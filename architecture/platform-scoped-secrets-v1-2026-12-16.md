# Platform-scoped secrets: `$PlatformSecrets` and the reserved-tenant guard

**Created:** 2026-12-16
**Last updated:** 2026-12-16
**Version:** v1
**Audience:** runtime team, anyone touching `ISecretProvider`, `TenantPolicyService`, or `ApiResourceHandler`'s binding injection.

---

## 1. Why

`$DB`/`$PlatformDB` already give scripts two scopes for data access: a tenant-scoped database and a platform-wide one, for data that belongs to the runtime rather than to any single tenant (see [atomicity-db-audit-queue-v10-2026-10-20.md](./atomicity-db-audit-queue-v10-2026-10-20.md)). Secrets had no equivalent. Every method on `ISecretProvider` takes `tenantId` as its first argument, and both shipped providers (`FileSystemSecretProvider`, `VaultSecretProvider`) validate it as mandatory and non-blank — there was no way for a script to read or write a secret shared across every tenant.

The client asked for a `$PlatformSecrets` binding filling that gap, with one explicit difference from `$PlatformDB`: it must be available on **every** endpoint, not gated behind a per-endpoint declaration the way `$PlatformDB`'s write access is gated by `atomicityScope` in `mappings.json`.

## 2. Design: no new provider, no new binding class

`tenantId` on `ISecretProvider` is an opaque namespacing string, nothing more — `SecretPath` (filesystem) resolves it straight into a directory segment, and `VaultSecretProvider` resolves it straight into a KV v2 path segment. Neither provider attaches any semantic meaning to the value beyond "a string that partitions storage." That makes a platform-wide scope reachable without changing the interface, any provider, or `SecretsBinding` at all: just reserve one string value as a pseudo-tenant and route every platform-level call through it.

A precedent for exactly this already existed in this codebase, for a different need: [`HsmKeyBindingSigner.PLATFORM_SCOPE`](../../payos/src/main/java/ma/s2m/payos/hsm/HsmKeyBindingSigner.java) (`= "platform"`) scopes the signing secret for a platform-level (tenant-less) HSM key-binding call. This change promotes that reserved value onto the contract itself, [`ISecretProvider.PLATFORM_SCOPE`](../../payos-foundation/src/main/java/ma/s2m/payos/secret/api/ISecretProvider.java), and makes `HsmKeyBindingSigner.PLATFORM_SCOPE` reference it instead of carrying its own duplicate literal — one reserved value, one source of truth, used by two independent features.

`ApiResourceHandler` injects `$PlatformSecrets` by instantiating the existing `SecretsBinding` a second time, pointed at the reserved constant instead of the request's `currentTenantId`:

```java
ISecretProvider secretProvider = PayOSConfig.getSecretProvider();
if (secretProvider != null) {
    scriptingEngine.putMember("$Secrets", new SecretsBinding(secretProvider, currentTenantId));
    scriptingEngine.putMember("$PlatformSecrets", new SecretsBinding(secretProvider, ISecretProvider.PLATFORM_SCOPE));
}
```

Both bindings share the same `SecretsBinding` class and the same configured provider instance — only the tenant string passed to the constructor differs. `$PlatformSecrets` is injected unconditionally alongside `$Secrets`, with no `atomicityScope` check, so it is present on every endpoint whenever a secret provider is configured at all.

## 3. The collision risk this opens, and the guard that closes it

Because `tenantId` is just a string, nothing stops a real caller from resolving to `tenantId == "platform"` too — via the `X-Tenant-Id` header, a principal's own tenant claim, the tenant simulator, or a value already sitting in the MDC. If that were ever allowed through, that caller's own `$Secrets` would read and write the exact same storage namespace `$PlatformSecrets` uses — an ordinary tenant could pollute or read platform-wide secrets, or vice versa.

Relying on the existing `multitenancy.tenants` allow-list (`TenantPolicyService.validateKnownTenant`) is not enough on its own: that check returns early, with no validation at all, whenever `multitenancy.tenants` is unconfigured — so any string, including `"platform"`, would otherwise pass through untouched in that (common, default) deployment shape.

The fix is [`TenantPolicyService.rejectReservedTenantId(tenantId)`](../../payos/src/main/java/ma/s2m/payos/multitenancy/TenantPolicyService.java), called in both places a tenant id is resolved from caller input, immediately after resolution and before anything derived from it is accepted:

- `enforceAndOpenScope` — the strict path, used whenever a tenant can be required (authenticated requests, or any transport without interactive login).
- `openPreAuthTenantScope` — the lenient, unauthenticated/pre-login path (e.g. a public endpoint with no declared `roles`, or a login/callback flow) — a request reaching this path must be rejected too, since nothing downstream re-checks the tenant id it resolves.

