# `IHsm` — a dedicated HSM abstraction

**Created:** 2026-11-25
**Last updated:** 2026-12-01
**Version:** v4 — supersedes v3 (2026-12-01): the vendor implementation module was renamed from `hsm-provider-payshield` to `payos-hsm-payshield` (directory, Maven `artifactId`, and `<name>`), to match the rest of the PayOS repo naming. No behavior change. v3 superseded v2 (2026-11-27): a first real vendor implementation now existed (`payshield` type), closing the one item v2 flagged as the remaining gap. Still missing: the dedicated audit event (G12) and `close()`-on-hot-reload (G10).
**Audience:** runtime team, Tech Lead, anyone picking this work back up later.

---

## 1. Why a dedicated abstraction, not `$Secrets` or `$Connector`

The `sec` capability (#18 Security Management) needs to talk to payment HSMs (e.g. Thales payShield) for PIN translation/verification, MAC compute/verify, card-data decryption, and key lifecycle management. Two options were on the table before this one:

- **`$Connector`** — rejected: its automatic retry (up to 3× on timeout) and answer cache (`REPLAY`) both violate a hard payments rule — a command already sent to an HSM must never be resent or rerouted, and a PIN block must never be cached.
- **An adapted `$Secrets`** — technically possible but every single assumption of `ISecretProviderFactory`/`$Secrets` has to be bent or broken to fit: errors as data instead of exceptions, a key that travels in the call instead of being held by the provider, a per-call deadline with a genuine "uncertain" outcome, topology supplied by the caller instead of owned by the provider, `close()`-with-drain on hot-reload (a platform change, not just a provider one), and per-app (not per-tenant) access control. A fit of 0/11 commands against the existing contract is a strong signal this isn't a specialization of "secrets," it's a different domain.

Decision: give it its **own** SPI (`IHsm`), independent of `ISecretProviderFactory`, the same way PayOS already gives each structurally distinct domain (audit, analytics, event-sourcing, metrics) its own dedicated interface rather than forcing it through one generic, payload-routing facade.

## 2. What exists today

| Module | Package | Files |
| --- | --- | --- |
| `payos-foundation` | `ma.s2m.payos.hsm.api` | `IHsm`, `IHsmFactory` |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmCallContext`, `HsmTarget`, `HsmOperationResult`, `HsmSubmissionOutcome`, `HsmHealthState`, `KeyPurpose`, `KeyMaterial`, `PinBlock`, `PinTranslationRequest`, `PinVerificationRequest`, `HsmMacRequest`, `HsmDataCryptoRequest`, `HsmKeyManagementRequest` |
| `payos-foundation` | `ma.s2m.payos.hsm.exception` | `HsmAccessDeniedException` |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `Hsms` (SPI loader), `HsmServiceInitializer` (config → `Hsms.create(...)` → `PayOSConfig`) |
| `payos` (kernel) | `ma.s2m.payos.scripting` | `HsmBinding` (`$Hsm`) |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldHsmFactory` (`type()` = `"payshield"`), `PayShieldHsm` (`IHsm`), `PayShieldConnectionPool`, `PayShieldConnection` (mutual-TLS, single-shot, never-resend), `PayShieldMessageCodec` (wire format — see that module's own README for the command-code verification caveat before any real-device use) |

`IHsm` covers every generic HSM function (not only what `sec` currently needs): `translatePin`, `verifyPin`, `computeMac`/`verifyMac`, `encryptData`/`decryptData`, `generateKey`/`importKey`/`exportKey`/`calculateKeyCheckValue`, `generateRandom`, `checkHealth`, `close()`. No vendor-specific command code, wire framing, or error-code meaning appears anywhere in the interface — that is entirely the implementation's concern.

**Sensitive-data handling** reuses the existing `ma.s2m.payos.secret.model.SecretValue` convention rather than inventing a parallel one: `decryptData` returns `HsmOperationResult<SecretValue>` (zero-on-close lifecycle for freshly-produced clear data), and every type carrying a raw sensitive `byte[]` (`KeyMaterial`, `PinBlock`, `HsmMacRequest`, `HsmDataCryptoRequest`, `PinVerificationRequest`) has `toString()` redacted and `equals()`/`hashCode()` disabled, matching `SecretValue` exactly.

## 3. SPI loading and boot wiring (done)

`IHsmFactory` (`String type()` + `IHsm create(Map<String,Object> parameters)`) mirrors `ISecretProviderFactory` exactly. `Hsms` (kernel) resolves one via `ServiceLoader` on `PayOSConfig.getServiceAdapterClassLoader()`, cached by type — same mechanics as `SecretProviders`/`QueueClients`/`AuditLoggers`, down to the log messages. One deliberate difference: `SecretProviders` falls back to `"filesystem"` when `type` is unset; `Hsms.create(...)` has no default and fails hard instead — a software fallback would be meaningless for a hardware security module.

`HsmServiceInitializer.initialize(PayOSConfig.settings)` reads the `hsm-service` block (`IConfigSpec.HsmService`), and — only when `enabled: true` — calls `Hsms.create(type, parameters)` and stores the result via `PayOSConfig.setHsm(...)`/`setHsmAllowedApps(...)`. Wired into `BootServer` at both call sites `SecretServiceInitializer` already runs at (initial boot and `reloadConfiguration()`), with the same fatal-on-failure severity (`System.exit(1)` if explicitly enabled but misconfigured).

**Known gap, inherited, not fixed here**: hot-reload replaces `PayOSConfig.getHsm()`'s value without ever calling `IHsm.close()` on the one being replaced — the exact same pre-existing limitation `SecretServiceInitializer` has for `ISecretProvider` (G10). For a provider holding open TCP/TLS sockets this is more than cosmetic, but fixing it is a platform-wide change (closing the previous instance of *any* hot-reloaded service), not specific to HSM.

## 4. Configuration layout (wired)

A top-level block, `hsm-service`, parallel to `secret-service` — not nested inside it, since `IHsm` is independent:

```json
{
  "hsm-service": {
    "configuration": {
      "enabled": true,
      "type": "payshield",
      "allowedApps": ["sec-tenant-api", "sec-platform-api"],
      "parameters": {
        "...": "implementation-specific keys"
      }
    }
  }
}
```

- `enabled`, `type` — `type` selects the `IHsmFactory`, discovered via `service-adapters-dir`.
- `allowedApps` — generic access control (which app may call `$Hsm` at all) — see §5.
- `parameters` — everything specific to the chosen `type`. Deliberately excludes the list of physical HSM members/groups — those come from `sec` on each call via `HsmTarget`, not from static config.

Example for a `payshield` implementation:

```json
{
  "hsm-service": {
    "configuration": {
      "enabled": true,
      "type": "payshield",
      "allowedApps": ["sec-tenant-api", "sec-platform-api"],
      "parameters": {
        "tls": {
          "clientCertificate": "${file:/run/secrets/hsm_client_cert.pem}",
          "clientKey": "${file:/run/secrets/hsm_client_key.pem}",
          "trustStore": "/opt/payos/hsm/truststore.jks"
        },
        "connectTimeoutMs": 2000,
        "maxConnectionsPerHost": 32,
        "headerLength": 4,
        "healthCheckIntervalMs": 5000
      }
    }
  }
}
```

Example for a contrasting implementation (e.g. a test stub), to show `parameters` is genuinely free-form per `type`:

```json
{
  "hsm-service": {
    "configuration": {
      "enabled": true,
      "type": "mock",
      "allowedApps": ["sec-tenant-api"],
      "parameters": {
        "simulatedLatencyMs": 50,
        "forcedHsmErrorCode": null
      }
    }
  }
}
```

## 5. The `$Hsm` binding (done)

`HsmBinding` exposes the `sec`-only subset `IHsm` covers today: `translatePin`, `computeMac`/`verifyMac`, `decryptCardData`, the four key-lifecycle operations, `checkHealth` — not `verifyPin`/`encryptData`/`generateRandom`, which `sec` never asked for. Full request/response payload shapes, worked examples, and error handling are in [developer/hsm-usage-v3-2026-12-01.md](../developer/hsm-usage-v3-2026-12-01.md).

Enforces gap **G11** itself: `requireAllowedApp(...)` checks the calling app against `PayOSConfig.getHsmAllowedApps()` before any work, throwing `HsmAccessDeniedException` otherwise — injected unconditionally in `ApiResourceHandler`/`HookEngine.injectCommonBindings` (kernel) and `ScriptJob.invokeScript` (`payos-job-scheduler`'s TSS), exactly like `$Secrets`.

## 6. A real vendor implementation: `payos-hsm-payshield`

A first `IHsm` implementation now exists, for the Thales payShield 10K, in its own repo —
`payos-hsm-payshield`, discovered via `service-adapters-dir` like any other `IHsmFactory`
(`type: "payshield"`). It covers every `IHsm` method over a mutual-TLS TCP connection, with a
bounded per-target connection pool and a strictly single-shot send path (no retry anywhere in
the connection layer, matching the never-resend-after-send-time invariant). Five classes:
`PayShieldHsmFactory`, `PayShieldHsm`, `PayShieldConnectionPool`, `PayShieldConnection`,
`PayShieldMessageCodec`.

**Important caveat, carried in the module's own README and in `PayShieldMessageCodec`'s
javadoc:** the two-character host-command codes and field layout are not verified against a
real payShield unit or the vendor's own Host Programmer's Manual — they follow the convention
most consistently cited across public integration references, chosen for internal consistency.
Every command's wire framing is isolated in one encode/decode method pair, so correcting a code
or field order against your real manual is a local change. Validate against a real or simulated
unit before any production use.

## 7. Not done yet

- Verifying `payos-hsm-payshield`'s command codes/field layout against a real payShield 10K
  unit or the vendor's Host Programmer's Manual (see §6).
- The dedicated audit event (gap **G12**: command/app/outcome/error-code/hsmId only, never a field value) — `HsmBinding` already has the hook point (`auditHsmCall(...)`) but it is not yet wired to a real sink beyond what's there today.
- `close()`-on-hot-reload (gap **G10** — see §3's "Known gap").

## Related

- [developer/hsm-usage-v3-2026-12-01.md](../developer/hsm-usage-v3-2026-12-01.md) — `$Hsm` usage guide: per-method payloads, worked examples, error handling.
- `payos-hsm-payshield/README.md` (own repo, not under `payos-docs`) — the payShield provider's configuration reference, TLS setup, and the command-code verification caveat.
- Source gap analysis: `documents/security/2026-11-20-secrets-adapted-for-hsm (1).md` (outside `payos-docs` — the original `$Secrets`-adaptation proposal that this design superseded).
- [configuration/README.md](../configuration/README.md) — `hsm-service` block entry.
