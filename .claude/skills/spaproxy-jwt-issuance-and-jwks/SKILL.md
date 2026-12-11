---
name: spaproxy-jwt-issuance-and-jwks
description: Covers how SPAProxyService builds and verifies its own RS256 JWTs with jose4j (AdvancedJWTokenUtil), serves them at /jwks (JwksEndpointController), and why SPAKeyStoreRepository.getUserTokenIdFromJWT brute-forces every stored key instead of using the JWT's kid header. Use this when touching JWT issuance/verification, the /jwks endpoint, bearer-auth on the generic proxy, or debugging why a previously-issued JWT does or doesn't still validate.
---

# SPAProxyService JWT issuance and JWKS verification

This is the RSA/jose4j JWT primitive that both the SSO-exchange-for-token flow and the
generic proxy's bearer-auth path share. It's one mechanism with two call sites — read this
before changing any of the three files below, because a change to key handling or claim
shape affects both callers at once.

## The three files

- `src/main/java/net/whydah/service/auth/AdvancedJWTokenUtil.java` — `buildJWT()` /
  `parseJWT()`, pure jose4j logic, no state.
- `src/main/java/net/whydah/service/auth/SPAKeyStoreRepository.java` — owns the actual
  `JsonWebKeySet`, backed by a Hazelcast map (`SPAPROXY_keystoreMap`) and mirrored to a local
  file `spa-keystore.jwks` (path = `System.getProperty("user.dir") + "/spa-keystore.jwks"`,
  written with `JsonWebKey.OutputControlLevel.INCLUDE_PRIVATE`, so it holds private keys in
  plaintext on disk).
- `src/main/java/net/whydah/service/auth/JwksEndpointController.java` — the one-liner
  `GET /jwks` endpoint that exposes the same keyset `PUBLIC_ONLY`.
- `src/main/java/net/whydah/service/auth/RsaJwkHelper.java` — key generation
  (`RsaJwkGenerator.generateJwk(2048)`, random UUID `kid`) and JWKS file load/save.

## Issuance: `AdvancedJWTokenUtil.buildJWT(RsaJsonWebKey, UserToken, String userTicket, String applicationId)`

Two call sites build a JWT the same way:
- `SSOLoginResource` (SSO exchange-for-token redirect, around line 301)
- `UserAuthenticationResource` (two call sites, ~86 and ~130)

All three call `spaKeyStoreRepository.getARandomKey()` for the signing key, then
`buildJWT(key, userToken, ticket, applicationToken.getApplicationID())`.

Claim shape set by `buildJWT`:
- `sub` = `usertoken.getUserName()`, `jti` = `usertoken.getUserTokenId()` (this is what
  `getUserTokenIdFromJWT` later reads back out), `iss` = `usertoken.getIssuer()`.
- `aud` = literal empty string `""` — not omitted, not null. `parseJWT`'s consumer uses
  `.setExpectedAudience(false, "")`, i.e. audience isn't *required* but if present must equal
  `""`. Don't change one side without the other.
- `exp` = now + `usertoken.getLifespan()` (ms, parsed with `Long.parseLong`) — the UserToken's
  own lifespan drives JWT expiry, there's no independent JWT TTL config.
- `applicationName`/`applicationId` claims come from the *first* `UserApplicationRoleEntry`
  matching `applicationId` (case-insensitive) in the user's role list — filtered again into a
  `roles` claim (list of `{orgName, roleName, roleValue}` maps) for every matching entry, not
  just the first.
- Signed with `AlgorithmIdentifiers.RSA_USING_SHA256` (RS256) and `jws.setKeyIdHeaderValue(key.getKeyId())`
  — the `kid` header is set on every JWT, but see below: nothing on the verify side uses it.

## Verification: `AdvancedJWTokenUtil.parseJWT(String jwt, Key key)`

Package-private, single-key verify: builds a fresh `JwtConsumer` per call requiring
expiration, subject, and a whitelist of exactly RS256, verifies with the one `Key` passed in,
and returns `null` (not a thrown exception) on any `InvalidJwtException` — including expiry.
Callers distinguish "bad signature" from "expired" only via the log line, never via return
value or a checked exception.

## The brute-force multi-key verify: `SPAKeyStoreRepository.getUserTokenIdFromJWT(String jwt)`

This is the one piece of real logic worth understanding before touching it:

```java
for (JsonWebKey jwk : getKeystore().getJsonWebKeys()) {
    claims = AdvancedJWTokenUtil.parseJWT(jwt, jwk.getKey());
    if (claims != null) break;
}
return claims.getJwtId();
```

