---
name: spaproxy-sso-session-init-flow
description: Explains SPASessionResource's two GET entry points (/proxy/load/{appName} and /proxy/load/api/{appName}) — application lookup, the dual userticket/ticket renewal param, and the no-such-app fallback redirect. Use when touching session-init request handling in SPAProxyService (adding a param, changing the fallback, debugging why a secret didn't survive two calls, or reasoning about auth exemption for these routes) — not for the SPASessionSecret/StringXORer internals or the separate SSOLoginResource popup flow.
---

# SPASessionResource request-entry-point mechanics

File: `src/main/java/net/whydah/service/spasession/SPASessionResource.java`

## Route shape

Class-level `@Path(PROXY_PATH)` where `PROXY_PATH = "/load"`, mounted under the
app's servlet context path `Main.CONTEXT_PATH = "/proxy"` (set in
`Main.start()`). So the two real routes are:

- `GET /proxy/load/{appName}` → `initSPASessionAndRedirectToSPA` (302 redirect flow)
- `GET /proxy/load/api/{appName}` → `initSPASession` (JSON-body flow)

Note the second one is **not** `/proxy/api/{appName}` — `"/api/{appName}"` is a
`@Path` on the method, relative to the class's `/load`, so `api` nests under
`load` too. Easy to misstate from memory; check `PROXY_PATH` + the method
`@Path` together if you need the literal route.

The javadoc on `initSPASessionAndRedirectToSPA` says it "should be preferred"
over `/api/{appName}`; the code comment above `initSPASession` explains why
the API variant exists at all — a CORS workaround for SPA client scripts that
can't follow a cross-origin redirect and read `Access-Control-Allow-Origin`
themselves.

## Both endpoints run the identical 3-step body

Only the final `Response` shape differs. Everything else — lookup, ticket
renewal, session bookkeeping — is shared:

1. `credentialStore.findApplication(appName)` — case-insensitive match against
   either `application.getName()` or `application.getId()`
   (`CredentialStore.findApp`). If not found on the first pass, it forces
   `getWas().updateApplinks(true)` and retries once before giving up. On a hit,
   it re-fetches the full `Application` via `CommandGetApplication` using the
   admin user token, because the app secret is obfuscated in the cached
   application list (`CredentialStore.findApplication`, see the "HUY:" comment).
2. `renewTicket(httpServletRequest)` on `SPASessionResource` — **reads
   `userticket` first, falls back to `ticket`** if `userticket` is null or
   empty:
   ```java
   String userticket = httpServletRequest.getParameter("userticket");
   if (userticket == null || userticket.isEmpty()) {
       userticket = httpServletRequest.getParameter("ticket");
   }
   ```
   The inline comment says this dual handling is temporary ("TODO") and dates
   back to 2018-11-13 ("userticket is used by SSOLWA... ticket is used by
   other clients at the moment") — it's still load-bearing, don't remove
   either param without checking both callers. If `SPASessionHelper.renewTicketWithUserTicket`
   can't resolve a user token (bad/expired/missing ticket), `newTicket` just
   ends up `null` — there's no error response for this; it silently proceeds
   without a ticket. A second code path using the raw cookie-derived
   `userTokenId` is commented out in `renewTicket()` with the note "We do not
   know of any use case where this will be called" — dead code, not a hidden
   fallback.
3. `initializer.addReferenceToApplicationSession(application)`
   (`SPASessionHelper`) — looks for an existing session for this
   `application.getId()` by linear-scanning `spaApplicationRepository.allSessions()`
   (`findSession`). If found, it `remove()`s that map entry (discarding the old
   secret as the key) and reuses the `ApplicationToken`; if not found, it logs
   the app on fresh via `CommandLogonApplication`. Either way it then mints a
   **brand-new `SPASessionSecret`** and re-adds the token under that new
   secret. **Practical gotcha:** calling either entry point twice in a row for
   the same app invalidates the first secret — there's no multi-active-secret
   support per application, by design.

## No-such-app path is a redirect on *both* endpoints

If `findApplication` returns null, both methods call the same
`redirectToFallbackUrl()` — including the JSON `/load/api/{appName}` endpoint.
There is no JSON error body for "app not found"; an SPA client hitting the API
variant for an unknown app still gets a 302, not a 4xx/JSON error, to
`CredentialStore.FALLBACK_URL` (`Configuration.getString("fallbackurl")`). That
fallback response always sets `Access-Control-Allow-Origin: *`, unlike the
success path (`ResponseUtil.spaRedirectUrl`), which only uses `*` when
`Configuration.getBoolean("allow.origin")` is true and otherwise echoes the
app's own `spaRedirectUrl` back as the origin.

## Response shape differences (where the two endpoints actually diverge)

- `initSPASessionAndRedirectToSPA` → `ResponseUtil.spaRedirectUrl`: 302 with
  `Location: <redirectUrl>?code=<secret>` and `&ticket=<newTicket>` appended
  only when `newTicket != null`.
- `initSPASession` → `ResponseUtil.okResponse`: 200 with a JSON body
  `{"secret": "...", "ticket": "..."}` (ticket key omitted, not null, when
  there's no new ticket), and `Access-Control-Allow-Origin` set to the app's
  redirect URL (`credentialStore.findRedirectUrl(application)`), not `*`.

## Auth-exemption mismatch worth knowing about

`Main.buildSecurityHandler()` adds an `ALLOWED` constraint mapping with
`pathSpec = SPASessionResource.PROXY_PATH` — i.e. the literal string `"/load"`,
with no `/*` wildcard. Jetty path specs without a wildcard only match that
exact path, not `/load/{appName}` or `/load/api/{appName}` — the actual routes
in this class. In practice this doesn't bite: the only *other* constraints
are scoped to `/client/*` and `/admin/*`, neither of which matches `/load/...`
either, so these endpoints are unauthenticated by default regardless of
whether the `ALLOWED` mapping technically applies. If someone ever adds a
broader constraint (e.g. on `/*`), this mapping will stop doing what its
comment claims — fix it to `"/load/*"` at that point.
