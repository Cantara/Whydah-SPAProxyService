---
name: spaproxy-query-param-allowlist
description: The ALLOWEDQUERYPARAMS application Tag convention (set on the Application in UAS/UAWA) that SSOLoginUtil.getAllowedQueryParamsForApplication reads, and how SSOLoginResource.completeSSOUserLogin uses it via removeKeysFromMap to decide which incoming query params survive onto the final redirect back to the SPA. Use this when a query param an SPA expects on its SSO redirect is silently missing, when configuring a new application's ALLOWEDQUERYPARAMS tag, or when touching completeSSOUserLogin / getAllowedQueryParamsForApplication / removeKeysFromMap.
---

# SPAProxyService query-param allowlist (`ALLOWEDQUERYPARAMS`)

Only query parameters an application explicitly whitelists are forwarded on the final
redirect back to the SPA after SSO login completes. Everything else — including
`userticket`, the very parameter the browser just arrived with — is silently dropped.
This is enforced in exactly one place:
`net.whydah.service.auth.ssologin.SSOLoginResource.completeSSOUserLogin`
(`src/main/java/net/whydah/service/auth/ssologin/SSOLoginResource.java`, around line 221/246).

## Where the allowlist comes from

`SSOLoginUtil.getAllowedQueryParamsForApplication(Application)`
(`src/main/java/net/whydah/service/auth/ssologin/SSOLoginUtil.java:196`):

```java
static String[] getAllowedQueryParamsForApplication(Application application) {
    final String WHITELISTED_QUERY_PARAMS_TAG_NAME = "ALLOWEDQUERYPARAMS";
    List<Tag> tagList = ApplicationTagMapper.getTagList(application.getTags());
    for (Tag tag : tagList) {
        if (tag.getName().equalsIgnoreCase(WHITELISTED_QUERY_PARAMS_TAG_NAME)) {
            return tag.getValue().split(";");
        }
    }
    return new String[0];
}
```

- `application.getTags()` is a plain string on the `Application` object that
  `credentialStore.findApplication(appName)` returns — sourced from UAS, configured per-app
  in UAS/UAWA as a Tag, not anything this repo writes.
- The tag must be literally named `ALLOWEDQUERYPARAMS` (case-insensitive match on the tag
  *name*), with its *value* a `;`-separated list of param names, e.g.
  `ALLOWEDQUERYPARAMS_code;firstName;lastName;streetAddress;someExtraQueryParam;` (the
  `NAME_value` form is `Tag`'s own encoding — see `Whydah-TypeLib`'s
  `net.whydah.sso.application.types.Tag` — the underscore splits tag name from value, `;`
  splits individual params within the value).
- Only the **first** matching tag is used (`for` loop returns on first hit) — a second
  `ALLOWEDQUERYPARAMS` tag on the same app is silently ignored, not merged.
- **Fail-closed default:** if the app has no `ALLOWEDQUERYPARAMS` tag at all, this returns
  `new String[0]` — an empty allowlist, not "allow everything." Every incoming query param
  except the session `code` (see below) gets stripped on the final redirect. This is the
  single most common cause of "my SPA isn't getting the param it expects after login."

## Where it's enforced: `completeSSOUserLogin` only

```java
String[] ALLOWED_QUERY_PARAMS = SSOLoginUtil.getAllowedQueryParamsForApplication(application);
...
Map<String, String[]> originalQueryParamsMap =
        removeKeysFromMap(ALLOWED_QUERY_PARAMS, httpServletRequest.getParameterMap());
String location = addQueryParamsToUri(originalQueryParamsMap, uri).build().toString();
```

`removeKeysFromMap` (`SSOLoginUtil.java:159`) is an allowlist filter despite the name — it
keeps only the keys present in `paramsToKeep`, dropping everything else from the original
request's full parameter map.

This filtering happens **only** on the `GET .../{ssoLoginUUID}/complete` endpoint
(`completeSSOUserLogin`). The earlier redirect-to-SSOLWA step
(`redirectInitializedUserLoginWithoutApplicationSession` /
`redirectInitializedUserLoginWithApplicationSession`, via
`SSOLoginUtil.buildQueryParamsForRedirectUrl` and `ssoLoginRedirectUrl`) forwards the
*original* incoming query parameters to the login service completely unfiltered — the
allowlist does not exist yet at that point in the flow. Don't go looking for it there.

## The `code` param bypasses the allowlist entirely

When no `SPASessionSecretHash` exists yet, `completeSSOUserLogin` adds the new SPA session
secret directly onto the redirect `UriBuilder` as `code`:

```java
uri = UriBuilder.fromUri(credentialStore.findRedirectUrl(application))
        .queryParam("code", spaSessionSecret.getSecret());
```

This happens *before* `removeKeysFromMap` runs, and `removeKeysFromMap` only ever touches
`httpServletRequest.getParameterMap()` (the incoming request's params), never `uri`'s own
params. So `code` always survives regardless of whether `"code"` is listed in
`ALLOWEDQUERYPARAMS` — the test fixture includes `"code"` in the tag value anyway
(`AbstractEndpointTest.setupExternalServicesMocks()`), but that's incidental, not load-bearing.
Conversely, if `ssoLoginSession.hasSpaSessionSecretHash()` is already true (a second
`complete` call reusing an existing app session), no `code` is added at all on that path —
don't assume `code` is always present on the final redirect.

## `userticket` is removed by the same generic mechanism, not special-cased

`userticket` — the query param the browser's `complete` request itself carries — is just
another entry in `httpServletRequest.getParameterMap()`. There's no explicit code that
strips it; it's dropped purely because it's (almost always) absent from
`ALLOWEDQUERYPARAMS`. If an application's tag value ever includes `userticket` by mistake,
it will leak into the final redirect URL. `SSOLoginResourceWithoutSessionTest.verifyQueryParamRedirect`
asserts this behavior directly: it sends `userticket` + `someExtraQueryParam`, then checks
the final `Location` does **not** contain `userticket=` while it **does** contain
`someExtraQueryParam=<value>` (the test app's tag, set in
`AbstractEndpointTest.setupExternalServicesMocks()`, is
`ALLOWEDQUERYPARAMS_code;firstName;lastName;streetAddress;someExtraQueryParam;`).

## Practical checklist

- SPA not receiving an expected param after login completes → check the application's
  `ALLOWEDQUERYPARAMS` tag in UAS/UAWA first, before assuming a code bug in this repo.
- Adding a new param an SPA needs forwarded → it must be added to that app's
  `ALLOWEDQUERYPARAMS` tag value (semicolon-separated), not hardcoded here.
- No tag configured at all → everything except `code` (and only on the first-session-secret
  path) is stripped; this is the default, working-as-designed behavior, not a bug.
- Tag name matching is case-insensitive; the value split is a literal `;` with no trimming
  of individual entries beyond what `Tag`'s own decoding does — don't assume whitespace
  around `;` is tolerated.
