---
name: spaproxy-spa-npm-library-api-contract
description: Maps the full external HTTP surface SPAProxyService exposes to the companion Whydah SPA JavaScript NPM Library and other browser SPA clients — /proxy/load, /proxy/api, /proxy/generic, /proxy/jwks and /proxy/application/.../ssologin — as one "which endpoint for which client scenario" reference. Use this when integrating a new SPA against SPAProxyService, reviewing a PR that adds or changes a client-facing route, or deciding which of several look-alike endpoints (session bootstrap vs. popup SSO vs. generic proxy) a given client call should use.
---

# SPAProxyService: SPA/NPM-library API contract

All routes below are mounted under the servlet context path `Main.CONTEXT_PATH = "/proxy"`
(`src/main/java/net/whydah/service/Main.java:31`), so every path a browser calls is
`https://<host>/proxy/...`. This skill is the cross-endpoint map; for the internals of any
one endpoint, follow the pointer to the deeper skill instead of re-deriving it here.

## The one shared concept: the session `secret`

Every family below keys off the **same** Hazelcast-backed `secret -> ApplicationToken`
map (`SPAApplicationRepository`, `src/main/java/net/whydah/service/SPAApplicationRepository.java`).
A `secret` minted by step 1 is the only thing that unlocks steps 2–4. There is no per-endpoint
secret — if you mint one via `/proxy/load`, it is valid as `{secret}` on `/proxy/api/...`,
`/proxy/generic/...` and `/proxy/application/session/{spaSessionSecret}/...` alike (the path
param is spelled differently per resource — `secret`, `spaSessionSecret` — but it is the same
value). See `spaproxy-spa-session-secret-scheme` for how the secret is actually constructed
(XOR of two UUIDs) and which parts of the README's two-secret cookie story are dead code.

## Client-scenario decision map

| Scenario | Call this first | Then this |
|---|---|---|
| New SPA, first load, no secret yet | `GET /proxy/load/{appName}` (browser top-level redirect) or `GET /proxy/load/api/{appName}` (XHR/JSON) | pick a row below |
| SPA has its own login form (no SSOLoginWebApp popup) | `POST /proxy/api/{secret}/authenticate_user/` | — |
| SPA already has a `ticket` (from `/proxy/load`'s `&ticket=`) and wants a JWT | `GET`/`POST /proxy/api/{secret}/get_token_from_ticket/{ticket}` | — |
| SPA wants the SSOLoginWebApp popup flow, **and already has** a `spaSessionSecret` | `POST /proxy/application/session/{spaSessionSecret}/user/auth/ssologin` | open the returned `ssoLoginUrl` as a popup, then `POST .../{ssoLoginUUID}/exchange-for-token` |
| SPA wants the popup flow but has **no** session secret yet (e.g. deep-link straight into login) | `POST /proxy/application/{appName}/user/auth/ssologin` | same popup/complete dance, without-session variant |
| SPA (or a backend on its behalf) needs to call a non-SPAProxy backend endpoint without exposing credentials to the browser | `GET`/`POST /proxy/generic/{secret}/{userTokenId}/{proxySpecificationName}` **or** `.../{secret}/{proxySpecificationName}` + `Authorization: Bearer <jwt>` | — |
| Something downstream wants to verify a JWT SPAProxy issued, independently | `GET /proxy/jwks` | — |
| "Is SPAProxy up and pointed at the right STS?" (not part of the SPA contract, but the first thing to check when any of the above misbehaves) | `GET /proxy/health` | — |

## 1. Session bootstrap — `SPASessionResource` (`PROXY_PATH = "/load"`)

- `GET /proxy/load/{appName}` — top-level browser navigation entry point. On success, 302s
  back to the application's registered redirect URL with `?code=<secret>` (and `&ticket=...`
  if a ticket was renewed). `Access-Control-Allow-Origin` is `*` if `allow.origin=true` in
  config, otherwise the app's own redirect URL (`ResponseUtil.spaRedirectUrl`).
- `GET /proxy/load/api/{appName}` — same lookup, but returns `200` with a JSON body
  `{"secret": "...", "ticket": "..."}` instead of a redirect, and always locks
  `Access-Control-Allow-Origin` to the app's redirect URL (`ResponseUtil.okResponse`). This is
  the variant an NPM-library XHR call should use when it cannot follow a cross-origin redirect
  and read the `Location` header itself.
- Both accept either a `userticket` or `ticket` query param to renew an existing ticket
  (`renewTicket()` checks `userticket` first, falls back to `ticket` — "userticket" is the name
  used by SSOLoginWebApp specifically).
- **Gotcha for integrators**: an unknown `{appName}` does **not** 404 — both methods redirect to
  `CredentialStore.FALLBACK_URL` instead. A typo'd `appName` in client config looks like a
  working redirect until you inspect where it actually lands.
- Deeper dive: `spaproxy-sso-session-init-flow`.

## 2. Direct credential / ticket exchange — `UserAuthenticationResource` (`API_PATH = "/api"`)

- `POST /proxy/api/{secret}/authenticate_user/` — form params `username`, `password`. Returns
  a JWT in the body (`UserResponseUtil.createResponseWithHeader`) or `403` if the credentials
  or the `{secret}` don't resolve. Use this only for SPAs that run their own username/password
  form instead of delegating to SSOLoginWebApp's popup (section 3).
- `GET`/`POST /proxy/api/{secret}/get_token_from_ticket/{ticket}` — exchanges a ticket (e.g. the
  one `/proxy/load` handed back) for a JWT. Both verbs call the same private
  `getJWTFromTicket()`.
