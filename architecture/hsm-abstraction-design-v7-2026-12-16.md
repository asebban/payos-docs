# `IHsm` — a dedicated HSM abstraction

**Created:** 2026-11-25
**Last updated:** 2026-12-16
**Version:** v7 — supersedes v6 (2026-12-02). v6's entire class inventory (§2) and vendor section (§6) described an `IHsm` with one typed method per operation (`translatePin`, `verifyPin`, `computeMac`/`verifyMac`, `encryptData`/`decryptData`, `generateKey`/`importKey`/`exportKey`/`calculateKeyCheckValue`, `generateRandom`). That interface was replaced — commit `603ea36`, landed after v6 was last updated and before anyone updated this doc to match — by a single generic `execute(HsmExecuteRequest)` over 17 named `HsmCommand`s; see §2a for why. This version rewrites §2 and §6 against the classes that actually exist today, gives every one a one-line purpose (the specific thing this update was asked to add), and folds in classes that were added since v6 with no architecture-doc entry at all: `HsmCommand`, `HsmExecuteRequest`, `HsmExecuteResult`, `HsmResult`, `HsmNotSubmittedReason`, `HsmHealthCheckResult`, `HsmKeyBindings`, `HsmKeyBindingEntry`, `HsmKeyBlockHeader`, `HsmExecutionGateway`, `HsmKeyBindingSigner`, `HsmHealthWatcher`. It also corrects gap status: **G12 (a dedicated HSM audit event) is done** — `HsmBinding.auditHsmCall` now wires to the real `AuditLogger.logEvent` sink, not just a hook point — and the payShield command codes/field layout are now grounded directly in the vendor's Core Host Commands manual (§6), not just the architecture-level Console Guide v6 had to make do with. Only **G10 (`close()`-on-hot-reload)** remains open.
**Audience:** runtime team, Tech Lead, anyone picking this work back up later.

---

## 1. Why a dedicated abstraction, not `$Secrets` or `$Connector`

