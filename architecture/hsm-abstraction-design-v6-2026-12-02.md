# `IHsm` — a dedicated HSM abstraction

**Created:** 2026-11-25
**Last updated:** 2026-12-02
**Version:** v6 — supersedes v5 (2026-12-02): added `HsmKeyManagementRequest.requestedScheme`, letting a caller ask `generateKey` for a particular `KeyScheme` (`VARIANT`/`KEY_BLOCK`) on a brand-new key, since unlike every other key-management operation there is no caller-supplied `KeyMaterial` to read a scheme off of. Explicitly a best-effort, unverified placeholder in `payos-hsm-payshield` (see §6) — left `null`, behavior is unchanged from v5. v5 superseded v4 (2026-12-01): grounded `payos-hsm-payshield`'s command codes and key wire format in the real Thales payShield 10K Host Programmer's Manual, and added `KeyScheme`/`PinVerificationMethod`. v4 superseded v3 (2026-12-01): the vendor implementation module was renamed from `hsm-provider-payshield` to `payos-hsm-payshield`. v3 superseded v2 (2026-11-27): a first real vendor implementation now existed (`payshield` type). Still missing: the dedicated audit event (G12) and `close()`-on-hot-reload (G10).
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
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmCallContext`, `HsmTarget`, `HsmOperationResult`, `HsmSubmissionOutcome`, `HsmHealthState`, `KeyPurpose`, `KeyScheme`, `KeyMaterial`, `PinBlock`, `PinTranslationRequest`, `PinVerificationMethod`, `PinVerificationRequest`, `HsmMacRequest`, `HsmDataCryptoRequest`, `HsmKeyManagementRequest` |
| `payos-foundation` | `ma.s2m.payos.hsm.exception` | `HsmAccessDeniedException` |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `Hsms` (SPI loader), `HsmServiceInitializer` (config → `Hsms.create(...)` → `PayOSConfig`) |
| `payos` (kernel) | `ma.s2m.payos.scripting` | `HsmBinding` (`$Hsm`) |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldHsmFactory` (`type()` = `"payshield"`), `PayShieldHsm` (`IHsm`), `PayShieldConnectionPool`, `PayShieldConnection` (mutual-TLS, single-shot, never-resend), `PayShieldMessageCodec` (wire format — see §6 and that module's own README for what is and isn't verified) |

`IHsm` covers every generic HSM function (not only what `sec` currently needs): `translatePin`, `verifyPin`, `computeMac`/`verifyMac`, `encryptData`/`decryptData`, `generateKey`/`importKey`/`exportKey`/`calculateKeyCheckValue`, `generateRandom`, `checkHealth`, `close()`. No vendor-specific command code, wire framing, or error-code meaning appears anywhere in the interface — that is entirely the implementation's concern.

**Sensitive-data handling** reuses the existing `ma.s2m.payos.secret.model.SecretValue` convention rather than inventing a parallel one: `decryptData` returns `HsmOperationResult<SecretValue>` (zero-on-close lifecycle for freshly-produced clear data), and every type carrying a raw sensitive `byte[]` (`KeyMaterial`, `PinBlock`, `HsmMacRequest`, `HsmDataCryptoRequest`, `PinVerificationRequest`) has `toString()` redacted and `equals()`/`hashCode()` disabled, matching `SecretValue` exactly.

**Model additions, both vendor-agnostic abstractions of a real, closed, industry-wide distinction** (not payShield-specific, even though payShield is what surfaced the need):

