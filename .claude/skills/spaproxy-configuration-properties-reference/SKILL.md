---
name: spaproxy-configuration-properties-reference
description: Full reference for how net.whydah.util.Configuration resolves properties (precedence, fail-fast lookup) and what every key in application.properties / application_localhost.properties / the Docker config_override_templates actually controls, including which keys the production override template silently omits and which properties file is dead code. Use this when deploying SPAProxyService to a new environment, writing or reviewing a config_override template, adding a new Configuration.getString/getInt/getBoolean call, or debugging a startup crash that says "Missing configuration property".
---

# SPAProxyService configuration properties

## Resolution mechanism (`net.whydah.util.Configuration`)

Precedence, highest first (preserved from the old Constretto behaviour, see the class javadoc):

1. JVM system property (`-Dkey=value`), read at **call time** (not cached — a test that calls
   `System.setProperty(...)` after startup is still seen).
2. `./config_override/application_override.properties` (relative to the process's working
   directory), loaded once into a static `Properties` at class-init.
3. The packaged classpath `application.properties`.

`getString`/`getInt`/`getBoolean` all funnel through `required(key)`, which throws
`IllegalStateException("Missing configuration property: " + key)` if the key is absent from
all three layers — there is no silent null. Only `getInt(key, defaultValue)` tolerates a
missing/blank/non-numeric value; **nothing in this codebase currently calls that overload**,
every other call site uses the throwing form. Because most readers are `@Value("#{T(net.whydah.util.Configuration).getString('...')}")`
on a `@Repository`/`@Singleton` constructor (`CredentialStore`, `GenericProxyResource`,
`ProxySpecificationRepository`) or a static initializer (`CookieManager`, `CredentialStore.FALLBACK_URL`),
a missing key doesn't fail at the call site you'd expect — it fails Spring context startup or
class-loading, often before the HTTP server binds its port.

## `application_localhost.properties` is dead

`src/main/resources/application_localhost.properties` exists but **nothing in the codebase
references it** — not `Configuration.java` (which hardcodes the literal
`"application.properties"` as `CLASSPATH_PROPERTIES`), not a test, not a build profile, not a
`-D` flag anywhere in the tree. It's a byte-for-byte near-duplicate of `application.properties`
minus its last 5 lines (`logonservice` is the last line both files share; `jetty.request.log.enabled`,
`proxy.specification.load.from.classpath` and `proxy.specification.directory` only exist in
`application.properties`). Don't edit it expecting it to affect local runs — it won't. If you
need a localhost override, use `./config_override/application_override.properties` (layer 2
above) or a `-D` system property.

## Every key, and who actually reads it

