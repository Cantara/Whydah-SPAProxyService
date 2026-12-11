---
name: spaproxy-template-fizzle-dsl
description: Covers the TemplateUtil/Fizzler mini expression language (`#variable` substitution and `#fizzle(function:input)` calls) that fills ProxySpecification templates, including its two-pass regex parser, per-instance memoization, circular-reference sentinel, and each Fizzler function's real semantics. Use when adding a new `#fizzle` function, debugging why a resolved proxy spec contains the literal word "null" or a `$$circular$$reference$$protection$$` string, or extending `TemplateUtil`/`Fizzler` in `net.whydah.service.httpproxy`.
---

# TemplateUtil / Fizzler expression language

`TemplateUtil` (`src/main/java/net/whydah/service/httpproxy/TemplateUtil.java`) and
`Fizzler` (same package) implement a small parser+evaluator ported from
[HTTPLoadTest-Baseline](https://github.com/Cantara/HTTPLoadTest-Baseline) (see the
javadoc link at the top of both files — that's the upstream to check before "fixing"
something here, it may already be fixed there). `ProxySpecification` is the only
consumer: `getTemplateUtil()` lazily builds one `TemplateUtil` per spec instance from
`command_replacement_map`, then calls `updateTemplateWithValuesFromMap()` on
`command_url`, `command_http_authstring` and `command_template`
(`ProxySpecification.java:219-226`).

## Two regexes, two passes, in a fixed order

```java
static final Pattern variablePattern = Pattern.compile("#\\(?([\\p{Alnum}_]+)\\)?");
static final Pattern fizzleFunctionPattern =
    Pattern.compile("#[Ff][Ii][Zz][Zz][Ll][Ee]\\(([^():]+)(?:\\(([^)]*)\\))?:?([^)]*)\\)");
```

Each `Expression.resolve()` runs `resolveWithFizzlePattern()` **then**
`resolveWithVariablePattern()` on its output (TemplateUtil.java:95-96). This order is
load-bearing: `variablePattern` alone would also match the literal `#fizzle` token as a
variable named `fizzle`. Resolving fizzle calls first consumes them before the variable
pass ever sees them. A malformed `#fizzle(...)` (e.g. a stray unmatched paren) that fails
to match `fizzleFunctionPattern` falls through to the variable pass, which then logs
"Unable to resolve template variable #fizzle" instead of a clear syntax error — that's
the symptom to search logs for when a fizzle call silently doesn't fire.

`fizzleFunctionPattern` group layout for `#fizzle(substring(0,32):#testString)`:
- group(1) = `substring` — function name, stops at `(`, `)` or `:`
- group(2) = `0,32` — only present when the function name is followed by `(...)`
- group(3) = `#testString` — the input expression, resolved recursively

For a function with no parenthesized args, e.g. `#fizzle(chars:#password)`, group(2) is
`null` and group(3) is `#password`. The function key lookup lowercases group(1), so
`#fizzle(CHARS:#x)` and `#fizzle(chars:#x)` are equivalent.

## Per-instance memoization — same `#variable`, same value; same literal `#fizzle(...)`, re-rolled

`TemplateUtil.expressionByKey` is built once in the constructor, one `Expression` object
per replacement-map entry. `Expression.resolve()` caches its result in
`resolvedExpression` and returns the cached value on a second call. Consequences:

- If `#password` resolves (via the map) to something containing `#fizzle(chars:#x)`, every
  occurrence of bare `#password` across `command_url`, `command_http_authstring` and
  `command_template` in **one** `resolveVariables()` call gets the *same* random value,
  because all three calls share the one `getTemplateUtil()` instance and its
  `expressionByKey` cache.
- But if a template string itself contains `#fizzle(chars:#x)` written out **twice**
  literally (not via a shared `#variable`), each match is evaluated via
  `new Expression(fizzleInput).resolve()` inside `resolveWithFizzlePattern` — a fresh,
  uncached `Expression` object every time (TemplateUtil.java:111). Those two occurrences
  will produce **different** random strings. Don't assume textual repetition of a fizzle
  call implies the same output; only repeated references to the same map-defined
  `#variable` are guaranteed consistent.

## Circular reference guard is a literal sentinel string, not an exception

```java
resolvedExpression = "$$circular$$reference$$protection$$";   // set BEFORE recursing
resolvedExpression = resolveWithFizzlePattern(template);       // then overwritten
resolvedExpression = resolveWithVariablePattern(resolvedExpression);
```

If `#a` → `#b` and `#b` → `#a` in the replacement map, resolving `#a` recurses into `#b`,
which recurses back into `#a`; the inner call sees `resolvedExpression != null` (the
sentinel) and returns it immediately. That sentinel text gets woven into `#b`'s resolved
value, which then becomes part of `#a`'s final resolved value. **The output URL/template
ends up containing the literal substring `$$circular$$reference$$protection$$`** — no
exception is thrown, no log line is emitted for this case specifically. If you see that
string in a resolved `command_url`, grep `command_replacement_map` for a cycle.

