# Developer guide

For developers **building applications on PayOS**. Applications are written primarily as JavaScript resources that run inside the [scripting sandbox](../architecture/scripting-engine.md) and interact with the platform through `$`-prefixed bindings.

## Reading order

0. [PayOS Build Guide](./build-guide.md) — Detailed build guide
1. [Getting started](getting-started.md) — build PayOS, run it locally, create your first app.
2. [Application model](application-model.md) — apps, capabilities, products, directory layout, `extends`.
3. [Capability system](./capability%20system.md) — capabilities as self-contained functional packages, managed by `cpm`, extending applications at runtime without redeployment.
4. [Writing API scripts](writing-apis.md) — the `loadControlData` / `execute` / `emitInsight` contract.
5. [Guide JavaScript des Endpoints API (FR)](javascript-api-endpoint-guide.md) — practical, detailed companion to "Writing API scripts", in French.
5.1. [Créer une interface utilisateur Vue.js (FR)](writing-vue-uis.md) — building a PayOS Vue UI app: main components, writing/registering a page served at `.../page/...`, async reusable components, and importing normal (non-async) Vue components/libraries.
6. [Scripting bindings reference](scripting-bindings.md) — every `$` binding and its use.
7. [Data access](data-access.md) — using `$DB`.
7.1. [Platform database usage](platform-database-usage.md) — using `$PlatformDB`, the tenant-independent counterpart to `$DB` for reference/master data.
7.2. [Atomicity setup guide (de A à Z)](atomicity-setup-guide.md) — configuring and using the `$DB`/`$PlatformDB` + `$Audit` + `$Queue` atomicity guarantee end to end: ordered setup steps, `atomicityScope`, two easy-to-miss activation pitfalls, worked examples, and troubleshooting.
8. [Secrets usage](secrets-usage.md) — using `$Secrets`.
9. [Vault secret-id secure injection](vault-secret-id-secure-injection.md) — securely injecting the Vault AppRole `secret-id` used by `$Secrets`.
10. [Cache usage](cache-usage.md) — using `$Cache` (distributed `memory`/`redis` cache, shared across instances/bundles).
11. [Sliding window counter usage](sliding-window-usage.md) — using `$SlidingWindow` (read-only exact sliding-window quota/rate-limit counter).
11.1. [XML validator usage](xml-validator-usage.md) — using `$XmlValidator` (always-available, stateless: `transform` applies an XSLT template, `validate` checks against an XSD schema, each taking every file path per call).
12. [Tenant resolution](tenant-resolution.md) — how PayOS decides which tenant a request belongs to, the exact priority order (authenticated identity first, `X-Tenant-Id` only for anonymous requests), and how to test as a specific tenant locally.
12.1. [Tenant quota enforcement](tenant-quota-enforcement.md) — how the platform's own per-tenant `requestsPerMinute` quota is counted, and why it's a different counter from `$SlidingWindow`.
12.2. [Tenant registry in a database table](tenant-config-loader-database-v1-2026-10-22.md) — declaring/managing `multitenancy.tenants` as rows in a database table (`tenant-config-loader-database`) instead of hand-editing JSON, with a worked table/script example and an opt-in live-reload poller.
13. [Queue messaging](queue-messaging.md) — using `$Queue`.
14. [Queue setup guide (de A à Z)](queue-setup-guide.md) — configuring and using both the publisher (`$Queue`) and consumer (`queue` transport) sides end to end.
15. [Notification service guide (A à Z)](notification-service-guide.md) — configuring, starting, and using `$Notification` end to end.
16. [Connector framework usage](connector-framework-usage.md) — calling `$Connector` from a script (business/payment connectors); not yet reachable in a running deployment, see the doc's caveat.
17. [Internationalization](internationalization.md) — using `$I18n` and the i18n config.
18. [Server-side i18n for JavaScript APIs](server-side-i18n-js-guide.md) — using `$I18n` from inside API handlers and hooks to return locale-translated messages.
19. [Webhooks & hooks](webhooks-and-hooks.md) — subscribing to events, `$WebHooks`.
20. [Java extensions](java-extensions.md) — why `Java.type()` is now fully blocked for scripts, and what to use instead (`$Types`, a new binding, or a connector).
21. [API documentation](api-documentation.md) — `@payos.openapi` annotations and `pdoc`. For the full reference, see [PayOS OpenAPI documentation guide](./openapi-docs/openapi-documentation-guide.md).
22. [API contracts](api-contracts.md) — the complete HTTP API surface of the PayOS HTTP transport layer: endpoints, headers, status codes, CORS, security flow, and error contracts.
23. [Swagger UI configuration](swagger.md) — enabling the built-in Swagger UI and the companion `/openapi.yaml` endpoint.
24. [pdoc: install & CLI reference](./openapi-docs/install-pdoc-command.md) — the standalone PayOS OpenAPI documentation CLI used to generate OpenAPI artifacts without starting PayOS Runtime.
25. [Debugging](debugging.md) — debugging server-side JavaScript.
26. [Debug backend JavaScript in VS Code (Windows)](debug-backend-javascript-vscode.md) — exposing GraalVM Polyglot backend JavaScript over the Chrome DevTools Protocol and debugging it from VS Code.
27. [Debug backend JavaScript in VS Code (Linux)](debug-backend-javascript-vscode-linux.md) — the same verified debugging flow, using Bash commands and Unix-style paths.
28. [Event category payload contracts (v8, 2026-09-14)](./event-category-payload-contracts-v8-2026-09-14.md) - one abstraction per event category (audit, analytics, event-sourcing, metrics, integration, diagnostics), all six implemented and all six SPI-resolved; §1 covers the audit trail's schema-v2 business-context fields (`businessKeys` et al.); supersedes the older [single-envelope observability proposal](./observability-event-contract-proposal.md)
29. [Implementing a custom licence validator](license-validation-v2-2026-11-01.md) — plugging a custom license validator into PayOS.
30. [Task Scheduling System: developer guide](task-scheduler-guide-v26-2026-12-16.md) — the A-to-Z guide to writing job scripts for `payos-job-scheduler` ("TSS"): configuring TSS itself, where tenant/platform job config files live and their full schemas, every trigger type a job can declare (`cron`/`interval`/`once`/`manual`/`queue`/`dependency`/`file-watch`, any mix, each in its own `triggers[]` entry; `file-watch`, added 2026-12-16, polls a directory and fires once a matching file's size has stayed unchanged for a configurable quiet period, with no persisted "already handled" record across a restart — the job script is expected to move/rename/delete the file once processed) and the `$Trigger` binding every execution gets, the full `$DB`/`$PlatformDB`/`$Queue`/`$Rules`/`$Logger`/`$Metrics`/`$Insight` method surfaces (including publishing to a queue destination under the same Transactional Outbox guarantee as API scripts, evaluating a TSS-local, per-tenant compiled rule base entirely independent of the kernel's own per-application `$Rules`, or emitting a custom Prometheus metric or a business/usage insight from a job script), `$Parallel` for fanning a batch out across a bounded worker pool within one execution (tenant-scoped jobs only, each worker with its own isolated engine and its own dedicated database session, read-only `$PlatformDB` available inside workers, no closures over the calling script's outer variables), a worked batch-job script example, every field on the `context` argument, per-job `arguments` declared in `jobs.json` and read through `context.getArguments()`, jobs file edits applied without a restart and firing a job on demand while testing, the five execution outcomes (`SUCCESS`/`SCRIPT_ERROR`/`MISFIRE`/`QUOTA_REJECTED`/`ABANDONED`), the per-tenant concurrency quota, querying your job's history, multiple attempts after cluster recovery, the `PayOSMetrics` samples emitted for every finished execution, the always-on, best-effort masking of sensitive-looking fragments before they ever reach history or logs, and (§14, since 2026-11-20) standalone-mode license validation (`LicenseAuthenticityValidator`) plus `${VAR}`/`${file:...}` token resolution and `CryptoService` decryption support for `tss-config.json`/`jobs.json`/job scripts.
31. [Analytics queue guide](analytics-queue-guide-v2-2026-11-19.md) — `payos-analytics-queue`, a queue-backed `IAnalyticsRecorder` implementation for the Analytics event category: publishes every `AnalyticsEvent` through the existing, already-connected `queue-service` client (`PayOSConfig.getQueueClient()`), with no broker-specific code of its own, working identically from the kernel's `$Analytics` binding and TSS's `$JobInsight` binding, in every TSS deployment mode (kernel, embedded TSS, standalone TSS) — including the classloader/`PayOSConfig` fixes standalone TSS needed to make that true.
32. [HSM usage](hsm-usage-v5-2026-12-02.md) — **Superseded for `$Hsm.execute` by entry 37** (the typed functions it describes were replaced by the single `execute` entry point). `$Hsm` (`HsmBinding`), the `sec`-only subset of the generic `IHsm` SPI: `translatePin`, `computeMac`/`verifyMac`, `decryptCardData`, the four key-lifecycle operations, and `checkHealth` — request/return payload shape for each (Base64 for every `byte[]`, nested objects for `target`/key material, each key object now also carrying a required `scheme` of `"VARIANT"`/`"KEY_BLOCK"`, and `generateKey` taking an optional, best-effort `requestedScheme`), the four common result fields (`submissionOutcome`/`hsmErrorCode`/`hsmId`/`durationMs`), why `UNCERTAIN` must never be retried, per-app access control, and error handling. The `hsm-service`-driven injection is now wired (`Hsms`/`HsmServiceInitializer`), and a first vendor implementation exists (`payos-hsm-payshield`) — see [architecture/hsm-abstraction-design-v7-2026-12-16.md](../architecture/hsm-abstraction-design-v7-2026-12-16.md).
33. [`$Config` and `$License` usage](config-and-license-bindings-v2-2026-12-21.md) — path-based, read-only access to `PayOSConfig.settings` (`$Config`) and the license file's own raw content (`$License`), in both the kernel and TSS; the shared `ConfigValueConverter` behind every `getString`/`getBoolean`/`getInt`/`getLong`/`getDouble`/`getDate`; why `$License` is loaded independently of license validation itself; the TSS-standalone caveats for each; (§1a, v2) `$Config`'s secret masking via the admin-maintained, `"*"`-wildcard `sensitive-config-paths` list, reusing `SensitiveFieldMasker`'s `"***"`, without ever mutating `PayOSConfig.settings` itself.
34. [Topic broadcast (pub/sub) guide](topic-broadcast-guide-v3-2026-12-01.md) — declaring a static subscription (`topic-subscriptions.json`), the dynamic `$Topic` binding (`subscribe`/`unsubscribe`), the (unchanged) script contract for a topic handler, tenant/correlation metadata, delivery/retry/dead-letter behavior, and a full worked example — the new `payos-server-topic` transport module, alongside the unchanged point-to-point `$Queue`/`queue` mechanism.
35. [Rule engine usage](rule-engine-usage-v1-2026-12-03.md) — `$Rules`: writing a `.drl` file (`declare`d dynamically-typed facts, no Java domain classes), where rules live (per-app `rules.path`, aggregated across the whole `extends` chain), the per-app-package caveat for same-named facts across apps, calling `$Rules.evaluate(facts)` from an API or hook script, a full worked example (`atomicity-test`'s `order.drl` + `rules-test.js`, with real verified output), hot-reload behavior, and troubleshooting.
36. [payShield 10K: how the 17 HSM commands are sent](hsm-payshield-fields-v5-2026-12-15.md) — what `$Hsm.execute` sends to a Thales payShield 10K (`payos-hsm-payshield`) for each command of sec's contract `hsm-functions-for-sec.md` as amended by sec's review: neutral names to payShield codes, the `lmks` table selected by `target.lmkContextId` and the `%` LMK Identifier, BDK-2 under both LMKs, TR-31 export, `import-transport-key` (`BY`), plain TCP for a test HSM, `BU` with `;FFF` under a Key Block LMK, `INVALID_BODY`/`invalidField`, stale connections replaced before sending, named error codes, key block header reading (v5, 2026-12-15).
37. [Guide développeur `$Hsm.execute` (FR)](hsm-execute-developer-guide-v4-2026-12-15.md) — the 17 HSM operations as complete `$Hsm.execute({...})` calls for sec script developers: arguments and `target`, response (`response`/`tags` = `null`, `invalidField`), `bindings` (verify entries in any order), each command's body, bindings and payShield frame, `$Hsm.bindingKeyVersion()`, `keyBlockHeader`, `rebind`, `watch`/`status`, error codes and open points (v4, 2026-12-15: sec's test of runtime 2.11.0 applied).
38. [Analyse de la relecture sec du guide `$Hsm.execute` v2 (FR)](hsm-sec-review-analysis-v3-2026-12-14.md) — every remark of sec's review of the v2 developer guide (`guide-hsm-execute-v2-corrections-sec.md`), with the code change planned for each (17th command `import-transport-key`/`BY`, BDK-2 everywhere, TR-31 `R` export, 16-hex MAC on caller-prepared SHA-256 data, `response`/`tags` = `null`, digest-matched `verify`, `deadlineMs <= 0`, `DUPLICATE` per `attempt`, `bindingKeyVersion()`) and the nine questions to settle before implementation (v3, 2026-12-14: all nine questions decided and implemented).
39. [IAM usage](iam-usage-v1-2026-12-19.md) — `$Iam`: the role-gate requirement every route needs before the binding is injected at all, login/logout, full user/role/group/organization management (27 operations), error handling (`IamNotFoundException`/`IamAccessDeniedException` message-substring matching, since GraalJS exposes no reliable way to branch on a caught exception's Java class from script code, plus a shared `lib/iamErrors.js`-style wrapper pattern), and per-tenant behavior (a tenant with its own `identity-service` override reaches a different IAM backend automatically, no script change needed).

## Related references

- [Architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md) — `atomicityScope`, the `$DB`/`$PlatformDB` read-only/absent lockdown, `$Audit`'s direct write, and `$Queue`'s Transactional Outbox pattern.
- [Configuration reference](../configuration/README.md) — every configuration key.
- [Reference: script bindings index](../reference/script-bindings-index.md) — quick lookup.
- [Architecture: request processing](../architecture/request-processing.md) — what runs your script.
- [Create an application guide](./create-application-guide.md) — Comprehensive guide for creating PayOS applications step by step
- [Runtime compatibility checks](./runtime-compatibility-checks-v1-2026-08-06.md) — `minRuntimeVersion`/`maxRuntimeVersion` declaration, `apm`/`cpm`/`ppm` install-time enforcement, and `BootServer`'s boot-time audit.
- [Session store design: distributed sessions (Redis)](./session-store-redis-design.md) — design doc for the `payos` core session-store abstraction and its `session-service-redis` implementation, replacing in-memory OIDC sessions not shared across nodes.
- [Architecture: event-category classloading across kernel and TSS](../architecture/analytics-event-category-classloading-v1-2026-11-19.md) — the SPI/classloader mechanics behind the Analytics queue guide's deployment section, generalizing to every "single implementation override" event category.

## The shortest possible application

An application is a directory of resources registered in the runtime. The smallest useful piece is a single API script:

```javascript
// apps/hello/api/greet.js
function loadControlData(request) {
    return {};                       // no extra control data needed
}

function execute(request, controlData) {
    $Response.setStatusCode(200);
    return { message: "Hello from PayOS" };
}

function emitInsight(request, response, payload) {
    return null;
}
```

Reachable (once the app `hello` is registered and served over HTTP) at:

```
POST /hello/api/greet
```

The next pages explain each part: the [application model](application-model.md), the
[script contract](writing-apis.md), and the [bindings](scripting-bindings.md) you used
(`$Response`).
