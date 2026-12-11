---
name: spaproxy-build-release-packaging
description: Explains the three build outputs `mvn package` produces for this service — a shaded fat jar (maven-shade-plugin), a Windows-service/JSW daemon bundle (appassembler-maven-plugin), and a deployable zip (maven-assembly-plugin) — and how their configs in pom.xml relate (or, for one descriptor, don't). Use this when editing the `<build><plugins>` section of pom.xml, adding a dependency that ships its own META-INF/spring.handlers or META-INF/services entries, chasing a "wrong Main-Class" or "NoSuchMethodError from a merged service file" error, or trying to figure out why a release zip is missing config files.
---

# SPAProxyService build & release packaging

`mvn package` on this repo runs three independent packaging plugins in the `package` phase,
each producing a different artifact under `target/`. They are configured back-to-back in
`pom.xml` (lines ~378-532) but don't depend on each other — read them as three separate
concerns, not a pipeline.

| Plugin | Output | Purpose |
|---|---|---|
| `maven-shade-plugin` 3.6.2 | `target/Whydah-SPAProxyService-<version>.jar` | Runnable fat jar — this is what actually gets deployed (see "Not the Docker path" below) |
| `appassembler-maven-plugin` 2.1.0 | `target/jsw/Whydah-SPAProxyService/` | Java Service Wrapper (JSW) scripts to install/run the service as a Windows service / Unix daemon |
| `maven-assembly-plugin` | `target/Whydah-SPAProxyService-<version>.zip` | Zip bundling the JSW output + config templates, for handing to ops |

## 1. maven-shade-plugin — the fat jar

Two near-identical `<filters>` blocks exist in the plugin config: one in the plugin-level
`<configuration>` (pom.xml ~383-395) and one repeated inside the `<execution><configuration>`
(~403-413). Both just exclude `META-INF/*.SF`, `*.DSA`, `*.RSA` — the comment calls these
"signed manifest files from dependencies." Maven merges plugin-level and execution-level
`<configuration>` for the same element, with the execution-level value winning on conflicts —
since both blocks here specify the identical filter, it's effectively harmless duplication
today, but if you ever need to change this exclusion list, edit the one **inside
`<execution>`** (~403-413): that's the one actually bound to the `shade` goal that runs at
`package`, and relying on the outer, plugin-level copy alone is the riskier edit.

Transformers on the `shade` execution, and why each is there:
- `ManifestResourceTransformer` sets `Main-Class: net.whydah.service.Main` — matches
  `src/main/java/net/whydah/service/Main.java`. If you move/rename `Main`, update this string;
  nothing else in the build derives it from the actual class.
- `ServicesResourceTransformer` merges `META-INF/services/*` across all shaded jars instead of
  letting one dependency's copy clobber another's — needed because multiple deps on the
  classpath (Jersey/HK2, Jackson, etc.) register providers via `META-INF/services`.
- Two `AppendingTransformer`s for `META-INF/spring.handlers` and `META-INF/spring.schemas` —
  every `spring-*` jar (`spring-core`, `spring-beans`, `spring-context`, `spring-aop`,
  `spring-web`) ships its own copy of these two files. Without appending them, shading keeps
  only the last one seen and Spring XML config from the other modules silently fails to
  resolve its namespace handlers at runtime. If you add another Spring-ecosystem dependency
  that ships its own `spring.handlers`/`spring.schemas` (or `spring.factories`, which isn't
  currently appended), it needs the same treatment or the same class of failure recurs.
- `<artifactSet><excludes>junit:junit</excludes>` explicitly keeps JUnit out of the shaded jar
  — belt-and-suspenders, since `junit` is already `test`-scoped and wouldn't normally be
  included anyway.

## 2. appassembler-maven-plugin — the Windows-service / JSW daemon

Generates into `target/jsw/${project.name}` (i.e. `target/jsw/Whydah-SPAProxyService`) via the
`generate-daemons` goal, bound to `package`. Only `windows-x86-64` is enabled under
`<generatorConfiguration><generator>jsw</generator>` — `windows-x86-32` is present but commented
out (pom.xml ~458).

Notable config:
- `configuration.directory.in.classpath.first = config_override` — the generated launcher
  scripts put a `config_override/` directory ahead of the jar on the classpath, so an operator
  can drop an override properties/logback file there without rebuilding.
- `wrapper.ntservice.name` / `displayname` are both set to `${service.name}`
  (`Whydah-SPAProxyService`), and `wrapper.console.title` the same — if you ever need to run
  two instances side-by-side on one Windows box, these three all need distinct values or the
  service registration collides.
- JVM args hardcode `-DIAM_MODE=PROD` and
  `-DIAM_CONFIG=config_override/microservice-baseline.PROD.properties` (pom.xml ~496-497).
  **That exact file does not exist anywhere in this repo** — there's no
  `src/main/assembly/config_override/` directory at all (only `assembly.xml` and
  `winservice.xml` live under `src/main/assembly/`), and no `microservice-baseline*` file
  anywhere in the tree. The name looks copy-pasted from another Whydah service's template. In
  practice this means: the JSW daemon as generated will try to load a config file that must be
  supplied entirely out-of-band at deploy time (ops has to create
  `config_override/microservice-baseline.PROD.properties` next to the installed jar) — don't
  assume a working config ships with the zip.

## 3. maven-assembly-plugin — the release zip

Bound to `package` (`assemble-zip` execution, goal `single`), descriptor
`src/main/assembly/assembly.xml`, `appendAssemblyId=false` so the output is just
`Whydah-SPAProxyService-<version>.zip`.

Two things worth knowing if you touch this:
- **`winservice.xml` is orphaned.** `src/main/assembly/winservice.xml` (assembly id
  `winservice`, bundles `src/main/service` + the built jar) exists in the repo but is **not**
  listed in `pom.xml`'s `<descriptors>` — only `assembly.xml` is. Nothing currently invokes it.
  If you're trying to produce the artifact it describes, you'd need to add it to
  `<descriptors>` yourself; don't assume it's already part of the `mvn package` output just
  because the file is there.
- **`assembly.xml`'s fileSets reference directories that don't exist in this checkout**:
  `src/main/assembly/config_override` and `dist/config` (assembly.xml lines ~17-27) are both
  absent from the repo. The zip is meant to include a `config_override/` and a
  `config_examples/` directory sourced from these paths; as checked out, neither source exists.
  Verify the actual `mvn package` output zip's contents (don't assume from the descriptor
  alone) before relying on it containing config examples — this wasn't re-verified by running
  the build here, only by confirming the source directories are absent from the tree.

## Not the Docker path

None of these three outputs is what the Docker image runs. `Docker/Dockerfile` doesn't `COPY`
or build from this repo's `target/` at all — at image-build time it runs
`scripts/update-service.sh`, which downloads a jar directly from the Cantara Nexus repo
(`net.whydah.service:Whydah-SPAProxyService`) by version pattern, independent of whatever you
just built locally. So a change to the shade/appassembler/assembly config here has no effect on
the Docker image until a new version is actually released to Nexus and the container is
rebuilt/updated — this is why Docker packaging is a separate concern (own skill, if one
exists) from this one.

## Don't duplicate

`whydah-support-services`, `cantara-whydah`, and `whydah-sdk-development` (global skills) cover
broader Whydah ecosystem/SDK ground — this skill is scoped specifically to what `pom.xml`'s
three packaging plugins in *this* repo do and the concrete gaps between them.
