---
name: spaproxy-ssologin-popup-state-machine
description: The SSOLoginResource popup-login protocol in Whydah-SPAProxyService — a 4-endpoint, UUID-tracked SSOLoginSession stored in Hazelcast, moving through INITIALIZED -> REDIRECTED -> COMPLETE, with the with-session and without-session path variants verified differently at each step. Use this when touching net.whydah.service.auth.ssologin.* (SSOLoginResource, SSOLoginUtil, SSOLoginSession, SSOLoginRepository), debugging a popup login getting 403/404/401 at some step, or changing how the spaSessionSecret hash gates a transition.
---

# SSOLoginResource popup-login state machine

Four REST endpoints in `net.whydah.service.auth.ssologin.SSOLoginResource`
(`src/main/java/net/whydah/service/auth/ssologin/SSOLoginResource.java`) coordinate one
`SSOLoginSession` object (same file's package, `SSOLoginSession.java`) through its lifetime,
keyed by a `UUID` (`ssoLoginUUID`) in a Hazelcast map owned by `SSOLoginRepository`. This is a
separate, more complex protocol than the plain `/load` redirect flow or JWT issuance covered by
the broader Whydah skills — don't confuse the two.

## The 4 endpoints and the two path families

Every endpoint exists in **two path variants**, selected by whether the caller already has an
SPA application session (`spaSessionSecret`):

| Step | With session | Without session |
|---|---|---|
| Initialize | `POST /application/session/{spaSessionSecret}/user/auth/ssologin` | `POST /application/{appName}/user/auth/ssologin` |
| Redirect | `GET .../ssologin/{ssoLoginUUID}` (same prefix) | `GET .../ssologin/{ssoLoginUUID}` (same prefix) |
| Complete | **always** `GET /application/{appName}/user/auth/ssologin/{ssoLoginUUID}/complete` | same |
| Exchange for JWT | `POST /application/session/{spaSessionSecret}/user/auth/ssologin/{ssoLoginUUID}/exchange-for-token` | **same path** (no without-session variant exists) |

`WITH_SESSION_PATH` and `WITHOUT_SESSION_PATH` are the two constants at the top of
`SSOLoginResource`. Two things that look like they'd vary but don't:

- **Complete is always `WITHOUT_SESSION_PATH`, even for with-session flows.** Look at
  `SSOLoginUtil.ssoLoginRedirectUrl`: it unconditionally builds the callback URI with
  `SSOLoginResource.WITHOUT_SESSION_PATH.replace("{appName}", application.getName())`, never
  with the session path. SSOLWA calls back by appName, not by the original secret — there's no
  way for it to know the original secret at that point. Confirmed by
  `SSOLoginResourceWithSessionTest.verifyCompleteInitializedUserLoginWithSecret`, which expects
  `expectedRedirectURI` of the form `/application/testApp/user/auth/ssologin/{uuid}/complete`
  even though the session was initialized with a secret.
- **Exchange-for-token has only one path**, `WITH_SESSION_PATH + "/exchange-for-token"`. A
  without-session flow doesn't have a secret going in, but gets one minted during `complete`
  (see below) and uses that for this final call.

## The state machine: `SessionStatus` (INITIALIZED -> REDIRECTED -> COMPLETE)

`SessionStatus.java` is a plain 3-value enum. Transitions happen only via
`SSOLoginSession.withStatus(...)`, called from three of the four resource methods:

1. `initializeSSOLoginWithApplicationSession` / `initializeSSOLoginWithoutApplicationSession`
   create the session at `INITIALIZED` and `ssoLoginRepository.put(uuid, session)`.
2. `redirectInitializedUserLoginWith[out]ApplicationSession` requires `INITIALIZED`, then sets
   `REDIRECTED` and re-puts.
3. `completeSSOUserLogin` requires `REDIRECTED`, then sets `COMPLETE` and re-puts.
4. `getJWTFromSSOLoginSession` (the exchange step) requires `COMPLETE`, and on success calls
   `ssoLoginRepository.remove(uuid)` — **this is the only place the session is ever removed from
   the map** outside the background cleanup thread. There is no explicit "EXPIRED"/terminal enum
   value; removal from the map *is* the terminal state.

A session that never reaches `exchange-for-token` just sits in the map until the cleanup thread
(see below) reaps it — there's no endpoint to cancel one early.

## Secret-hash verification gating each transition

All verification funnels through four static methods in `SSOLoginUtil`, which differ in how
strictly they check the `spaSessionSecretHash`:

- `verifySSOLoginSession` (private core) — checks session exists (404 if not), `application`
  name matches `ssoLoginSession.getApplicationName()` (403 if not), and status matches the
  expected `SessionStatus` for that step (403 if not). Every other verify method delegates here
  last.
- `verifySSOLoginSessionWithSessionSecret(... expectedHash)` — if the **stored** session's hash
  is non-null and doesn't equal `expectedHash`, return 403 immediately; otherwise fall through to
  the core check. Used by the with-session `redirect` and by `exchange-for-token`.
- `verifySSOLoginSessionWithoutSessionSecret` — just calls the above with `expectedHash = null`.
  Safe only because without-session sessions are created with `spaSessionSecretHash = null`, so
  the "stored hash non-null" guard never fires for them.
- `verifySSOLoginSessionIgnoreSessionSecret` — skips the hash check entirely, delegating straight
  to the core. This is what `completeSSOUserLogin` uses, for `expectedStatus = REDIRECTED` —
  because SSOLWA's callback can't present the original secret, completion is guarded only by
  UUID possession + appName match + state match, not by the secret.

Gotcha: the hash comparison is skipped whenever the *stored* hash is null, regardless of what's
passed in — so passing `null` as expected (the without-session path) is only correct because
those sessions start with a null hash. If you ever call
`verifySSOLoginSessionWithoutSessionSecret` on a session that *does* have a hash set, the guard
is silently bypassed (stored-hash-null short-circuit never triggers the mismatch branch the way
you'd expect — re-read `verifySSOLoginSessionWithSessionSecret` carefully before reusing it
elsewhere).

## The secret gets minted *during* `complete`, not only at init

`completeSSOUserLogin` branches on `ssoLoginSession.hasSpaSessionSecretHash()`:

- **True** (with-session flow): redirect straight to `credentialStore.findRedirectUrl(application)`,
  no `code` query param added — the caller already has its secret.
- **False** (without-session flow): calls
  `spaSessionHelper.addReferenceToApplicationSession(application)` (in
  `net.whydah.service.spasession.SPASessionHelper`) to mint a brand-new `SPASessionSecret`, calls
  `ssoLoginSession.withSpaSessionSecretHash(sha256Hash(secret))` to **backfill the hash onto the
  existing session object**, and appends `?code=<secret>` to the redirect location.

So for a without-session flow, the session's `spaSessionSecretHash` field is null for its entire
`INITIALIZED`→`REDIRECTED` life and only gets set at the `COMPLETE` transition — the field name
suggests it's fixed at session creation, but for this path it isn't. The client reads the raw
secret off the `code` query param on the final redirect and presents it (hashed server-side) to
`exchange-for-token`. Both `SSOLoginResourceWithSessionTest` and
`SSOLoginResourceWithoutSessionTest` round-trip this exactly — see
`verifyCompleteInitializedUserLoginWithoutSecret` extracting `code` from the completion
`Location` header before calling `exchange-for-token`.

## Query-param handling across redirects

`SSOLoginUtil.buildQueryParamsForRedirectUrl` forwards the original request's query params to
the SSOLWA redirect, **overwriting** `targetApplicationId` and `ssoLoginUUID` unconditionally (so
a caller can't spoof those two). On the way back in `completeSSOUserLogin`, the inverse happens:
`getAllowedQueryParamsForApplication` reads a per-application `ALLOWEDQUERYPARAMS` tag
(semicolon-separated) off the `Application`'s tags via `ApplicationTagMapper`, and
`removeKeysFromMap` strips everything else — notably `userticket` itself is never in that
allow-list, so it's always stripped from the final app-facing redirect even though it's the query
param the `complete` endpoint itself consumes.

## Hazelcast storage and session lifetime (`SSOLoginRepository`)

- Map name is always `"SPAPROXY_userloginSessions"` (hardcoded `gridPrefix = "SPAPROXY"`),
  regardless of per-app config.
- Default constructor schedules the cleanup thread with `maxAgeSeconds=600, delaySeconds=60,
  initialDelaySeconds=120` — a session has roughly 10 minutes from creation before
  `deleteOldIncompleteSessions` can remove it (first sweep at 120s, every 60s after).
- **The age check uses `initializedTimestamp`, set once in the `SSOLoginSession` constructor and
  never updated by `withStatus(...)`.** A session that sat at `REDIRECTED` or even `COMPLETE` for
  >10 minutes before the client calls `exchange-for-token` can be silently reaped by the cleanup
  thread — the name "`deleteOldIncompleteSessions`" is a bit misleading since it doesn't actually
  check status, just age, so a slow-but-legitimately-in-progress session is fair game too.
- Hazelcast config comes from `-Dhazelcast.config=<path>` if the system property is set and the
  path string is longer than 10 chars; otherwise it silently falls back to `hazelcast.xml` on the
  classpath. Worth checking this property first if sessions aren't being shared across nodes in a
  cluster the way you expect.

## Serialization note worth double-checking before trusting multi-node behavior

`SSOLoginSession.writeData` (its `DataSerializable` implementation) calls
`out.writeUTF(userTicket)` and `out.writeUTF(spaSessionSecretHash)` unconditionally — both fields
are `null` for a chunk of the session's life (`userTicket` until `complete`;
`spaSessionSecretHash` until `complete` for without-session flows). I did not verify whether this
build's Hazelcast `ObjectDataOutput.writeUTF` tolerates a null argument or throws — if it throws,
any Hazelcast-triggered serialization of an in-flight session (e.g. migration in a multi-member
cluster) before `complete` would NPE. Confirm this against the actual Hazelcast version in
`pom.xml` before relying on multi-node behavior for not-yet-completed sessions.

## Naming trap in `SSOLoginResource`

Two private helpers look almost identical and are easy to swap by accident:
`initializeSSOLoginWithSecret(application, uuid, spaSessionSecretHash)` (constructs the session
*with* a hash — used by the with-session init endpoint) vs. `initializeSSOLogin(application,
uuid)` (no hash arg — without-session init endpoint). Neither name tells you which path calls it;
go by the 4-arg vs. 2-arg `SSOLoginSession` constructor they call instead.
