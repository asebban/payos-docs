# Rule engine usage (`$Rules`)

**Created:** 2026-12-03
**Last updated:** 2026-12-03
**Version:** v1 — initial guide.
**Audience:** application developers writing or calling business rules from PayOS scripts.

---

## 1. What `$Rules` is

`$Rules` is a scripting binding available in both API scripts and hook scripts, exactly like `$WebHooks`. It evaluates a list of facts against your application's compiled rule base (Drools/Apache KIE under the hood, via the `IRuleEngine` SPI — see [architecture/rule-engine-design-v1-2026-12-03.md](../architecture/rule-engine-design-v1-2026-12-03.md) for the full design) and returns the (possibly mutated) facts back. You write the rules as `.drl` files on disk; PayOS compiles them at boot and on every hot reload — there is nothing to call to "load" a rule base from script code, it is always already loaded when `$Rules` is injected.

If your app has no `.drl` files anywhere (itself or any app it `extends`), or no rule engine factory is registered/configured, `$Rules.evaluate(...)` is a harmless no-op: it returns the facts you gave it, unchanged. Calling `$Rules` is always safe, even in an app that never configured any rules.

## 2. Where rules live

Each application has its own rules directory, resolved as `<application base.path>/<rules.path>`. `rules.path` is a per-app config key; if you don't set it, it defaults to `rules`. Every `*.drl` file directly inside that directory is loaded — there is no further subdirectory scanning, and no naming convention beyond the `.drl` extension.

```
apps/
  atomicity-test/
    rules/
      order.drl
      refunds.drl
```

If your app `extends` another app or capability, every `.drl` file in **every** app across that whole `extends` chain is loaded and merged into one rule base for your app — not just your own app's files, and not stopping at the first ancestor that has any. See the architecture doc §4/§6 for exactly how that merge and its conflict handling work; the one thing to keep in mind as a developer is in §5 below.

## 3. Writing a `.drl` file

Facts are declared directly in DRL, as dynamically-typed records — you do not write a Java class for them:

```drl
package atomicitytest.rules

declare OrderFact
    amount : double
    currency : String
    flagged : boolean
end

rule "Flag large orders"
when
    $o : OrderFact(amount > 10000)
then
    $o.setFlagged(true);
end
```

- `declare <Name> ... end` defines the fact's fields and their types (`double`, `String`, `boolean`, `int`, …).
- Standard DRL `when`/`then` rules match against instances of that declared type.
- Give every `.drl` file its own `package` line, scoped to your app (e.g. `package <yourapp>.rules`). This is not cosmetic: two apps declaring a fact with the *same simple name* under *different* `package`s are treated by Drools as two unrelated types that happily coexist — they will **not** trigger the "same fact name across apps" boot-time conflict check, and `$Rules.evaluate(...)` for that type name will only ever reach whichever one was compiled first. If two apps genuinely need to share one fact type, put it under a package name they both agree on; if they don't, make sure their package names actually differ (which an app-scoped package name naturally gives you) — see the architecture doc §6 for the full limitation.

## 4. Calling `$Rules` from a script

```javascript
function execute(request, controlData) {
    var body = request.getJsonBody() || {};

    var facts = [
        { type: "OrderFact", attributes: { amount: body.amount, currency: body.currency || "MAD", flagged: false } }
    ];

    var results = $Rules.evaluate(facts);

    return { output: results };
}
```

