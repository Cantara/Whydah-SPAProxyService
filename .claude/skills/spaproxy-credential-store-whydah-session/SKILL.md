---
name: spaproxy-credential-store-whydah-session
description: Explains CredentialStore (src/main/java/net/whydah/service/CredentialStore.java) — the static WhydahApplicationSession singleton it wraps, why its three "has*" health-probe methods can look redundant or lie on the health endpoint, and why findApplication() does a second, admin-user round-trip to UAS just to get an unobfuscated application secret. Use this when touching CredentialStore itself, debugging /proxy/health fields (DEFCON/STS/UAS/hasApplicationToken/hasApplicationsMetadata), or chasing why createApplicationToken() (UserAuthenticationResource) fails or succeeds with the "wrong" secret.
---

# CredentialStore: SPAProxyService's one link to STS/UAS

`CredentialStore` (`src/main/java/net/whydah/service/CredentialStore.java`) is the only class in
this repo that touches `net.whydah.sso.session.WhydahApplicationSession` (from Whydah-Admin-SDK,
`whydah-admin-sdk-version` 3.1.12 in `pom.xml`) — confirmed by grepping the whole `src/main/java`
tree for `WhydahApplicationSession`. Every other class (`HealthResource`,
`SPAApplicationRepository`, `UserAuthenticationResource`, `SSOLoginUtil`, `SPASessionHelper`, …)
reaches STS/UAS only by holding a `CredentialStore` and calling `credentialStore.getWas()...`.
If you need to change how this service talks to Whydah's STS/UAS, this is the file.

## The static `was` field is a second singleton on top of Spring's

```java
@Singleton
@Repository
public class CredentialStore {
    private static WhydahApplicationSession was = null;
    ...
    public WhydahApplicationSession getWas() {
        if (was == null) {
            was = WhydahApplicationSession.getInstance(stsUri, uasUri, myApplicationCredential);
            if (hasWhydahConnection()) {
                was.updateApplinks(true);
            }
        }
        return was;
    }
}
```

`CredentialStore` is already a Spring singleton bean (`@Singleton @Repository`, constructor-injected
with `@Value` config), so in normal app wiring there's only ever one instance anyway. But `was` is
also `static`, so it is shared across *every* `CredentialStore` instance in the JVM, not just the
one Spring bean — e.g. if a test or a second Spring context constructs another `CredentialStore`
with different STS/UAS URIs, it inherits whatever `was` the first instance already initialized
instead of connecting to its own configured STS/UAS. There's no `CredentialStoreTest`, no reset
hook, and nothing ever sets `was` back to `null` — the only way to get a fresh
`WhydahApplicationSession` in a running JVM is to restart it.

## `getWas()` bootstraps itself through `hasWhydahConnection()`

`hasWhydahConnection()` guards on `was == null` *before* calling `getWas()`:

```java
public boolean hasWhydahConnection() {
    if (was == null) {
        return false;
    }
    return getWas().checkActiveSession();
}
```

This looks like it would always return `false` on a cold start, but `getWas()` calls it *after*
assigning `was` (line order matters): by the time `getWas()`'s own `hasWhydahConnection()` call
runs, `was` is already non-null, so the guard passes and `checkActiveSession()` actually executes.
Net effect: the very first call to `getWas()` synchronously creates the `WhydahApplicationSession`
*and* checks whether the session came up live, and only calls `updateApplinks(true)` (pulls the
application list from UAS) if that first `checkActiveSession()` succeeded. If STS is unreachable
at startup, `was` is still left non-null (construction succeeded, the session object just isn't
"active" yet) — later calls don't retry construction, they just keep asking the same session object
to re-check itself.

## The three `has*` probes mostly collapse to the same answer

```java
public String hasApplicationToken() {
    if (hasWhydahConnection()) {                                   // calls checkActiveSession()
        return Boolean.toString(getWas().getActiveApplicationTokenId() != null);
    }
    return Boolean.toString(false);
}

public String hasValidApplicationToken() {
    if (hasWhydahConnection()) {                                   // calls checkActiveSession() again
        return Boolean.toString(getWas().checkActiveSession());    // same call, same moment
    }
    return Boolean.toString(false);
}
```

Both methods gate on `hasWhydahConnection()`, which already calls `checkActiveSession()`. Having
passed that gate, `hasValidApplicationToken()` calls `checkActiveSession()` a *second* time and
returns that — in practice indistinguishable from "the gate passed", i.e. `true`, barring an actual
state flip between the two calls a few nanoseconds apart. So on `/proxy/health`
(`HealthResource.getHealthTextJson()`), `hasApplicationToken` and `hasValidApplicationToken` will
almost always read identically; don't expect them to diverge and signal different failure modes —
if you need a probe that can distinguish "connected but no token id" from "token id present but
session not active", this pair doesn't currently give you that, you'd need a new method.