| Key | Read by | What it does |
|---|---|---|
| `service.port` | `Main.java` (`Configuration.getInt("service.port")`) | Jetty `ServerConnector` port |
| `securitytokenservice` | `CredentialStore` ctor (STS URI for `WhydahApplicationSession`); `GenericProxyResource` ctor (also injected directly, used as `#securitytokenservice` in `TemplateUtil`'s proxy-spec replacement map) | Whydah STS base URL |
| `useradminservice` | `CredentialStore` ctor | Whydah UAS base URL |
| `applicationid`, `applicationsecret`, `applicationname` | `CredentialStore` ctor → builds the `ApplicationCredential` this service logs in to Whydah as | This service's own app registration in Whydah. `application.properties` ships an `applicationid` of `402222` (the localhost dev app); the Docker override template ships a **different** `applicationid` (`12212`) for the `whydahdev.cantara.no` STS, each with its own matching secret — an id/secret pair from one environment will not authenticate against another STS. The id must match a real registered application on whatever STS `securitytokenservice` points at, or application login fails inside `CredentialStore.getWas()` |
| `applicationname` (again) | `HealthResource` (`Configuration.getString("applicationname")`) | Name shown in the health endpoint |
| `adminuserid`, `adminusersecret` | `CredentialStore` ctor → `UserCredential` used by `getUserAdminTokenXml()`/`findApplication()` | The admin user SPAProxyService logs on as to call `CommandGetApplication` (needed because the app-secret is obfuscated in the plain application list) |
| `myuri` | `CookieManager` static init (derives `cookieDomain` from its host when `whydah.cookiedomain` is blank, and `isMyUriSecured` from its scheme — both only feed the commented-out, dead cookie-writing code per `spaproxy-spa-session-secret-scheme`); `SSOLoginResource` (`spaProxyBaseUri`, live — used to build the popup redirect URI) | This service's own externally-visible base URL |
| `whydah.cookiedomain` | `CookieManager` static init | Explicit cookie domain override; if blank, derived from `myuri`'s host (stripping a leading `www.`) |
| `cookie_user_token_reference_name` | `CookieManager.userTokenReferenceName` (static field, overwritten at class-init) | Name used by the **live** `getUserTokenCookie`/`getUserTokenIdFromCookie` lookup — unlike the domain/secure logic above, this one is on a real path |
| `fallbackurl` | `CredentialStore.FALLBACK_URL` (static field, read once at class-load) | Redirect used by `findRedirectUrl` when an `Application` has no OAuth2-redirect ACL and no valid `applicationUrl` |
| `logonservice` | `SSOLoginResource.ssoLoginBaseUri` | Base URL of the Whydah SSO login UI, used to build redirect `Location` headers |
| `login.user` / `login.password` | `Main.java` | Basic-auth credentials for the `USER_ROLE` Jetty `UserStore` entry |
| `login.admin.user` / `login.admin.password` | `Main.java` | Basic-auth credentials for the `ADMIN_ROLE` entry |
| `jetty.request.log.enabled` | `Main.java` (`Configuration.getBoolean(...)`) | Gates whether `buildRequestLog()`'s `CustomRequestLog` is attached to the Jetty `Server` |
| `allow.origin` | `ResponseUtil.java` (`Configuration.getBoolean(...)`) | `true` → CORS origin header is always `"*"`; `false` → echoes `spaRedirectUrl` instead |
| `proxy.specification.directory` | `ProxySpecificationRepository` ctor | Directory (relative path, resolved against the process CWD) scanned for `{verb}-{name}.json` proxy specs — see `spaproxy-generic-proxy-specifications` for the file format itself |
| `proxy.specification.load.from.classpath` | `ProxySpecificationRepository` ctor | If `true`, *also* loads specs found on the classpath under the same folder name, merged on top of the disk ones |
| `allow.simple.secret` | **nobody** | Present (commented out) in `application.properties` and uncommented (`=true`) in `Docker/config_override_templates/application_override.properties_template`, but `grep` across all of `src/` finds zero `Configuration.get*("allow.simple.secret")` calls. Vestigial — setting it in an override does nothing today. |

## The Docker override templates are two unrelated mechanisms

`Docker/config_override_templates/` has two files that both have "override" in the name but
are consumed completely differently:

- **`application_override.properties_template`** — copied by `Docker/Dockerfile`
  (`COPY config_override_templates/* $HOME/config_override/`) into the volume-mounted
  `$HOME/config_override/` directory. Once deployed as `application_override.properties`
  (the `_template` suffix is dropped by whatever provisioning step fills it in — the file
  itself is not renamed by the Dockerfile), this is exactly layer 2 that `Configuration.java`
  reads. **It's a subset**: it sets `service.port`, `securitytokenservice`, `applicationid`,
  `applicationsecret`, `applicationname`, `fallbackurl`, `allow.simple.secret`, `login.user`,
  `login.password` — and nothing else. Every other key (`myuri`, `whydah.cookiedomain`,
  `cookie_user_token_reference_name`, `useradminservice`, `logonservice`, `adminuserid`,
  `adminusersecret`, `login.admin.*`, `jetty.request.log.enabled`, `proxy.specification.*`)
  silently falls through to the packaged `application.properties`'s **localhost** values
  (`http://localhost:9898/proxy`, `http://localhost:9992/useradminservice/`, etc.) unless you
  add them to the override yourself. If you're writing a new per-environment override, decide
  explicitly for every key in the table above, don't assume the template is complete.
- **`service_override.properties_template`** — never touched by `Configuration.java` or any
  Java code at all. It's Maven/devops build metadata (`releaseRepo`, `snapshotRepo`, `groupId`,
  `artifactId`, `version`) plus the `JAVA_PARAMS` string (JVM heap/logback flags) consumed by
  the Cantara devops `pull_deploy` start scripts the `Dockerfile` downloads
  (`start-service.sh`/`update-service.sh`). Don't go looking for a `Configuration` key to match
  something you want to change here — it's shell/build tooling, not an application property.
