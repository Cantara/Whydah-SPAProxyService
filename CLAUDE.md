# Whydah-SPAProxyService

## Purpose
Backend proxy service that supports Whydah application sessions for Single-Page Applications (SPAs). Manages application token lifecycle on behalf of SPAs that cannot securely hold credentials client-side. Companion to the Whydah SPA JavaScript NPM Library.

## Tech Stack
- Language: Java 21
- Framework: Jersey 2.x, Jetty 9.x, Spring 5.x
- Build: Maven
- Key dependencies: Whydah-Admin-SDK, Hystrix, Jackson, Jersey

## Architecture
Standalone microservice that acts as a secure proxy between SPAs and Whydah's SecurityTokenService. Handles application session creation and renewal, SSO session detection, and secure code exchange. SPA session identity is a single opaque XOR-combined secret (`SPASessionSecret`/`StringXORer`, two random UUIDs XORed into one value) delivered once — in the redirect URL's `code=` param or the JSON `secret` field — and used verbatim as the `{secret}` path segment on every other endpoint. The README's older "secret in URL + secret in a cookie" two-channel description is documented but not shipped: the cookie-setting code (`CookieManager`, the `SET-COOKIE` paths in `ResponseUtil`) is commented out and never executed. Don't go looking for a cookie; there isn't one. Details: `spaproxy-spa-session-secret-scheme` skill.

## Key Entry Points
All routes are served under the `/proxy` context path (`Main.CONTEXT_PATH`).

- `/proxy/health` - Health and status endpoint
- `/proxy/load/{appName}` - SPA SSO flow entry point (`SPASessionResource`)
- `/proxy/load/api/{appName}` - API variant of the above
- `/proxy/api/{secret}/authenticate_user/` - Exchange the session secret for a user ticket (`UserAuthenticationResource`)
- `/proxy/api/{secret}/get_token_from_ticket/{ticket}` - Exchange a ticket for the application token
- `/proxy/generic/{secret}/{proxySpecificationName}` and `/proxy/generic/{secret}/{userTokenId}/{proxySpecificationName}` (GET/POST, plus JWT variants) - File-driven generic proxy, see `GenericProxyResource`
- `/proxy/jwks` - JWKS endpoint (`JwksEndpointController`)
- `/proxy/application/{appName}/user/auth/ssologin/...` and `/proxy/application/session/{spaSessionSecret}/user/auth/ssologin/...` - SSO login popup flow (`SSOLoginResource`)
- `pom.xml` - Maven coordinates: `net.whydah.service:Whydah-SPAProxyService`

Generic-proxy endpoints are config, not code: each one is a JSON file under `proxy-specifications/`, named `{get|post}-{name}.json`, where `{name}` is the `proxySpecificationName` path segment. Add or change a backend call by adding/editing a spec file, not by writing a new resource method. Details: `spaproxy-generic-proxy-specifications` skill.

## Development
```bash
# Build
mvn clean install

# Run
java -jar target/Whydah-SPAProxyService-*.jar
```

`src/main/resources/application.properties` ships **dev-only** values (localhost STS/UAS URLs, a throwaway `applicationsecret`) for local builds/tests — it is not production config. Real deployed values come from `Docker/config_override_templates/*_template` files, applied at container startup. Don't mistake the checked-in properties file for what's actually running anywhere.

## Domain Context
SPA authentication infrastructure for the Whydah IAM ecosystem. Solves the challenge of secure authentication for browser-based single-page applications that cannot safely store application secrets.

## Skills
`.claude/skills/` holds 19 topic-specific skills (e.g. generic-proxy specs, the session-secret scheme, JWT/JWKS, Hazelcast keystore, CORS, build/release, Docker ops, WireMock test harness). Check there before assuming you need to re-derive something from scratch.

One flagged drift: `knowledge.yaml`'s `token-injection` unit describes header/cookie injection; the real mechanism is `#variable` template substitution into the URL/body. See the `spaproxy-knowledge-yaml-drift` skill before repeating that unit's description to someone or acting on it.