- `KeyScheme` on `KeyMaterial` (`VARIANT` / `KEY_BLOCK`) — how a wrapped key is encoded on the wire and under the LMK. `null` when the caller leaves it unset; an implementation backed by a single fixed-scheme LMK may fall back to that device's own scheme, but must reject the call (pre-send validation error, never a silent guess) when it cannot safely default — see §6, `payos-hsm-payshield` always requires it explicit on every caller-supplied key.
- `PinVerificationMethod` on `PinVerificationRequest` (`IBM` / `VISA` / `DIEBOLD` / `COMPARISON`) — these methods are never interchangeable on the wire, so an implementation must pick one real device command per method. `null` resolves to `COMPARISON`, the one method needing no extra context.
- **v6**: `requestedScheme` on `HsmKeyManagementRequest` — only meaningful for `generateKey`, where (unlike `importKey`/`exportKey`/`calculateKeyCheckValue`) there is no caller-supplied `KeyMaterial` to read a scheme off of. Left `null`, a new key's scheme is whatever the device defaults to, same as before this field existed. See §6 for why this is explicitly a best-effort, unverified placeholder rather than a settled part of the contract.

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
- `parameters` — everything specific to the chosen `type`. Deliberately excludes the list of physical HSM members/groups — those come from `sec` on each call via `HsmTarget`, not from static config. It also has no `lmkScheme`-style default-scheme knob: see §6 for why that was deliberately not added — the scheme is a per-key, per-call concern (`KeyMaterial.scheme()` / `requestedScheme`), not a connection-level one.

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

`HsmBinding` exposes the `sec`-only subset `IHsm` covers today: `translatePin`, `computeMac`/`verifyMac`, `decryptCardData`, the four key-lifecycle operations, `checkHealth` — not `verifyPin`/`encryptData`/`generateRandom`, which `sec` never asked for (so `PinVerificationMethod` only matters at the Java `IHsm` call level today, not through this script binding). Full request/response payload shapes, worked examples, and error handling are in [developer/hsm-usage-v5-2026-12-02.md](../developer/hsm-usage-v5-2026-12-02.md).

