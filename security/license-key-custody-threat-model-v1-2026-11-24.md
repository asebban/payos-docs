# License Key Custody — Threat Model

**Created:** 2026-11-24
**Last updated:** 2026-11-24
**Version:** v1
**Audience:** external partner, for an independent review and recommendation

---

## 1. Purpose

PayOS intend to ship its Javascript source code encrypted to clients. A signed **license file** (`*.lic`) carries the AES key that decrypts the bundle, itself encrypted with the editor's (S2M's) RSA public key. This document describes the mechanism as implemented, then isolates unresolved problems: **where the editor's RSA key pair lives and how a client-side runtime authenticates to it** — the core question for review.

---

## 2. How a license is generated (editor side)

```mermaid
sequenceDiagram
    participant Op as Editor operator
    participant Gen as payos-license-generator
    participant V as Editor Vault (RSA key pair: editor-signing-key)

    Op->>Gen: client_id, entitlements, quotas, validity, machine_bindings
    Gen->>V: sign(document) with editor private key
    V-->>Gen: signature
    Gen->>V: encrypt(AES source key) with editor public key
    V-->>Gen: key_envelope.encrypted_key
    Gen-->>Op: client_2.lic (signed, key_envelope embedded)
```

The `.lic` file is self-contained JSON: `license_id`, `validity`, `entitlements`/`quotas`, `machine_bindings`, `key_envelope.encrypted_key` (AES key, RSA-encrypted), `signature` (RSA signature over the rest of the document).

---

## 3. How a license is validated (client runtime, every full restart)

```mermaid
sequenceDiagram
    participant Boot as PayOS BootServer
    participant FS as Bundle filesystem
    participant V as Editor Vault (RSA key pair)
    participant Crypto as CryptoService (in-process)

    Boot->>FS: locate *.lic (fixed convention, before payos.json)
    rect rgb(255, 204, 204)
    Boot->>V: authenticate (token / AppRole)
    end
    Boot->>V: verify(signature) with editor public key
    V-->>Boot: OK / FAIL
    rect rgb(255, 204, 204)
    Boot->>V: decrypt(key_envelope.encrypted_key) with editor private key
    end
    V-->>Boot: AES source key (plaintext, in transit)
    Boot->>Crypto: setKey(AES source key)
    Crypto->>FS: decrypt payos.json / bundle with AES key
```

Key point: **this sequence runs on the client's own machine.** The runtime process performing step 3-5 is the client's process, on the client's hardware. The problematic parts are hilighted in red in the diagram: Where does the editor's RSA key pair live and how the runtime will authenticate to it.

---

## 4. Where does the editor's RSA key pair live? We see two options

```mermaid
flowchart LR
    subgraph OptA["Option A — Central Vault (editor-hosted)"]
        C1[Client runtime] -- "network call\n+ token/AppRole" --> VA[(S2M central Vault)]
    end
    subgraph OptB["Option B — Local Vault (client-hosted)"]
        C2[Client runtime] -- "local call\n+ token/AppRole" --> VB[(Vault replica\nat client site,\nholds editor key pair)]
    end
```

| | Option A — Central Vault | Option B — Local Vault |
| --- | --- | --- |
| Network dependency | Client site must reach S2M over the internet | None — works air-gapped |
| Editor key pair location | Stays at S2M | Copied to client infrastructure |
| Authentication needed | Yes — token/AppRole | Yes — token/AppRole |

---

## 5. Problem #1 — Option A requires outbound connectivity

Several clients run closed networks and will not open a path to an external Vault. **Option A is rejected outright for those deployments.**

---

## 6. Problem #2 — the authentication credential is the egg-and-chicken

To reach *either* Vault, the runtime needs a credential (`token` or `role-id`/`secret-id`). That credential **must be present on the client's machine**, because the client's machine is what performs the Vault call.

```mermaid
flowchart TD
    A[Credential delivered to client machine\nenv var / file / secret store] --> B[Client's own PayOS process\nreads it to call Vault]
    B --> C[Vault returns decrypted AES key\nto whoever presents the credential]
    C --> D{Who else can present\nthe same credential?}
    D -->|Client, root on the host| E[Client calls Vault directly\n— same decrypt operation,\noutside PayOS entirely]
    E --> F[Client now holds the AES key\noffline, forever]
```

Whatever protects the credential at rest (file permissions, Docker/K8s secrets, env var) only protects it from a **passive** reader. It does nothing against the **license holder itself**, who legitimately runs the process that must read that same credential to function. There is no delivery mechanism that gives the runtime the credential without also giving it to the client operating that runtime.

**This holds identically for Option A and Option B** — moving the Vault on-site removes the network problem but does not remove the authentication problem.

---

## 7. Problem #3 — Option B additionally exposes the editor's master key material

In Option B, the editor's RSA key pair itself is replicated onto client-controlled infrastructure. A client with root access to that host can target Vault's own storage/unseal material, not just one license's AES key:

```mermaid
flowchart LR
    Root[Client, root on local Vault host] --> Storage[Vault storage backend\n+ unseal keys, on client's disk]
    Storage --> Key[Editor's RSA private key\nextracted]
    Key --> All[Compromise is not scoped\nto this one client anymore]
```

Option A does not have this failure mode — the key pair itself never leaves S2M. Only the **result** of one decrypt/sign operation does.

---

## 8. Problem #4 — even a perfect credential leaks the key anyway

Independent of Vault entirely: step 5 of §3 puts the AES key, in the clear, inside the client's own process (`CryptoService`). A light obfuscation (`SplitKeyGuard`: XOR-split, periodic remask) shrinks the window a passive memory scan would catch it in, but does not stop a root user attaching a debugger or taking a core dump of a process they fully control.

**So even if §6 and §7 were both solved perfectly, root-on-host still recovers the plaintext key once the licensed process has booted successfully a single time.**

---

## 9. Summary — what is and isn't achieved today

| Goal | Achieved | Not achieved |
| --- | --- | --- |
| Reject a forged/expired/wrong-machine license | Yes (RSA signature, validity window, machine binding) | — |
| Enforce entitlements/quotas at install & runtime | Yes | — |
| Block a legitimate client's root user from exfiltrating the decrypted AES key once, for offline reuse | — | Not achieved by Option A, Option B, or in-process key handling |
| Revoke a client remotely | Only at the *next full restart* (via Vault policy/token revocation) | Cannot claw back a key already extracted |

---

## 10. Questions

1. **This is the most important question:** Is there an industry-standard pattern for delivering a decrypt credential to a host while denying that same host's root user the ability to replay the decrypt operation itself?
2. Given the runtime must hold the plaintext AES key in memory to function, is there a mitigation beyond `SplitKeyGuard`-style masking that materially raises the cost of key extraction?
3. Would it be more secure to not have a single editor's key, but one key pair per client?
---
