# `rule-engine` configuration

**Created:** 2026-12-03
**Last updated:** 2026-12-03
**Version:** v1 — initial reference.
**Audience:** anyone configuring or deploying the rule engine (`$Rules`) in a bundle.

---

## 1. The `rule-engine` block

Defined as `IConfigSpec.RuleEngineService` in `payos-foundation`, read from `payos.json`:

```json
{
    "rule-engine": {
        "configuration": {
            "type": "drools"
        }
    }
}
```

| Key | Default | Purpose |
| --- | --- | --- |
| `rule-engine.configuration.type` | — | The `IRuleEngineFactory#type()` to use (case-insensitive), e.g. `"drools"`. Optional when exactly one `IRuleEngineFactory` is registered (see §3) — required, and must match exactly, once more than one is registered. |

The whole `rule-engine` block, like `hsm-service`, is optional — an app with no `.drl` files anywhere in its chain works identically whether or not this block is present.

## 2. The per-app `rules.path` key

Each application entry (`bootstrap.json`'s `applications[]`, or the app's own merged config) may set:

| Key | Default | Purpose |
| --- | --- | --- |
| `rules.path` | `rules` | Directory, relative to the application's `base.path`, scanned for `*.drl` files. |

```json
{
    "id": "atomicity-test",
    "base.path": "./apps/atomicity-test",
    "rules.path": "rules"
}
```

Omitting `rules.path` entirely is equivalent to setting it to `"rules"` — most apps never need to set this key.

## 3. How the factory `type` is resolved

`RuleEngines.factory(type)` applies this logic, in order, and never falls back to an arbitrary choice:

1. **A non-blank `rule-engine.configuration.type` is configured** — the registered factory whose `type()` matches (case-insensitive) is used. An unmatched value is treated as "no factory available," never silently redirected to a different registered one.
2. **No `type` is configured, and exactly one factory is registered** — that one factory is used automatically.
3. **No `type` is configured, and two or more factories are registered** — unresolved; `$Rules` stays a no-op for every app that has `.drl` files, with a warning logged naming the registered types. Set `rule-engine.configuration.type` explicitly to resolve this.

Today, only one implementation exists (`payos-rule-engine-drools`, `type() == "drools"`), so case 2 is the common path in practice — but setting `rule-engine.configuration.type` explicitly is still recommended so a second implementation can be added later without silently changing which one gets picked.

## 4. Deploying the Drools implementation

`payos-rule-engine-drools` is distributed as a standalone shaded jar, deployed by dropping it into the bundle's `service-adapters-dir` (the same directory `payos-hsm-payshield`, `payos-database-audit-trail`, `queue-service-nats`, and `tenant-config-loader-database` already use):

```
<bundle>/
  connectors/
    payos-rule-engine-drools-1.0.0-RELEASE.jar
```

```json
{
    "service-adapters-dir": "./connectors"
}
```

No change to `payos-runtime` itself is needed — the factory is discovered through `ServiceLoader` over `PayOSConfig.getServiceAdapterClassLoader()`, exactly like every other SPI-backed connector. A boot log line `"Registered rule engine factory '...DroolsRuleEngineFactory' for type 'drools'"` confirms it was picked up.

## 5. Boot-hard vs. hot-reload-tolerant compile failures

`BootServer` audits every configured application's rule base through `RuleEngineServiceInitializer.audit(settings)`, both at cold boot and on every config hot reload, but reacts differently each time:

- **Cold boot:** any compile failure (bad `.drl` syntax, or a fact-declaration conflict across apps) logs every issue and calls `System.exit(1)` — the process never starts serving traffic with a broken rule base. This is identical in spirit to `RuntimeCompatibilityAuditor`'s boot check.
- **Hot reload:** the same failures are only logged (`"Rule engine hot reload rejected — app '<id>': ..."`); each affected app keeps running whatever rule base it had compiled before the edit, and the rest of the server is unaffected. A `.drl` edit that compiles cleanly is picked up live, the same way a config JSON edit already is.

`.drl` files participate in the same hot-reload mechanism as config JSON files — each app's resolved rules directory is added to the watched directories at boot, and `ConfigWatcher` now reacts to both `.json` and `.drl` changes (previously `.json`-only).

## 6. Related

- [architecture/rule-engine-design-v1-2026-12-03.md](../architecture/rule-engine-design-v1-2026-12-03.md) — full design, SPI shape, inheritance aggregation, known limitations.
- [developer/rule-engine-usage-v1-2026-12-03.md](../developer/rule-engine-usage-v1-2026-12-03.md) — writing `.drl` files and calling `$Rules` from scripts.
- [operations/hot-reload.md](../operations/hot-reload.md) — the general hot-reload mechanism this plugs into.
