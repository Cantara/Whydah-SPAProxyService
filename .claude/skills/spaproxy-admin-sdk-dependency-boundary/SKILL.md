---
name: spaproxy-admin-sdk-dependency-boundary
description: Explains how SPAProxyService's single pom.xml property, whydah-admin-sdk-version, actually controls three stacked jars (Whydah-Admin-SDK -> Whydah-Java-SDK -> Whydah-TypeLib) and that almost none of the SDK types/Command classes this repo imports (Application, ApplicationToken, UserToken, CommandLogonApplication, CommandGetUserTokenByUserTicket, CommandCreateTicketForUserTokenID) are actually Admin-SDK's own code. Use this before bumping whydah-admin-sdk-version, when a build breaks after a dependency update with no visible SDK change in this repo's pom.xml, or when deciding which upstream repo (Admin-SDK, Java-SDK, or TypeLib) actually owns a type this service touches.
---

# SPAProxyService's Admin-SDK dependency boundary

`pom.xml` declares exactly one Whydah dependency:

```xml
<whydah-admin-sdk-version>3.1.12</whydah-admin-sdk-version>
...
<dependency>
    <groupId>net.whydah.sso</groupId>
    <artifactId>Whydah-Admin-SDK</artifactId>
    <version>${whydah-admin-sdk-version}</version>
</dependency>
```

That single property is the only Whydah version knob in this repo. But it does not pin what you
think it pins: Admin-SDK's own POM declares `Whydah-Java-SDK` via its own `whydah.sdk.version`
property, and Java-SDK's POM declares `Whydah-TypeLib` via `whydah-typelib-version`. Confirmed
with `mvn -o dependency:tree` against this checkout:

```
net.whydah.sso:Whydah-Admin-SDK:jar:3.1.12:compile
  \- net.whydah.sso:Whydah-Java-SDK:jar:3.1.13:compile
     +- net.whydah.sso:Whydah-TypeLib:jar:3.0.21:compile
```

So bumping `whydah-admin-sdk-version` in this repo's `pom.xml` is a 3-jar bump by proxy
(Admin-SDK **and** whatever Java-SDK/TypeLib versions that particular Admin-SDK release happens
to depend on), and **none of those transitive versions are visible anywhere in this repo's own
`pom.xml`**. You can't tell what you're actually getting without resolving the tree.

## Most of what this repo imports isn't Admin-SDK's own code

Checked by disassembling the actual jars in `~/.m2/repository/net/whydah/sso/`: almost every
`net.whydah.sso.*` type used across `src/main/java/net/whydah/service/` physically lives in
**Whydah-Java-SDK** or **Whydah-TypeLib**, pulled in only transitively through Admin-SDK. The one
exception is `CommandGetApplication`, which really is Admin-SDK's own class.

| Used in this repo | Lives in | Where it's used here |
|---|---|---|
| `CommandGetApplication` (`commands.adminapi.application`) | **Admin-SDK itself** | `CredentialStore.findApplication()` — admin-only lookup to get the unobfuscated app secret |
| `WhydahApplicationSession` | Java-SDK | `CredentialStore.getWas()` — the static session singleton everything else goes through |
| `CommandLogonApplication` (`commands.appauth`) | Java-SDK | `SPASessionHelper.createApplicationToken()`, `UserAuthenticationResource.createApplicationToken()` |
| `CommandLogonUserByUserCredential` (`commands.userauth`) | Java-SDK | `CredentialStore.getUserToken()`, `UserAuthenticationResource.getUserTokenFromCredential()` |
| `CommandGetUserTokenByUserTicket` (`commands.userauth`) | Java-SDK | `SSOLoginUtil.getUserToken()`, `SPASessionHelper.getUserTokenXml()`, `UserAuthenticationResource.getUserTokenFromTicket()` |
| `CommandCreateTicketForUserTokenID` (`commands.userauth`) | Java-SDK | `SPASessionHelper.generateAUserTicket()`, `UserAuthenticationResource.createNewTicket()` |
| `CommandRenewApplicationSession` (`commands.appauth`) | Java-SDK | `SPAApplicationRepository.renewApplicationSessions()` |
| `Application`, `ApplicationACL`, `ApplicationToken`, `ApplicationCredential`, `Tag` | TypeLib | everywhere above |
| `UserToken`, `UserCredential` | TypeLib | everywhere above |
| `ApplicationMapper`, `ApplicationTokenMapper`, `ApplicationTagMapper`, `UserTokenMapper` | TypeLib | XML<->object marshalling in the same classes |
| `UserTokenXpathHelper` | Java-SDK | `SPASessionHelper.renewTicketWithUserTicket()` |

So a "bump Admin-SDK" PR here is really betting on Java-SDK and TypeLib compatibility too, and
Admin-SDK's own release notes won't mention Java-SDK/TypeLib API changes — you have to check
those repos' own changelogs separately, or just diff the resolved tree.

## What actually breaks, and where to look first

1. **Check the property first**: `whydah-admin-sdk-version` in `pom.xml` (currently `3.1.12`).
   This is the only lever — there is no `whydah-sdk-version`/`whydah-typelib-version` override in
   *this* repo's `pom.xml` to separately pin Java-SDK or TypeLib.
2. **Resolve the real tree before and after the bump**:
   ```bash
   mvn -o dependency:tree | grep whydah
   ```
   Diff the Java-SDK and TypeLib versions it prints, not just the Admin-SDK version in the PR
   diff — that's the part nobody reviews because it isn't text in this repo.
3. **A compile break after the bump** almost always means a signature/package change in one of
   the `Command*` classes or the `*Mapper` classes above — all of which are Java-SDK/TypeLib
   classes, not Admin-SDK's. Grep the stack trace's package: `commands.appauth` /
   `commands.userauth` / `application.mappers` / `user.mappers` -> Java-SDK or TypeLib, not
   Admin-SDK; `commands.adminapi.*` -> actually Admin-SDK.
4. **A runtime break with no compile error** is the more dangerous case: these `Command*` classes
   are thin HTTP wrappers over STS/UAS endpoints (`getTargetPath()`, `getFormParameters()`), so a
   server-side contract change on the Whydah STS/UAS side (not a Java signature change) won't show
   up until a real logon/ticket/renew call fails at runtime — there's no contract test in this
   repo pinning the wire format for any of these commands.

## Distinct from the other Whydah skills in this repo

`whydah-sdk-development` documents the SDK's own API surface (what `WhydahApplicationSession`,
`CommandLogonApplication`, etc. do and how to call them in general). `whydah-support-services`
and `cantara-whydah` cover the Whydah platform/architecture. None of them document *this
specific consumer's* exposure: that the one version property this repo controls is several jars
removed from most of the classes it actually imports, and that the split between "really
Admin-SDK" (`CommandGetApplication`) and "really Java-SDK/TypeLib, just riding along" (everything
else in the table above) is invisible from this repo's own `pom.xml`.
