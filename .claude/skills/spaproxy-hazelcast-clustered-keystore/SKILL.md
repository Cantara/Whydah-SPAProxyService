---
name: spaproxy-hazelcast-clustered-keystore
description: Explains SPAKeyStoreRepository's hybrid local-disk (spa-keystore.jwks) + Hazelcast shared-map JWT signing-key store in Whydah-SPAProxyService — first-boot key generation in loadkeystoreFromLocalDisk, cross-instance key reconciliation in syncMap, and the hazelcast.xml resolution order (system property -Dhazelcast.config, then classpath fallback). Use when debugging why different SPAProxyService instances sign or validate JWTs with different keys, why a fleet accumulates more keys than expected on scale-up/restart, or when touching hazelcast.xml or the hazelcast.config system property for this service.
---

# SPAKeyStoreRepository: clustered JWT keystore

`src/main/java/net/whydah/service/auth/SPAKeyStoreRepository.java` is the only source of RSA
keys used to sign and verify the JWTs this service issues (`getARandomKey()`, called from
`UserAuthenticationResource` and `SSOLoginResource`) and to serve the public JWKS endpoint
(`JwksEndpointController` calls `spaKeyStoreRepository.getKeystore()`). This skill covers the
**clustering/persistence** mechanics — not JWT building (`AdvancedJWTokenUtil`), not what the
keys sign (see the session-secret / SSO popup skills in this repo).

Two data stores back every instance, and they are kept in sync lazily, not atomically:

- **Local disk**: `spa-keystore.jwks`, path = `System.getProperty("user.dir") + "/spa-keystore.jwks"`
  (a `static` field set once at class load — line 28). Read/written via `RsaJwkHelper`
  (`loadJWKS`, `saveKeystoretoFile`, `addToKeyStore`) and `FileUtils`.
- **Shared Hazelcast map** `"SPAPROXY_keystoreMap"`, created in the constructor
  (`hazelcastInstance.getMap(gridPrefix + "_keystoreMap")`, `gridPrefix = "SPAPROXY"`). This
  same `"SPAPROXY"` prefix + independent `Hazelcast.newHazelcastInstance(...)` call pattern is
  repeated in `SSOLoginRepository` (`"_userloginSessionMap"`) and `SPAApplicationRepository` —
  each repository bean bootstraps its *own* Hazelcast instance in its constructor rather than
  sharing one via DI; they end up as members of the same cluster only because they load
  compatible config and the map names are namespaced by the shared prefix to avoid collisions.

## Hazelcast config resolution order (constructor, lines 33–59)

```java
String xmlFileName = System.getProperty("hazelcast.config");
Config hazelcastConfig = new Config();

if (xmlFileName != null && !xmlFileName.isEmpty()) {
    try {
        hazelcastConfig = new XmlConfigBuilder(xmlFileName).build();
    } catch (FileNotFoundException notFound) {
        logger.error("Error - not able to load hazelcast.xml configuration.  Using embedded configuration as fallback");
    }
} else {
    InputStream configFromClassPath = SPAKeyStoreRepository.class.getClassLoader().getResourceAsStream("hazelcast.xml");
    hazelcastConfig = new XmlConfigBuilder(configFromClassPath).build();
}
```

**Gotcha — the catch block does NOT fall back to the classpath file.** Despite the log message
("Using embedded configuration as fallback"), the `catch (FileNotFoundException)` branch does
nothing except log. `hazelcastConfig` is left as the bare `new Config()` from line 37 — Hazelcast's
own library defaults, not this project's bundled `src/main/resources/hazelcast.xml`. The
classpath fallback (the `else` branch) only ever runs when `-Dhazelcast.config` is **unset or
empty**. If it's set to a path that doesn't exist, you silently get plain Hazelcast defaults
instead of either file — worth checking first when an instance's clustering behaves differently
than expected despite `hazelcast.config` apparently being configured. (Verified from the code;
not independently verified what Hazelcast 3.5's own default `Config()` enables for join —
treat that part as something to check if it matters for the incident at hand.)

