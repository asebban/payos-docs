# payShield 10K: how the 17 HSM commands are sent

**Created:** 2026-12-11
**Last updated:** 2026-12-15
**Version:** v5 — supersedes v4 (2026-12-14). v5 applies sec's test of runtime 2.11.0 on the client's payShield (2026-12-15): `BU` with a key block sends the reserved 3-digit key type `;FFF` (the HSM answered `28` without it), a refused body field is answered `INVALID_BODY` with its name in `invalidField`, an idle connection closed by the HSM is replaced before sending, a frame that cannot be written is `NOT_SUBMITTED` / `CONNECTION`, and error codes `15`, `26`, `27`, `28`, `68` get a named `hsmResult`. v4 — supersedes v3 (2026-12-13). v4 applied sec's review of the developer guide v2 (2026-12-14, see [the analysis](hsm-sec-review-analysis-v3-2026-12-14.md)): a 17th command `import-transport-key` (`BY`), a BDK-2 under both LMK schemes, TR-31 (`R`) export by default, 16-hex MACs over caller-prepared data, exportability `N` on import, `BW` without `;0S0` for a key block, unknown body fields refused, `PIN_BLOCK_INVALID`, and an optional plain-TCP connection for a test HSM. v3 introduced the `lmks` table selected by `target.lmkContextId` and the `%` LMK Identifier.
**Status:** implemented in `payos-hsm-payshield` (`PayShieldMessageCodec`, `PayShieldHsm`). Covered by unit tests built from the Core Host Commands manual (PUGD0537-007 v1.4a), from the frames the client's test HSM accepted and from sec's review; checked end to end against the bundled simulator. No key command has been sent to a real payShield under a Key Block LMK yet.

This page tells a developer what `$Hsm.execute` sends to a Thales payShield 10K for each of the 17 commands, which neutral body fields it reads, and what it returns. The body and response fields are those of `hsm-functions-for-sec.md` as amended by sec's review; this page adds only the payShield side. The French developer guide is [hsm-execute-developer-guide-v3-2026-12-14.md](hsm-execute-developer-guide-v3-2026-12-14.md).

## Wire rules

A frame is the message header, the 2-character command code, then the fields in the manual's order and length. Codes and flags are plain ASCII (`609`, `05`, `FFF`). Binary values (PIN block, KSN, IV, MAC, `encryptedData`) are hex digits. Keys are sent exactly as received, scheme tag included. A length field is sent only where the manual defines one: the `Message Length` of `M2` (4 hex digits, counting hex digits) and the `Message Data Length` of `GW` (4 decimal digits, counting bytes). The `GW` message data is the only raw binary field.

## Connection

TLS 1.3 with a client certificate (`tls.clientCertificate`, `tls.clientKey`, `tls.trustStore`). `"tls": { "enabled": false }` opens plain TCP instead, for a test HSM without TLS on its host ports only: the service logs a warning at startup and on every new connection, and the certificate fields are then not required. Never in production. The simulator's `--plain` option listens in plain TCP to test this mode.

Connections are pooled per `connectionReference`. Before reusing an idle connection, the driver reads from it for at most 1 ms: a timeout means it is still open; end of stream, an error or unexpected bytes mean the HSM closed it, and a new connection is opened instead. Nothing has been written at that point, so this is not a resend. If writing the frame fails, the HSM never got a whole frame (its length prefix announces more bytes than arrived): the answer is `NOT_SUBMITTED` / `CONNECTION`. Only a frame written completely without an answer in time gives `UNCERTAIN`.

## Variant or Key Block LMK