- Each input fact is `{ type: "<declared type name>", attributes: { ...fields } }`. `type` must match a `declare`d simple name somewhere in your app's merged rule base (see §3's package caveat for what "somewhere" means in practice).
- `attributes` must cover every field the declared type has; fields you omit are left at their Java default (`0`/`0.0`/`false`/`null`).
- The return value is a list of plain maps, one per input fact, in the same order, reflecting whatever the fired rules mutated.
- An unknown `type` (not declared anywhere in the merged rule base) throws `IllegalArgumentException` — this is a script bug (a typo, or a rule base that doesn't have the type you think it does), not something to silently swallow.

This works identically from a hook script (`HookEngine` injects the same `$Rules`) and from an API script (`ApiResourceHandler`).

## 5. Worked example

This is the actual example used to verify the engine end to end, in `payos-bundles/client2`'s `atomicity-test` app.

`apps/atomicity-test/rules/order.drl`:

```drl
package atomicitytest.rules

declare OrderFact
    amount : double
    currency : String
    flagged : boolean
end

rule "Flag large orders"
when
    $o : OrderFact(amount > 10000)
then
    $o.setFlagged(true);
end
```

`apps/atomicity-test/api/rules-test.js`:

```javascript
function loadControlData(request) {
    return {};
}

function execute(request, controlData) {
    var body = request.getJsonBody() || {};
    var amount = typeof body.amount === "number" ? body.amount : 15000;
    var currency = body.currency || "MAD";

    var facts = [
        { type: "OrderFact", attributes: { amount: amount, currency: currency, flagged: false } }
    ];

    var results = $Rules.evaluate(facts);

    return { input: facts, output: results };
}

function emitInsight(request, response, payload) {
    return null;
}
```

`apps/atomicity-test/config/mappings.json` (API routes are declared explicitly, not auto-discovered by filename — see [writing-apis.md](writing-apis.md)):

```json
{
    "mappings": {
        "api": {
            "/rules-test": {
                "POST": {
                    "handler": "rules-test",
                    "description": "Builds an OrderFact and calls $Rules.evaluate(...) against this app's compiled rules/order.drl."
                }
            }
        }
    }
}
```

`POST /atomicity-test/api/rules-test` with body `{"amount": 20000, "currency": "MAD"}` returns:

```json
{"output":[{"amount":20000.0,"flagged":true,"currency":"MAD"}],"input":[{"attributes":{"amount":20000,"flagged":false,"currency":"MAD"},"type":"OrderFact"}]}
```

With `{"amount": 5000}`, `flagged` stays `false` — the rule's condition (`amount > 10000`) simply doesn't match, and the fact comes back unmutated.

## 6. Hot reload

Editing a `.drl` file is picked up the same way editing a config JSON file is — no restart needed, as long as `config-hot-reload-enabled` is `true` (the default). If your edit introduces a compile error (bad syntax, or a fact-shape conflict with another app's `.drl` — see §3), the hot reload is rejected and logged, and your app keeps running whatever rule base it had before the edit. A compile error only aborts the whole process at **cold boot** — never during a hot reload. See [configuration/rule-engine-service-v1-2026-12-03.md](../configuration/rule-engine-service-v1-2026-12-03.md) for the full boot-vs-reload behavior.

## 7. Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `$Rules.evaluate(...)` just echoes your input facts back unchanged, no rule ever seems to fire | No `.drl` file was found anywhere in your app's `extends` chain, or no rule engine factory is registered/matches the configured type — this is the deliberate no-op path (§1), not a bug. Check the `rules.path` directory actually has `.drl` files, and check boot logs for `"Registered rule engine factory ... for type '<type>'"`. |
| `IllegalArgumentException: No fact type named '<X>' declared in this rule base` | The `type` you passed doesn't match any `declare`d simple name reachable by your app — typo, or the `.drl` that declares it isn't actually being picked up (wrong directory, wrong `rules.path`, or it lives in an app you don't actually `extends`). |
| Boot fails with `"Rule engine: app '<id>': ..."` and the process exits | A `.drl` file failed to compile, or two apps in the same chain declared a conflicting fact — this is a cold-boot-hard failure by design (§6 of the architecture doc); fix the `.drl` named in the message. |
| A hot reload logs `"Rule engine hot reload rejected — app '<id>': ..."` but the server keeps running | Same kind of compile failure, but caught during a hot reload instead of boot — the app's previous rule base is still serving `$Rules` calls untouched; fix the `.drl` and save again. |
