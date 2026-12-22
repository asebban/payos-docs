# Scripting bindings reference

Created: 2026-06-05
Last updated: 2026-12-21

Before a script runs, the kernel injects a set of `$`-prefixed **bindings** into the
scripting context via `scriptingEngine.putMember(name, value)`. They are the only sanctioned
way for JavaScript to reach the platform (the sandbox blocks ambient I/O — see
[architecture/scripting-engine.md](../architecture/scripting-engine.md)).

This page is the authoritative per-binding reference. For a one-line lookup table, see
[reference/script-bindings-index.md](../reference/script-bindings-index.md).

## Always available

These are injected for every API request.

### `$Request`

The transport-neutral [`Request`](../architecture/request-processing.md). Body, headers,
parameters, method, path, and context data (tenant, correlation, appId). Also passed as the
`request` argument to `loadControlData` / `execute`.

```javascript
var body = JSON.parse($Request.getBodyAsString() || "{}");
var corr = $Request.getContextData().get("correlationId");
```

`getHeaders()` returns a Java `Map<String, String>`, not a plain JS object — iterate it with
`entrySet()` in a `for...of` loop rather than `Object.keys()`/`for...in`:

```javascript
for (var entry of $Request.getHeaders().entrySet()) {
    $Logger.info(entry.getKey() + ": " + entry.getValue());
}
```

### `$Response`

The mutable [`Response`](../architecture/request-processing.md) for the current call. Set
status, headers, and (optionally) body explicitly. Also exposes `contextData`, a
`Map<String, Object>` for passing backend-internal data from the script to later Java
processing — it is never serialized into the HTTP response.

```javascript
$Response.setStatusCode(200);
$Response.setHeader("X-Custom", "value");
$Response.addContextData("skipAudit", true);
```

### `$Api`

API invocation utility (`ApiProxy`) that calls APIs within the current application or falls
back to remote HTTP/HTTPS endpoints when the local API is not found. Provides `get()`,
`post()`, `put()`, and `delete()` methods.

`$Api` is seeded with every header of the current `$Request` (`Authorization`, session cookie, `X-Tenant-Id`, `X-Correlation-Id`, custom headers, ...), so a call to another endpoint carries the caller's identity by default — this is what lets a role-protected callee accept a call made from another endpoint on behalf of the same authenticated user. On the remote-HTTP fallback path, sensitive headers (`Authorization`, `Cookie`, anything token/secret/credential-shaped) are stripped automatically before the request leaves the PayOS instance. `setHeaders(...)` merges on top of this base rather than replacing it; `clearHeaders()`/`removeHeader(name)` opt a specific call out of some or all of it. Full details and examples in [javascript-api-endpoint-guide.md](javascript-api-endpoint-guide.md), section "`$Api` : façade endpoint".

By default (no `setTimeout` call), a local call has no bound of its own and a remote call uses a fixed 30s HTTP timeout. `setTimeout(timeoutMs)` bounds every subsequent call on that proxy until `clearTimeout()` resets it: on a remote call it *replaces* the fixed 30s entirely; on a local call it bounds how long the caller waits for the local dispatch to finish, throwing `TimeoutException` past that point (best-effort cancellation only — see the guide section above for the caveat).

```javascript
// Call a local API within the same bundle — Authorization/session/tenant already carried over
var response = $Api.get("/orders/123");

// If local API not found and path is a valid HTTP URL, falls back to remote call
// (Authorization/Cookie are stripped automatically for this remote hop)
var remoteResponse = $Api.post("http://payment-service:8080/process", JSON.stringify({amount: 100}));

// Bound a specific call (local or remote) to 2s; clearTimeout() reverts to the defaults above
$Api.setTimeout(2000);
var boundedResponse = $Api.get("/payments/456");
$Api.clearTimeout();
```

### `$App`

The current [`Application`](application-model.md) — its id, name, version, and configuration.

### `$Principal` / `$User`

The authenticated principal as a map: `id` (from the OIDC `sub`), `email`, `name`,
`preferred_username`, and `roles`. Present when the request is authenticated (see
[security-architecture](../architecture/security-architecture.md)).

```javascript
var userId = $Principal.get("id");
var roles  = $Principal.get("roles");
```

### `$Tenant`

