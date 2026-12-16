# `hsm-service` configuration

**Created:** 2026-12-16
**Last updated:** 2026-12-16
**Version:** v1 — initial reference. The `enabled`/`type`/`allowedApps`/`parameters` shape has been stable since the earliest `IHsm` commits; this document did not exist until now, unlike every sibling pluggable service (`secret-service`, `rule-engine`), which each got one when built. See [architecture/hsm-abstraction-design-v7-2026-12-16.md](../architecture/hsm-abstraction-design-v7-2026-12-16.md) for the full history of versions this design doc has gone through.
**Audience:** anyone configuring or deploying a payment HSM provider (`$Hsm`) in a bundle.

---

## 1. The `hsm-service` block

Defined as `IConfigSpec.HsmService` in `payos-foundation`, read from `payos.json`. A top-level block, parallel to `secret-service` — not nested inside it, since `IHsm` is an independent SPI:

```json
{
  "hsm-service": {
    "configuration": {
      "enabled": true,
      "type": "payshield",
      "allowedApps": ["sec-tenant-api", "sec-platform-api"],
      "bindingKeyVersion": "v1",
      "parameters": {
        "...": "implementation-specific keys — see §4"
      }
    }
  }
}
```

| Key | Default | Purpose |
| --- | --- | --- |
| `hsm-service.configuration.enabled` | `false` | Whether `$Hsm` is injected at all. Disabled by default — only `sec` uses this today. |
| `hsm-service.configuration.type` | — | The `IHsmFactory#type()` to use, e.g. `"payshield"`. Required once `enabled: true` — unlike `secret-service`/`ISecretProviderFactory`, `Hsms.create(...)` has **no default fallback**: a software fallback would be meaningless for a hardware security module, so an unset or unmatched `type` fails boot hard rather than silently picking one. |
| `hsm-service.configuration.allowedApps` | — | Which application ids may call `$Hsm` at all — generic access control, independent of any one HSM vendor. Checked by `HsmBinding.requireAllowedApp(...)` before any work; an app not listed gets `HsmAccessDeniedException`. |
| `hsm-service.configuration.parameters` | — | Everything specific to the chosen `type`, passed as-is to `IHsmFactory.create(...)`. Deliberately excludes the list of physical HSM members/groups — those come from `sec` on each call via `HsmTarget`, not from static config — and has no default-scheme knob (the key wire scheme is a per-key, per-call concern, not a connection-level one). See §4 for the `payshield` implementation's own `parameters` shape. |
| `hsm-service.configuration.bindingKeyVersion` | — | Which version of the key-binding tag signing secret `HsmKeyBindingSigner` uses for every new `sign` call, e.g. `"v2"`. Required once any command carries a `bindings.sign` entry. See §3. |

The whole block is optional, like `secret-service` and `rule-engine` — an app that never calls `$Hsm` works identically whether or not it is present.

## 2. How the factory `type` is resolved

