---
name: spaproxy-generic-proxy-dual-auth-paths
description: Explains the two parallel authentication paths on GenericProxyResource's /generic/{secret}/... endpoints — path-supplied userTokenId vs. an Authorization Bearer JWT decoded via SPAKeyStoreRepository — and the 4-way near-duplicate code this creates across GET/POST. Use this when adding/modifying a method on GenericProxyResource, adding a third HTTP verb to it, debugging why a request returns FORBIDDEN/404, or changing how userTokenId is resolved.
---

# GenericProxyResource dual authentication paths

`src/main/java/net/whydah/service/httpproxy/GenericProxyResource.java` exposes `/generic/...`
(`API_PATH = "/generic"`) and resolves the caller's `userTokenId` in one of two ways, selected
purely by **path segment count** — not by any header or query param:

- `GET|POST /generic/{secret}/{userTokenId}/{proxySpecificationName}` (3 segments after
  `/generic`) — `userTokenId` comes straight from the path (`getGeneric` / `postGeneric`).
- `GET|POST /generic/{secret}/{proxySpecificationName}` (2 segments) — `userTokenId` is
  derived from an `Authorization: Bearer <jwt>` header (`getGenericWithJWT` /
  `postGenericWithJWT`).

JAX-RS dispatches between these two overloads on segment count alone, so there is no single
`@Path` to edit — the pattern is physically duplicated per verb. **Adding a third verb (e.g.
PUT) means writing this same pair of methods a third time**; there is no shared routing layer
to extend. All four existing methods (`getGeneric`, `getGenericWithJWT`, `postGeneric`,
`postGenericWithJWT`) are copy-pasted near-identically — the only differences are the HTTP
method passed to `proxyRequest(...)` and whether `userTokenId` is a `@PathParam` or derived
from the JWT. If you change the secret-lookup or JWT-decode logic, you must change it in all
four places (or extract a shared helper — none exists today).

## Step 1 — secret lookup (identical in all 4 methods)

```java
ApplicationToken applicationToken = spaApplicationRepository.getApplicationTokenBySecret(secret);
if (applicationToken == null) {
    return status(Status.FORBIDDEN).build();
}
```

`SPAApplicationRepository.getApplicationTokenBySecret` (`src/main/java/net/whydah/service/SPAApplicationRepository.java`)
is a plain Hazelcast map (`SPAPROXY_applicationTokenMap`) lookup keyed by the raw secret string
— no hashing/constant-time comparison. An unknown secret and a `null`/empty secret both just
return `null` from the map lookup, and the resource always converts that into `403 FORBIDDEN`
(not 401, despite test method names like `get_withoutValidSecret_401` in
`GenericProxyResourceTest` — the asserted status is actually `Status.FORBIDDEN`/403).

## Step 2a — path-supplied userTokenId (`getGeneric`, `postGeneric`)

`userTokenId` is taken as-is from the path with no validation at this layer — it is trusted
input to `TemplateUtil.getCloneWithReplacements(...)` downstream in `proxyRequest`.

## Step 2b — JWT-derived userTokenId (`getGenericWithJWT`, `postGenericWithJWT`)

```java
if (authorizationHeader != null && authorizationHeader.toLowerCase().startsWith(BEARER_TOKEN_PREFIX + " ")) {
    String jwt = authorizationHeader.substring(BEARER_TOKEN_PREFIX.length()).trim();
    userTokenId = spaKeyStoreRepository.getUserTokenIdFromJWT(jwt);
    if (userTokenId == null || userTokenId.isEmpty()) {
        return status(Status.FORBIDDEN).build();
    }
} else {
    return status(Status.FORBIDDEN).build();
}
```

`BEARER_TOKEN_PREFIX = "bearer"` (lowercase constant; the header is lower-cased before the
`startsWith` check, so `Bearer`, `BEARER`, etc. all work — but the literal substring removed
is just the 6 chars of `"bearer"`, relying on `.trim()` to eat the following space).

`SPAKeyStoreRepository.getUserTokenIdFromJWT(jwt)` (`src/main/java/net/whydah/service/auth/SPAKeyStoreRepository.java`):
- Does **not** use the JWT's `kid` header to pick a key. It iterates every `JsonWebKey` in the
  shared Hazelcast-backed keystore (`SPAPROXY_keystoreMap`) via `getKeystore().getJsonWebKeys()`
  and calls `AdvancedJWTokenUtil.parseJWT(jwt, jwk.getKey())` on each, stopping at the first key
  that validates (RS256-only, required `exp` + `sub`, 30s clock skew — see
  `AdvancedJWTokenUtil.parseJWT`). In a multi-node Hazelcast grid this means a JWT signed by
  node A's key can be validated by node B as long as B has synced that key into its map.
  `syncMap()` is what pulls in keys other grid members added.
- The returned "userTokenId" is actually the JWT's **`jti` claim** (`claims.getJwtId()`), not
  `sub` (`sub` holds the username — see `AdvancedJWTokenUtil.buildJWT`, which sets
  `claims.setJwtId(usertoken.getUserTokenId())`). If you're tracing why a decoded value doesn't
  look like a username, that's why.
- If **no** key in the keystore validates the JWT, `claims` stays `null` and
  `claims.getJwtId()` throws an NPE that's caught by the method's own `catch (Exception e)` —
  logged as `"Failed to retrieve the keystore before parsing JWT."` (a misleading message for
  this case) and the method returns `null`, which the resource then turns into `403 FORBIDDEN`.
  There's no way to tell "all keys rejected" apart from an actual keystore-load error from the
  resource's perspective — both just produce `FORBIDDEN`.

## Step 3 — shared proxying + NOT_FOUND

Both auth paths converge on the same private `proxyRequest(httpMethod, proxySpecificationName,
applicationToken, userTokenId, httpheaders)`. If `proxySpecifications.get(httpMethod,
proxySpecificationName)` has no match, it's `404 NOT_FOUND` — this is the *only* place that
returns 404 in this resource; everything auth-related is 403. See
`GenericProxyResourceTest` for the concrete wire-level expectations
(`get_withoutValidSecret_401` → 403, `get_validSecret_unkown_proxySpecification_404` → 404,
`sts_validate_usertokenid_jwt` / `sts_validate_jwt` for the Bearer-header shape used in tests:
`header("AUTHORIZATION", "Bearer " + validJwt)`).

## Checklist for adding a third HTTP verb

1. Add two new `@Path` methods on `GenericProxyResource`, one with `{userTokenId}` in the path,
   one without — mirroring an existing GET/POST pair exactly (secret lookup block, then either
   the path-param branch or the Bearer/JWT branch).
2. Call `proxyRequest(HttpMethod.<VERB>, ...)` and add the matching `else if` branch inside
   `proxyRequest` (it currently only branches on `GET`/`POST`; anything else falls through to
   `INTERNAL_SERVER_ERROR`).
3. You'll likely want a `<Verb>CommandGenericProxy` class alongside `GetCommandGenericProxy`/
   `PostCommandGenericProxy` — but that class's internals (and the proxy-spec template
   substitution itself) are out of scope here; see the proxy-spec-focused skills for that.