The resolved tenant identifier for the current request. For an authenticated caller this is
always their own tenant (Keycloak realm or `tenantId` claim) — `X-Tenant-Id` is not even consulted
in that case; for an anonymous caller it falls back to the tenant simulator, then `X-Tenant-Id`,
then request context, then MDC. See [tenant resolution](tenant-resolution.md) for the full
priority order and worked examples, and [architecture/multi-tenancy.md](../architecture/multi-tenancy.md)
for the runtime model.

### `$Logger`

A plain SLF4J logger. The simplest way to emit a log line from a script; unlike `$WebHooks` or
the audit trail, it has no structured event contract — just message + level.

```javascript
$Logger.info("processing order " + orderId);
$Logger.warn("unexpected discount code: " + code);
```

> **`console.log` also works** — GraalJS provides a built-in `console` global (`log`/`info`/
> `warn`/`error`) independently of the `$`-binding mechanism, writing to the host process's raw
> `stdout`/`stderr`. It is convenient for ad hoc local debugging, but unlike `$Logger` it does
> not go through SLF4J: it bypasses whatever log level/appender/aggregation the deployment has
> configured, and its output is not tagged with the structured fields (`tenantId`,
> `correlationId`, ...) that the platform's own log lines carry. Prefer `$Logger` for anything
> that needs to be visible in production logs.

### `$Errors`

`ErrorsProxy` — throws typed, script-facing business errors that the kernel translates into
the appropriate HTTP response.

```javascript
if (!order) {
    $Errors.notFound("Order not found");
}
if (amount <= 0) {
    $Errors.badRequest("amount must be positive");
}
```

### `$Types`