`hasApplicationsMetadata()` has a side effect that's easy to miss while reading the health JSON:

```java
public String hasApplicationsMetadata() {
    try {
        if (hasWhydahConnection()) {
            was.updateApplinks(true);                               // forces a UAS refetch, every time
            return Boolean.toString(getWas().getApplicationList().size() > 2);
        }
    } catch (Exception ignored) {}
    return Boolean.toString(false);
}
```

`HealthResource.getHealthTextJson()` calls this unconditionally on every hit to `/proxy/health`.
That means every health check (load balancer probes included) forces a fresh `updateApplinks(true)`
round-trip to UAS, not just a local-state read — a tight health-check interval turns into UAS
polling pressure. The `> 2` threshold is a heuristic ("more than just the built-in/default apps"),
not a real count check against expected app count.

## `findApplication()`: the extra admin-token round trip is load-bearing

```java
public Application findApplication(String appName) {
    Application found = findApp(appName);                 // linear scan of getWas().getApplicationList()
    if (found == null) {
        getWas().updateApplinks(true);
        found = findApp(appName);                          // retry once after a forced refresh
    }
    UserToken adminToken = getUserAdminToken();             // logs the configured admin USER into STS
    if (found != null && adminToken != null) {
        // HUY: we have to use admin function to get the full specification of this app
        // Problem is the app secret is obfuscated in application list
        CommandGetApplication app = new CommandGetApplication(URI.create(getWas().getUAS()),
                getWas().getActiveApplicationTokenId(), adminToken.getUserTokenId(), found.getId());
        String result = app.execute();
        if (result != null) {
            found = ApplicationMapper.fromJson(result);
        }
    }
    return found;
}
```

`findApp()`'s linear scan over `getWas().getApplicationList()` returns an `Application` whose
secret is obfuscated — fine for display, useless for logging the app on. To get the real secret,
`findApplication()` unconditionally (every call, whether or not `found` was already non-null on the
first scan) logs the configured *admin user* (`adminuserid`/`adminusersecret`, injected via
`@Value`) into STS through `getUserAdminToken()` → `getUserToken(adminUserCredential, ticket)`, then
spends that admin `UserToken` on a `CommandGetApplication` call to UAS, and replaces `found` with
the result of `ApplicationMapper.fromJson(result)` — now carrying the unobfuscated secret.

Two real failure modes worth knowing before you debug downstream symptoms instead of this method:

- **`getUserAdminToken()` throws instead of degrading.** `getUserAdminTokenXml()` logs
  `"Problems getting userAdminTokenId"` and rethrows on any exception, and `findApplication()` calls
  it with no try/catch. A misconfigured `adminuserid`/`adminusersecret`, or STS briefly rejecting the
  admin user's logon, makes the *entire* `findApplication()` call blow up with a raw exception —
  including the common caller `UserAuthenticationResource.createApplicationToken()` — rather than
  returning the obfuscated-secret `Application` it already had in `found`.
- **If `adminToken` comes back `null` (not thrown, just null), the method silently returns the
  obfuscated-secret `found` from the first scan.** The one real caller that cares,
  `UserAuthenticationResource.createApplicationToken()`, immediately does
  `application.getSecurity().getSecret()` and feeds it straight into a new `ApplicationCredential`
  for `CommandLogonApplication` — so this failure surfaces downstream as a confusing STS logon
  rejection ("bad application secret"), not as an error here in `findApplication()`. If you're
  chasing a `CommandLogonApplication` failure for a *specific* app, check whether the admin-user
  round trip in `findApplication()` actually got a token before assuming the app's secret itself is
  wrong.

`findRedirectUrl(String appName)` is the other caller of `findApplication()` — it only needs
`application.getAcl()`/`getApplicationUrl()`, not the secret, so it pays the same admin round-trip
cost for no benefit; that's inherent to `findApplication()` not branching on what the caller needs.

## Where this is distinct from the SDK/auth-flow skills

`whydah-sdk-development` and `cantara-whydah` cover the SDK/STS contracts generically;
`whydah-support-services` covers support-service patterns broadly. This skill is specific to
*this* service's one `CredentialStore` chokepoint: the static-singleton bootstrap order, why the
three health probes don't actually disagree, the `updateApplinks(true)` side effect hiding inside a
health-check method, and the admin-token round trip inside `findApplication()`. The auth-flow
resources (`UserAuthenticationResource`, `SSOLoginResource`, `SPASessionHelper`) are *callers* of
`CredentialStore` — their own request/response shapes and secret-passing conventions are the
`spaproxy-spa-session-secret-scheme` skill's ground, not this one's.
