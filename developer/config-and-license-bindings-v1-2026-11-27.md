# `$Config` and `$License` usage

**Created:** 2026-11-27
**Last updated:** 2026-11-27
**Version:** v1

Two read-only, path-based bindings, injected unconditionally (no configuration gate, unlike `$Secrets`/`$Hsm`) in every API script, hook invocation, and TSS job script:

| Binding | Backs | Holds |
| --- | --- | --- |
| `$Config` | `PayOSConfig.settings` | The merged `bootstrap.json` configuration — the exact same map every config block (`secret-service`, `queue-service`, ...) lives in. |
| `$License` | `PayOSConfig.licenseDocument` | The license file's own raw JSON content — loaded independently of validation, right after it succeeds (see §3). |

Both share the exact same `get(path)` shape and the exact same type-conversion methods, via a common `ConfigValueConverter` class — learn one, you know the other.

## 1. `$Config.get(path)`

`path` segments are separated by `/`, walking nested maps:

```javascript
var enabled = $Config.getBoolean("queue-service/configuration/enabled");
var timeout = $Config.getInt("secret-service/configuration/timeout");
var address = $Config.getString("secret-service/configuration/address");
```

This delegates directly to `ma.s2m.payos.config.ConfigUtil.getConfigValue(...)` — the same path-walker `TenantPolicyService`/`DatabaseServiceInitializer` already use internally, not a reimplementation.

## 2. `$License.get(path)`

Same shape, same delimiter, over the license document instead:

```javascript
var requestsPerMinute = $License.getInt("entitlements/quotas/requests_per_minute");
var clientId = $License.getString("licensee/client_id");
var expiresAt = $License.getDate("validity/expires_at");
```

**The whole document is reachable, not just the standard fields** — a license may declare a custom field anywhere (e.g. an extra quota type under `entitlements/quotas` that no validator interprets, or an entirely different block), and `$License.get(...)` reaches it exactly the same way as `license_id` or `licensee/client_id`. Nothing about this binding is hard-coded to the documented schema (see [the license threat-model doc](../security/license-key-custody-threat-model-v1-2026-11-24.md) and [the license validation architecture doc](../architecture/license-validation-architecture-v5-2026-11-20.md) for what the standard fields mean).

## 3. Why `$License` is independent of license validation itself

`PayOSConfig.licenseDocument` is **not** populated by `LicenseContext` or by any `ILicenseValidator` implementation. It is loaded by a small, dedicated `ma.s2m.payos.license.LicenseDocumentLoader.load(path)` — a plain read-and-parse, no signature check, no validity-window check, no machine-binding check — called once, right after the host process's **own** license check already succeeded:

- In the kernel, `BootServer` calls it right after `"License validation successful."` (the real `LicenseValidator` path only).
- In TSS standalone mode, `StandaloneMain` calls it right after its own `LicenseAuthenticityValidator` check succeeds.

This decoupling matters because the kernel and TSS standalone use **different** validators (`LicenseValidator` vs. the lighter `LicenseAuthenticityValidator`, which deliberately never touches `LicenseContext` — see its own Javadoc). Tying `$License` to `LicenseContext` would have made it silently unavailable in TSS standalone specifically; loading it as its own, independent step makes `$License` behave identically everywhere a license is checked at all.

A failure to (re-)read the file at this point is logged as a warning, never fatal — the real validation already succeeded by then; this is a supplementary, best-effort read for scripts.

## 4. Shared type conversion (`ConfigValueConverter`)

Both bindings expose the same six accessors, each delegating to `ma.s2m.payos.scripting.ConfigValueConverter`:

| Method | Returns |
| --- | --- |
| `getString(path)` | `String`, via `String.valueOf(...)` |
| `getBoolean(path)` | `Boolean` — native if already boolean, else `Boolean.parseBoolean(...)` (tolerant: anything but `"true"` becomes `false`, never throws) |
| `getInt(path)` | `Integer` |
| `getLong(path)` | `Long` |
| `getDouble(path)` | `Double` |
| `getDate(path)` | `java.util.Date` — **not** `Instant`: GraalVM's JS interop converts `Date` to a native JS `Date` object, `Instant` would only ever be a generic host object. Accepts an ISO-8601 string or an epoch-milliseconds number/string. |

**Rules, identical for both bindings:**

- `path` not found → every accessor returns `null`. Normal, not exceptional — most config/license paths are optional.
- `path` found, but the value can't be made sense of as the requested type → `IllegalArgumentException`, naming the offending path. That's a script bug (asking for the wrong type), not a missing-config case.

```javascript
try {
    var limit = $Config.getInt("multitenancy/configuration/defaultQuota");
} catch (e) {
    // the key exists but holds something that isn't an integer — a config authoring error
    throw new BusinessException("Bad tenant quota configuration");
}
```

## 5. TSS-specific caveats

Both bindings are wired into `ScriptJob.invokeScript(...)` exactly like every other TSS binding (`$DB`, `$Metrics`, ...). Two things behave differently depending on deployment mode:

- **Standalone TSS, admin endpoint disabled (default), or the `sync`/`trigger`/`list` CLI commands**: `PayOSConfig.settings` is never populated at all in these cases — `$Config` returns `null` for every path. Even with the admin endpoint enabled, `PayOSConfig.settings` holds the PayOS tenant-DB config file's content, **never** `tss-config.json`'s own values (those stay reachable only through TSS's own `StandaloneConfigLoader`).
- **Embedded TSS** (inside `payos-runtime`): `PayOSConfig.settings` is the kernel's normal, fully-populated config — `$Config` works exactly as it does for API scripts.
- `$License` follows the same embedded/standalone split, but for a different reason (§3): it's populated by whichever process (`BootServer` or `StandaloneMain`) runs the license check that process actually does.

## Next

- [architecture/hsm-abstraction-design-v4-2026-12-01.md](../architecture/hsm-abstraction-design-v4-2026-12-01.md) — `$Hsm`, built the same session, shares some of the same TSS-wiring considerations.
- [architecture/license-validation-architecture-v5-2026-11-20.md](../architecture/license-validation-architecture-v5-2026-11-20.md) — what the license document's standard fields mean and how validation itself works.
