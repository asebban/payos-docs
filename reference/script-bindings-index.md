# Script bindings index

Quick reference for the `$` bindings injected into API scripts. Full explanations are in
[developer/scripting-bindings.md](../developer/scripting-bindings.md).

## Always available

| Binding | Type | Purpose |
| --- | --- | --- |
| `$Request` | `Request` | Body, headers, parameters, method, path, context data. |
| `$Response` | `Response` | Set status, headers, body. |
| `$Api` | `ApiProxy` | Call local or remote APIs (`get()`, `post()`, `put()`, `delete()`); `setTimeout(ms)`/`clearTimeout()` bound subsequent calls, overriding the fixed 30s remote timeout. |
| `$App` | `Application` | Current application (id, name, version, config). |
| `$Principal` / `$User` | Map | Authenticated principal: `id`, `email`, `name`, `preferred_username`, `roles`. |
| `$Tenant` | String | Resolved tenant id. |
| `$Library` | loader | Load shared JS from `lib/`. |
| `$Logger` | SLF4J logger | Plain log line, message + level only. |
| `$Errors` | `ErrorsProxy` | Typed business errors (`badRequest`, `notFound`, `conflict`, ...). |
| `$Types` | `TypesBinding` | Factories for a fixed set of JDK types (`UUID`, `Date`, `List`/`ArrayList`, `LinkedHashMap`, `Long`, `Instant`, `Calendar`/`GregorianCalendar`, `SecureRandom`, `Timestamp`) — the replacement for `Java.type()`, now fully blocked. |
| `$Analytics` | `AnalyticsBinding` (wraps the `AnalyticsRecorder` static facade; `logEvent`; best-effort — errors logged, never thrown) | [scripting-bindings.md](../developer/scripting-bindings.md), [event-category-payload-contracts-v8-2026-09-14.md](../developer/event-category-payload-contracts-v8-2026-09-14.md) |
| `$Metrics` | `MetricsBinding` (wraps `MetricsRecorder`; `record`; best-effort) | [scripting-bindings.md](../developer/scripting-bindings.md), [event-category-payload-contracts-v8-2026-09-14.md](../developer/event-category-payload-contracts-v8-2026-09-14.md) |
| `$Integration` | `IntegrationEventBinding` (wraps `IntegrationEventPublisher`; `publish`; best-effort) | [scripting-bindings.md](../developer/scripting-bindings.md), [event-category-payload-contracts-v8-2026-09-14.md](../developer/event-category-payload-contracts-v8-2026-09-14.md) |
| `$EventStore` | `EventStoreBinding` (wraps `EventStore`; `append`/`replay`; **propagates errors**, does not swallow them — unlike the other three) | [scripting-bindings.md](../developer/scripting-bindings.md), [event-category-payload-contracts-v8-2026-09-14.md](../developer/event-category-payload-contracts-v8-2026-09-14.md) |
| `$Audit` | `AuditBinding` (builds a generic `AuditEvent`, sets an ambient `AtomicWriteContext` session, calls the kernel's existing `AuditLogger.logEvent(AuditEvent)` unconditionally — knows no table/entity/column name itself, and `IAuditLogger` carries no reference to a database concept either; **only** the free-form `logEvent(eventType, result, [operation, resourceType, resourceId,] [businessKeys,] extra)` — no typed lifecycle methods; **always succeeds** regardless of the active audit-trail category — atomicity is a bonus only the `"database"` category provides, never a requirement to use `$Audit` at all; **propagates errors** only when `atomicityScope` names a database that isn't configured) | [scripting-bindings.md](../developer/scripting-bindings.md), [atomicity-db-audit-queue-v10-2026-10-20.md](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md), [event-category-payload-contracts-v8-2026-09-14.md](../developer/event-category-payload-contracts-v8-2026-09-14.md) |
| `$Diagnostics` | `DiagnosticsBinding` (wraps `Diagnostics`; generic `logEvent(nature, stage, ...)`; best-effort) | [scripting-bindings.md](../developer/scripting-bindings.md), [event-category-payload-contracts-v8-2026-09-14.md](../developer/event-category-payload-contracts-v8-2026-09-14.md) |
| `$Topic` | `TopicBinding` (wraps the kernel singleton `TopicSubscriptionRegistry`; `subscribe`/`unsubscribe` only — dynamic topic-broadcast subscription from script code; throws `IllegalStateException` immediately if no `TopicServer` is configured in this process's `servers[]`) | [topic-broadcast-guide-v3-2026-12-01.md](../developer/topic-broadcast-guide-v3-2026-12-01.md), [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) |
| `$XmlValidator` | `XmlValidator` (stateless; `transform(xmlPath, xsltPath)` returns the XSLT output as text, `validate(xmlPath, xsdPath)` returns an `XmlValidationResult` with `isValid()`/`getErrors()` — every file path resolved per call, nothing to configure) | [scripting-bindings.md](../developer/scripting-bindings.md), [xml-validator-service.md](../configuration/xml-validator-service.md) |

## Available when the service is configured

| Binding | Service | Type | Doc |
| --- | --- | --- | --- |
| `$DB` | database-service | `DatabaseBinding` (full read/write); **absent entirely** when this endpoint's `atomicityScope` is `"platform"` | [data-access.md](../developer/data-access.md), [atomicity-db-audit-queue-v10-2026-10-20.md](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md) |
| `$PlatformDB` | platform-database-service | `ReadOnlyDatabaseBinding` by default; full `DatabaseBinding` (read/write) when this endpoint's `atomicityScope` is `"platform"` | [platform-database-usage.md](../developer/platform-database-usage.md), [atomicity-db-audit-queue-v10-2026-10-20.md](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md) |
| `$Queue` | queue-service | `QueueBinding` (exposes `publish(destination, message[, replyTo])` — `message` a plain `Map`/object or a `QueueMessage` — and `isConnected` only, no `subscribe`; every `publish` overload writes a Transactional Outbox row through the `atomicityScope`-selected session instead of calling the broker) | [queue-messaging.md](../developer/queue-messaging.md), [atomicity-db-audit-queue-v10-2026-10-20.md](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md) |
| `$Secrets` | secret-service | `SecretsBinding` (wraps `ISecretProvider`; exposes `get`/`list`/`tokenize`/`detokenize` only) | [secrets-usage.md](../developer/secrets-usage.md) |
| `$PlatformSecrets` | secret-service | Same `SecretsBinding` class as `$Secrets`, scoped to the reserved pseudo-tenant `ISecretProvider.PLATFORM_SCOPE` instead of the request's tenant; injected unconditionally alongside `$Secrets`, **not** gated by `atomicityScope` the way `$PlatformDB`'s write access is | [platform-scoped-secrets-v1-2026-12-16.md](../architecture/platform-scoped-secrets-v1-2026-12-16.md) |
| `$Cache` | cache-service | `CacheBinding` (wraps `ICacheStore`; exposes `put`/`get`/`remove`/`exists`/`increment`, auto-scoped by tenant) | [cache-usage.md](../developer/cache-usage.md), [cache-service.md](../configuration/cache-service.md) |
| `$SlidingWindow` | sliding-window-service | `SlidingWindowBinding` (wraps `ISlidingWindowCounter`; exposes `count` only — read-only, auto-scoped by tenant) | [sliding-window-usage.md](../developer/sliding-window-usage.md), [sliding-window-service.md](../configuration/sliding-window-service.md) |
| `$I18n` | i18n | i18n accessor | [internationalization.md](../developer/internationalization.md) |
| `$WebHooks` | webhooks | `WebhookHooksProxy` | [webhooks-and-hooks.md](../developer/webhooks-and-hooks.md) |
| `$Connector` | connector framework | `ConnectorBinding` (gated on `PayOSConfig.getConnectorRegistry()`; **wired into `BootServer` since 2026-07-27** via `ConnectorFrameworkInitializer` — absent only when no connectors are configured/found) | [scripting-bindings.md](../developer/scripting-bindings.md), [connector-framework-parameters-v5-2026-12-09.md](../configuration/connector-framework-parameters-v5-2026-12-09.md) |
| `$Notification` | notification-service | `NotificationBinding` (gated on `PayOSConfig.getNotificationServiceFactory()`) | [scripting-bindings.md](../developer/scripting-bindings.md), [notification-service.md](../configuration/notification-service.md) |
| `$Rules` | rule-engine | `RulesBinding` (wraps `IRuleEngine` via `RuleEngines.resolve(appId)`; exposes `evaluate(facts)` only; **pass-through no-op**, not an exception, when no rule engine is compiled for this app — unlike `$Topic`) | [rule-engine-usage-v1-2026-12-03.md](../developer/rule-engine-usage-v1-2026-12-03.md), [rule-engine-design-v1-2026-12-03.md](../architecture/rule-engine-design-v1-2026-12-03.md) |
| `$Hsm` | hsm-service | `HsmBinding` (gated on `PayOSConfig.getHsm()`; restricted to the `sec` capability's HSM needs — a single generic `execute(request)` over 17 named `HsmCommand`s, plus `checkHealth`, `bindingKeyVersion()`, `keyBlockHeader(...)`, `rebind(entry)`, `watch(targets, cycle)`/`status(target)`; `requireAllowedApp(...)` checks the calling app against `PayOSConfig.getHsmAllowedApps()` before any work, throwing `HsmAccessDeniedException` otherwise; **wired into `ApiResourceHandler` and `HookEngine` since 2026-12-09**) | [hsm-execute-developer-guide-v4-2026-12-15.md](../developer/hsm-execute-developer-guide-v4-2026-12-15.md), [hsm-abstraction-design-v7-2026-12-16.md](../architecture/hsm-abstraction-design-v7-2026-12-16.md) |
| `$Iam` | identity-service | `IamBinding` (wraps `IIdentityProvider`, resolved per-tenant via `IdentityServiceInitializer.resolve(tenantId)` — tenant-scoped like `$Secrets`, not platform-wide; exposes 27 flat operations: login/logout plus full user/role/group/organization management; **injected only for an API route that itself requires at least one role** — absent on any route with no `"roles"` entry in `mappings.json`, regardless of whether `identity-service` is enabled; `HookEngine`'s standalone hook execution still injects it unconditionally, the same trust boundary `$Hsm`/`$Secrets` use there) | [iam-usage-v1-2026-12-19.md](../developer/iam-usage-v1-2026-12-19.md), [iam-abstraction-design-v1-2026-12-19.md](../architecture/iam-abstraction-design-v1-2026-12-19.md) |

## Task Scheduling System job scripts

Job scripts run by `payos-job-scheduler` (`ScriptJob`) get a different, smaller set of bindings, plus a `context` argument passed to their `execute(context)` function. None of the API-script bindings above (`$Request`, `$Response`, `$Api`, ...) exist there. Full explanations are in the [TSS developer guide](../developer/task-scheduler-guide-v26-2026-12-16.md).

| Binding | Present when | Purpose |
| --- | --- | --- |
| `$DB` | Tenant-scoped job | The job's tenant database, on a session dedicated to this run (`JobDatabaseBinding`). |
| `$PlatformDB` | Platform database configured | Platform database: read-only for a tenant job, read/write for a platform job. |
| `$Parallel` | Tenant-scoped job | `forEach(items, fn[, options])`: process a batch on worker threads, each with its own `$DB` session. |
| `$Queue` | A queue client is configured for this process (`PayOSConfig.getQueueClient()`) | Same kernel `QueueBinding` as the API-script `$Queue` above (`publish`/`createMessage`/`isConnected`); the Transactional Outbox write goes through `$DB` (tenant-scoped job) or `$PlatformDB` (platform-level job) instead of an `atomicityScope`. `publish(...)` still throws `IllegalStateException` if this execution has neither bound. |
| `$Logger` | Always | `info`/`warn`/`error`/`debug`; lines of a tenant job are tagged with its tenant. |
| `$Metrics` | Always | `record(name, type, value, unit, tags)` (`JobMetricsBinding`) — custom Prometheus metric, tags masked via `SensitiveFieldMasker`. |
| `$Insight` | Always | `emit(insight)` (`JobInsightBinding`) — business/usage insight via the Analytics facade (`"job_insight_emitted"`), payload masked via `SensitiveFieldMasker`; silent no-op for a platform-level job (no tenant). |
| `$Rules` | Always | `evaluate(facts)` (`JobRulesBinding`, wraps `IRuleEngine` via TSS's own `TssRuleEngines#resolve(tenantId)`) — entirely independent of the kernel's own per-application `$Rules`/`RuleEngines`; backed by `jobs/<tenantId>/rules/*.drl` + `jobs/platform-rules/*.drl`, never the kernel's app-scoped rule base. **Pass-through no-op**, not an exception, when no TSS rule engine is configured or no compiled rule base applies — same convention as the kernel's own `$Rules`. |
| `$Trigger` | Always | What caused this execution (`TriggerBinding`): `getType()`/`getId()` always set (`"cron"`/`"nightly"`, `"manual"`/`"manual"`...); `getEventId()`/`getTriggeredBy()`/`getPayload()`/`getAttributes()`/`getUpstream()` only for an event-driven firing (`manual`/`queue`/`dependency`/`file-watch`) — `null` for a `cron`/`interval`/`once` firing; `getPayload()` is `{path, fileName, sizeBytes, lastModified}` for `file-watch`. |
| `context` (argument of `execute`) | Always | `getJobId()`, `getTenantId()`, `getScriptPath()`, `getFiredAt()`, `getArguments()` (the job's `arguments` object from `jobs.json`, stored in the scheduler and identical on every node), plus `getDb()`, `getPlatformDb()`, `getParallel()`, `getQueue()`, `getRules()`, `getLogger()`, `getMetrics()`, `getInsight()`. |

## Java interop

| Mechanism | Notes |
| --- | --- |
| `Java.type("...")` | **Fully blocked**, every class — no denylist/allowlist distinction left. No longer reaches extension-JAR classes either, even when an extensions dir is configured. The fixed set of JDK types scripts used this for is now exposed via `$Types` instead. See [java-extensions.md](../developer/java-extensions.md). |

## Injection

Bindings are injected by `ApiResourceHandler` via `putMember(name, value)` immediately before
script execution, after the tenant scope is opened and security has run. Optional bindings are
injected only when their service is present (`$DB`/`$PlatformDB` additionally depend on
`atomicityScope`, resolved from `mappings.json`). `$DB`/`$PlatformDB`/`$Audit`/`$Queue` are all
injected together, after the request-scoped transaction(s) are open — not during the pre-request
hook. See [architecture/request-processing.md](../architecture/request-processing.md) and
[architecture/atomicity-db-audit-queue-v10-2026-10-20.md](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md).