Enforces gap **G11** itself: `requireAllowedApp(...)` checks the calling app against `PayOSConfig.getHsmAllowedApps()` before any work, throwing `HsmAccessDeniedException` otherwise — injected unconditionally in `ApiResourceHandler`/`HookEngine.injectCommonBindings` (kernel) and `ScriptJob.invokeScript` (`payos-job-scheduler`'s TSS), exactly like `$Secrets`.

## 6. A real vendor implementation: `payos-hsm-payshield`

A first `IHsm` implementation now exists, for the Thales payShield 10K, in its own repo —
`payos-hsm-payshield`, discovered via `service-adapters-dir` like any other `IHsmFactory`
(`type: "payshield"`). It covers every `IHsm` method over a mutual-TLS TCP connection, with a
bounded per-target connection pool and a strictly single-shot send path (no retry anywhere in
the connection layer, matching the never-resend-after-send-time invariant). Five classes:
`PayShieldHsmFactory`, `PayShieldHsm`, `PayShieldConnectionPool`, `PayShieldConnection`,
`PayShieldMessageCodec`.

**Grounded in the real manual (v5).** The command codes and the key wire format were originally
an internally-consistent *guess* (v1–v4), not verified against any payShield documentation. They
are now cross-checked against the vendor's own Thales payShield 10K Host Programmer's Manual
(PUGD0541-005, "payShield 10K Console Guide"):

- **Command codes corrected**: MAC is `M6`/`M8` (generate/verify), not the originally-guessed
  `M2`/`M4`; data encrypt/decrypt is `M0`/`M2`, not `N0`/`N4`. There is no single generic
  "verify PIN" command on a real device — the manual lists five to seven distinct commands split
  by method and terminal-vs-interchange context — so `PinVerificationMethod` (§2) now selects
  among four interchange-side commands (`EA`/`EC`/`EG`/`BE` for IBM/Visa/Diebold/Comparison).
  `translatePin` is scoped to the ZPK-to-ZPK case (`CC`) only for now; the other real translate-PIN
  paths (`JE`/`JG`/`JC`) and the terminal-side verify-PIN commands (`DA`/`DC`/`CG`/`BC`) are a
  documented gap, not a silent omission — see §7.
- **Key wire format replaced.** The real device tags every key field on the wire with a
  one-character scheme+length tag (manual Appendix A) — `U`/`T`/`Z` for a Thales **Variant**-LMK
  key (double/triple/single length, raw hex, no length prefix — the tag fixes the length), or `S`
  for a **Key Block**-LMK key (a single self-describing ASCII block carrying its own usage,
  algorithm and exportability metadata plus an integrity tag, per manual Chapter 8). A
  caller-supplied check value is gone: on a real device, check values are only ever *returned*,
  never sent as an input alongside a key. `PayShieldMessageCodec.appendKey`/`Cursor.takeKeyField()`
  implement both directions; a `KeyMaterial` with `scheme() == null` is now rejected before
  anything is sent — Variant and Key Block are never interchangeable on the wire, so there is no
  safe default to guess (this is why §4's configuration layout has no `lmkScheme` default-scheme
  parameter: the scheme always comes from the caller's `KeyMaterial.scheme()` on the way out, and
  from the device's own tag on the way back).
- **Both LMK schemes are now genuinely supported**, not just modeled: `generateKey`/`importKey`/
  `exportKey` responses report back whichever scheme the device's own tag said it used (no
  guessing or configured default needed on the read side), and any key the caller supplies
  (`suppliedKey`, `wrappingKey`, a MAC/crypto/PIN-verification key) must carry an explicit
  `scheme()` the caller already knows from its own key material.

**New in v6 — requesting a scheme for a brand-new key.** Every key-management operation except
`generateKey` reads its scheme from a caller-supplied `KeyMaterial`. `generateKey` has none — the
device is creating the key, not receiving one — so there was previously no way at all to ask for
a particular scheme; the device's own default (whatever its LMK is configured for) always won.
`HsmKeyManagementRequest.requestedScheme()` now lets a caller express that intent:
`PayShieldMessageCodec.encodeKeyManagement` appends a single `V` (Variant) or `K` (Key Block)
character right after the algorithm field when it is set, and omits it entirely when it's
`null` (unchanged behavior). **This is explicitly a best-effort, unverified placeholder**: unlike
everything else described above, neither this character, nor the claim that the real `A0`
command even accepts a per-call scheme selector at all, is confirmed against any manual. It is a
reasonable starting guess that keeps the door open, not a grounded fact — correct it (or remove
it, if the real device turns out to have no such field) once the Core Host Commands manual is
available.

**Still a caveat, carried in the module's own README and in `PayShieldMessageCodec`'s javadoc:**
the uploaded manual is the Console Guide / architecture-level document, not the vendor's separate
"Core Host Commands" reference it itself cites repeatedly — so the exact byte-level *order* of
the non-key fields within each command body (which PIN block comes before which key, how an
algorithm code is spelled on the wire, etc. — `requestedScheme`'s placement included) remains
unverified. Every command's wire framing is still isolated in exactly one encode/decode method
pair, so correcting field order against that other manual, once available, is a local,
one-method change, not a redesign.

## 7. Not done yet

- Verifying the **non-key field layout** inside each command body against the vendor's separate
  Core Host Commands reference manual (see §6's last paragraph) — command codes and the key wire
  format itself are now grounded, this is what remains. `requestedScheme`'s existence, encoding,
  and position are part of this same open question, not a separately-settled fact.
- The terminal-side PIN-verification commands (`DA`/`DC`/`CG`/`BC`) and the non-ZPK-to-ZPK
  translate-PIN paths (`JE`/`JG`/`JC`) — `PinVerificationMethod` currently always maps to the
  interchange-side command, and `translatePin` always uses `CC`; both are documented gaps, not
  silent ones (§6).
- The dedicated audit event (gap **G12**: command/app/outcome/error-code/hsmId only, never a field value) — `HsmBinding` already has the hook point (`auditHsmCall(...)`) but it is not yet wired to a real sink beyond what's there today.
- `close()`-on-hot-reload (gap **G10** — see §3's "Known gap").

## Related

- [developer/hsm-usage-v5-2026-12-02.md](../developer/hsm-usage-v5-2026-12-02.md) — `$Hsm` usage guide: per-method payloads, worked examples, error handling.
- `payos-hsm-payshield/README.md` (own repo, not under `payos-docs`) — the payShield provider's configuration reference, TLS setup, and the current verification status.
- Source gap analysis: `documents/security/2026-11-20-secrets-adapted-for-hsm (1).md` (outside `payos-docs` — the original `$Secrets`-adaptation proposal that this design superseded).
- [configuration/README.md](../configuration/README.md) — `hsm-service` block entry.