**The bundled `hazelcast.xml` (identical in `src/main/resources/` and `src/test/resources/`)
has every join mechanism disabled**: `multicast enabled="false"`, `tcp-ip enabled="false"`,
`aws enabled="false"`. So relying on the classpath fallback alone (no working
`-Dhazelcast.config` override) gives you a Hazelcast node with no way to discover peers — each
instance runs as an isolated single-node cluster, and `syncMap()`'s cross-instance
reconciliation (below) becomes a no-op because there's nothing to reconcile with. A real
multi-instance JWKS deployment must point `-Dhazelcast.config` at an XML file that enables one
of `tcp-ip`/`multicast`/`aws` — the file on disk/classpath here is only a disabled-by-default
template.

## First-boot key generation — `loadkeystoreFromLocalDisk()` (lines 61–88)

Called once, synchronously, from the constructor.

- If `spa-keystore.jwks` exists on local disk: load it (`RsaJwkHelper.loadJWKS`), and `map.put`
  every key that has both a non-blank `keyId` and non-null key material into the shared map
  (keys with blank `algorithm` only log a warning and are still added; keys with blank `keyId`
  or null key material are skipped via `continue`).
- If it does **not** exist: generate exactly one new 2048-bit RSA key
  (`RsaJwkHelper.produce()`, random `UUID` as `keyId`), write it as a brand-new keystore file
  (`RsaJwkHelper.addToKeyStore`), and `map.put` that single key.

**Gotcha — cold-start fleets each mint their own key before seeing each other.** If several
instances start together with no `spa-keystore.jwks` on disk (ephemeral containers, no shared
volume), each one independently generates its own key and writes its own local file *before*
any reconciliation happens — `syncMap()` is never called from the constructor, only lazily from
`getARandomKey()`/`getKeystore()` on the first actual request. So a freshly-scaled fleet can
briefly have as many distinct signing keys as instances, and every instance's in-memory `keySet`
only picks up the others' keys the first time something calls `getARandomKey()` or
`getKeystore()` on it.

## Cross-instance reconciliation — `syncMap()` (lines 90–101)

```java
private void syncMap() throws Exception {
    for (JsonWebKey key : new ArrayList<>(map.values())) {
        if (RsaJwkHelper.getKeyFromKeyStore(keySet, key.getKeyId()) == null) {
            keySet.addJsonWebKey(key);
        }
    }
    RsaJwkHelper.saveKeystoretoFile(keystoreSource, keySet);
}
```

- Walks the **shared map's current values**, and for any key not already present (by `keyId`)
  in this instance's in-memory `keySet`, adds it. This is how an instance picks up keys other
  instances generated or loaded.
- Always rewrites the entire local `spa-keystore.jwks` file at the end, even when nothing new
  was added — every call is a full file rewrite, not a conditional one.
- **Strictly additive, no pruning**: there is no code path that removes a key from `keySet`,
  from the local file, or from the shared map. Keys accumulate for the lifetime of the map;
  there's no rotation/expiry here.
- `syncMap()` runs on **every** `getARandomKey()` call (every JWT signed — see
  `UserAuthenticationResource` lines 86/130, `SSOLoginResource` line 301) and every
  `getKeystore()` call (every JWT verified via `getUserTokenIdFromJWT`, and every hit of the
  public JWKS endpoint in `JwksEndpointController`). That means a full map traversal + full local
  file rewrite on the hot path of both signing and verification, not just at startup — relevant
  if you're chasing latency or disk I/O on this service rather than correctness.
- Note `getKeystore()` has package-private (no-modifier) visibility — only callers inside
  `net.whydah.service.auth` can invoke it directly; `JwksEndpointController` lives in that same
  package, which is why it can call it.

## Quick diagnostic checklist

- Instances signing/verifying with different keys → check whether `-Dhazelcast.config` is set
  and actually resolves (see the catch-block gotcha above) and whether that XML enables a real
  join mechanism (the bundled template does not).
- More keys in `spa-keystore.jwks`/the shared map than expected after a scale-up → expected
  per the cold-start behavior above, not a bug by itself — each instance seeds one key before
  any sync happens.
- Keystore file or map growing without bound over a long-lived cluster → expected; `syncMap()`
  never deletes. There is no rotation mechanism to point to in this file.