`Hsms.create(type, parameters)` is a strict lookup, with no "exactly one factory registered" convenience fallback the way `RuleEngines.factory(type)` has (see [rule-engine-service-v1-2026-12-03.md §3](./rule-engine-service-v1-2026-12-03.md#3-how-the-factory-type-is-resolved)):

1. `type` must be set when `enabled: true` — there is no default.
2. The registered `IHsmFactory` whose `type()` matches is used. An unmatched value is treated as "no factory available."
3. Boot fails hard (`System.exit(1)`) if `enabled: true` but no matching factory is found — the same fatal-on-misconfiguration severity `SecretServiceInitializer` already applies to `secret-service`.

`HsmServiceInitializer.initialize(PayOSConfig.settings)` runs this at both call sites `SecretServiceInitializer` already runs at: initial boot, and every config hot reload.

## 3. `bindingKeyVersion` and `$Secrets`

`HsmKeyBindingSigner` computes/checks the tag on `bindings.verify`/`bindings.sign` entries (see [developer/hsm-execute-developer-guide-v4-2026-12-15.md](../developer/hsm-execute-developer-guide-v4-2026-12-15.md)) — a seal, independent of any HSM vendor, tying a wrapped key's bytes to the metadata it carries. It reuses `$Secrets`/`ISecretProvider` for the signing secret itself, one secret per version, named `hsm.binding-key.<version>`, **never overwritten** — so a tag signed under an older version still verifies after `bindingKeyVersion` moves on to a newer one.

A platform-level call (`tenantId` `null`, e.g. `sec-platform-api`) scopes that signing secret under the reserved pseudo-tenant `ISecretProvider.PLATFORM_SCOPE` (`"platform"`) rather than a real tenant — the same reserved value `$PlatformSecrets` now uses for the same reason, and the same value `TenantPolicyService` refuses to accept as an actual tenant id. See [architecture/platform-scoped-secrets-v1-2026-12-16.md](../architecture/platform-scoped-secrets-v1-2026-12-16.md) for the full design and the guard that keeps a real tenant from colliding with it.

## 4. Deploying a vendor implementation (`payshield`)

The only shipped implementation today, `payos-hsm-payshield` (Thales payShield 10K), is distributed as a standalone jar, deployed by dropping it into the bundle's `service-adapters-dir` — the same directory `payos-rule-engine-drools`, `payos-database-audit-trail`, `queue-service-nats`, and `tenant-config-loader-database` already use:

```
<bundle>/
  connectors/
    payos-hsm-payshield-1.0.0-RELEASE.jar
```

```json
{
    "service-adapters-dir": "./connectors"
}
```

No change to `payos-runtime` itself is needed — the factory is discovered through `ServiceLoader` over `PayOSConfig.getServiceAdapterClassLoader()`, exactly like every other SPI-backed connector.

`parameters` for `type: "payshield"` is entirely implementation-specific (TLS material, per-`HsmTarget` connection map, LMK table, timeouts, pool sizing) and documented once, in the module's own README rather than duplicated here: see [payos-hsm-payshield/README.md §Configuration](../../payos-hsm-payshield/README.md#configuration) for the full key table.

## 5. Boot-hard vs. hot-reload

Unlike `rule-engine`'s compile-failure handling (boot-hard, hot-reload-tolerant), `hsm-service` misconfiguration is fatal in **both** cases — initial boot and hot reload — the same severity `SecretServiceInitializer` already applies: `System.exit(1)` if `enabled: true` but the factory can't be created or fails to initialize.

**Known, inherited gap** (not specific to HSM): a hot reload that swaps in a new `IHsm` never calls `close()` on the instance it replaces — the exact same pre-existing limitation `SecretServiceInitializer` has for `ISecretProvider`. For a provider holding open TCP/TLS sockets (like `payshield`'s connection pool) this is more than cosmetic, but fixing it is a platform-wide change affecting every hot-reloaded service, not an HSM-specific one.

## 6. Related

- [architecture/hsm-abstraction-design-v7-2026-12-16.md](../architecture/hsm-abstraction-design-v7-2026-12-16.md) — full design: why a dedicated SPI, every current class and its purpose, the generic `execute`/`HsmCommand` redesign, SPI loading/boot wiring, the seven-operation `$Hsm` binding, the `payshield` vendor implementation, and what's still not done.
- [architecture/platform-scoped-secrets-v1-2026-12-16.md](../architecture/platform-scoped-secrets-v1-2026-12-16.md) — the reserved pseudo-tenant (`ISecretProvider.PLATFORM_SCOPE`) `bindingKeyVersion`'s platform-level signing secret relies on, and the guard around it.
- [developer/hsm-execute-developer-guide-v4-2026-12-15.md](../developer/hsm-execute-developer-guide-v4-2026-12-15.md) — the current, single `$Hsm.execute({...})` entry point: every operation as a complete call, `bindings`, `bindingKeyVersion()`, error codes. `developer/hsm-usage-v5-2026-12-02.md` describes the typed-method API this one replaced — kept only as a historical snapshot, not a live reference.
- [payos-hsm-payshield/README.md](../../payos-hsm-payshield/README.md) — the `payshield` implementation's own configuration keys, TLS setup, and local simulator for testing without a real device.
