---
name: spaproxy-generic-proxy-specifications
description: Covers authoring ProxySpecification JSON config files under proxy-specifications/ (the {verb}-{name}.json naming convention and command_* fields) and how GenericProxyResource/ProxySpecificationRepository resolve and execute them via Hystrix. Use when adding, renaming, or debugging a generic-proxy endpoint in Whydah-SPAProxyService (404s on /generic/..., wrong spec picked up, GET/POST routing confusion, or a new backend call needs to be proxied without new Java code).
---

# SPAProxyService generic proxy specifications

How `/generic/{secret}/{userTokenId|JWT}/{proxySpecificationName}` turns a JSON file
into an outbound HTTP call. All classes referenced live in
`src/main/java/net/whydah/service/httpproxy/`.

## The file naming convention IS the lookup key

`GenericProxyResource.proxyRequest()` calls `proxySpecifications.get(httpMethod, proxySpecificationName)`,
which in `ProxySpecificationRepository` builds the key as:

```java
httpMethod.name().toLowerCase() + "-" + proxySpecificationName
```

`ProxySpecificationRepository.getProxySpecifications()` loads every file in the configured
directory and registers it under `file.getName().replace(".json", "")`. So:

- A file must be named `{get|post}-{name}.json`, lowercase verb, e.g. `get-sts-validate.json`,
  `post-sts-parrot-mock.json`.
- `{name}` is exactly the `proxySpecificationName` path segment a client calls with — no prefix
  stripping beyond the verb and `.json`.
- Only `GET` and `POST` are wired up in `GenericProxyResource` (`getGeneric`/`getGenericWithJWT`
  and `postGeneric`/`postGenericWithJWT`). A `put-*.json` or `head-*.json` file will load into the
  map fine but nothing in the resource layer will ever request that key — it's dead weight.
- Lookup is case-sensitive on the map key but the verb comparison already lowercases, so
  `Get-Foo.json` (capital G) produces a different map key than any real request and will 404.

## Where the directory comes from

`ProxySpecificationRepository`'s constructor is wired via Spring `@Value` SpEL against
`net.whydah.util.Configuration`:

- `proxy.specification.directory` — the folder path (relative to the working directory for
  disk loading). In `src/main/resources/application.properties` this is `proxy-specifications`.
