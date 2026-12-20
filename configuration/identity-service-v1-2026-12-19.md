# `identity-service` configuration

**Created:** 2026-12-19
**Last updated:** 2026-12-19
**Version:** v1 — initial reference, written alongside the feature's first implementation. Revised same day, before anyone else consumed it: §3's per-tenant override originally required an explicit `realm` per tenant; it now defaults `realm` to the tenant id automatically via a generic `tenantId` hint (§3), since a Keycloak realm is effectively a tenant and requiring a one-line override per tenant for a fully predictable value was pure boilerplate.
**Audience:** anyone configuring or deploying an IAM provider (`$Iam`) in a bundle, single-tenant or multi-tenant.

---

## 1. The `identity-service` block

Defined as `IConfigSpec.IdentityService` in `payos-foundation`, read from `payos.json`'s merged configuration. A top-level block, parallel to `hsm-service`/`secret-service` — not nested inside either, since `IIdentityProvider` is its own independent SPI, used for IAM admin operations (user/role/group/organization management and login/logout), not the browser OIDC login flow `security.*` already configures:

```json
{
  "identity-service": {
    "configuration": {
      "enabled": true,
      "type": "keycloak",
      "parameters": {
        "baseUrl": "http://127.0.0.1:8080",
        "realm": "payos",
        "clientId": "payos-runtime",
        "clientSecret": "...",
        "timeoutSeconds": 10
      }
    }
  }
}
```

| Key | Default | Purpose |
| --- | --- | --- |
| `identity-service.configuration.enabled` | `false` | Whether `$Iam` is injected at all. Disabled by default — an app that never uses `$Iam` works identically whether or not this block is present. |
| `identity-service.configuration.type` | — | The `IIdentityProviderFactory#type()` to use, e.g. `"keycloak"`. Required once `enabled: true` — like `hsm-service`, there is **no default fallback**: an unset or unmatched `type` fails boot hard rather than silently picking one. |
| `identity-service.configuration.parameters` | — | Everything specific to the chosen `type`, passed as-is to `IIdentityProviderFactory.create(...)`. For `type: "keycloak"`, see §4. |

The whole block is optional, like `hsm-service` and `secret-service` — absent or `enabled: false`, `$Iam` is simply never injected and scripts see it as `undefined`.

**Access control reminder:** even when this block is enabled, `$Iam` is only ever injected for an API route whose `mappings.json` entry declares at least one entry under `"roles"` (any role — the specific role(s) required are enforced before the binding is ever constructed). A route with no `"roles"` key never gets `$Iam`, regardless of this block's configuration. See [architecture/iam-abstraction-design-v1-2026-12-19.md §6](../architecture/iam-abstraction-design-v1-2026-12-19.md#6-access-control) for the full reasoning, and [developer/iam-usage-v1-2026-12-19.md](../developer/iam-usage-v1-2026-12-19.md) for the developer-facing version of the same rule.

## 2. How the factory `type` is resolved

`IdentityProviders.create(type, parameters)` is a strict lookup, with no "exactly one factory registered" convenience fallback:

1. `type` must be set when `enabled: true` — there is no default.
2. The registered `IIdentityProviderFactory` whose `type()` matches is used. An unmatched value is treated as "no factory available."
3. Boot fails hard (`System.exit(1)`-equivalent, an `IllegalStateException` thrown during `BootServer` startup) if `enabled: true` but no matching factory is found — the same fatal-on-misconfiguration severity `HsmServiceInitializer`/`SecretServiceInitializer` already apply to their own blocks.

`IdentityServiceInitializer.initialize(PayOSConfig.settings)` runs this at both call sites `HsmServiceInitializer` already runs at: initial boot, and every config hot reload.

## 3. Per-tenant override, and the automatic `realm` default