## Unresolved `#variable` renders as the literal word "null"

```java
Expression expression = expressionByKey.get(variableIdentifier);
if (expression == null) {
    log.warn("Unable to resolve template variable #{}", variableIdentifier);
    result.append(expression);   // Expression is null -> StringBuilder.append(Object) -> "null"
}
```

`result.append(expression)` resolves to the `StringBuilder.append(Object)` overload
because `expression` is typed `Expression`, not `String`. `String.valueOf(null)` is
`"null"`, so a missing variable doesn't vanish or stay as `#foo` — it's replaced with the
four characters `null` in the resolved output (TemplateUtil.java:138-139). Same pattern
would apply to any future `append(someNullableObject)` added here.

Separately, a replacement-map **key** that isn't on the `#name` / `#(name)` form (checked
against `variablePattern` with `m.matches()`, i.e. the whole key must match — not a
substring) is dropped from `expressionByKey` entirely with a warn log
("template-replacement-map contains key not on #variable form"), so a typo'd key like
`userTokenId` (missing the `#`) silently never resolves anything — any `#userTokenId` in
the template falls through to the `null`-rendering path above.

## Optional `#(name)` form exists to disambiguate adjacency

`variablePattern` matches `#name` or `#(name)`. Use the parenthesized form when a variable
name would otherwise run into following literal alphanumeric text, e.g. `#(userTokenId)abc`
vs. the ambiguous `#userTokenIdabc` (which would be parsed as one variable named
`userTokenIdabc`). `\p{Alnum}_` means variable names are letters/digits/underscore only.

## Fizzle function reference (`TemplateUtil.fizzleFunctionByKey`, TemplateUtil.java:31-39)

All functions are keyed lowercase; `parameters` is group(2) (the `(...)` after the
function name), `input` is the **resolved** group(3) expression.

| key | implementation | real behavior / gotcha |
|---|---|---|
| `chars`, `digits`, `u_chars`, `l_chars`, `hex` | `Fizzler.getRandom*(input.length())` | Ignores the *value* of `input` — only uses `input.length()` to decide how many random chars to generate. `#fizzle(chars:#existingPassword)` does NOT scramble `#existingPassword`'s characters; it produces an unrelated random string of the same length. |
| `option` | `Fizzler.getRandomSetValue(input)` | Splits `input` on literal `,`, trims each part, picks one at random. No JSON parsing. |
| `optionvalue` | `Fizzler.getRandomSetValueAsString(input)` | Same split/pick as `option`, then strips `[`, `"`, `]` chars via `replaceAll` to crudely de-JSON an array-literal element (comment in `Fizzler.java:95` calls it "quick un-escaping of json set"). Doesn't handle escaped quotes or nested structures — it's a blunt regex strip, not a parser. |
| `substring` | `Fizzler.getSubString(parameters, input)` | `parameters` (e.g. `"0,32"`) is split on `[, ]` (comma or space) into start/stop indices and passed straight to `String.substring(start, stop)` — **absolute indices, not a length**. If the resolved `input` is shorter than `stop`, this throws `StringIndexOutOfBoundsException` at resolve time with no guard. |
| `timestamp` | `Fizzler.getTimestamp(input)` | Unlike the others, `input` here (group 3, not `parameters`) is used directly as a `DateTimeFormatter` pattern string, e.g. `#fizzle(timestamp:yyyy-MM-dd)`. Empty/null input falls back to the fixed pattern `yyyy-MM-dd'T'HH:mm:ssX`. The zone is hardcoded to `ZoneId.of("Z")` (UTC) — there's no way to request another zone through this DSL. Formatters are cached forever per distinct pattern string in a static `ConcurrentHashMap` (`Fizzler.formatterByPattern`) — fine for a fixed set of patterns, a slow leak if callers generate pattern strings dynamically. |

`Fizzler.generatePin()` exists in `Fizzler.java:25-30` but is **not** wired into
`fizzleFunctionByKey` — it's dead code from the ported baseline, not reachable via
`#fizzle(...)`.

## Adding a new fizzle function

Add an entry to the static initializer in `TemplateUtil.java:31-39`
(`fizzleFunctionByKey.put("yourkey", (parameters, input) -> ...)`), lowercase key, and
implement the actual logic in `Fizzler.java` following the existing static-method style
(it's a stateless utility class with a shared `Random r`, not a Spring bean — no DI
available inside it). Decide up front whether your function needs `parameters` (the
`(...)` group — only `substring` uses it today) or just `input`, and document which one
in a comment the way `Fizzler.getSubString` does (`// #fizzle(substring(0,32):#testString)`).