```mermaid
flowchart TD
    A["Request arrives"] --> B["resolveTenantIdentity /\nresolveNoPrincipalTenantId"]
    B --> C["rejectReservedTenantId(tenantId)"]
    C -->|"tenantId == 'platform'\n(any case)"| D["TenantPolicyException\n403 Forbidden"]
    C -->|"otherwise"| E["validateKnownTenant\n(allow-list, if configured)"]
    E --> F["ApiResourceHandler\n$Secrets → currentTenantId\n$PlatformSecrets → ISecretProvider.PLATFORM_SCOPE"]
```

Two properties of the guard matter:

- It runs **regardless of whether `multitenancy.tenants` is configured** — it does not depend on, or substitute for, the allow-list check, and it runs before that check so even an operator mistake that declares `"platform"` as a real tenant in config cannot make it reachable.
- The match is **case-insensitive** (`ISecretProvider.PLATFORM_SCOPE.equalsIgnoreCase(tenantId)`) — the filesystem secret provider's per-tenant directory would otherwise collide under a different casing (`"Platform"`, `"PLATFORM"`) on a case-insensitive filesystem such as NTFS.

## 4. What's intentionally out of scope

- **Vault policy provisioning** — if the configured provider is `secret-service-vault`, the `"platform"` pseudo-tenant still needs its own explicit Vault policy/token scope, configured operationally. That is deployment configuration, not a code change, and nothing here automates it.
- **`ApiProxy`'s internal `$Api.*` recursive calls** — a nested call runs a fresh `ApiResourceHandler` on the same thread (see `ApiResourceHandler`'s own commentary on `isRequestScopeOwner`) and goes through the same binding-injection code, so it receives the same `$PlatformSecrets` the same way; nothing request-identity-specific needed special-casing.

## 5. Files touched

| File | Change |
| --- | --- |
| [`payos-foundation/.../secret/api/ISecretProvider.java`](../../payos-foundation/src/main/java/ma/s2m/payos/secret/api/ISecretProvider.java) | Added the `PLATFORM_SCOPE` constant (`"platform"`), documented as the reserved pseudo-tenant. |
| [`payos/.../hsm/HsmKeyBindingSigner.java`](../../payos/src/main/java/ma/s2m/payos/hsm/HsmKeyBindingSigner.java) | `PLATFORM_SCOPE` now references `ISecretProvider.PLATFORM_SCOPE` instead of its own literal. |
| [`payos/.../resources/api/ApiResourceHandler.java`](../../payos/src/main/java/ma/s2m/payos/resources/api/ApiResourceHandler.java) | Injects `$PlatformSecrets` unconditionally alongside `$Secrets`. |
| [`payos/.../multitenancy/TenantPolicyService.java`](../../payos/src/main/java/ma/s2m/payos/multitenancy/TenantPolicyService.java) | New `rejectReservedTenantId` guard, called from `enforceAndOpenScope` and `openPreAuthTenantScope`. |
| [`payos/.../multitenancy/TenantPolicyServiceTest.java`](../../payos/src/test/java/ma/s2m/payos/multitenancy/TenantPolicyServiceTest.java) | New tests for the guard (see below). |

No change to `ISecretProvider`'s method signatures, to `FileSystemSecretProvider`/`VaultSecretProvider`, or to `SecretsBinding` — all three already treated `tenantId` as an opaque string, which is exactly what made this a zero-new-class change.

## 6. Tests

Four new cases in `TenantPolicyServiceTest`:

- `enforceAndOpenScopeRejectsReservedPlatformTenantIdEvenWithoutAnyAllowList` — no `multitenancy.tenants` configured at all; the guard must still reject `"platform"`.
- `enforceAndOpenScopeRejectsReservedPlatformTenantIdRegardlessOfCase` — `"PLATFORM"` is rejected the same way.
- `enforceAndOpenScopeRejectsReservedPlatformTenantIdEvenIfDeclaredInAllowList` — `"platform"` declared as a real tenant in `multitenancy.tenants` is still rejected.
- `openPreAuthTenantScopeRejectsReservedPlatformTenantId` — the lenient, pre-auth path rejects it too.

Full `payos` module suite: 716 tests, 0 failures, 0 errors, after this change.

## Next

- [Multi-tenancy](multi-tenancy.md) — tenant identity, scopes, isolation, and quotas (the guard described here is enforced where that document's tenant resolution happens).
- [Secret Provider architecture](secret-provider-architecture.md) — `ISecretProvider`, `AbstractSecretProvider`, the two shipped connectors, and `$Secrets`'s existing per-tenant isolation guarantees, which this document extends with the platform scope.
