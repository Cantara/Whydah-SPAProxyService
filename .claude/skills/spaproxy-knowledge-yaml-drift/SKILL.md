---
name: spaproxy-knowledge-yaml-drift
description: Explains how to verify whether this repo's knowledge.yaml unit descriptions still match the real code before trusting them — including a confirmed drift (the token-injection unit describes header/cookie injection, but the real mechanism is #variable template substitution) and a confirmed version-field mismatch against pom.xml. Use this when you've just read knowledge.yaml for Whydah-SPAProxyService and are about to act on (or repeat) a unit's description, before quoting it to someone, or when deciding whether the manifest needs a correction PR.
---

# knowledge.yaml drift in Whydah-SPAProxyService

`knowledge.yaml` at the repo root (KCP manifest, `kcp_version: "0.26"`, `updated: "2026-06-20"`,
signed via `knowledge.yaml.sig`) is hand-maintained prose. Nothing in CI regenerates it from
code or diffs it against the `units[].path` trees on each change — the signature (`scope:
this-manifest`) only proves the YAML bytes weren't tampered with after signing, it says
nothing about whether the YAML still describes the code. Treat every unit `description` as a
claim to spot-check, not a fact, especially before an agent repeats it to a person or uses it
to decide where to make a change.

## Confirmed drift: the `token-injection` unit

`knowledge.yaml` currently says:

```yaml
- id: token-injection
  name: Token Injection
  type: component
  description: Injects Whydah auth tokens into proxied HTTP requests as headers or cookies.
```

That's wrong for the generic-proxy path (`/generic/...`), which is the only code this unit can
plausibly refer to (there's no `path:` on this unit — see "No path = no anchor" below). Read
`GetCommandGenericProxy.run()` and `PostCommandGenericProxy.run()`
(`src/main/java/net/whydah/service/httpproxy/`): both just replay the **incoming** request's
headers verbatim onto the outbound call —

```java
for (Map.Entry<String, List<String>> entry : headers.entrySet()) {
    for (String value : entry.getValue()) {
        httpRequest.header(entry.getKey(), value);
    }
}
```

— there is no line anywhere in this package that adds an `Authorization` header, sets a cookie,
or otherwise injects a token as a header/cookie value on the outbound request.
`ProxySpecification.getCommand_http_authstring()` does contain Basic/Bearer-string-building
logic, but grep confirms it (`getCommand_http_authstring`/`command_http_authstring`) is never
called from either `*CommandGenericProxy` class — it's parsed and exposed but not wired to any
outbound header. (Sibling skill `spaproxy-generic-proxy-specifications` already flags this field
as "out of scope, covered by the SDK/auth-mode skill" — it is not where token injection happens
either.)

The **real** mechanism is template-variable substitution into the URL/body, not header/cookie
injection:

1. `GenericProxyResource.proxyRequest()` calls `TemplateUtil.getCloneWithReplacements(spec,
   applicationToken.getApplicationTokenId(), userTokenId, logonServiceBaseUrl,
   securitytokenservice)` (`GenericProxyResource.java:167-170`).
2. That seeds four built-in replacement values — `#applicationTokenId`, `#userTokenId`,
   `#logonservice`, `#securitytokenservice` — onto the cloned `ProxySpecification`
   (`TemplateUtil.java:180-188`).
3. `ProxySpecification.resolveVariables()` resolves those `#variable` placeholders into
   `command_url` and `command_template` (and `command_http_authstring`, though that field is
   dead per above) at request time.
4. The *result* is a backend URL (and, for POST, a request body) that already has the user's
   token baked into it as plain text — e.g. a spec file's
   `"command_url": "#securitytokenservice#applicationTokenId/api/#userTokenId/parrot"`
   resolves to a URL path segment, not a header.

So: tokens do reach the backend, but as substituted path/body content picked by the spec
author, never as an added header or cookie. If you need the actual mechanics (regex grammar,
Fizzle functions, built-in variables, resolution order), that's fully covered by
`spaproxy-template-fizzle-dsl` and `spaproxy-generic-proxy-specifications` — this skill exists
only to flag that the manifest's one-line summary contradicts them, not to re-document the DSL.

## Other drift found in the same manifest (so you know this isn't a one-off)

- **Version field**: `knowledge.yaml` says `version: 2.27.1-SNAPSHOT`; `pom.xml` (root, line 5)
  currently says `<version>2.31.27-SNAPSHOT</version>`. Different minor lines entirely — check
  `pom.xml`'s `<version>` directly, never trust the manifest's `version:` field.
- **Staleness vs. git history**: `knowledge.yaml`'s own `updated:` field is `2026-06-20`, but
  `git log -- knowledge.yaml` shows its last real edit was `2026-07-14` (commit `167866c`,
  "KCP 0.26 — repair manifest YAML") — the `updated:` field wasn't bumped on its own last edit.
  Separately, `git log --since=2026-06-20 -- src/main/java/net/whydah/service/httpproxy` shows
  at least one substantive commit after the stated update date (`20d3ad9`, "migrate to Jakarta:
  Spring 6.2, Jetty 12, Jersey 3.1, no constretto") touching the exact package the `proxy` and
  `token-injection` units describe, with no corresponding manifest update. Don't take `updated:`
  as a bound on code churn — check `git log --since=<that date> -- <unit's path>` yourself.
- **No `path:` = no anchor to re-check**: of the three units, only `proxy` has a `path:`
  (`src/main/java/net/whydah/service`, the whole package root, not a specific class). Both
  `token-injection` and `route-config` have no `path:` field at all, so there's no manifest
  pointer telling you which files to go verify them against — you have to infer it (as this
  skill did: `token-injection` → the `httpproxy/` subpackage, `route-config` →
  `ProxySpecificationRepository`/`ProxySpecification`). A missing `path:` is itself a signal
  that the unit description was never wired to anything checkable and is more likely to drift
  silently.

## Quick re-verification recipe for any unit in this manifest

1. If the unit has a `path:`, `find`/read everything under it; if it doesn't, grep the repo for
   the unit's `name`/`id` keywords to find the likely package yourself (as above).
2. Grep for the specific mechanism nouns in the `description` (e.g. "header", "cookie",
   "injects") against the actual classes, not just their names — a method named
   `getCommand_http_authstring()` existing is not evidence it's called anywhere; `grep -rn
   "getCommand_http_authstring\b"` across `src/main` to see if anything besides its own getter
   references it (as of this writing: nothing does).
3. Diff the manifest's `version:` against `pom.xml`'s `<version>` directly — they're
   independently maintained and already disagree (see above).
4. Run `git log --since="<knowledge.yaml updated: date>" -- <the unit's code path>` to see if
   code moved since the manifest was last touched, regardless of whether `knowledge.yaml`
   itself shows a recent commit.
5. If you find a real contradiction, fix it in `knowledge.yaml` (and re-sign per
   `signing:` block / KCP tooling) rather than just working around it in your head — the next
   agent to read this manifest starts from the same wrong summary you did.