Even though `buildJWT` stamps a `kid` header on every JWT it signs, nothing on the verify
side reads it. Instead it **linearly tries every key currently in the keystore** until one
parses successfully. This is why old JWTs keep validating long after new keys have been
generated: `SPAKeyStoreRepository` never evicts or rotates out old keys (no TTL, no key
rotation job in this repo) — `loadkeystoreFromLocalDisk()` only ever *adds* keys, so the
keystore only grows. The flip side: every key the service has ever generated is tried, in
keyset order, on every bearer-auth request, so verify cost is O(number of keys ever issued),
not O(1).

Gotcha when debugging "token won't validate": if **no** key in the loop produces non-null
`claims`, the subsequent `claims.getJwtId()` throws an unchecked `NullPointerException` that
gets swallowed by the method's own `catch (Exception e)` and logged as `"Failed to retrieve
the keystore before parsing JWT."` — a misleading message, since the keystore loaded fine;
the real failure is "no key in the store could verify this JWT" (wrong signer, corrupted
token, or the signing key is in a sibling Hazelcast member that hasn't synced yet — see
below). The method then just returns `null`, and both call sites in
`GenericProxyResource` (`getGenericWithJWT`, `postGenericWithJWT`) turn that into a plain
403 with no further detail.

## Signing-key selection is random, not "current"

`getARandomKey()` calls `syncMap()` then `RsaJwkHelper.getKeyFromKeyStore(keySet, -1)`
(`index == -1` is the sentinel for "pick uniformly at random via `RandomUtils.nextInt`" in
`RsaJwkHelper.getKeyFromKeyStore(JsonWebKeySet, int)`). There is no notion of a single
"current" signing key — every `buildJWT` call may sign with a different, uniformly-random
key out of the *entire* history of keys this cluster has ever generated. New callers should
not assume "the newest key" or "the first key" is what gets used for signing.

## `syncMap()` runs on every build and every /jwks fetch — and writes to disk

Both `getARandomKey()` and `getKeystore()` (used by `/jwks` and by
`getUserTokenIdFromJWT`) call `syncMap()` first. `syncMap()` walks the Hazelcast map, adds
any keys present there but missing from the in-memory `keySet` (i.e. keys generated by a
sibling cluster member), and then unconditionally calls
`RsaJwkHelper.saveKeystoretoFile(keystoreSource, keySet)` — a full rewrite of
`spa-keystore.jwks` to local disk. In practice this means **every JWT issuance, every
bearer-auth verify, and every `/jwks` request does a local-disk write**, not just key
creation. If you're chasing an I/O or latency issue on these paths, this is the place to
look, and it's also why the JWKS file on disk can legitimately differ between cluster
members until their next `syncMap()` call.

## `/jwks` endpoint

`JwksEndpointController` (`@Path("/jwks")`, constant `JwksEndpointController.JWKS_PATH`) is a
thin wrapper: `spaKeyStoreRepository.getKeystore().toJson(JsonWebKey.OutputControlLevel.PUBLIC_ONLY)`.
On any exception it returns 500 with a `Location: FALLBACK_URL` header and open CORS headers
— no body, so a client can't distinguish "keystore empty" from "serialization blew up" from
the response alone. `JWKSEndpointTest` only asserts `200` + the presence of `keys`, `kty:RSA`,
`kid`, `n`, `e` — it does not test the 500 path or assert private fields are absent, so
don't rely on test coverage to catch an accidental switch to `INCLUDE_PRIVATE` here.

## Where this plugs into the proxy

`GenericProxyResource` has two pairs of endpoints: `{secret}/{userTokenId}/{proxySpecificationName}`
(userTokenId given directly in the path, no JWT involved) vs. `{secret}/{proxySpecificationName}`
with an `Authorization: Bearer <jwt>` header (`BEARER_TOKEN_PREFIX = "bearer"`, matched
case-insensitively, header value substring'd after the prefix and trimmed) — the latter is
`getGenericWithJWT`/`postGenericWithJWT`, which resolve `userTokenId` via
`spaKeyStoreRepository.getUserTokenIdFromJWT(jwt)` and return 403 on `null`/empty.

## Not duplicated here

High-level architecture (how SPAProxyService fits with OAuth2Service/jjwt, token mapping
Whydah↔JWT, the two-independent-JWT-implementations note, PQC/ML-DSA feasibility) is covered
by the `whydah-support-services`, `cantara-whydah`, and `whydah-sdk-development` skills —
this skill only covers the concrete jose4j/Hazelcast mechanics inside this one repo.
