# `IHsm` — a dedicated HSM abstraction

**Created:** 2026-11-25
**Last updated:** 2026-11-25
**Version:** v1
**Status:** proposal / in progress — `IHsm` and its model types exist in `payos-foundation`; no factory, no vendor implementation, no platform wiring (binding, app allowlist, audit, hot-reload `close()`) yet.
**Audience:** runtime team, Tech Lead, anyone picking this work back up later.

---

## 1. Why a dedicated abstraction, not `$Secrets` or `$Connector`

The `sec` capability (#18 Security Management) needs to talk to payment HSMs (e.g. Thales payShield) for PIN translation/verification, MAC compute/verify, card-data decryption, and key lifecycle management. Two options were on the table before this one:

- **`$Connector`** — rejected: its automatic retry (up to 3× on timeout) and answer cache (`REPLAY`) both violate a hard payments rule — a command already sent to an HSM must never be resent or rerouted, and a PIN block must never be cached.
- **An adapted `$Secrets`** — technically possible but every single assumption of `ISecretProviderFactory`/`$Secrets` has to be bent or broken to fit: errors as data instead of exceptions, a key that travels in the call instead of being held by the provider, a per-call deadline with a genuine "uncertain" outcome, topology supplied by the caller instead of owned by the provider, `close()`-with-drain on hot-reload (a platform change, not just a provider one), and per-app (not per-tenant) access control. A fit of 0/11 commands against the existing contract is a strong signal this isn't a specialization of "secrets," it's a different domain.

Decision: give it its **own** SPI (`IHsm`), independent of `ISecretProviderFactory`, the same way PayOS already gives each structurally distinct domain (audit, analytics, event-sourcing, metrics) its own dedicated interface rather than forcing it through one generic, payload-routing facade.

## 2. What exists today

All of it in `payos-foundation`, package `ma.s2m.payos.hsm`:

| Package | Files |
| --- | --- |
| `ma.s2m.payos.hsm.api` | `IHsm` |
| `ma.s2m.payos.hsm.model` | `HsmCallContext`, `HsmTarget`, `HsmOperationResult`, `HsmSubmissionOutcome`, `HsmHealthState`, `KeyPurpose`, `KeyMaterial`, `PinBlock`, `PinTranslationRequest`, `PinVerificationRequest`, `HsmMacRequest`, `HsmDataCryptoRequest`, `HsmKeyManagementRequest` |

`IHsm` covers every generic HSM function (not only what `sec` currently needs): `translatePin`, `verifyPin`, `computeMac`/`verifyMac`, `encryptData`/`decryptData`, `generateKey`/`importKey`/`exportKey`/`calculateKeyCheckValue`, `generateRandom`, `checkHealth`, `close()`. No vendor-specific command code, wire framing, or error-code meaning appears anywhere in the interface — that is entirely the implementation's concern.

**Sensitive-data handling** reuses the existing `ma.s2m.payos.secret.model.SecretValue` convention rather than inventing a parallel one: `decryptData` returns `HsmOperationResult<SecretValue>` (zero-on-close lifecycle for freshly-produced clear data), and every type carrying a raw sensitive `byte[]` (`KeyMaterial`, `PinBlock`, `HsmMacRequest`, `HsmDataCryptoRequest`, `PinVerificationRequest`) has `toString()` redacted and `equals()`/`hashCode()` disabled, matching `SecretValue` exactly.

## 3. Configuration layout (not yet wired to any loader)

A new top-level block, `hsm-service`, parallel to `secret-service` — not nested inside it, since `IHsm` is independent:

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

- `enabled`, `type` — same role as the equivalent keys on `secret-service`: `type` selects an `IHsmFactory` (mirroring `ISecretProviderFactory`: `String type()` + `create(Map<String,Object> parameters)`), discovered via `service-adapters-dir`.
- `allowedApps` — generic access control (which app may call `IHsm` at all), independent of which implementation is active.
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

## 4. Not done yet

- `IHsmFactory` (the SPI entry point `type()`/`create(...)` that resolves this config into an `IHsm`).
- Any vendor implementation (e.g. `PayShieldHsm` — translating each `IHsm` method into payShield's own two-character host commands, TCP/TLS framing, LMK/port selection, never-resend-after-send-time, health polling).
- Platform wiring: the `$`-binding (if one is added later), the caller-app-identity check behind `allowedApps`, the dedicated audit event (command/app/outcome/error-code/hsmId only, never a field value), and hooking `close()` into hot-reload so a config change drains in-flight requests instead of leaking sockets.

## Related

- Source gap analysis: `documents/security/2026-11-20-secrets-adapted-for-hsm (1).md` (outside `payos-docs` — the original `$Secrets`-adaptation proposal that this design superseded).
- [configuration/README.md](../configuration/README.md) — once `hsm-service` is real, add it to the block table there.