Each entry under `multitenancy.tenants` may declare its own `identity-service` block, overriding the global one for that tenant only — the same mechanism `multitenancy.tenants.<tenantId>.security` already uses for per-tenant OIDC login settings (see [multi-tenancy.md §Per-tenant overrides](multi-tenancy.md#per-tenant-overrides)). This exists because a Keycloak **realm** is, in this platform's multitenancy model, effectively a **tenant**: a single platform-wide `$Iam` instance cannot serve tenants that each have their own realm, or an entirely different IAM backend.

In the common case — every tenant on the same Keycloak server, same admin client, realm name equal to the tenant id — **no override is needed at all**. The kernel (`IdentityServiceInitializer`) adds a generic, type-agnostic `tenantId` key to the parameters it resolves for every tenant, and the Keycloak provider defaults `realm` to that value whenever `realm` itself isn't explicitly set, anywhere in the cascade:

```json
{
  "identity-service": {
    "configuration": {
      "enabled": true,
      "type": "keycloak",
      "parameters": {
        "baseUrl": "http://127.0.0.1:8080",
        "clientId": "payos-runtime",
        "clientSecret": "..."
      }
    }
  }
}
```

No `realm` key above at all. A request for tenant `acme` resolves `$Iam` against Keycloak realm `acme`; a request for tenant `payos` resolves it against realm `payos` — with zero `multitenancy.json` changes per tenant.

An explicit `realm` — global or per-tenant — always wins over this default, for the cases where realm names don't match tenant ids, or a shared realm serves several tenants:

```json
{
  "multitenancy": {
    "tenants": {
      "acme": {
        "isolationMode": "shared-schema",
        "identity-service": {
          "realm": "acme-prod",
          "clientId": "acme-admin-client",
          "clientSecret": "${ACME_IAM_CLIENT_SECRET}"
        }
      }
    }
  }
}
```

Resolution cascade (mirrors `SecurityConfigFactory.resolveTenantSecurityConfig()`'s cascade for `security.*`, with one addition):

1. The global `identity-service.configuration.parameters` is the base.
2. `multitenancy.tenants.default.identity-service` is merged on top, key-by-key, if present — a tenant-wide default for every tenant that declares no override of its own.
3. `multitenancy.tenants.<tenantId>.identity-service` is merged on top of that, key-by-key, if present — the most specific override wins per key.
4. A `tenantId` key, set to the actual resolving tenant id, is added last — always, overwriting any same-named key that happened to appear in the merged config up to this point, so it can never be stale or attacker-influenced.

The override object's keys are the same implementation-specific keys the global `parameters` map uses (for `keycloak`: `baseUrl`, `realm`, `clientId`, `clientSecret`, `loginClientId`, `loginClientSecret`, `timeoutSeconds`) — only the keys you actually want to differ need to appear; everything else is inherited. One additional key, `type`, may also be overridden per tenant (e.g. one tenant on Keycloak, another on a different, future `IIdentityProviderFactory` implementation) — rare, but supported since the SPI is generic.

**Requires the global block to be `enabled: true`.** A tenant override cannot turn on identity-service support that isn't enabled globally — it can only redirect an already-enabled `$Iam` at a different backend, realm, or set of credentials. If the global block is absent or `enabled: false`, every tenant's `$Iam` is absent too, overrides or not.

**Resolution happens lazily, once per tenant — and there is no "share the global instance" shortcut.** Unlike `security.*`'s cheap per-request config merge, an `IIdentityProvider` is a constructed object (an HTTP client, cached admin token, etc.). Because the `tenantId` hint alone can change what a provider resolves to (via the `realm` default above) even with zero declared override, every distinct tenant id gets its own instance, built once on first use and cached — not just tenants with an explicit override. The truly shared, global instance (built from `identity-service.configuration.parameters` alone, with no `tenantId` hint) is used only for a genuinely tenant-less call (e.g. a platform-level hook with no tenant context) — never for an ordinary per-tenant request, even one whose effective config happens to equal the global default's. A config hot reload clears every cached per-tenant instance, forcing a fresh build against the then-current config on next use.

## 4. `type: "keycloak"` parameters (`iam-service-keycloak`)

The only shipped implementation today, `iam-service-keycloak`, is distributed as a standalone jar, deployed by dropping it into the bundle's `service-adapters-dir` — the same directory `payos-hsm-payshield`, `payos-rule-engine-drools`, `payos-database-audit-trail`, `queue-service-nats`, and `tenant-config-loader-database` already use:

```
<bundle>/
  connectors/
    iam-service-keycloak-2.12.0.jar
```

```json
{
    "service-adapters-dir": "./connectors"
}
```

No change to `payos-runtime` itself is needed — the factory is discovered through `ServiceLoader` over `PayOSConfig.getServiceAdapterClassLoader()`, exactly like every other SPI-backed connector.

| Key | Default | Purpose |
| --- | --- | --- |
| `baseUrl` | — | Keycloak server base URL, e.g. `http://127.0.0.1:8080`. Required. |
| `realm` | the resolving tenant id (§3), or required if there is none | The realm this provider manages, e.g. `payos`. Only required to be set explicitly when resolving with no tenant context at all (a platform-level/tenant-less call) — see §3 for the per-tenant default. |
| `clientId` | — | A confidential client's id, used for the admin client-credentials grant (Admin REST API calls). Required. Its service account needs the right `realm-management` client roles for whichever operations are used — see §5. |
| `clientSecret` | — | That client's secret. Required. |
| `loginClientId` | inherits `clientId` | The client id used for the end-user password grant (`$Iam.login(...)`), when different from the admin client — e.g. a public client with "Direct Access Grants" enabled, separate from the confidential admin client. |
| `loginClientSecret` | inherits `clientSecret` | That client's secret, if it has one (a public client typically doesn't). |
| `timeoutSeconds` | `10` | HTTP client connect/request timeout. |

## 5. Keycloak service-account permissions

`clientId`'s service account needs `realm-management` client roles granted (Admin Console → Clients → `<clientId>` → Service account roles → Assign role, filtered to `realm-management`) matching whichever `$Iam` operations are actually used:

| Operation group | Required role(s) |
| --- | --- |
| Read (list/get users, roles, groups, organizations) | `view-users`, `query-users` — often already present by default. |
| Write (create/update/delete users, roles, groups, organizations; reset password; role/group/organization membership) | `manage-users`, `manage-realm`. |

A read-only setup that never calls `$Iam.create*`/`update*`/`delete*`/`reset*`/`assign*`/`add*` works with only the read roles. Attempting a write operation without `manage-users`/`manage-realm` fails with `IamAccessDeniedException` (HTTP 403) — see [developer/iam-usage-v1-2026-12-19.md §Error handling](../developer/iam-usage-v1-2026-12-19.md#error-handling). For local development/testing only, the single aggregate role `realm-admin` grants everything at once — never use it in anything resembling production.

**`loginClientId`/`loginClientSecret`'s client also needs "Direct Access Grants Enabled"** (Admin Console → Clients → `<loginClientId>` → Settings → Capability config) for `$Iam.login(...)`'s password grant to succeed at all — without it, Keycloak rejects the grant type itself, independent of whether the username/password are correct.

## 6. Boot-hard vs. hot-reload

Like `hsm-service`, `identity-service` misconfiguration is fatal in **both** cases — initial boot and hot reload — the same severity `HsmServiceInitializer`/`SecretServiceInitializer` already apply.

**Known, inherited gap** (not specific to IAM): a hot reload that swaps in a new global `IIdentityProvider`, or clears a per-tenant override's cached instance, never calls `close()` on the instance(s) being replaced — the same pre-existing limitation `SecretServiceInitializer`/`HsmServiceInitializer` already have for their own providers.

## 7. Related

- [architecture/iam-abstraction-design-v1-2026-12-19.md](../architecture/iam-abstraction-design-v1-2026-12-19.md) — full design: why a dedicated SPI, every current class and its purpose, SPI loading/boot wiring, the `$Iam` binding, access control (including the role-gate and its one known boundary), per-tenant resolution, and the `iam-service-keycloak` implementation.
- [developer/iam-usage-v1-2026-12-19.md](../developer/iam-usage-v1-2026-12-19.md) — `$Iam` usage guide for script authors.
- [multi-tenancy.md](multi-tenancy.md) — the general `multitenancy.tenants.*` per-tenant override mechanism this block's own override reuses.
- [hsm-service-v1-2026-12-16.md](hsm-service-v1-2026-12-16.md) — the sibling pluggable-service configuration doc this one mirrors most closely.
