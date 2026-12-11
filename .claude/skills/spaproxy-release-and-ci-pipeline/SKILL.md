---
name: spaproxy-release-and-ci-pipeline
description: Explains the maven-release-plugin commit-pair pattern in Whydah-SPAProxyService's git history, the recurring pom.xml scm/tag drift it leaves behind, Renovate's dependency-bump PR flow, and which CI is actually live (Jenkins + the sign-kcp.yml GitHub Action) versus vestigial (.travis.yml). Use when reading git log/blame on this repo, deciding whether a pom.xml diff is a real change or release-plugin noise, investigating why `<tag>` in pom.xml looks wrong, triaging a Renovate PR, or figuring out what actually gates a merge/release here.
---

# SPAProxyService release & CI mechanics

Process/versioning mechanics only — nothing here about what the service does (see the
other `spaproxy-*` skills and `CLAUDE.md` for that).

## The maven-release-plugin commit pair

Every release in `git log` shows up as two Jenkins-authored commits, always in this order:

```
[maven-release-plugin] prepare release Whydah-SPAProxyService-X.Y.Z
[maven-release-plugin] prepare for next development iteration
```

(newest first, so "next development iteration" appears *above* "prepare release" in
`git log`). Both are authored by `Jenkins <jenkins@ip-172-31-26-66.eu-central-1...>`, not
a human. Example pair from this repo: `47f4a4d` → `93006a9`.

- **"prepare release" commit**: drops the `-SNAPSHOT` suffix in `pom.xml`'s `<version>`
  and rewrites `<scm><tag>` to match the release version exactly
  (`2.31.26-SNAPSHOT` → `2.31.26`, tag → `Whydah-SPAProxyService-2.31.26`). This is also
  the commit a release tag (e.g. `Whydah-SPAProxyService-2.31.26`) points at.
- **"prepare for next development iteration" commit**: bumps `<version>` to the next
  `-SNAPSHOT` (`2.31.26` → `2.31.27-SNAPSHOT`) — normal — but **also resets
  `<scm><tag>` back to the literal string `Whydah-SPAProxyService-2.24.2`**, every single
  time, regardless of what the real previous tag was. Verified across five consecutive
  cycles (`93006a9`, `6d642a5`, `fde0e40`, `e09493c`, `69b3cf9`) — the reset target is
  always exactly `2.24.2`, never the version that was just released.

**Why this matters**: don't read `<scm><tag>` in a checked-out `pom.xml` as "the last
released version" — on `master` right now it reads `Whydah-SPAProxyService-2.24.2` while
the actual current version is `2.31.27-SNAPSHOT` (7 releases + ~90 minor versions ahead).
The field is only trustworthy *inside* a "prepare release" commit itself; on every other
commit it's either correct-by-accident or hard-stuck at the 2.24.2 fossil. (The mechanism
producing the hardcoded reset wasn't tracked down — no `release.properties` or backup pom
survives in the repo to explain it — but the effect is reproducible and consistent across
every cycle checked.)

When diffing a release-prep commit's `pom.xml` change, expect exactly these two lines to
move and nothing else:
```diff
-    <version>2.31.26-SNAPSHOT</version>
+    <version>2.31.26</version>
...
-        <tag>Whydah-SPAProxyService-2.24.2</tag>
+        <tag>Whydah-SPAProxyService-2.31.26</tag>
```
If a "prepare release"/"prepare for next development iteration" commit touches anything
else, that's unusual and worth a second look.

## Renovate dependency-bump PRs

`renovate.json` is a one-liner that defers everything to a shared org config:
```json
{ "extends": ["local>cantara/Cantara-Renovate-Config"] }
```
so there's no per-repo renovate policy to tune here — rules live in `Cantara/Cantara-Renovate-Config`.

Bump commits land on `master` with two message shapes, both carrying the PR number:
- `fix(deps): update dependency <groupId>:<artifactId> to vX.Y.Z (#NNN)` — patch/fix-level
- `chore(deps): update dependency ... (#NNN)` or `chore(deps): bump ... from A to B (#NNN)` — chore-level bumps

Recent examples from `git log`: jetty-ee10-servlet → v12.1.16 (#956), mockito-core →
v5.25.0 (#953), logback-classic → v1.6.8 (#952), org.json → v20260814 (#950). These are
squash-merged single commits, not rebased PR branches — one commit per dependency bump,
interleaved with the release-plugin pairs (a release often fires right after a bump
merges, since `pom.xml` changed).

## CI: what's actually live vs. dead weight

Three CI-shaped things exist in the repo; only two run:

1. **Jenkins — live, this is the real build/test gate.**
   README.md badges it directly: `https://jenkins.cantara.no/buildStatus/icon?job=Whydah-SPAProxyService`.
   Jenkins is also the commit author on every release-plugin pair, confirming it's the
   system actually running `mvn release:prepare`/`release:perform` against this repo, not
   just a status badge left over from elsewhere.

2. **`.github/workflows/sign-kcp.yml` — live, but narrow-scope, not a build/test pipeline.**
   ```yaml
   on:
     push:
       branches: [main, master]
       paths: [knowledge.yaml]
     workflow_dispatch:
   jobs:
     sign:
       uses: Cantara/.github/.github/workflows/sign-kcp.yml@main
       secrets: inherit
   ```
   It only fires when `knowledge.yaml` changes on `main`/`master` (or manually), and
   delegates to a reusable workflow in the `Cantara/.github` repo to produce
   `knowledge.yaml.sig`. It does **not** run tests or build the jar — don't expect it to
   catch a broken build. If you edit `knowledge.yaml` content, expect this workflow to
   fire and regenerate the `.sig`; if you edit it without triggering a push to
   main/master (e.g. in a PR branch), the signature will be stale until merge.

3. **`.travis.yml` — present but vestigial.** Configures a Zulu-8/Java-8 build
   (`mvn clean test -Dcheckstyle.skip=true`) with a commented-out Slack notification
   block. README.md has no Travis badge anywhere (only GitHub tag, Jenkins, commit
   activity, repostatus, and Snyk badges) — nothing currently surfaces a Travis build
   status, and the Java 8 toolchain it configures doesn't match the repo's actual
   `java.version` of 21 in `pom.xml`. Treat it as dead unless you find evidence (e.g. a
   Travis webhook still configured on the GitHub repo settings, which isn't visible from
   the checkout) that it's still wired up.

## Quick triage checklist

- Pom.xml diff is only the version/tag two-liner above → release-plugin noise, not a real change.
- Commit message starts `fix(deps)`/`chore(deps)` with a `(#NNN)` → Renovate, check `Cantara/Cantara-Renovate-Config` for policy, not this repo.
- Need to know if the build actually passed → check Jenkins (`jenkins.cantara.no/job/Whydah-SPAProxyService`), not GitHub Actions — GitHub Actions here never runs the test suite.
- `<scm><tag>` in a working-tree pom.xml → not a reliable "latest release" indicator; use `git tag` or the Jenkins build history instead.