The `sec` capability (#18 Security Management) needs to talk to payment HSMs (e.g. Thales payShield) for PIN translation/verification, MAC compute/verify, card-data decryption, and key lifecycle management. Two options were on the table before this one:

- **`$Connector`** — rejected: its automatic retry (up to 3× on timeout) and answer cache (`REPLAY`) both violate a hard payments rule — a command already sent to an HSM must never be resent or rerouted, and a PIN block must never be cached.
- **An adapted `$Secrets`** — technically possible but every single assumption of `ISecretProviderFactory`/`$Secrets` has to be bent or broken to fit: errors as data instead of exceptions, a key that travels in the call instead of being held by the provider, a per-call deadline with a genuine "uncertain" outcome, topology supplied by the caller instead of owned by the provider, `close()`-with-drain on hot-reload (a platform change, not just a provider one), and per-app (not per-tenant) access control. A near-zero fit against the existing contract is a strong signal this isn't a specialization of "secrets," it's a different domain.

Decision: give it its **own** SPI (`IHsm`), independent of `ISecretProviderFactory`, the same way PayOS already gives each structurally distinct domain (audit, analytics, event-sourcing, metrics) its own dedicated interface rather than forcing it through one generic, payload-routing facade.

## 2. What exists today

| Module | Package | Class | Purpose |
| --- | --- | --- | --- |
| `payos-foundation` | `ma.s2m.payos.hsm.api` | `IHsm` | The vendor-neutral contract itself: `execute` (one generic call for all 17 commands), `checkHealth` (liveness probe), `keyBlockHeader` (read a key block's clear header, no device call), `close()`. No vendor command code or wire format appears here. |
| `payos-foundation` | `ma.s2m.payos.hsm.api` | `IHsmFactory` | SPI factory discovered via `ServiceLoader`: `type()` names the provider (`"payshield"`), `create(parameters)` builds it from `hsm-service.configuration.parameters` — mirrors `ISecretProviderFactory` exactly. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmCommand` | Enum of the 17 commands `execute` accepts, named the way a caller writes them (`wireName()`, kebab-case, e.g. `"generate-key"`). An unrecognized name never throws — it resolves to `HsmNotSubmittedReason.UNMAPPED_COMMAND`. Adding a command here never changes `IHsm` itself. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmExecuteRequest` | One call to `execute`: the `HsmCommand`, an untyped `body` map of that command's own fields, the `HsmTarget`, a deadline, de-duplication identifiers (`requestRef`/`requestInstanceId`/`commandIndex`/`attempt`), and `HsmKeyBindings`. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmExecuteResult` | The answer to one `execute` call: whether it reached the device (`HsmSubmissionOutcome`), why not if it didn't (`HsmNotSubmittedReason`), the device's own business answer (`HsmResult`/`hsmErrorCode`), the response fields, and any signed key-binding `tags`. Static factories (`notSubmitted`, `invalidBody`, `uncertain`, `received`) keep every call site building a consistent shape. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmTarget` | Which logical HSM to contact: `hsmId` for correlation/inventory, `connectionReference` as an opaque lookup key into the implementation's own static connection config (never a host/port sent by the caller), `lmkContextId` to pick which LMK, plus optional connection/concurrency caps. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmSubmissionOutcome` | `NOT_SUBMITTED` / `RESPONSE_RECEIVED` / `UNCERTAIN` — whether a request reached the device at all, kept strictly separate from the device's own business answer. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmNotSubmittedReason` | Why a request never reached the device: `CONNECTION`, `CAPACITY`, `DEADLINE`, `DUPLICATE`, `BINDING_MISMATCH`, `UNMAPPED_COMMAND`, `INVALID_BODY`, `CLOSING`. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmResult` | The device's own business answer once a request actually reached it (`SUCCESS`, `MAC_INVALID`, `PIN_BLOCK_INVALID`, named values for the standard error codes 15/26/27/28/68, `UNKNOWN` otherwise) — never thrown, always data. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmHealthCheckResult` | The result of `IHsm#checkHealth` — a liveness probe, never a business operation: outcome, `HsmHealthState`, `hsmId`, duration. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmHealthState` | `HEALTHY` / `DEGRADED` / `UNREACHABLE` / `UNKNOWN`. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmKeyBindings` | The `verify`/`sign` lists of `HsmKeyBindingEntry` carried on `HsmExecuteRequest` — most commands need neither, so both default to empty, never `null` (`HsmKeyBindings.NONE`). |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmKeyBindingEntry` | One entry: ties a wrapped key's real bytes (`protectedValueDigest`) to the metadata it's supposed to carry (which key, what it's for, under which LMK), sealed with an HMAC `tag` only the runtime can compute/check — see `HsmKeyBindingSigner`. Carries no key material itself. |
| `payos-foundation` | `ma.s2m.payos.hsm.model` | `HsmKeyBlockHeader` | What `IHsm#keyBlockHeader` reads from a key block's clear header, in neutral terms: `keyType` (`BDK`/`ZPK`/`ZMK`...) and `algorithmFamily` (`TDES`/`DES`/`AES`/`HMAC`/`RSA`). No device call, no key material. |
| `payos-foundation` | `ma.s2m.payos.hsm.exception` | `HsmAccessDeniedException` | Thrown when an app not on the configured `allowedApps` list calls any `$Hsm` operation — gap **G11**: any app may call `$Secrets`, but only `sec` apps may call the HSM. |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `Hsms` | SPI loader/cache: resolves one `IHsm` from `hsm-service.configuration.type` via `ServiceLoader` on the `service-adapters-dir` classloader — same mechanics as `SecretProviders`/`QueueClients`/`AuditLoggers`. Unlike `SecretProviders`, there is **no default type**: an unconfigured `type` is a hard failure, never a silent software fallback. |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `HsmServiceInitializer` | Reads the `hsm-service` config block and, only when `enabled: true`, calls `Hsms.create(...)` and stores the result plus `allowedApps`/`bindingKeyVersion` on `PayOSConfig`. Wired into `BootServer` at both boot and `reloadConfiguration()`, fatal-on-misconfiguration like `SecretServiceInitializer`. |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `HsmExecutionGateway` | Everything about `execute` that must behave identically regardless of vendor, sitting between `HsmBinding` and the configured `IHsm`: deadline check, de-duplication (`requestRef`+`requestInstanceId`+`commandIndex`+`attempt`, 24h in-process cache), key-binding verify/sign (delegating the cryptography to `HsmKeyBindingSigner`), and a two-line SLF4J journal (intent, then outcome) that never logs `body`/`response`. |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `HsmKeyBindingSigner` | Computes/checks the HMAC-SHA256 `tag` on a key-binding entry, under a secret held only by the runtime (`hsm.binding-key.<version>`, read via `$Secrets`/`ISecretProvider`, never overwritten so old tags keep verifying). A tenant-less (platform-level) call resolves under the reserved pseudo-tenant `ISecretProvider.PLATFORM_SCOPE` — see [platform-scoped-secrets-v1-2026-12-16.md](platform-scoped-secrets-v1-2026-12-16.md). |
| `payos` (kernel) | `ma.s2m.payos.hsm` | `HsmHealthWatcher` | Backs `$Hsm.watch`/`$Hsm.status`: runs a background `checkHealth` for a tenant's watched targets on a configurable cycle (default 5s, minimum 1s) and answers `status` instantly from the last observation, without calling the device. State is kept per-JVM only — no cross-node sharing yet. |
| `payos` (kernel) | `ma.s2m.payos.scripting` | `HsmBinding` | `$Hsm` itself — see §5. |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldHsmFactory` | `IHsmFactory` for `type: "payshield"` — just builds a `PayShieldHsm` from the configured `parameters`. |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldHsm` | The `IHsm` implementation itself: resolves the target's connection/LMK from static config, encodes the request via `PayShieldMessageCodec`, borrows a connection from `PayShieldConnectionPool`, sends it once, and maps whatever comes back (or doesn't) onto `HsmExecuteResult` — never resending, never throwing for a business-level non-success answer. |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldConnectionPool` | One bounded pool of `PayShieldConnection`s per `connectionReference` (capped at `maxConnectionsPerHost`): a connection released keeps its slot for reuse, one discarded frees its slot for a fresh connect. Never retries a failed connect. |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldConnection` | One mutual-TLS, single-shot, single-request-at-a-time TCP connection to one endpoint. Framing is a 2-byte length prefix around whatever the codec produced; once the request is written, the connection never resends or retries internally. |
| `payos-hsm-payshield` (own repo) | `ma.s2m.payos.hsm.payshield` | `PayShieldMessageCodec` | Turns a neutral `HsmCommand`+`body` into the actual payShield 10K wire frame (and back), field by field per the vendor's Core Host Commands manual — see §6. The only class in the module that knows any real command code or wire byte layout. |

### 2a. Why a generic `execute`, not one method per operation

v1–v5 of this design gave `IHsm` one typed method per operation (`translatePin`, `verifyPin`, `computeMac`/`verifyMac`, `encryptData`/`decryptData`, `generateKey`/`importKey`/`exportKey`/`calculateKeyCheckValue`, `generateRandom`). That had a real cost once `sec` started asking for more payShield commands than the original set covered (key-block reprotection, terminal-key derivation, transport-key import, command-support discovery, ...): each new command meant a new interface method, which meant touching `IHsm`, every implementation of it, `HsmBinding`, and every caller — for a change that is otherwise purely "the vendor adapter learns one more wire command."

The redesign (commit `603ea36`) collapses this to a single `execute(HsmExecuteRequest)` carrying a `HsmCommand` enum value and an untyped `body` map. Adding command #18 is now a two-step, interface-untouched change: add the enum value to `HsmCommand`, teach `PayShieldMessageCodec` (or whichever vendor module) how to encode/decode it. `IHsm`, `HsmBinding`, `HsmExecutionGateway` and every other vendor's implementation never need to change. The trade-off, accepted deliberately: `body`/`response` are `Map<String,Object>` instead of a typed request/response class per command, so a malformed field is caught at the vendor boundary (`HsmNotSubmittedReason.INVALID_BODY` / `invalidField`) rather than at compile time. Full per-command payload shapes now live in the developer guide (§5 of [developer/hsm-execute-developer-guide-v4-2026-12-15.md](../developer/hsm-execute-developer-guide-v4-2026-12-15.md)), not in typed Java classes.

**Sensitive-data handling**, unchanged in spirit from v6 but mechanically different: since there is no longer a dedicated `KeyMaterial`/`PinBlock`/`SecretValue`-shaped wrapper per field to redact itself, the discipline moved up a level — `body` and `response` are never logged or audited anywhere in the kernel (`HsmExecutionGateway`'s journal, `HsmBinding.auditHsmCall`), only command name, outcome, error code and `hsmId`. Binary fields cross the boundary as hex strings, never `byte[]`, never Base64 (no wrapper type left to need that distinction).

## 3. SPI loading and boot wiring (done)

`IHsmFactory` (`String type()` + `IHsm create(Map<String,Object> parameters)`) mirrors `ISecretProviderFactory` exactly. `Hsms` (kernel) resolves one via `ServiceLoader` on `PayOSConfig.getServiceAdapterClassLoader()`, cached by type — same mechanics as `SecretProviders`/`QueueClients`/`AuditLoggers`, down to the log messages. One deliberate difference: `SecretProviders` falls back to `"filesystem"` when `type` is unset; `Hsms.create(...)` has no default and fails hard instead — a software fallback would be meaningless for a hardware security module.

`HsmServiceInitializer.initialize(PayOSConfig.settings)` reads the `hsm-service` block (`IConfigSpec.HsmService`), and — only when `enabled: true` — calls `Hsms.create(type, parameters)` and stores the result via `PayOSConfig.setHsm(...)`/`setHsmAllowedApps(...)`/`setHsmBindingKeyVersion(...)`. Wired into `BootServer` at both call sites `SecretServiceInitializer` already runs at (initial boot and `reloadConfiguration()`), with the same fatal-on-failure severity (`System.exit(1)` if explicitly enabled but misconfigured).

**Known gap, inherited, not fixed here**: hot-reload replaces `PayOSConfig.getHsm()`'s value without ever calling `IHsm.close()` on the one being replaced — the exact same pre-existing limitation `SecretServiceInitializer` has for `ISecretProvider` (G10). For a provider holding open TCP/TLS sockets this is more than cosmetic, but fixing it is a platform-wide change (closing the previous instance of *any* hot-reloaded service), not specific to HSM.

## 4. Configuration layout

A top-level block, `hsm-service`, parallel to `secret-service` — not nested inside it, since `IHsm` is independent:

```json
{
  "hsm-service": {
    "configuration": {
      "enabled": true,
      "type": "payshield",
      "allowedApps": ["sec-tenant-api", "sec-platform-api"],
      "bindingKeyVersion": "1",
      "parameters": {
        "...": "implementation-specific keys"
      }
    }
  }
}
```

- `enabled`, `type` — `type` selects the `IHsmFactory`, discovered via `service-adapters-dir`.
- `allowedApps` — generic access control (which app may call `$Hsm` at all) — see §5.
- `bindingKeyVersion` — which version of the `hsm.binding-key.<version>` secret `HsmKeyBindingSigner` signs new key bindings with; read fresh on every sign, never cached past config reload.
- `parameters` — everything specific to the chosen `type`. Deliberately excludes the list of physical HSM members/groups — those come from `sec` on each call via `HsmTarget`, not from static config.

The full key set (every `IConfigSpec.HsmService.Configuration` constant) and a worked `payshield` example are in [configuration/hsm-service-v1-2026-12-16.md](../configuration/hsm-service-v1-2026-12-16.md); this section only covers the shape, not every field.

## 5. The `$Hsm` binding (done)

`HsmBinding` now exposes seven operations, not one-per-command:

- **`execute(request)`** — the generic entry point for all 17 `HsmCommand`s. Parses the request into an `HsmExecuteRequest`, delegates to `HsmExecutionGateway.execute(...)` (which runs de-duplication/binding checks before ever touching the configured `IHsm`), audits the outcome, records metrics, and returns an `HsmExecuteResult` as a plain map.
- **`checkHealth(target)`** — direct liveness probe, bypassing `HsmExecutionGateway` (no dedup/binding concerns for a probe).
- **`bindingKeyVersion()`** — reports the version the next signed binding `tag` will carry, so a caller can check it at installation time without a device call.
- **`keyBlockHeader(protectedValue)`** — reads `keyType`/`algorithmFamily` from a key block's clear header, no device call.
- **`rebind(entry)`** — re-signs a binding entry under the *current* key version, after verifying its existing tag — used when `bindingKeyVersion` has moved on and old stored bindings need migrating forward.
- **`watch(targets, cycle)` / `status(target)`** — delegate to `HsmHealthWatcher`: start/replace a background health-check loop, and read its last result instantly.

Full request/response payload shapes, worked examples, and error handling for all seven are in [developer/hsm-execute-developer-guide-v4-2026-12-15.md](../developer/hsm-execute-developer-guide-v4-2026-12-15.md).

Enforces gap **G11** itself: `requireAllowedApp(...)` checks the calling app against `PayOSConfig.getHsmAllowedApps()` before any work, throwing `HsmAccessDeniedException` otherwise — injected unconditionally in `ApiResourceHandler`/`HookEngine.injectCommonBindings` (kernel) and `ScriptJob.invokeScript` (`payos-job-scheduler`'s TSS), exactly like `$Secrets`.

**Gap G12 — done.** `auditHsmCall` builds a real `AuditEvent` (`"HSM_OPERATION"`, with `tenantId`/`appId`/`command`/`submissionOutcome`/`notSubmittedReason`/`hsmResult`/`hsmErrorCode`/`hsmId`/`journalRef`, never `body`/`response`) and sends it through `AuditLogger.logEvent` — the same approved-sink discipline every other audited operation uses, not just a hook point waiting for one.

## 6. A real vendor implementation: `payos-hsm-payshield`

Five classes implement `IHsm` for the Thales payShield 10K, in their own repo, discovered via `service-adapters-dir` like any other `IHsmFactory` (`type: "payshield"`) — see §2 for what each does. It covers all 17 `HsmCommand`s over a mutual-TLS TCP connection, with a bounded per-target connection pool and a strictly single-shot send path (no retry anywhere in the connection layer, matching the never-resend-after-send-time invariant).

**Grounded directly in the vendor's Core Host Commands manual.** Unlike v6 (which only had the architecture-level Console Guide and flagged the byte-level field order as unverified), `PayShieldMessageCodec` is now built against the Thales payShield 10K **Core Host Commands** manual itself (PUGD0537-007 v1.4a) — the document v6 could only cite secondhand. Current request/response command-code pairs:

| `HsmCommand` | Request → Response code |
| --- | --- |
| `VERIFY_MAC` / `GENERATE_MAC` | `GW` → `GX` |
| `DECRYPT_DATA` | `M2` → `M3` |
| `TRANSLATE_PIN_DUKPT` | `G0` → `G1` |
| `TRANSLATE_PIN_ZPK` | `CC` → `CD` |
| `GENERATE_KEY` / `DERIVE_EXPORT_TERMINAL_KEY` | `A0` → `A1` |
| `IMPORT_KEY` | `A6` → `A7` |
| `IMPORT_TRANSPORT_KEY` | `BY` → `BZ` |
| `FORM_KEY` | `A4` → `A5` |
| `EXPORT_KEY` | `A8` → `A9` |
| `CALCULATE_KCV` / `CHECK_HEALTH_KEY` / `REGISTER_KCV` | `BU` → `BV` |
| `REPROTECT_KEY` | `BW` → `BX` |
| `DIAGNOSTICS` / `COMMAND_SUPPORT` | `NC` → `ND` |

(These supersede v6's guessed `M6`/`M8` for MAC and `N0`/`N4` for data encrypt/decrypt — both wrong guesses from the pre-manual v1–v4 era, already corrected once in v6 to `GW`/`GX`/`M0`/`M2` from the Console Guide, and now reconfirmed against the Core Host Commands manual as `GW`/`GX`/`M2`/`M3`.)

Both LMK schemes (Thales **Variant** and **Key Block**) are supported: `config.lmks` declares each device LMK's scheme and optional 2-digit identifier, keyed by the `lmkContextId` a target names; a key's scheme always travels with the key itself (the wire tag), never guessed from a connection-level default. `IHsm#keyBlockHeader` reads a key block's type/algorithm straight from its clear header without a device call.

Exact field-by-field request/response shapes for every command are in [developer/hsm-payshield-fields-v5-2026-12-15.md](../developer/hsm-payshield-fields-v5-2026-12-15.md) — this doc deliberately does not duplicate that level of detail, to avoid the same drift that made v6 go stale.

## 7. Not done yet

- `close()`-on-hot-reload (gap **G10** — see §3's "Known gap"). The only item carried forward unresolved from v6.
- Cross-node sharing of `HsmHealthWatcher` observations (`$Hsm.status`'s `nodes` field is always an empty list today — each runtime node only knows its own view).
- Whatever the Core Host Commands manual itself flags as vendor-side limitations for specific commands — tracked in the field-reference doc (§6), not duplicated here.

## Related

- [developer/hsm-execute-developer-guide-v4-2026-12-15.md](../developer/hsm-execute-developer-guide-v4-2026-12-15.md) — `$Hsm` usage guide: all seven operations, the 17 commands, worked examples, error handling.
- [developer/hsm-payshield-fields-v5-2026-12-15.md](../developer/hsm-payshield-fields-v5-2026-12-15.md) — exact field-by-field payShield wire shapes.
- [developer/hsm-sec-review-analysis-v3-2026-12-14.md](../developer/hsm-sec-review-analysis-v3-2026-12-14.md) — `sec` team's own review of the execute-based design.
- [configuration/hsm-service-v1-2026-12-16.md](../configuration/hsm-service-v1-2026-12-16.md) — `hsm-service` configuration reference.
- [platform-scoped-secrets-v1-2026-12-16.md](platform-scoped-secrets-v1-2026-12-16.md) — the reserved pseudo-tenant `HsmKeyBindingSigner` uses for platform-level (tenant-less) calls.
- `payos-hsm-payshield/README.md` (own repo, not under `payos-docs`) — the payShield provider's configuration reference, TLS setup, and the current verification status.
- Source gap analysis: `documents/security/2026-11-20-secrets-adapted-for-hsm (1).md` (outside `payos-docs` — the original `$Secrets`-adaptation proposal this design superseded).
