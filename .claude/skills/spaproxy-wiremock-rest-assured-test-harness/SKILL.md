---
name: spaproxy-wiremock-rest-assured-test-harness
description: Covers the net.whydah.testsupport package (AbstractEndpointTest, TestServer, DynamicPortUtil) that boots a real SPAProxyService instance on a dynamic port with STS/UAS mocked via WireMock, plus the REST-assured/TestNG idioms every resource test uses on top of it. Use this when writing or debugging a new `*ResourceTest` integration test, adding a WireMock stub, or puzzling over why a stub from one test class is visible in another.
---

# SPAProxyService integration test harness

Integration tests under `src/test/java/net/whydah/service/**` (e.g. `HealthResourceTest`,
`JWKSEndpointTest`, `GenericProxyResourceTest`, `SSOLoginResourceWithSessionTest`,
`SSOLoginResourceWithoutSessionTest`) all `extends AbstractEndpointTest`
(`src/test/java/net/whydah/testsupport/AbstractEndpointTest.java`). That one base class is
the entire bootstrap mechanism — there's no Spring test context, no `@SpringBootTest`.

## What `AbstractEndpointTest` actually does

1. `@BeforeSuite startTestServer()` picks a free port via `DynamicPortUtil.findAvailableTcpPort()`
   (raw `ServerSocket` bind-and-close on `localhost`, range 1024–65535 — a classic TOCTOU port
   probe, not a reservation), then:
   - starts a WireMock server on `options().dynamicPort()` (`setupWiremock()`),
   - points the app at it via **system properties**: `securitytokenservice`,
     `useradminservice`, `logonservice` — all three map to the *same* WireMock instance, just
     different path prefixes (`/tokenservice/`, `/useradminservice/`, `/oidsso/`),
   - also sets `myuri`, `proxy.specification.load.from.classpath=true`,
     `proxy.specification.directory=proxy-specifications`, `jetty.request.log.enabled=false`,
   - then builds a `TestServer(serverPort)` and calls `start()`.
   `net.whydah.util.Configuration` treats a JVM system property as the highest-precedence
   source (above `application.properties`), which is exactly why setting these as
   `System.setProperty(...)` before `testServer.start()` is enough to redirect the whole app —
   no config file edits needed.
2. `TestServer.start()` runs `new Main().withPort(port)` on a background `Thread`, then busy-waits
   (`Thread.sleep(10)` loop) on `main.isStarted()` — which is just `server.isStarted()` on the
   underlying Jetty `Server`. It also sets `RestAssured.port` and
   `RestAssured.basePath = Main.CONTEXT_PATH` (`"/proxy"`) as a side effect, but every actual test
   below still calls `.port(getServerPort())` explicitly rather than relying on that static default
   — follow that convention, don't rely on the implicit `RestAssured.port`.
3. `@AfterSuite stop()` calls `testServer.stop()` → `main.stop()`. The WireMock server itself is
   never explicitly stopped.
4. `@BeforeMethod setupCommonStubs()` re-runs `setupExternalServicesMocks()` **before every single
   test method**, not just once.

Subclasses use the protected accessors `getServerPort()` and `getBaseUrl()` (base URL already
includes `/proxy`), and the public static helpers `addWiremockStub(MappingBuilder)` /
`getWireMockPort()` for anything beyond the baked-in stubs. As of this writing no test actually
calls `addWiremockStub`/`getWireMockPort` — they're available hooks, not an established pattern
you can copy from another test class.

## The gotcha: one suite, one server, shared mutable WireMock state

There's no `testng.xml` and no `<suiteXmlFile>` in `pom.xml`'s surefire config, so Maven Surefire's
TestNG provider auto-builds a single dynamic suite out of every discovered test class. That means
`@BeforeSuite`/`@AfterSuite` run **once for the whole `mvn test` run**, not once per test class:
every `*ResourceTest` class shares the *same* running `Main` instance, the *same* dynamic port, and
the *same* `WireMockServer` for the entire build.

