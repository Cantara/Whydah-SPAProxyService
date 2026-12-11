---
name: spaproxy-spa-session-secret-scheme
description: Explains the real SPASessionSecret/StringXORer two-part XOR construction that SPAProxyService actually uses as its application-session map key, and documents that the README's "code in URL + secret in cookie" splitting flow (CookieManager, the commented-out SET-COOKIE code in ResponseUtil) is dead code never executed in production. Use this when touching net.whydah.service.spasession, debugging why a `{secret}` path param works without any cookie, reconciling SPAProxyService's README against its code, or deciding whether CookieManager/the commented cookie paths are safe to delete.
---

# SPAProxyService session-secret scheme: code vs. README

## What the code actually does

`SPASessionSecret` (`src/main/java/net/whydah/service/spasession/SPASessionSecret.java`) generates two random UUIDs and XORs them into one opaque value:

```java
this.secretPart1 = UUID.randomUUID().toString();
this.secretPart2 = UUID.randomUUID().toString();
this.secret = StringXORer.encode(secretPart1, secretPart2);
```

`StringXORer` (same package, package-private, final) does a repeating-key byte XOR then base64-encodes it (`encode`), with a matching `decode`. Nobody calls `decode` or `getSecretPart1()`/`getSecretPart2()` outside `SPASessionSecret` itself and its test — the split halves never leave the object. Only `getSecret()` (the combined, already-XORed value) is ever read by callers.

`SPASessionHelper.addReferenceToApplicationSession()` is where the secret becomes a session key:

```java
SPASessionSecret spaSessionSecret = new SPASessionSecret();
spaApplicationRepository.add(spaSessionSecret.getSecret(), appToken);
```

`SPAApplicationRepository.add`/`getApplicationTokenBySecret` just wrap a Hazelcast distributed map (`SPAPROXY_applicationTokenMap`) keyed by this single string. Every later call that needs the session — `UserAuthenticationResource` (`/{secret}/authenticate_user/`, `/{secret}/get_token_from_ticket/{ticket}`), `GenericProxyResource` (`/generic/{secret}/...`), and `SSOLoginResource` — takes `{secret}` as one path segment and calls `getApplicationTokenBySecret(secret)` with that whole combined string. There is no reassembly step anywhere: the "secret" the client ever sees and uses *is* `secretPart1 XOR secretPart2`, delivered as one value.

Delivery is also single-channel. `ResponseUtil.spaRedirectUrl()` puts it in the redirect URL: `?code=" + spaSessionSecret.getSecret()`. `ResponseUtil.okResponse()` puts it in a JSON body: `{"secret": spaSessionSecret.getSecret(), ...}`. Both are live, uncommented code paths.

## What the README claims (and why it's stale)

`README.md`'s "SPA SSO Flow" section describes a two-channel split:

> 1. ... Create 302-redirect with two secrets
>    - secret 1 is the code=xxx param on the redirect-URI ...
>    - secret 2 is in an embedded cookie in the 302-request
> 2. (Optional) if you are unable to get/process the cookie — do a js XREF request to `../load/{myapp}/ping` ...
> 3. to get the secret (initial application ticket) fo a secret1 XOR secret2

None of this is how the code behaves today:

- No cookie is ever set. `ResponseUtil.spaRedirectUrl()` has the `setCookie`/`SET-COOKIE` header build commented out (lines ~108–122); `ResponseUtil.okResponse()` has its `.cookie(getCookie(...))` call commented out too.
- The `/load/{myapp}/ping` endpoint the README tells clients to fall back to does not exist anywhere in `SPASessionResource` or elsewhere in `src/main` — there is no `ping` path in this service at all.
- `CookieManager` (same package) is almost entirely commented out. Its live code is just `getUserTokenIdFromCookie()` / the private `getUserTokenCookie()` helper — every caller of `getUserTokenIdFromCookie` is itself dead: one is inside a commented-out block in `SPASessionResource.renewTicket()` (marked `//ED: 2018-11-13 We do not know of any use case where this will be called`), the other is `CookieManager`'s own `getUserTokenId()`, which is inside the same class's large `/* ... */` commented-out region (lines ~52–175). So the class compiles and has tests (`CookieManagerTest`, `ResponseUtilTest`), but nothing in a running request path ever reaches its cookie-reading logic either.
- Client-side, this means there is no "secret1 XOR secret2" step to perform: the client already receives the fully-combined `secret` (in the URL `code=` param or the JSON `secret` field) and uses it verbatim as the `{secret}` path segment on every other endpoint.

## Practical implications

- **Don't "fix" a missing cookie** — if a client integration seems to be missing secret2's cookie, that's expected; the cookie path was never wired up. The single `secret` from the redirect/JSON response is sufficient and is what every downstream endpoint expects.
- **Don't implement README's `/ping` fallback** — it isn't there to call.
- **Safe-deletion candidate check**: if asked to clean up dead code in this module, `CookieManager`'s commented-out bodies and the commented cookie-construction code in `ResponseUtil`/`SPASessionResource` are confirmed unreachable — but note `CookieManagerTest`/`ResponseUtilTest` exist against the small live surface that remains, so don't delete those methods without checking the tests first.
- **If you need to update the docs**: the accurate flow is "redirect/response carries one opaque XOR-derived `secret`; use it as the `{secret}` path segment on `/authenticate_user/`, `/get_token_from_ticket/{ticket}`, or `/generic/{secret}/...`" — no splitting, no cookie, no ping round-trip.
