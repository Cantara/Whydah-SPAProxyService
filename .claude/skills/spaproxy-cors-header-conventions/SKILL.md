---
name: spaproxy-cors-header-conventions
description: Documents the repeated-but-inconsistent Access-Control-Allow-* header pattern across SPASessionResource, SSOLoginResource, SSOLoginUtil, GenericProxyResource, JwksEndpointController, ResponseUtil and UserResponseUtil — which of four different origin values each response uses, and the specific early-return/error paths across these classes that silently omit the headers. Use this when adding or changing any endpoint in SPAProxyService that a browser SPA calls directly (not via a server-to-server proxy), or when debugging a CORS failure reported by a browser against this service.
---

# SPAProxyService CORS header conventions

Every endpoint a browser SPA talks to directly needs its own
`Access-Control-Allow-Origin` / `-Credentials` / `-Headers` headers set by hand — there is
no servlet filter or Spring `CorsConfiguration` doing this centrally. Each resource method
builds its own `Response` and must remember to add them. That makes it easy to add a new
endpoint, or a new early-return branch in an existing one, that works fine from curl/Postman
but fails in a browser with an opaque CORS error instead of the real status code.

## The four origin values in use, and where

There is no single helper everyone calls. Four different ways of computing
`Access-Control-Allow-Origin` are spread across the codebase, and they are not
interchangeable:

| Value | Used in | Notes |
|---|---|---|
| literal `"*"` | `SPASessionResource.redirectToFallbackUrl()`; `JwksEndpointController.getJwks()` catch block | Unconditional — ignores `allow.origin` config |
| `Configuration.getBoolean("allow.origin") ? "*" : spaRedirectUrl` | `ResponseUtil.spaRedirectUrl()` (used by `SPASessionResource#initSPASessionAndRedirectToSPA`, the `/load/{appName}` endpoint) | The **only** call site that reads the `allow.origin` config flag at all |
| `credentialStore.findRedirectUrl(application)` | `ResponseUtil.okResponse()` (`/api/{appName}`); `GenericProxyResource.proxyRequest()`; `UserResponseUtil.createResponseWithHeader()` (via `UserAuthenticationResource`, and `SSOLoginResource.getJWTFromSSOLoginSession`) | Checks the application's ACL for an `OAUTH2_REDIRECT` entry first, then `application.getApplicationUrl()`, then `CredentialStore.FALLBACK_URL` (`CredentialStore.findRedirectUrl`, ~line 181) |
| `application.getApplicationUrl()` directly | `SSOLoginUtil.initializeSSOLoginResponse()`; `SSOLoginResource.completeSSOUserLogin()` | Skips the ACL/fallback logic above — can differ from `findRedirectUrl` for any app with an `OAUTH2_REDIRECT` ACL entry configured |

If you're adding a new endpoint, match whichever of these the *sibling* endpoint in the same
resource uses — don't default to `"*"` just because it's simplest, and don't assume
`findRedirectUrl(application)` and `application.getApplicationUrl()` are the same value; they
diverge whenever ACLs are involved.

`SPASessionResource` is the sharpest example of the inconsistency: the success path
(`initSPASessionAndRedirectToSPA` → `ResponseUtil.spaRedirectUrl`) honors `allow.origin`, but
its own `redirectToFallbackUrl()` fallback (used when the app isn't found) hardcodes `"*"`
regardless of that config.

## The three-or-four headers that travel together

The recurring bundle is:
```java
.header("Access-Control-Allow-Origin", <one of the four values above>)
.header("Access-Control-Allow-Credentials", true)
.header("Access-Control-Allow-Headers", "*")
```
`ResponseUtil.spaRedirectUrl()` additionally adds `Access-Control-Expose-Headers: Cookie` —
no other call site does, so don't assume it's part of the standard trio.

## Where the headers are missing (the actual regression risk)

The bug this skill exists to prevent isn't picking the wrong origin — it's an early-return
branch that has no CORS headers at all. The browser then reports a generic CORS/network
failure, hiding the real 401/403/404/500 from the SPA's JS. This pattern already exists
in multiple places; don't make it worse when adding a new branch, and don't assume an
existing error path already has headers just because a sibling success path does:

- **`JwksEndpointController.getJwks()`** — the success path (`200`, the normal case) has
  **no CORS headers whatsoever**. Only the `catch` block (`500`) sets `Access-Control-Allow-Origin: "*"`.
  A browser fetching `/jwks` directly will fail CORS on the common case and only "work"
  (CORS-wise) on failure.
- **`GenericProxyResource`** — the `FORBIDDEN` returns for an unresolvable `secret` (all four
  of `getGeneric`, `getGenericWithJWT`, `postGeneric`, `postGenericWithJWT`) and the
  `NOT_FOUND` for an unknown `proxySpecificationName` inside `proxyRequest()` have no CORS
  headers. Only the final successful `fromResponse(response)...build()` at the bottom of
  `proxyRequest()` adds them.
- **`UserAuthenticationResource`** — every early `FORBIDDEN`/`INTERNAL_SERVER_ERROR` return
  (`username`/`password` null, unresolvable `secret`, invalid `UserToken`, failed ticket
  renewal in `getJWTFromTicket`) is bare. Only the final success call into
  `UserResponseUtil.createResponseWithHeader(...)` sets headers.
- **`SSOLoginResource.getJWTFromSSOLoginSession()`** shows the inconsistency *within one
  method*: the `UNAUTHORIZED` (unknown secret) and `NOT_FOUND` (unknown app) early returns
  near the top have no CORS headers, but a few lines later the `FORBIDDEN` returned when the
  resolved `UserToken` is invalid explicitly sets all three headers against `redirectURI`.
  If you touch this method, keep that asymmetry in mind rather than copying whichever branch
  is closest above your edit.
- **`SSOLoginUtil`**'s shared verifier helpers (`verifySSOLoginSession`,
  `verifySSOLoginSessionWithSessionSecret`, `verifySSOLoginSessionIgnoreSessionSecret`) return
  bare `NOT_FOUND`/`FORBIDDEN` responses with no headers; every caller in `SSOLoginResource`
  that uses `Optional<Response> optionalResponse = verify...(...)` and returns it unchanged
  inherits that gap.

No existing test asserts on these missing-header cases — `ResponseUtilTest`,
`SSOLoginUtilTest`, `SSOLoginResourceWithSessionTest`, and
`SSOLoginResourceWithoutSessionTest` only check headers on *success* responses (e.g.
`SSOLoginUtilTest` asserts `Access-Control-Allow-Origin` equals `applicationUrl` on the
happy path of `initializeSSOLoginResponse`). There's no regression net here — if you fix or
intentionally change one of the gaps above, add the header assertion to the relevant test
alongside it.

## Practical checklist for a new SPA-facing endpoint

1. Does this endpoint get called by browser JS directly (not server-to-server)? If not, skip
   CORS entirely — most internal/proxy-target calls don't need it.
2. Pick the origin value by matching the sibling success-path endpoint in the same resource
   class — check the table above for which of the four patterns that resource already uses.
3. Audit every early return (`FORBIDDEN`, `NOT_FOUND`, `UNAUTHORIZED`, `INTERNAL_SERVER_ERROR`)
   you add or touch. Decide explicitly whether it needs the same three headers as the success
   path — the existing code is not a reliable template, since (as above) most error paths in
   this codebase omit them.
4. If you're reusing `ResponseUtil`, `UserResponseUtil`, or `SSOLoginUtil` helpers, check
   which origin-value variant they use (table above) rather than assuming.