Consequences for a new test:
- You cannot assume a fresh app or fresh WireMock state per test class — whatever a sibling test
  class's stubs or app state left behind is still there.
- `setupExternalServicesMocks()` re-adds the same ~12 stubs via `wireMockServer.stubFor(...)` on
  every `@BeforeMethod`, across every test class, for the life of the suite. WireMock doesn't
  dedupe; it just accumulates stub mappings and resolves ties by most-recently-added-wins. This is
  harmless today only because every repeated stub is byte-for-byte identical — if you add a new
  baked-in stub here, keep it idempotent/identical for the same reason.
- If you call `addWiremockStub()` from a subclass's `@BeforeClass`/`@BeforeMethod`, that stub is
  **never removed or reset** (no `WireMock.reset()`/`resetAll()` anywhere in the harness) — it
  stays live for every test in every class that runs afterward in the same suite. A narrowly-scoped
  URL matcher is not optional here, it's load-bearing.
- Each stubbed app-token/user-token is fixed test data baked into
  `setupExternalServicesMocks()`: application id `inMemoryTestAppId` / token `402222` (initial
  logon) and token id `12340f039fcfbb083bed8c12da581234` (the `testApp` logon used by actual
  tests), app-token id `86560f039fcfbb083bed8c12da58bdee`, user token id
  `testAppUserTokenId1234`. Reuse these constants rather than inventing new ones unless you're
  deliberately testing an unknown-app/unknown-token path (see `get_validSecret_unkown_proxySpecification_404`
  style tests in `GenericProxyResourceTest`, which pass `"irrelevant"` on purpose to hit a 404/403).

## Getting a valid session secret / JWT (copy this, don't reinvent it)

Nothing in `AbstractEndpointTest` hands you a logged-in session — every resource test that needs
one duplicates the same two calls inline (see `GenericProxyResourceTest.loadApplicationSecret()` /
`.authenticateAndGetJWT()`, and the inline version in `SSOLoginResourceWithSessionTest`):

```java
// 1. "Load" the test app to mint a session secret (sessionSecret == query param "code")
ValidatableResponse r = given()
        .when().port(getServerPort())
        .redirects().follow(false)           // the secret is in the 302's Location header
        .get("/load/testApp")
        .then().log().ifError()
        .statusCode(Status.FOUND.getStatusCode());
String secret = UriComponentsBuilder.fromUriString(r.extract().header("Location"))
        .build().getQueryParams().get("code").get(0);

// 2. Optionally exchange a ticket for a JWT, if the endpoint under test takes a Bearer token
// instead of a path secret:
given().when().port(getServerPort())
        .post("/api/" + secret + "/get_token_from_ticket/" + UUID.randomUUID())
        .then().statusCode(Response.Status.OK.getStatusCode())
        .extract().body().asString();
```

Both calls rely on the baked-in `testApp` / `inMemoryTestAppId` stubs above — they work for any
test class, no extra WireMock setup required.

## Minimal new test skeleton

```java
public class MyResourceTest extends AbstractEndpointTest {
    @Test
    public void myEndpoint_returnsExpected() {
        given()
                .when()
                .port(getServerPort())
                .get(MyResource.MY_PATH)        // reference the resource's own path constant
                .then().log().ifValidationFails()
                .statusCode(HttpURLConnection.HTTP_OK)
                .body(/* hamcrest matcher */);
    }
}
```

`.then().log().ifValidationFails()` (or `.ifError()` where a redirect/4xx is itself the expected
assertion target) is the house style for surfacing a REST-assured failure's response body —
every existing test uses one or the other; plain `given()...then().statusCode(...)` with no log
clause is the outlier, not the pattern to copy.

If your endpoint needs an upstream response the baked-in stubs don't cover, add a narrowly-scoped
stub with `addWiremockStub(WireMock.get(urlEqualTo("/tokenservice/..."))...)` in a
`@BeforeClass` on your own test class — remembering it will leak into later-running test classes
in the same suite, so make the URL matcher specific enough that a collision would be surprising
rather than likely.
