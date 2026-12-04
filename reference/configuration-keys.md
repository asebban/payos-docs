# Configuration keys index

A flat index of every PayOS configuration key, grouped by block. Defined as constants in
`ma.s2m.payos.config.IConfigSpec`. For explanations and examples, follow the link in each
block heading.

## Top level — [bootstrap-reference.md](../configuration/bootstrap-reference.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `runtimeBaseDir` | directory containing `payos.json` | Effective runtime base directory; computed by the loader, not normally authored in `payos.json`. |
| `configDir` | `.` | Directory merged into the configuration, resolved relative to `runtimeBaseDir` when not absolute. |
| `config-hot-reload-enabled` | `true` | Enable configuration hot-reload (watches config directories for changes). Also governs whether the connector framework's `ConnectorRuntimeReloader` may hot-swap a replacement connector JAR — see [connector-framework-parameters-v3-2026-08-11.md](../configuration/connector-framework-parameters-v3-2026-08-11.md) §4. |
| `service-adapters-dir` | — | Service-adapter (SPI) JAR directory — the legacy SPI-backend loader (database/queue/secret factories), not the business/payment connector framework. Formerly `connectors-dir`. See [distinguishing the two](../configuration/connector-framework-parameters-v3-2026-08-11.md#distinguishing-this-from-the-service-adapter-loader). |
| `extensions-dir` | — | Extension JAR directory. |
| `tcp-handlers-dir` | — | TCP plugin directory (also per-server). |
| `applications[]` | — | Registered applications (see below). |
| `applicationCatalog` | — | Optional app catalog (`local`/`git`, `baseUrl`/`path`). |
| `capabilityCatalog` | — | Optional capability catalog (`local`/`git`, `baseUrl`/`path`). |
| `productCatalog` | — | Optional product catalog (`local`/`git`, `baseUrl`/`path`). |
| `runtimeCompatibility.warnOnly` | `false` | `false` aborts boot on a `minRuntimeVersion`/`maxRuntimeVersion` mismatch; `true` only logs a warning. See [runtime compatibility checks](../developer/runtime-compatibility-checks-v1-2026-08-06.md). |

Internal/effective: `RUNTIME_CONFIG_FILE = payos.json`, `RUNTIME_BASE_DIRECTORY = runtimeBaseDir`, `CAPABILITIES_DIR = .capabilities`.

### `applications[]` entry

| Key | Default | Purpose |
| --- | --- | --- |
| `id` (required) | — | Unique id; first URI segment. |
| `name` | — | Display name. |
| `base.path` | `.apps/{id}` | Application directory, resolved relative to `configDir`. |
| `version` | — | Semantic version. |
| `minRuntimeVersion` / `maxRuntimeVersion` | — | Compatible payos-runtime version bounds (inclusive). See [runtime compatibility checks](../developer/runtime-compatibility-checks-v1-2026-08-06.md). |
| `category` | `application` | `application` / `capability`. |
| `extends` | — | Parent app/capability id(s). |
| `authorized-tenants` / `authorized.tenants` | — | Tenant allowlist. |
| `defaultUrl` | — | Post-login redirect. |
| `mapping-files` | — | Data-model mappings. |
| `security` | inherits global | Per-app security overrides. |
| `database-service` | inherits global | Per-app DB overrides. |
| `rules.path` | `rules` | Directory (relative to `base.path`) scanned for `*.drl` files. See [rule-engine-service-v1-2026-12-03.md](../configuration/rule-engine-service-v1-2026-12-03.md). |

## `servers[]` — [servers.md](../configuration/servers.md)

| Key | Purpose |
| --- | --- |
| `protocol` | `http`/`https`/`tcp`/`queue`. |
| `host` | Bind address. |
| `port` | Bind port. |
| `keystore` / `keystorePassword` / `keystoreType` / `keyAlias` / `keyPassword` | TLS (https). |
| `tcp-handlers-dir` | TCP plugin dir (tcp). |
| `type` | Queue connector type (queue). |
| `consumer-topic` | Consumer topic (queue; default `default-topic`). |
| `maxAttempts` | Transactional Outbox dispatcher's logging threshold (queue; default `10`) — never an abandon threshold. See [atomicity-db-audit-queue-v10-2026-10-20.md](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md). |
| `pollIntervalSeconds` | Transactional Outbox dispatcher's poll frequency in seconds (queue; default `10`). |

### `swaggerUI`

| Key | Default | Purpose |
| --- | --- | --- |
| `local-only` | `true` | Restrict Swagger UI to localhost. |
| `openapi-yaml` | — | OpenAPI document path. |

## `security` — [security-oidc.md](../configuration/security-oidc.md)

| Key | Purpose |
| --- | --- |
| `provider` | `nimbus` (default) / `pac4j` (legacy). |
| `oidcProviderBaseUrl` / `keycloakBaseUrl` | IdP base URL. |
| `realm` | IdP realm. |
| `discoveryUri` | OIDC discovery URL. |
| `clientId` / `clientSecret` | OIDC client. |
| `callBackUri` | Redirect URI. |
| `scope` | Requested scopes. |
| `preferredJwsAlgorithm` | Token signing alg. |
| `logoutUrl` / `postLogoutRedirectUri` | Logout. |
| `sessionTtlSeconds` / `sessionMaxEntries` / `sessionCookieSecure` | Sessions. |
| `sessionStoreType` | Session backend: `memory` (default) or `redis` (requires `session-service-redis` on the classpath). |
| `sessionStoreRedis.host` / `port` / `password` / `database` / `tls` / `keyPrefix` | Redis connection, used only when `sessionStoreType` is `redis` — see [`oidc-configuration-guide.md` §10](../configuration/oidc-configuration-guide.md#10-session-configuration). |
| `allowedOrigins` | CORS origins. |

## `multitenancy` — [multi-tenancy.md](../configuration/multi-tenancy.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `requireTenantId` | `true` | Reject requests with no tenant. |
| `default-database-schema` | — | Default schema. |
| `default-isolation-mode` | — | Default isolation. |
| `default-tenant-quotas.requestsPerMinute` | — | Default rate limit. |
| `default-tenant-quotas.enabled` | — | Enforce default quotas. |
| `tenantSimulator.enabled` | `false` | Dev-only fixed tenant. |
| `tenantSimulator.tenantId` | — | Simulated tenant id. |
| `tenants[]` | — | Per-tenant overrides (see below). |

### `tenants[]` entry

| Key | Default | Purpose |
| --- | --- | --- |
| `id` (required) | — | Unique tenant identifier. |
| `database-schema` / `schema` | inherits `default-database-schema` | Database schema for this tenant. |
| `isolation-mode` / `isolationMode` | inherits `default-isolation-mode` | Isolation mode. |
| `tcp.handlers.dir` | — | Per-tenant TCP plugin directory. |
| `quotas.requestsPerMinute` | inherits default | Requests per minute limit. |
| `quotas.enabled` | inherits default | Enforce quota. |
| `security` | inherits global | Per-tenant OIDC overrides (all keys from global `security`). |
| `database-service` | inherits global | Per-tenant DB config (all keys from global `database-service`). |

## `database-service` — [database-service.md](../configuration/database-service.md)

| Key | Purpose |
| --- | --- |
| `dialect` | Hibernate dialect. |
| `driver_class` | JDBC driver. |
| `url` | JDBC URL. |
| `username` / `password` | Credentials. |
| `schema` | Default schema. |
| `max-pool-size` / `minimum-idle` | Pool sizing. |
| `ddl-auto` | Schema management. |
| `retired-session-factory-close-delay-seconds` | Graceful retire delay on reload. |

## `queue-service` — [queue-service.md](../configuration/queue-service.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `name` | — | Logical name. |
| `type` | — | Connector type (e.g. `nats`). |
| `host` | `localhost` | Broker host. |
| `port` | `4222` | Broker port. |
| `publisher-topic` | — | Default publish topic. |
| `consumer-topic` | `default-topic` | Topic consumed by the queue transport. |

## `notification-service` — [notification-service.md](../configuration/notification-service.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `type` | connector-derived (`nats`) | Connector type; selects the `IQueueClientFactory` used by the notification connector's own connection. |
| `host` | `localhost` | Notification broker host. |
| `port` | `4222` | Notification broker port. |
| `topic` | `payos.notifications` | Topic used for the connector's own connection. |

Independent of `queue-service` — the notification connector owns its own broker connection
rather than reusing `$Queue`'s client.

## `secret-service` — [secret-service.md](../configuration/secret-service.md)

Keys below live under `secret-service.configuration.*`.

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | — | Enable `$Secrets`. |
| `type` | — | `filesystem` / `vault`. |
| **filesystem** `root` | `secrets` | Storage root. |
| **filesystem** `keyfile` | — | Master key file (or `PAYOS_SECRET_MASTER_KEY`). |
| **vault** `address` | — | Vault server. |
| **vault** `token` | — | Static token. |
| **vault** `role-id` / `secret-id` | — | AppRole (precedence over token). |
| **vault** `approle-mount` | `approle` | AppRole mount. |
| **vault** `kv-mount` | `secret` | KV v2 mount. |
| **vault** `namespace` | — | Vault namespace. |
| **vault** `tls-skip-verify` | `false` | Skip TLS verify. |
| **vault** `timeout` | `10` | HTTP timeout (s). |

## `editor-secret-service` — [editor-secret-service.md](../configuration/editor-secret-service.md)

Keys below live under `editor-secret-service.configuration.*` — same shape as `secret-service.configuration.*` above (filesystem/vault keys included), just a separate top-level block backing the bundle-wide `encryptionKey` (`CryptoService`/`IEditorProvider`) instead of `$Secrets`.

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | — | Enable the editor secret provider. |
| `type` | `vault` | `filesystem` / `vault`. Defaults to `vault`, unlike `secret-service` (defaults to `filesystem`). |

Can alternatively be provisioned entirely from environment variables — required if `payos.json` itself is encrypted, since nothing can read a JSON block inside a file that needs that same block to be decrypted first. See the dedicated env-var table below.

### `editor-secret-service` / `CryptoService` env vars (bypass `${...}` substitution entirely)

These are **not** `${VAR}` placeholders resolved by `EnvVarResolver` (see [env-var-resolution.md](../configuration/env-var-resolution.md)) — `EditorEncryptionKeyInitializer`/`CryptoService` read them directly via `System.getenv(...)`, before `payos.json` is even opened, which is exactly what lets `payos.json` be encrypted in its entirety.

| Env var | Equivalent JSON key | Default if unset |
| --- | --- | --- |
| `PAYOS_EDITOR_SECRET_TYPE` | `editor-secret-service.configuration.type` | falls back to reading `editor-secret-service` from `payos.json` |
| `PAYOS_EDITOR_SECRET_ENABLED` | `editor-secret-service.configuration.enabled` | falls back to reading `editor-secret-service` from `payos.json` |
| `PAYOS_EDITOR_SECRET_CFG_<NAME>` | `editor-secret-service.configuration.<name>` (`<NAME>` uppercased, `-` → `_`, e.g. `KV_MOUNT` → `kv-mount`) | falls back to reading `editor-secret-service` from `payos.json` |
| `PAYOS_CRYPTO_REMASK_INTERVAL_SECONDS` | — (no JSON equivalent; a `CryptoService` in-memory hardening tunable, not a secret-provider setting) | `300` (5 minutes) if unset, blank, non-numeric, or non-positive |

If any `PAYOS_EDITOR_SECRET_*` variable is set, resolution happens from the environment alone — the `editor-secret-service` block in `payos.json` (if present) is never read; mixing sources is not supported. See [editor-secret-service.md](../configuration/editor-secret-service.md#configuring-via-environment-variables-instead-required-if-payosjson-is-fully-encrypted) and [architecture/tenant-bundle-encryption-key-lifecycle](../architecture/tenant-bundle-encryption-key-lifecycle-v11-2026-09-13.md) for the full mechanism.

## `webhooks` / `http-webhook-service` — [webhook-service.md](../configuration/webhook-service.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `webhooks.dispatcher` | `http` | Dispatcher type. |
| `http-webhook-service.enabled` | `true` | Enable HTTP dispatcher. |
| `http-webhook-service.connectTimeoutMs` | `5000` | Connect timeout. |
| `http-webhook-service.requestTimeoutMs` | `10000` | Request timeout. |

Per-app subscription fields (`webhooks.json` at the application's root, not `config/webhooks.json`): `id`, `event`, `native`, `url`,
`secret`, `method`, `headers`, `disabled`, `filter.path`, `filter.method`,
`filter.statusCodes`.

## `i18n` — [i18n.md](../configuration/i18n.md)

| Key | Purpose |
| --- | --- |
| `headerName` | Locale header. |
| `defaultLocale` | Default locale. |
| `fallbackLocale` | Fallback locale. |
| `supportedLocales` | Allowed locales. |

## `idempotency` — [idempotency.md](../configuration/idempotency.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `true` | Enable the idempotency service. |
| `ttlSeconds` | `86400` | Cached-response TTL (s). |
| `headerName` | `X-Idempotency-Key` | Request header carrying the idempotency key. |
| `failOnAbsenceOfIdempotencyKey` | `true` | Reject requests with a missing/blank key (`400`) when `true`; proceed without an idempotency check when `false`. |

Each key also resolves from a system property (`payos.idempotency.<key>`) and environment
variable (`PAYOS_IDEMPOTENCY_<KEY>`) if not set in `bootstrap.json` — see
[idempotency.md](../configuration/idempotency.md#resolution-order).

## `audit-trail` — [audit-trail.md](../configuration/audit-trail.md)

Entirely optional — absent means a best-effort zero-config default (`buffered-store` + `filesystem`) activates automatically. No system property / environment variable fallback for any key below.

| Key | Default | Purpose |
| --- | --- | --- |
| `implementation.category` | `buffered-store` (zero-config only) | `IAuditLogger` provider `type()` to resolve — `buffered-store` or `database`, coexisting, neither replaces the other. |
| `implementation.parameters.buffer.initial-capacity` | `10000` | `buffered-store` only. Starting buffer size. |
| `implementation.parameters.buffer.max-capacity` | value of `initial-capacity` | `buffered-store` only. Upper bound the buffer may grow to. |
| `implementation.parameters.buffer.growth-percentage` | `0` | `buffered-store` only. Growth step size (%), capped at `max-capacity`. |
| `implementation.parameters.buffer.growth-enabled` | `false` | `buffered-store` only. Allow bounded growth before falling back to synchronous overflow persistence. |
| `implementation.parameters.disabled-event-types` | `[]` | `database` category only. System event types to suppress entirely — never `$Audit`'s own writes. |
| `implementation.parameters.retention-days` | `90` | `database` category only. Purge delay for already-exported `payos_audit_event` rows. |
| `implementation.parameters.poll-interval-seconds` | `10` | `database` category only. How often the background writer exports/purges. |
| `store.backend` | `filesystem` (zero-config only) | `IAuditTrailStore` provider `type()` to resolve; may be left unset to run without a store. |
| `store.filesystem.root` | current working directory (WARN logged) | Base directory for `tenant=<id>/date=YYYY-MM-DD/` partitions. |
| `store.filesystem.partitioning` | `tenant-plus-day` | Only value supported. |
| `store.integrity.mechanism` | `hash-chain` | Only value supported. |
| `store.integrity.chain-scope` | `partition-local` | Only value supported. |
| `business-keys.approved` | `[]` (deny-by-default) | Allowlist of `AuditEvent.businessKeys` names eligible for indexing. |

## `cache-service` — [cache-service.md](../configuration/cache-service.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `false` | Enable the distributed cache service. Absent or `false` means `PayOSConfig.getCacheStore()` stays `null` — no automatic memory fallback. |
| `storeType` | `memory` | Store backend: `memory` (module `cache-service-memory`) or `redis` (module `cache-service-redis`). |
| `storeRedis.host` | `localhost` | Redis host (read only when `storeType` is `redis`). |
| `storeRedis.port` | `6379` | Redis port. |
| `storeRedis.password` | — | Redis auth password (optional). |
| `storeRedis.database` | `0` | Redis logical database index. |
| `storeRedis.tls` | `false` | Enable TLS for the Redis connection. |
| `storeRedis.keyPrefix` | `payos:cache:` | Key prefix for cached entries. |

No system property / environment variable fallback for this block — see
[cache-service.md](../configuration/cache-service.md#resolution-order).

## `sliding-window-service` — [sliding-window-service.md](../configuration/sliding-window-service.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `false` | Enable the sliding window counter service. Absent or `false` means `PayOSConfig.getSlidingWindowCounter()` stays `null` — no automatic memory fallback. |
| `storeType` | `memory` | Store backend: `memory` (module `sliding-window-counter-memory`) or `redis` (module `sliding-window-counter-redis`). |
| `storeRedis.host` | `localhost` | Redis host (read only when `storeType` is `redis`). |
| `storeRedis.port` | `6379` | Redis port. |
| `storeRedis.password` | — | Redis auth password (optional). |
| `storeRedis.database` | `0` | Redis logical database index. |
| `storeRedis.tls` | `false` | Enable TLS for the Redis connection. |
| `storeRedis.keyPrefix` | `payos:slidingwindow:` | Key prefix for sliding-window sorted sets. |

No system property / environment variable fallback for this block — see
[sliding-window-service.md](../configuration/sliding-window-service.md#resolution-order).

## Plugin discovery env vars / system props — [extensions-connectors.md](../configuration/extensions-connectors.md)

| Bootstrap key | Env var |
| --- | --- |
| `service-adapters-dir` | `PAYOS_SERVICE_ADAPTERS_DIR` |
| `extensions-dir` | `PAYOS_EXTENSIONS_DIR` |
| `tcp-handlers-dir` | `TCP_HANDLERS_DIR` |
| (filesystem secrets master key) | `PAYOS_SECRET_MASTER_KEY` |

Resolution order for each: system property → env var → bootstrap/server key.

## Connector framework — [connector-framework-parameters-v3-2026-08-11.md](../configuration/connector-framework-parameters-v3-2026-08-11.md)

`connectors.json`'s structural keys are `IConfigSpec.ConnectorFramework` constants (used by `ConnectorConfigurationLoader`), so — unlike the rest of this section — they belong in the tables above too; repeated here for discoverability next to the descriptor keys. `META-INF/connector.properties` keys are still not `IConfigSpec` constants — they're parsed by `ConnectorDescriptorParser` in the standalone `connector-sdk` module, not the kernel.

| Surface | Keys |
| --- | --- |
| `META-INF/connector.properties` (descriptor, not `IConfigSpec`) | `connector.type`, `connector.name`, `connector.api.version`, `connector.required.params`, `connector.requires.idempotency` |
| `connectors.json` (config, `IConfigSpec.ConnectorFramework`) | `connectors[].type`, `connectors[].name`, `connectors[].jar`, `connectors[].parameters` |

Wired into `BootServer` since 2026-07-27 (`ConnectorFrameworkInitializer`). Do not confuse with the
`service-adapters-dir` legacy SPI loader above (formerly `service-adapters-dir`) — see the linked doc's
"Distinguishing this from the service-adapter loader" section.

## `rule-engine` — [rule-engine-service-v1-2026-12-03.md](../configuration/rule-engine-service-v1-2026-12-03.md)

| Key | Default | Purpose |
| --- | --- | --- |
| `configuration.type` | — | `IRuleEngineFactory#type()` to use (e.g. `drools`), case-insensitive. Optional when exactly one factory is registered. |

See also `applications[]`'s `rules.path` key, above.

## `task-scheduler` (Task Scheduling System) — [task-scheduling-system-v14-2026-12-03.md](../configuration/task-scheduling-system-v14-2026-12-03.md)

Defined in `ma.s2m.payos.scheduler.config.IJobConfigSpec` (`payos-job-scheduler`), not in `IConfigSpec`. In embedded mode these fields are read from the `task-scheduler` block of `payos.json`; in standalone mode the same fields are read from `tss-config.json` (blocks `database`, `scheduler`, `jobs`, `admin`), each overridable by the environment variable or system property shown.

| Key (embedded: `task-scheduler.` + key) | Standalone env var | Default | Purpose |
| --- | --- | --- | --- |
| `enabled` | — (embedded only) | `false` | Start TSS inside `payos-runtime`. |
| `database.dbUrl` | `TSS_DB_URL` | *(required)* | JDBC URL of TSS's own schema (`QRTZ_*`, `tss_job_execution`). |
| `database.dbUser` | `TSS_DB_USER` | — | Username. |
| `database.dbPassword` | `TSS_DB_PASSWORD` | — | Password. |
| `database.dbDriver` | `TSS_DB_DRIVER` | *(required)* | JDBC driver class. |
| `database.dbVendor` | `TSS_DB_VENDOR` | generic | `postgresql` or `oracle` (Quartz delegate). |
| `database.dbSchema` | `TSS_DB_SCHEMA` | — | Schema name. |
| `database.dbMaxPoolSize` | `TSS_DB_MAX_POOL_SIZE` | `5` | TSS connection pool size. |
| `scheduler.schedulerInstanceName` | `TSS_SCHEDULER_INSTANCE_NAME` | `TSS-Cluster` | Cluster name, identical on every node. |
| `scheduler.threadCount` | `TSS_THREAD_COUNT` | `5` | Quartz worker threads per node. |
| `scheduler.maxConcurrentExecutionsPerTenant` | `TSS_MAX_CONCURRENT_EXECUTIONS_PER_TENANT` | `0` (off) | Per-tenant concurrency quota, cluster-wide. |
| `scheduler.maxParallelWorkersPerJob` | `TSS_MAX_PARALLEL_WORKERS_PER_JOB` | `4` | `$Parallel.forEach` worker ceiling. |
| `scheduler.metricsHttpPort` | `TSS_METRICS_HTTP_PORT` | `0` (off) | Standalone only: Prometheus `/metrics` port. |
| `scheduler.hotReloadEnabled` | `TSS_HOT_RELOAD_ENABLED` | `true` | Apply `jobs/` edits without a restart. |
| `scheduler.eventTriggerRefreshSeconds` | `TSS_EVENT_TRIGGER_REFRESH_SECONDS` | `30` | How often each node re-reads and starts/stops event-driven triggers (`manual`/`queue`/`dependency`). |
| — (no `task-scheduler` block; env/property only in embedded mode too) | `TSS_QUEUE_TYPE` (standalone JSON: `queue.queueType`) | *(none — no queue client)* | TSS's own broker type for `queue` triggers (SPI `IQueueClientFactory#type()`), independent of the host's own queue connection. |
| — (same as above) | `TSS_QUEUE_HOST` (standalone JSON: `queue.queueHost`) | *(required once set)* | Broker host. |
| — (same as above) | `TSS_QUEUE_PORT` (standalone JSON: `queue.queuePort`) | `4222` | Broker port. |
| — (same as above) | `TSS_QUEUE_ADAPTERS_DIR` (standalone JSON: `queue.queueAdaptersDir`) | *(none — classpath only)* | Directory of extra `IQueueClientFactory` JARs to load alongside the classpath (standalone: relative to `--scheduler-base-dir`). |
| — (same as above) | `TSS_RULE_ENGINE_TYPE` (standalone JSON: `rules.ruleEngineType`) | *(none — `$Rules` disabled)* | TSS's own rule-engine type for `$Rules` in job scripts (SPI `IRuleEngineFactory#type()`), entirely independent of the kernel's own `rule-engine` block above. |
| — (same as above) | `TSS_RULE_ADAPTERS_DIR` (standalone JSON: `rules.ruleAdaptersDir`) | *(none — classpath only)* | Directory of extra `IRuleEngineFactory` JARs (standalone: relative to `--scheduler-base-dir`; embedded: the connector jar must be an actual `payos-runtime` classpath dependency, or this must point at a directory — dropping it into `service-adapters-dir` is not enough). |
| `jobs.rootDir` | `TSS_JOBS_ROOT_DIR` | `jobs` | Standalone only: jobs root (embedded: always `<bundle>/jobs`). Also the root `JobsHotReloader`/`TssRuleEngines` walk for `jobs/<tenantId>/rules/*.drl` + `jobs/platform-rules/*.drl`. |
| `jobs.payosConfigFile` | `TSS_PAYOS_CONFIG_FILE` | `payos.json` | Standalone only: PayOS configuration read for tenants and databases. |
| `admin.httpPort` | `TSS_ADMIN_HTTP_PORT` | `0` (off) | Admin endpoint port (`/tss/admin/...`). |
| `admin.platformRole` | `TSS_ADMIN_PLATFORM_ROLE` | `tss-platform-admin` | Role allowed every admin operation. |
| `admin.tenantRole` | `TSS_ADMIN_TENANT_ROLE` | `tss-tenant-admin` | Role allowed `list`/`trigger` on its own tenant. |

The standalone config file itself is located by `TSS_CONFIG_FILE` (default `tss-config.json`); a relative path resolves against the scheduler base directory (`--scheduler-base-dir`), an absolute one is used as is. Job declarations (`jobs/<tenantId>/jobs.json`, `custom-jobs.json`, `jobs/platform-jobs.json`, `jobs/template.json`) are a separate file format, described in the linked page.