A payShield 10K can hold up to 20 LMKs at once (Host Programmer's Manual, chapter 9), each one Variant or Key Block. The scheme of a key is the scheme of the LMK that encrypts it, so choosing Variant or Key Block for a new key means choosing its LMK. The driver gets that choice from `target.lmkContextId`, on every call, and looks it up in the configuration parameter `lmks`:

```json
"lmks": {
  "lmk-variant": { "scheme": "VARIANT", "id": "00" },
  "lmk-kb": { "scheme": "KEY_BLOCK", "id": "01" }
},
"defaultLmk": "lmk-variant"
```

| Parameter | Meaning |
|---|---|
| `lmks` | Required. One entry per LMK of the device, keyed by the `lmkContextId` sec sends. `scheme`: `VARIANT` or `KEY_BLOCK`. `id`: optional 2-digit payShield LMK Identifier (`00` to `19`) |
| `defaultLmk` | Optional. The entry used when the target has no `lmkContextId`. Without it, a single entry is the default; with several entries, every call must name its LMK |

What the driver does with the selected LMK:

- `generate-key` uses its scheme to choose the Variant or the key block format.
- Every key under the LMK in the body must have the matching tag: `S` under a Key Block LMK, any Variant tag (`Z`, `U`, `T`, `X`, `Y`, untagged hex) under a Variant LMK. A mismatch is answered `NOT_SUBMITTED` / `INVALID_BODY` (the field in `invalidField`), nothing is sent. Keys that are not under the LMK are not checked: `keyUnderZmk` of `import-key` and `import-transport-key`, and the input key of `reprotect-key`, which comes under the old LMK.
- `reprotect-key` needs a Key Block LMK: the target is the LMK the key moves to.
- When `id` is set, the frame carries the manual's optional `%` + LMK Identifier field: just before the `#` key block section in `A0`, `A4`, `A6`, `BY` and `BW` (before `!` in a `BW` with no `#` section), at the end of the frame in the other commands. Without `id`, nothing is sent and the HSM uses its own default LMK.
- An `lmkContextId` absent from `lmks`, or no `lmkContextId` and no default, is answered `NOT_SUBMITTED` / `UNMAPPED_COMMAND`.

The former `lmkScheme` parameter is rejected at startup with a message pointing to `lmks`. The client's test HSM has LMK `00` = Variant 3DES (the default LMK of host ports 1501 and 1502) and LMK `01` = Key Block AES, whose use awaits the HSM administrators' approval.

| Neutral `keyType` | Variant key type | Key block usage, mode of use |
|---|---|---|
| `BDK` | `609` (BDK-2) | `41` (BDK-2), `X` |
| `ZPK` | `001` | `P0`, `B` |
| `ZMK` | `000` | `K0`, `B` |

| Neutral `algorithm` | Variant key scheme | Key block algorithm |
|---|---|---|
| `TDES_2KEY` | `U` | `T2` |
| `TDES_DUKPT_2009` (BDK only) | `U` | `T2` |
| `TDES_3KEY` | `T` | `T3` |
| `AES_128`, `AES_192`, `AES_256` | refused (no AES key under a Variant LMK) | `A1`, `A2`, `A3` |

A BDK accepts only `TDES_DUKPT_2009` and `TDES_2KEY`, which give the same key; `TDES_DUKPT_2009` is refused for any other key type. There is no AES BDK: a DUKPT command (`GW`, `A0` mode `B`) refuses a key block BDK whose algorithm is AES.

| Neutral PIN format | payShield code |
|---|---|
| `ISO_0` | `01` |
| `ISO_1` | `05` |
| `ISO_3` | `47` |
| `ISO_4` | `48` |

A BDK is a BDK-2 under both LMK schemes (sec's TDES DUKPT 2009 preset; usage `41` = BDK-2, `B0` = BDK-1, manual p. 37). This choice drives three other fields: `G0` sends the `~` flag for a Variant BDK (a key block BDK-2 is recognised by its usage), `GW` uses MAC mode `A` (verify) and `D` (generate), and `A0` mode `B` sends DUKPT Master Key Type `2`.

## Commands

| `command` | payShield | What the driver adds to the neutral body |
|---|---|---|
| `verify-mac` | `GW` / `GX` | Mode `A`, method `1` (X9.19); KSN descriptor `A05` (20-hex KSN) or `000` (24-hex KSN); `mac` must be 16 hex; `data` sent as given (sec prepares 40 bytes: SHA-256 + ISO 9797-1 method 2) |
| `generate-mac` | `GW` / `GX` | Mode `D`, method `1`; same `data` rule; always a 16-hex MAC |
| `decrypt-data` | `M2` / `M3` | Mode `01` (CBC) when `iv` is given, else `00`; input and output in hex; key type `FFF` or `609`; KSN descriptor |
| `translate-pin-dukpt` | `G0` / `G1` | `~` flag for a Variant BDK; KSN descriptor; format codes; PAN field |
| `translate-pin-zpk` | `CC` / `CD` | Maximum PIN length `12`; format codes; PAN field |
| `generate-key` | `A0` mode `0` / `A1` | Variant: key type code and scheme (`A0 0 609 U`). Key block: `FFF`, `S`, then `#` usage, algorithm, mode of use, version `00`, exportability `E` |
| `import-key` | `A6` / `A7` | Variant: key type code, scheme. Key block: `FFF`, `S`, and for a non-key-block key `#` usage, mode of use, `00`, exportability `N`, `00`; for a TR-31 BDK `#4100` (Modified Key Usage `41`, no optional block); a ZMK is refused (use `import-transport-key`) |
| `import-transport-key` | `BY` / `BZ` | ZMK under the LMK, the received ZMK, `;0`, key scheme (`S`, or `U`/`T` under a Variant LMK), KCV type `1`; key block LMK and a `U`/`T` ZMK: `#K0B00N00`. `algorithm` must match the received form (`U` = `TDES_2KEY`, `T` = `TDES_3KEY`); any other form is refused, and so is a key block under a Variant LMK |
| `form-key` | `A4` / `A5` | Number of components; each component sent as a key; key block: `#0000` |
| `export-key` | `A8` / `A9` | Key block LMK: `FFF` and scheme `R` (TR-31, default) or `S` (`exportFormat: 'THALES'`). Variant LMK: needs the optional `keyType`, scheme `U` or `T`; `exportFormat` refused |
| `calculate-kcv`, `check-health-key`, `register-kcv` | `BU` / `BV` | `FF`, length flag (`F` for a key block), `;` and the 3-digit key type (the reserved `FFF` for a key block, p. 460; the Variant code from `keyType` for a Variant key), `;001` for a 6-digit KCV. `method` is checked but not sent (`BU` has no such field): `ZERO_BLOCK` for a TDES key, `CMAC` for an AES key |
| `reprotect-key` | `BW` / `BX` | `protectionType` must be `KEY_BLOCK`; a Variant key gets `;0S0` and the `#` section (exportability `E`); a key block (`S`, change of Key Block LMK) gets neither; always `!11` for a 6-digit KCV |
| `derive-export-terminal-key` | `A0` mode `B` / `A1` | Master key type `2`; `initialIdentification` sent as is (15 hex); no `;0` (ZMK is the default); IKEY type `302` (Variant) or ZMK scheme `R`/`S` then `#B1T2X00E00` (key block). The IKEY under the LMK in `A1` is read past and never returned |
| `diagnostics`, `command-support` | `NC` / `ND` | Nothing. `diagnostics` also returns `lmkCheckValue` and `firmwareNumber` |

The PAN field of `CC` and `G0`: the body has no PAN (sec sends `ISO_1` only for now). Without one, only `ISO_1` to `ISO_1` works, and the driver sends 12 zeros, which ISO format 1 does not use. An optional `pan` (full PAN) is accepted for the other formats: the 12 digits before the check digit, or the full PAN followed by `;` for `ISO_4`.

## Answers

`00` is the only `SUCCESS`. `verify-mac` `01` gives `MAC_INVALID`; `translate-pin-dukpt` and `translate-pin-zpk` `20` give `PIN_BLOCK_INVALID`; any other code gives `UNKNOWN` with the code in `hsmErrorCode`, including `01` (key parity) of `import-key` and `import-transport-key`. The response fields are decoded only on `00`, and `$Hsm` returns `response: null` for anything but `SUCCESS`.

`decrypt-data` returns `decryptedData` (hex) and `iv`: a Nexo `PlainCardData` followed by ISO 9797-1 method 2 padding, which sec's script unpads and reads (and turns into `PADDING_INVALID` when the padding is wrong).

## Invalid requests

A missing, wrong or unknown field is never thrown. The driver answers `NOT_SUBMITTED` before taking a connection, so nothing reaches the HSM. The reason is `INVALID_BODY` and `invalidField` gives the field's name, never its value: the field that breaks the rule, which is not always the one the caller changed (`ISO_0` without `pan` gives `pan`). The log line names the command, the field and the rule. `UNMAPPED_COMMAND` is kept for an unknown command name and an undeclared `lmkContextId`. The fields each command accepts are those of sec's contract plus the documented extensions `pan`, `ksnDescriptor`, `keyType` (`BU`, `A8`) and `exportFormat`. An answer the driver cannot read gives `RESPONSE_RECEIVED` with `UNKNOWN`.

## Error codes

Only `00` is `SUCCESS`. Command-specific codes: `01` of `verify-mac` is `MAC_INVALID`, `20` of `translate-pin-dukpt`/`translate-pin-zpk` is `PIN_BLOCK_INVALID`. Standard codes, the same for every command: `15` `INPUT_DATA_INVALID`, `26` `KEY_SCHEME_INVALID`, `27` `KEY_LENGTH_INCOMPATIBLE`, `28` `KEY_TYPE_INVALID`, `68` `COMMAND_DISABLED`. Any other code is `UNKNOWN`; the raw code is always in `hsmErrorCode`.

## Key block header

`$Hsm.keyBlockHeader(protectedValue)` reads the clear header of a Thales (`S`) or TR-31 (`R`) key block: Key Usage at bytes 5-6 and Algorithm at byte 7 after the tag. Usages `41`/`B0` give `BDK`, `P0` `ZPK`, `K0` `ZMK`, any other `null`; algorithms `T` `TDES`, `D` `DES`, `A` `AES`, `H` `HMAC`, `R` `RSA`. A Variant key throws.

## To check on a real device

- Under the Key Block LMK `01` of the client's test HSM, sec validated `NC`, `A0`, `GW` and `M2` on 2026-12-15, and found the missing `;FFF` of `BU` (fixed in v5, to test again). Still to test: `A6`, `BY`, `A4`, `A8` (TR-31 export), `A0` mode B (derive), `G0`, `CC`, `BW`, the `#` sections and exportability `N`/`E`.
- The `%` placements other than at the end of `BU` (p. 460).
- The `%` LMK Identifier on a device whose security setting makes it ignore the LMK identifier in key block headers. The driver does not compare a key block's header LMK identifier (bytes 14-15) with the configured `id`, because that setting makes a difference legitimate.