`TypesBinding` — factory methods for the fixed set of JDK utility types scripts need to
construct, now that `Java.type()` is fully blocked (see [Java interop](#java-interop) below).
Each method returns an already-constructed host object (a real `UUID`, a real `Date`, ...)
rather than letting the script resolve a Java class itself.

```javascript
var id = $Types.randomUUID();                       // java.util.UUID
var sameId = $Types.uuidFromString(id.toString());

var createdAt = $Types.newDate();                    // java.util.Date — survives $DB.save/update,
                                                       // unlike a plain JS `new Date()` (see data-access.md)
var fromEpoch = $Types.dateFromMillis(0);

var list = $Types.newArrayList();                     // mutable java.util.List
list.add("a");
var copy = $Types.listOf("a", "b", "c");              // mutable java.util.List seeded with these items

var map = $Types.newLinkedHashMap();                  // java.util.LinkedHashMap, insertion order preserved

var id64 = $Types.parseLong(request.getPathVariables()["id"]); // java.lang.Long
var seven = $Types.longValueOf(7);

var now = $Types.now();                               // java.time.Instant
var instant = $Types.instantFromMillis(0);
var parsed = $Types.parseInstant("2026-01-01T00:00:00Z");

var cal = $Types.newCalendar();                       // java.util.Calendar
var greg = $Types.newGregorianCalendar();              // java.util.GregorianCalendar

var random = $Types.newSecureRandom();                 // java.security.SecureRandom

var ts = $Types.newTimestamp();                        // java.sql.Timestamp
var tsFromEpoch = $Types.timestampFromMillis(0);
```

`$Types` only covers this fixed list. It is not a general replacement for `Java.type()` — a
script that needs a different Java class (including one from an extension JAR) has no
mechanism to reach it today; see [java-extensions.md](java-extensions.md).

### `$Analytics`, `$Metrics`, `$Integration`, `$EventStore`

Four bindings over the event-category facades built in
[event-category-payload-contracts-v8-2026-09-14.md](event-category-payload-contracts-v8-2026-09-14.md)
— business/usage tracking, numeric time series, external choreography, and durable replay,
respectively. Unlike every other binding in this section, they wrap a **static facade**
(`AnalyticsRecorder`/`MetricsRecorder`/`IntegrationEventPublisher`/`EventStore`, all in
`payos-kernel`), not a per-request service instance — the facade always resolves to at least an
SLF4J default via SPI, so all four are injected unconditionally, exactly like `$Logger`/`$Errors`.
Each pre-fills `tenantId`/`correlationId` from the current request so a script never passes
either explicitly, the same ergonomic pattern `$Cache`/`$SlidingWindow` use for tenant
namespacing.

```javascript
$Analytics.logEvent("checkout_started", { plan: "pro" });
$Analytics.logEvent("checkout_started", { plan: "pro" }, $Principal.get("id")); // explicit actorId

$Metrics.record("connector.execution.duration", "histogram", 42.0, "ms",       // distribution, e.g. a duration
        { connectorType: "CardNetwork", outcome: "SUCCESS" });
$Metrics.record("checkout.items.count", "counter", items.length, "count", { plan: "pro" }); // monotonic, this call's own amount
$Metrics.record("checkout.cart.value", "gauge", cartTotal, "amount", { currency: "MAD" });  // point-in-time reading, up or down

$Integration.publish("ma.s2m.payos.payment.completed.v1", { paymentId: paymentId, amount: 1500 });

$EventStore.append("payment-" + paymentId, "Payment", "PaymentAuthorized",
        1 /* sequenceNumber */, 1 /* schemaVersion */, { amount: 1500, authCode: "00" });
var history = $EventStore.replay("payment-" + paymentId); // array of plain objects, oldest first
```

**Error semantics differ per binding, matching each category's own delivery guarantee:**
`$Analytics`, `$Metrics`, and `$Integration` are **best-effort** — any failure (a bad call from
the script included) is logged at `warn` and never thrown, so a broken analytics/metrics/
integration call can never break the surrounding script. `$EventStore` is the one exception: it
**propagates errors** (e.g. `sequenceNumber` out of order raises `IllegalStateException`), because
event-sourcing correctness depends on every fact actually landing — silently swallowing a bad
append would corrupt replay with no visible error. Wrap `$EventStore.append(...)` in `try/catch`
if the script needs to handle that itself.

`$EventStore.append(...)` has a second overload taking an explicit `occurredAtEpochMilli` as its
last argument, for backfill scenarios where the fact happened before "now" — the default overload
uses the current instant, which is correct for the common case of a script emitting an event live.

### `$Audit`, `$Diagnostics`

The remaining two of the six event categories, both pre-existing "reference shape" categories
(§1 and §6 of the contract doc) rather than newly built — but only now, alongside the four
above, exposed to scripts.

`$Audit.logEvent(...)` builds a generic `AuditEvent` and calls `AuditLogger.logEvent(AuditEvent)`
— the exact same static facade and call site the kernel's own system events already use — after
setting an ambient session (whichever of `$DB`/`$PlatformDB` this endpoint's `atomicityScope`
names, `mappings.json`, default `"tenant"`) that an implementation opting in can write through,
joining that same transaction: a later failure in the script rolls the audit write back along
with everything else, and a successful script commits both together. **This call always
succeeds, no matter which audit-trail category is active** — `AuditBinding` never checks or
refuses based on that. `AuditBinding` itself never knows a table, entity, or column name, and
neither `IAuditLogger` nor `AuditEvent` carries any reference to a database concept — the ambient
session lives in a separate, standalone channel (`AtomicWriteContext`), read only by an
implementation that happens to look for it (today, only `payos-database-audit-trail`'s
`"database"` category does); one that doesn't (e.g. `payos-buffered-audit-trail`'s in-memory
`BufferedAuditLogger`, the zero-config default) just logs the event the normal way — the call
still succeeds, it simply isn't tied to the transaction. Picking a non-database category is a
trade-off (lose the atomicity guarantee), never a reason `$Audit` stops working. The kernel's own
system events — `logAuthSuccess`, `logApiExecution`, `logStartup`, ... — go through the same
`AuditLogger.logEvent(AuditEvent)` call, just never with that ambient session set — a separate,
best-effort-durable path by whatever the active implementation chooses; `$Audit` deliberately
exposes none of those typed methods to scripts, both because they're redundant with what the
kernel already emits itself and because letting a script call them could fabricate a fake
`AUTH_SUCCESS` record in a trail that's supposed to be immutable/WORM). See
[architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md#3-audit--always-works-atomicity-is-a-bonus-only-some-implementations-provide)
for the full mechanism, including what happens if `atomicityScope` names a database that isn't
configured at all (that one case does throw — unrelated to which audit-trail category is active).
`tenantId`/`correlationId`/`appId`/`path`/`userId` are all pre-filled from the current
request/principal — the script only supplies what's actually event-specific.

Three overloads are available, all building the same schema-v2 `AuditEvent` shape (see [event-category-payload-contracts-v8-2026-09-14.md §1](event-category-payload-contracts-v8-2026-09-14.md#1-regulatory-audit-trail--auditevent-existing-reference-shape) for the full field contract). The 3-argument form only ever populates `extra` (free-form, never indexed/queryable):

```javascript
$Audit.logEvent("CARD_TOKENISED", "SUCCESS", { maskedPan: "************1234", tokenId: "tok_xyz" });
```

The 4-argument form additionally accepts `businessKeys` — approved, scalar-only lookup values the audit store can later index and query on (see [configuration/audit-trail.md#business-keys-allowlist](../configuration/audit-trail.md#business-keys-allowlist) for the allowlist a deployment must configure before a key is actually indexed rather than stripped with a WARN log):

```javascript
$Audit.logEvent("CARD_TOKENISED", "SUCCESS",
        { paymentId: "pay_8391" },
        { maskedPan: "************1234", tokenId: "tok_xyz" });
```

The 7-argument form additionally accepts `operation`/`resourceType`/`resourceId` — the remaining schema-v2 business-context fields, each an optional plain string describing the audited action/object (e.g. `"AUTHORIZE"`/`"payment"`/`"pay_8391"`) rather than a lookup key/value pair:

```javascript
$Audit.logEvent("CARD_TOKENISED", "SUCCESS", "TOKENIZE", "api", "/tokenize",
        { paymentId: "pay_8391" },
        { maskedPan: "************1234", tokenId: "tok_xyz" });
```

Pass `null` for any argument that doesn't apply (`businessKeys`, `extra`, or any of `operation`/`resourceType`/`resourceId`) rather than an empty string/object — there is no requirement to supply values the event doesn't have, and the shorter overloads remain available when only `extra` (or `extra` plus `businessKeys`) is needed.

`$Diagnostics` wraps `Diagnostics` with a single generic `logEvent(nature, stage, errorCode,
rootCauseCategory, attemptCount, reason, details)` — `DiagnosticEvent` is already nature-agnostic
(see [connector-framework-usage.md](connector-framework-usage.md) for the `nature="connector"`
precedent), so a script can emit its own `nature` (e.g. `"script"`) without needing a dedicated
method.

```javascript
$Diagnostics.logEvent("script", "VALIDATION_FAILED", "BAD_INPUT", null, 1,
        "missing required field 'amount'", { field: "amount" });
```

**Error semantics**: `$Audit` **propagates errors** (like `$EventStore`) — the audit trail "must
never lose an event," so a blank `eventType` must surface immediately, not be silently dropped.
`$Diagnostics` is **best-effort** (like `$Analytics`/`$Metrics`/`$Integration`) — the category
tolerates loss entirely by design (short retention, WARN-level logs).

## Available when configured

These bindings are injected only when the corresponding service is configured at bootstrap.
If you use one without configuring its service, it will be absent.

### `$DB`

The database access service (`IDatabaseService`). Backed by the
[database connector](../configuration/database-service.md). See [data access](data-access.md).
Absent entirely (`typeof $DB === 'undefined'`) on an endpoint declared `atomicityScope: "platform"`
in `mappings.json` — see [architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md).

```javascript
var rows = $DB.find("SELECT * FROM accounts WHERE tenant = ?", [$Tenant]);
```

### `$PlatformDB`

The tenant-independent counterpart to `$DB`, backed by the
[platform database connector](../configuration/platform-database-service.md). See
[platform database usage](platform-database-usage.md). Read-only (`get`/`getFresh`/`findAll`/
`find`/`list`/`unique`/`first`/`newParams`) unless this endpoint declares `atomicityScope:
"platform"` in `mappings.json`, in which case it gets the full read/write surface instead (and
`$DB` disappears from that same endpoint entirely) — see
[architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md).

```javascript
var countries = $PlatformDB.findAll("Country");   // works regardless of atomicityScope
```

### `$Queue`

A `QueueBinding` wrapping the message-queue client (`IQueueClient`), registered via
`PayOSConfig.setQueueClient`. Backed by a [queue connector](../configuration/queue-service.md)
such as NATS. Narrow by design: exposes only four `publish(destination, message[, replyTo])`
overloads (`message` either a plain `Map`/object or a `QueueMessage`) and `isConnected()` —
`subscribe(...)` is not reachable from scripts at all (a subscription's lifetime must match the
process, not a single script execution; see [queue messaging](queue-messaging.md) for why).
Consuming a queue always means a dedicated `payos-server-queue` instance instead — see
[queue setup guide §4](queue-setup-guide.md#4-configurer-et-utiliser-le-côté-consumer).

```javascript
// Simplest form — a plain object, no QueueMessage construction needed.
$Queue.publish("payments.events", { id: 42, type: "payment.created" });

// With a reply destination:
$Queue.publish("orders.created", { orderId: 42 }, "orders.created.replies");
```

Every overload writes a Transactional Outbox row through the same `atomicityScope`-selected
session `$Audit` uses, instead of calling the broker during the request — a background dispatcher
performs the real broker publish afterward, with unlimited retry. `IQueueClient` has two other,
legacy `publish` overloads (implicit default topic, no durable `destination` to route an outbox
row by) — `$Queue` doesn't expose either of them, precisely because they could never carry this
guarantee. See
[queue-messaging.md](queue-messaging.md#the-publish-overloads)
and [architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md#4-queue--the-transactional-outbox-pattern).

### `$Secrets`

A `SecretsBinding` wrapping the tenant's configured `ISecretProvider`, backed by a
[secret service](../configuration/secret-service.md) (`filesystem` or `vault`). Exposes
`get`/`list`/`tokenize`/`detokenize` only — no writes. See [secrets usage](secrets-usage.md).

```javascript
var apiKey = $Secrets.get("psp-api-key");
```

### `$Cache`

A `CacheBinding` wrapping the resolved `ICacheStore` (`memory` or `redis`), backed by the
[cache service](../configuration/cache-service.md). Exposes `put`/`get`/`remove`/`exists`/
`increment` for data shared across every instance of a bundle, or across bundles on the same
cluster with the `redis` backend. Like `$Secrets`, it automatically namespaces every key by the
current tenant — a script never passes a tenant explicitly, and never collides with another
tenant reusing the same key name. See [cache usage](cache-usage.md).

```javascript
$Cache.put("quote:" + quoteId, JSON.stringify(quote), 60);
var raw = $Cache.get("quote:" + quoteId); // null if missing/expired
```

### `$SlidingWindow`

A `SlidingWindowBinding` wrapping the resolved `ISlidingWindowCounter` (`memory` or `redis`),
backed by the [sliding window counter service](../configuration/sliding-window-service.md). Unlike
`$Cache.increment`'s fixed/tumbling window, this counts events in an exact trailing window ending
"now". **Read-only**: only `count(key, windowMillis)` is exposed — a script can check the current
usage for a quota decision but cannot record a new event or reset the counter. Namespaces every
key by the current tenant, like `$Cache`. See [sliding window counter usage](sliding-window-usage.md).

```javascript
var callsThisHour = $SlidingWindow.count("api-calls", 3600000); // windowMillis, not seconds
```

### `$XmlValidator`

The `XmlValidator` instance itself, put directly into scope — stateless, nothing to configure, see
[xml-validator-service.md](../configuration/xml-validator-service.md). Two independent methods,
each taking every file path it needs as an argument (resolved like any other configured file
path): `transform(xmlPath, xsltPath)` applies an XSLT template and returns the output as text
(a generic transform, not a validation); `validate(xmlPath, xsdPath)` checks the document against
a W3C XSD schema and reports every violation rather than throwing on a rule violation — a
violation is business data for the script, not a processing failure. Always injected, like
`$Types`; not injected for Vue pages.

```javascript
var output = $XmlValidator.transform(xmlPath, xsltPath);

var result = $XmlValidator.validate(xmlPath, xsdPath);
if (!result.isValid()) {
    throw new Error("XML validation failed: " + result.getErrors().join(", "));
}
```

### `$I18n`

The internationalization accessor, resolving messages for the request's locale (see
[internationalization](internationalization.md) and [i18n config](../configuration/i18n.md)).

```javascript
var msg = $I18n.t("payment.declined");
```

### `$WebHooks`

The webhook hooks proxy (`WebhookHooksProxy`), available when a
[webhook dispatcher](../configuration/webhook-service.md) is configured. Two `emit(...)`
overloads: `emit(eventName, payload)` dispatches to whatever `webhooks.json` configures for
that event; `emit(eventName, payload, options)` supplies the destination (`url`, `method`,
`headers`, `secret`, `retry`) directly as an argument instead, bypassing `webhooks.json`
entirely. See [webhooks & hooks](webhooks-and-hooks.md).

### `$Library`

Loads shared JavaScript from the application's `lib/` directory (see
[writing APIs](writing-apis.md#using-shared-libraries)).

### `$Connector`

A `ConnectorBinding`, injected when a `TenantConnectorRegistry` is set via
`PayOSConfig.setConnectorRegistry(...)`. This is the business/payment connector framework —
see [connector-framework-usage.md](connector-framework-usage.md) for the full script-caller
guide (resolution rules, idempotency behavior, error handling) and
[configuration/connector-framework-parameters-v5-2026-12-09.md](../configuration/connector-framework-parameters-v5-2026-12-09.md)
for the full configuration and behavioral contract (idempotency, deduplication, retry, DLQ
routing, diagnostics).

> **Reachable in a running deployment since 2026-07-27.** `BootServer` calls
> `ConnectorFrameworkInitializer.initialize(...)`, which sets the registry from
> `connectors.json` + `<runtimeBaseDir>/connectors/`. `$Connector` is absent only when no
> connectors are configured/found — a normal, fully-supported state, not a wiring gap.

```javascript
var handle = $Connector('CardNetwork', 'visa'); // or $Connector('CardNetwork') for the first match
var response = handle.execute({ amount: 100, currency: "MAD" });

if (response.status() == "SUCCESS") {
    return response.data();
}
// response.errorCategory(): NONE | RETRYABLE_ERROR | PERMANENT_ERROR | TIMEOUT | UNKNOWN_ERROR
$Errors.badRequest(response.errorMessage());
```

`.execute(payload)` is the connector's **sole** interaction method — there is no separate
lookup/connect step. The idempotency key (if any) is not a parameter to `.execute()`; it comes
from the `X-Idempotency-Key` request header and is bound in automatically. Deduplication,
retry scheduling, execution-state persistence, and DLQ/terminal-state routing are all handled
by the platform, never by the connector or the calling script — see the configuration doc
linked above for the full decision sequence.

### `$Notification`

A `NotificationBinding`, injected when a notification service factory is registered via
`PayOSConfig.setNotificationServiceFactory(...)` (this **is** wired into `BootServer` today,
unlike `$Connector`). See [configuration/notification-service.md](../configuration/notification-service.md).

```javascript
var result = $Notification.send(
    "Your payment of 100 MAD was received", "+212600000000", "sms");
```

## Java interop

`Java.type()` is fully blocked — scripts cannot reach **any** host Java class this way anymore,
not even a plain JDK utility class or a class from an admin-configured extension JAR. The fixed
set of JDK types scripts legitimately needed is exposed instead through [`$Types`](#types)
above. See [Java extensions](java-extensions.md) for what this changes for the extension-JAR
workflow.

## Injection order

Bindings are injected by `ApiResourceHandler` immediately before script execution, after the
tenant scope is opened and security has run. `HookEngine.injectCommonBindings(...)` duplicates
the same wiring for the standalone hook-execution path — the two must be kept in sync when adding
a binding. Optional bindings (`$DB`, `$PlatformDB`, `$Queue`, `$Secrets`, `$Cache`,
`$SlidingWindow`, `$I18n`, `$WebHooks`, `$Connector`, `$Notification`) are injected only when their
service is present (`$DB`/`$PlatformDB` additionally depend on `atomicityScope` — see their
entries above). `$Analytics`, `$Metrics`, `$Integration`, `$EventStore`, `$Audit`,
`$Diagnostics`, `$Types`, and `$XmlValidator` are always injected, like `$Logger`/`$Errors` — see
their entries above for why.
`$DB`/`$PlatformDB`/`$Audit`/`$Queue` are all injected together, after the request-scoped
transaction(s) are open — later than every other binding in this list, and later than the
pre-request hook — never during it; see
[architecture/request-processing.md](../architecture/request-processing.md) for exactly where.