- `proxy.specification.load.from.classpath` — boolean; when `true`, classpath resources under
  the same folder name are loaded **on top of** disk files (`getSpecificationsFromDisk()` result
  is put into the map first, then `getSpecificationsFromClasspath()` is `putAll`'d over it) — so
  with both enabled, a classpath file silently wins over a disk file with the same name.
- If the directory doesn't exist, `folder.listFiles()` returns `null` and the repo just logs a
  warning and starts with an empty map (no startup failure) — a typo'd directory path fails
  silently, not loudly.

Real examples to copy from: `src/test/resources/proxy-specifications/*.json` (`get-sts-validate.json`,
`get-sts-validate-usertokenid.json`, `post-sts-parrot-mock.json`, `get-shared-delivery-address.json`),
exercised by `GenericProxyResourceTest` and `ProxySpecificationRepositoryTest`.

## The command_* fields (`ProxySpecification.java`)

| Field | Type | Default | Notes |
|---|---|---|---|
| `command_url` | String | — | The outbound URL. Supports `#variable` placeholders, see below. |
| `command_contenttype` | String | `"application/json"` | Sent as the outbound `Content-Type` on POST. |
| `command_http_authstring` | String | — | See auth-string handling below — out of scope here, covered by the SDK/auth-mode skill. |
| `command_http_post` | boolean | `false` | **Parsed but not read anywhere else in this package.** The actual verb routing comes entirely from the `{verb}-{name}.json` filename / the REST path the client hits, not from this flag. Don't rely on it to make a GET-named file behave like POST. |
| `command_use_hystrix` | boolean | `true` | Also parsed but not read by `GetCommandGenericProxy`/`PostCommandGenericProxy` — both commands always run through Hystrix regardless of this value. |
| `command_timeout_milliseconds` | int | `2000` | This one IS live — it sets `HystrixCommandProperties.Setter().withExecutionTimeoutInMilliseconds(...)` in both command constructors. |
| `command_template` | String | `""` | The POST request body (used verbatim as `requestBody` in `PostCommandGenericProxy`); irrelevant for GET. |
| `command_replacement_map` | Map<String,String> | `{}` | Seed values for `#variable` substitution — this is the templating DSL's input, covered by the sibling templating skill, not here. |
| `command_response_map` | Map<String,String> | `{}` | Deserialized and round-tripped by getters/setters/`toLongString()`, but **never read by `GenericProxyResource`, `GetCommandGenericProxy`, or `PostCommandGenericProxy`**. Setting it in a spec file has no observable effect today — don't expect it to shape the proxied response. |

Built-in variables every clone gets for free (added by `TemplateUtil.getCloneWithReplacements`,
called from `GenericProxyResource.proxyRequest()` before either command runs): `#applicationTokenId`,
`#userTokenId`, `#logonservice`, `#securitytokenservice`. Any `command_url` can reference these
without declaring them in `command_replacement_map`.

**Placeholders have a leading `#` only, no trailing one** — `TemplateUtil.variablePattern` is
`#\(?([\p{Alnum}_]+)\)?`, so the variable name is just the run of alphanumerics/underscores right
after the `#` (or wrapped as `#(name)` if you need to butt it against more alnum text). This means
adjacent variables with no separator are legal and common: `get-sts-validate.json`'s
`"#securitytokenservice#applicationTokenId/validate"` is **two** back-to-back variable references
(`#securitytokenservice` then `#applicationTokenId`) followed by the literal `/validate` — not one
variable framed by hashes. `post-sts-parrot-mock.json` chains three the same way:
`"#securitytokenservice#applicationTokenId/api/#userTokenId/parrot"`. Full Fizzle-function syntax
(`#fizzle(...)`) is `TemplateUtil`'s domain, not this skill's — just know a bare config author only
needs the plain `#name` form plus `command_replacement_map` entries keyed `"#name"` (leading `#`,
no trailing one — see `get-sts-validate-usertokenid.json`'s `"#userpath": "user"`).

## Resolution flow at request time

1. `GenericProxyResource.proxyRequest()` looks up the spec by `{verb}-{name}` key.
2. It clones the spec via `TemplateUtil.getCloneWithReplacements(...)` — this is important because
   the repository's stored instance is a shared template (`ProxySpecification.isTemplate = true`
   by default); `clone()` flips `isTemplate = false` on the copy. Variable resolution in
   `getCommand_url()`/`getCommand_http_authstring()` is gated on `!isTemplate`, so the
   **shared map entry itself is never mutated** — only the per-request clone is.
3. The clone is handed to `new GetCommandGenericProxy(spec, headers)` or
   `new PostCommandGenericProxy(spec, headers)`, whose constructors call
   `specification.resolveVariables(...)` again (redundant with step 2's clone call, but harmless)
   before reading `getCommand_url()`.
4. `execute()` (Hystrix's synchronous entry point) runs `run()`, which builds the request with
   `com.github.kevinsawicki.http.HttpRequest`, forces `acceptEncoding("identity")` (no gzip), and
   on POST sets `contentType(contentType)` and sends `command_template` as the body verbatim
   (no placeholder resolution is re-applied to the already-resolved template at send time, but it
   was resolved once in step 3 via `setCommand_template(getTemplateUtil()...)` inside `resolveVariables`).

## Known gotcha: shared Hystrix group key

Both `GetCommandGenericProxy` and `PostCommandGenericProxy` declare:

```java
private static final String GROUP_KEY = "GetCommandGenericProxy";
```

`PostCommandGenericProxy` never changed this literal from a copy-paste of the GET command — so
GET and POST generic-proxy calls share one Hystrix command group (`HystrixCommandGroupKey.Factory.asKey("GetCommandGenericProxy")`)
for metrics/circuit-breaker purposes. If you're debugging Hystrix dashboards or thread-pool
isolation for this service, don't expect POST traffic to show up under its own group name.

## Debugging checklist

- 404 from `/generic/...`: check the exact filename against `{verb-lowercase}-{proxySpecificationName}.json`
  in the configured `proxy.specification.directory`; also check `getProxySpecifications()` only
  registers entries where `file.isFile()` — a stray subdirectory under `proxy-specifications/` is
  silently skipped, not an error.
- FORBIDDEN (403) before you even get to spec lookup: that's the `secret`/JWT check in
  `GenericProxyResource` (`SPAApplicationRepository.getApplicationTokenBySecret` /
  `SPAKeyStoreRepository.getUserTokenIdFromJWT`), not a spec problem — out of scope for this skill,
  see the SDK/auth-mode skill.
- Wrong backend URL at runtime: check `command_url` placeholder spelling (`#name` form, no
  trailing `#`, case-insensitive per `TemplateUtil.variablePattern`) and whether the variable is
  one of the four built-ins or needs an entry in `command_replacement_map`.