- Every path here requires a `{secret}` already minted by section 1 — `authenticateUser` will
  try to silently re-mint an `ApplicationToken` via `createApplicationToken()` if the first
  lookup finds a stale one, but it still needs the original `{secret}` to key that retry.

## 3. SSOLoginWebApp popup flow — `SSOLoginResource` (mounted at root `"/"`, so the full paths
below already include everything after `/proxy`)

Four endpoints move one `SSOLoginSession` through `INITIALIZED -> REDIRECTED -> COMPLETE`,
in two parallel path families that differ only in whether the SPA already holds a session
secret:

- `WITH_SESSION_PATH = "/application/session/{spaSessionSecret}/user/auth/ssologin"`
- `WITHOUT_SESSION_PATH = "/application/{appName}/user/auth/ssologin"`

| Step | With-session endpoint | Without-session endpoint |
|---|---|---|
| 1. Initialize | `POST .../ssologin` → JSON `{ssoLoginUrl, ssoLoginUUID}` | `POST .../ssologin` → same shape |
| 2. Popup entry | `GET .../ssologin/{ssoLoginUUID}` → 302 into SSOLoginWebApp's `/login` | `GET .../ssologin/{ssoLoginUUID}` → same |
| 3. Callback from SSOLoginWebApp (not called by the SPA directly) | — (reuses the without-session path below even for with-session sessions) | `GET .../ssologin/{ssoLoginUUID}/complete?userticket=...` |
| 4. Token exchange | `POST .../ssologin/{ssoLoginUUID}/exchange-for-token` → JWT | converges onto the with-session endpoint above (see note) |

There is only **one** `complete` endpoint, and it lives under the without-session,
`{appName}`-keyed path (`SSOLoginResource.completeSSOUserLogin`) — SSOLoginWebApp calls it as
the shared callback regardless of which family initiated the session. What it does next
branches on `ssoLoginSession.hasSpaSessionSecretHash()`:
- **with-session session** (secret hash already set at init) → redirects straight to the
  app's registered redirect URL, no `code` param. The SPA already has its secret; it just
  calls step 4's `exchange-for-token` with the secret + `ssoLoginUUID` it already held.
- **without-session session** (no secret hash yet) → mints a brand-new `SPASessionSecret`
  here (`spaSessionHelper.addReferenceToApplicationSession`), stores its hash on the session,
  and redirects to the app's URL with `?code=<new secret>`. The SPA must pick up that `code`
  and **then call the with-session `exchange-for-token` endpoint** using it, with the *same*
  `ssoLoginUUID` from step 1 — the two families converge on that one call.

So the npm library's choice of initiate/redirect endpoint (with- vs. without-session) is a
one-time decision per integration based on whether a `spaSessionSecret` already exists, but
`exchange-for-token` is always the with-session-shaped call. Mixing up *which secret* you hand
it will fail — `verifySSOLoginSessionWithSessionSecret` 403s if the hash of the secret you pass
doesn't match the hash stored on the session (the one set either at without-session init or by
`complete`, per above).
Deeper dive on the state machine and 403/404 causes: `spaproxy-ssologin-popup-state-machine`.

## 4. Generic backend proxy — `GenericProxyResource` (`API_PATH = "/generic"`)

- `GET`/`POST /proxy/generic/{secret}/{userTokenId}/{proxySpecificationName}`
- `GET`/`POST /proxy/generic/{secret}/{proxySpecificationName}` + `Authorization: Bearer <jwt>`

Pick the bearer-JWT variant once your SPA already holds a JWT from section 2 or 3 — it avoids
threading `userTokenId` through the URL again. Both variants 403 if `{secret}` doesn't resolve
to an `ApplicationToken` via `SPAApplicationRepository.getApplicationTokenBySecret`, and 404 if
no `proxy-specifications/{VERB}-{proxySpecificationName}.json` file matches. This endpoint
exists for a client that needs to reach some *other* Whydah-internal backend through
SPAProxy's credentials rather than calling it directly from the browser.
Deeper dive on auth-path selection: `spaproxy-generic-proxy-dual-auth-paths`. Deeper dive on
authoring the JSON spec files themselves: `spaproxy-generic-proxy-specifications`.

## 5. JWKS — `JwksEndpointController` (`JWKS_PATH = "/jwks"`)

`GET /proxy/jwks` — public-only JWK set for independently verifying JWTs minted by sections
2–4. The npm library itself doesn't need this (it just carries the JWT it was handed); this is
for a downstream service receiving that JWT from the SPA and wanting to verify it without
calling back into SPAProxy. Deeper dive: `spaproxy-jwt-issuance-and-jwks`.

## 6. Health — `HealthResource` (`HEALTH_PATH = "/health"`)

`GET /proxy/health` — not part of the SPA contract, but the first call to make when any of the
above misbehaves: reports `STS`/`UAS` URLs this instance is configured against,
`hasValidApplicationToken`, and a per-application session count. A wrong `STS`/`UAS` here
explains downstream 403s from every section above before you go looking at the SPA's own code.

## CORS note

Every row above is a direct browser-to-SPAProxy call, and each resource method sets its own
`Access-Control-Allow-*` headers by hand (no shared filter) — see
`spaproxy-cors-header-conventions` for exactly which of four different origin values each one
uses and which error branches forget the headers entirely (a real integration symptom: a 403
that curl shows fine but the browser reports only as an opaque CORS failure).
