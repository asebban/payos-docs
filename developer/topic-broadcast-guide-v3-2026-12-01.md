Created: 2026-11-30
Last updated: 2026-12-01
Version: 3 — supersedes v2: replaces every `Java.type("ma.s2m.payos.queue.QueueMessage")` example with `$Queue.createMessage(id, payload, metadata)` (§2/§5) — see [queue-messaging.md](queue-messaging.md) for the binding-level change.

# Topic broadcast (pub/sub) guide

Configuring and using topic-broadcast messaging end to end: declaring a static subscription, subscribing/unsubscribing dynamically from a script with `$Topic`, writing the handler, and understanding delivery/retry/dead-letter behavior. This is the developer-facing companion to [architecture/topic-server-class-diagram-v5-2026-11-30.md](../architecture/topic-server-class-diagram-v5-2026-11-30.md) (design) and [operations/topic-server-operations-v2-2026-11-30.md](../operations/topic-server-operations-v2-2026-11-30.md) (running it in production).

## 1. What this is for, and how it differs from `$Queue`/the `queue` transport

The existing point-to-point mechanism ([queue-messaging.md](queue-messaging.md), [queue-setup-guide.md](queue-setup-guide.md)) is for a publisher that knows exactly which endpoint should handle its message — the message envelope carries a `path`. Topic broadcast is for the opposite case: a publisher announces "this happened" without knowing who, if anyone, is listening, and any number of independent subscribers — in the same application or different ones — can each declare interest in that topic and each receive their own copy. Nothing about the existing point-to-point mechanism changes; this is an additional mechanism, not a replacement, and the two share nothing on the wire (different NATS stream retention policy, different consumer naming, never the same destination name — see [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) for the startup-order caveat on why a topic name must never collide with an existing `queue`-protocol destination).

A subscriber's handler is an **ordinary API endpoint** — `loadControlData`/`execute(request, controlData)`/`emitInsight`, declared in `mappings.json` exactly like any other endpoint. There is no separate script contract, no dedicated binding to call from inside the handler, and no new concept beyond "declare that this endpoint should also receive a copy of every message on this topic."

## 2. Publishing — unchanged

Publishing to a topic uses the exact same `$Queue.publish(destination, message[, replyTo])` your scripts already use for point-to-point messages — see [queue-messaging.md](queue-messaging.md). The only difference between a point-to-point destination and a broadcast topic is on the **receiving** side (who subscribes, and how); publishing code never needs to know which kind of destination it's writing to.

```javascript
var message = $Queue.createMessage(null,                           // technical id, auto-generated if absent
    { orderId: "ORD-123", amount: 4200 },                           // the business event — nothing else
    { tenantId: "acme-corp", correlationId: correlationId });       // metadata — travels separately, §4
$Queue.publish("orders-created", message);
```

The plain-`Map`/object overload (`$Queue.publish(destination, { orderId: "ORD-123", amount: 4200 })`, no `QueueMessage` to construct — see [queue-messaging.md](queue-messaging.md)) works just as well for a topic as long as you don't need to set `tenantId`/`correlationId` metadata (§5); reach for the `QueueMessage` form specifically when you do, exactly as for a point-to-point publish — built with `$Queue.createMessage(id, payload, metadata)` (`id`/`metadata` nullable), never `Java.type("ma.s2m.payos.queue.QueueMessage")`. `destination` must be a plain identifier — only letters, digits, `_`, and `-` (no dots, no NATS-style hierarchical subjects like `orders.created`) — the same `NatsQueueClient.requireDestination` restriction point-to-point destinations already have. `message` is either a `QueueMessage` or a plain object/`Map`; an event's JSON body is the business event only, never an envelope with `path`/`method` fields the way a point-to-point message carries. See [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) for the one new deployment requirement this implies: a `queue`-protocol `servers[]` entry must also exist in this process for `$Queue.publish(...)` to work at all (it writes a Transactional Outbox row, drained by that entry's dispatcher) — the `topic`-protocol entry on its own only lets a process *receive* broadcast deliveries.

## 3. Declaring a static subscription — `topic-subscriptions.json`

Placed in an application's `config/` directory, next to `mappings.json`, merged into that application's effective config the same way every other `config/*.json` file is (see [application-model.md](application-model.md)) — under the `subscriptions` key.

```json
// capabilities/billing/config/topic-subscriptions.json
{
  "subscriptions": [
    { "topic": "orders-created", "path": "/orders/handle-created" },
    { "topic": "orders-cancelled", "path": "/orders/handle-cancelled", "method": "POST" }
  ]
}
```

```json
// capabilities/billing/config/mappings.json — the endpoint itself, ordinary, no roles (§5)
{ "mappings": { "api": { "/orders/handle-created": { "POST": { "handler": "handle-order-created" } } } } }
```

Each entry names an **existing API endpoint** — `path` and optionally `method` (defaults to `POST` if omitted) — the same `(UriTemplate, method)` pair `mappings.json` is already indexed by. The two entries in the first example above are equivalent whether `method` is omitted or written out explicitly: the default is resolved to `"POST"` before anything else (including `groupId` derivation, §3.1) so that an entry's effective identity never depends on whether `method` was spelled out.

### 3.1 `groupId` — why several subscriptions to the same topic don't collide

Every subscription — static or dynamic — gets its own NATS durable consumer, named by a deterministic `groupId`:

- Same application, target implicit (the declaring application itself): `groupId = declaringAppId + "-" + path + "-" + method`.
- Cross-app target (`app` field present, §3.2): `groupId = declaringAppId + "-" + app + "-" + path + "-" + method`.

Two subscriptions on the **same** `topic` with **different** `path`s therefore get two different `groupId`s — two independent delivery groups, each with its own NATS consumer and its own acknowledgment cursor:

```json
{
  "subscriptions": [
    { "topic": "orders-created", "path": "/orders/invoice" },
    { "topic": "orders-created", "path": "/orders/notify-warehouse" }
  ]
}
```

A subscription that repeats the exact same `(topic, app, path, method)` triplet twice **within the same application's own `topic-subscriptions.json`** is a configuration error, rejected at boot with `IllegalStateException` rather than left to collide silently on the broker. Duplicate detection is per-application only — two different applications subscribing to the same `(topic, path, method)` are never a collision, since `groupId` is anchored on the declaring application and always produces two different consumers (§3.2).

**Horizontal scaling is automatic, not something to configure.** If the same application runs on several processes with the same `topic-subscriptions.json`, every process derives the same `groupId` for the same entry and they converge on the same NATS durable consumer — each message is then delivered to only one of those processes (NATS's native pull-consumer load distribution across every process pulling on that same durable), while any *other* delivery group subscribed to the same topic still gets its own independent copy, unaffected.

### 3.2 Subscribing to an endpoint in another application

An optional `app` field (defaulting to the declaring application) targets a different application's endpoint — the same way the point-to-point `Request` envelope's `appId` field already can:

```json
// capabilities/billing/config/topic-subscriptions.json
{ "subscriptions": [{ "topic": "orders-created", "app": "warehouse", "path": "/orders/notify" }] }
```

```json
// capabilities/warehouse/config/mappings.json — the endpoint lives in warehouse, not billing
{ "mappings": { "api": { "/orders/notify": { "POST": { "handler": "notify-warehouse" } } } } }
```

No opt-in is required on the target application's side, same precedent as any other API path being reachable once declared: `Server.processRequest(appId, request)` already resolves the target application by id, and `ResourceLocator` already applies that application's own capability activation, license entitlement, and `extends[]` chain resolution for the `path` — none of this is reconstructed for topics, it is the same mechanism every other transport already goes through.

### 3.3 Dynamic subscription from a script — `$Topic`

In addition to the static declaration above, a script can subscribe/unsubscribe at runtime, without a restart or a file to edit:

```javascript
$Topic.subscribe("orders-created", "/orders/handle-created-dynamic");          // method omitted -> "POST"
$Topic.unsubscribe("orders-created", "/orders/handle-created-dynamic");

// explicit method, and a cross-app target (§3.2):
$Topic.subscribe("orders-created", "warehouse", "/orders/notify", "PUT");
```

`$Topic` is injected into every script unconditionally — API scripts (`ApiResourceHandler`) and hooks (`HookEngine`) alike — the same way `$Logger` always is. Calling `$Topic.subscribe(...)`/`unsubscribe(...)` before any `TopicServer` is configured in this process's `servers[]` (§[configuration/servers.md](../configuration/servers.md#topic-keys-topic)) throws `IllegalStateException` immediately — an explicit rejection, not a silent no-op.

Method overloads:

| Call | Target | `method` |
| --- | --- | --- |
| `subscribe(topic, path)` | calling application | `"POST"` |
| `subscribe(topic, path, method)` | calling application | explicit |
| `subscribe(topic, app, path, method)` | `app` | explicit |
| `unsubscribe(topic, path)` | calling application | `"POST"` |
| `unsubscribe(topic, path, method)` | calling application | explicit |
| `unsubscribe(topic, app, path, method)` | `app` | explicit |

The calling application is always the script's own resolved application — never a parameter a script can supply — so a script can never register a subscription on behalf of an application it doesn't belong to, except through the explicit cross-app `app` parameter (identical reach to the static `app` field, §3.2).

A few properties worth understanding before relying on this:

- **Survives the script that created it, tied to the process instead.** The returned subscription is not attached to the calling script's own execution (which ends long before any message on the topic could arrive) — it is kept in a process-lifetime kernel singleton (`TopicSubscriptionRegistry`), the same registry that owns every statically-declared subscription too. From the moment it's created, a dynamic subscription is indistinguishable from a static one.
- **Idempotent.** Calling `subscribe(topic, path[, method])` again with the same effective tuple from the same application is a no-op — the already-live subscription is returned, nothing is recreated.
- **Not persisted across a restart.** A subscription created with `$Topic.subscribe(...)` does not modify `topic-subscriptions.json` and does not survive a process restart — if it should, declare it statically instead (§3). This is a deliberate v1 decision, not an oversight: PayOS has no generic "application loaded, run this once" hook to re-run such a call automatically on startup.
- **`unsubscribe` only removes what it added.** Calling it against a statically-declared entry is a documented no-op, not an error.

## 4. The script contract — identical to any other API endpoint

No new contract: `loadControlData(request)` / `execute(request, controlData)` / `emitInsight(request, response, payload)`, exactly like every other API endpoint. `request.getJsonBody()` carries the published event; `request.getPath()`/`request.getMethod()` are the ones declared in `topic-subscriptions.json` (or passed to `$Topic.subscribe`), never anything from the message itself. `$DB`/`$PlatformDB`/`$Logger`/`$Queue`/`$Request`/`$Response`/every other binding is available exactly as for any other endpoint, including `atomicityScope` if the `mappings.json` entry declares one.

```javascript
// capabilities/billing/js/handle-order-created.js (mapped to /orders/invoice in mappings.json)
function loadControlData(request) { return {}; }

function execute(request, controlData) {
    var order = request.getJsonBody();
    var topic = request.getContextData().get("topic");
    var correlationId = request.getHeaders().get("X-Correlation-Id");    // or request.getContextData().get("correlationId") — both are set, §5
    $Logger.info("generating invoice for order " + order.orderId + " (topic " + topic + ", correlationId " + correlationId + ")");
    $Response.setStatusCode(200);
    return {};
}

function emitInsight(request, response, payload) { return null; }
```

`TopicServer` adds `topic`, `messageId`, and `deliveryAttempt` to `request.getContextData()` **after** copying every entry of the publisher's metadata (§5) into it — so these three keys are reserved to the topic mechanism and can never be shadowed by a publisher-chosen metadata key of the same name. `deliveryAttempt` is the broker's own redelivery count for this message on this delivery group specifically — `"1"` on a first delivery, higher on a JetStream-driven retry (§6) — useful for a handler that wants to behave differently on a later attempt without inventing and persisting its own counter (there is nowhere safe to put one: `$DB` rolls back together with whatever exception the handler throws, same transaction `$Audit`/`$Queue` share, and raw filesystem access from a script is blocked by the scripting sandbox — see [architecture/scripting-engine.md](../architecture/scripting-engine.md)). The response this endpoint returns is never sent anywhere (there is no `replyTo` for a broadcast) — it only ever decides ack/nack/term (§6).

**`roles` must stay empty on an endpoint reachable via a topic.** The `Request` built for a topic delivery carries no bearer token and no principal — the exact same constraint already documented for a point-to-point queue endpoint. An endpoint with `roles` declared stays usable over HTTP, but is simply never reachable via a topic subscription (there is no principal to satisfy `roles` against); this isn't something to work around — an endpoint meant to be driven by a topic must be public.

## 5. Tenant and correlation metadata

A topic message's JSON body is 100% business payload — unlike a point-to-point envelope, there is no `path`/`method`/`tenantId`/`correlationId` wrapper to read them from. The publisher supplies `tenantId`/`correlationId` explicitly as `QueueMessage` metadata instead — the same metadata channel `$Queue.publish`/`IQueueClient.publish` already carries separately from the payload (originally added for `replyTo`):

```javascript
var message = $Queue.createMessage(null, event, { tenantId: "acme-corp", correlationId: correlationId });
$Queue.publish("orders-created", message);
```

Both spellings are accepted, the same dual resolution `QueueServer` already applies for point-to-point: `tenantId`/`X-Tenant-Id`, `correlationId`/`X-Correlation-Id` (in that priority order). Once resolved, both are exposed **both** ways on the constructed `Request` — in `request.getContextData()` and as real headers (`request.getHeaders().get("X-Tenant-Id")`/`"X-Correlation-Id"`) — so a handler can read either indifferently. `tenantId`, if present, is then resolved/validated by `TenantPolicyService` exactly as for point-to-point; `correlationId`, if absent from both spellings, is generated (`UUID.randomUUID()`). A publisher that supplies no metadata at all therefore produces a message with no `tenantId` (treated as non-multi-tenant) but always with a `correlationId` — generated at delivery time rather than carried through.

Any other metadata key the publisher sets is copied into `request.getContextData()` as-is, with no closed list to maintain on the receiving side — except `topic`/`messageId`/`deliveryAttempt` (§4), which are always set last and can never be overridden this way.

## 6. Delivery, retries, and the dead-letter destination

Success (`processRequest(...)` returns without throwing) → the message is acked. A thrown exception, with retries remaining → the message is nacked, letting JetStream redeliver it later (`AckWait`, standard JetStream redelivery). The maximum attempt count is `maxDeliverAttempts`, a per-process `TopicServer` setting (default `5`) — see [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) — applied identically to every delivery group this `TopicServer` owns.

Once attempts are exhausted on a given message, `TopicSubscriptionRegistry` (1) logs an error and increments `topic.delivery.exhausted` (tagged by `topic`/`group_id` — see [operations/topic-server-operations-v2-2026-11-30.md](../operations/topic-server-operations-v2-2026-11-30.md) for the full metrics catalog entry); (2) republishes the same payload and metadata — plus the failure reason and attempt count — to a dead-letter destination named `sanitize(topic) + "-" + sanitize(groupId) + "-dlq"` (`sanitize` replaces any character outside `[A-Za-z0-9_-]` with `_`, the same alphabet `NatsQueueClient.requireDestination` enforces on a real destination); (3) terminates the message (`term()`, never relying on JetStream's own silent "stops redelivering once `maxDeliver` is reached" behavior). Replaying a dead-lettered message is a manual operation — nothing in this mechanism consumes its own DLQ destination automatically.

Each delivery group has its own JetStream consumer, its own acknowledgment cursor, and therefore its own independent retry/exhaustion behavior — a group whose handler keeps failing never slows down or blocks any other group subscribed to the same topic.

## 7. End-to-end example

Two applications, unaware of each other, each declare their own subscription to the same topic — two independent delivery groups, each receiving its own copy of every message:

```json
// capabilities/billing/config/topic-subscriptions.json
{ "subscriptions": [{ "topic": "orders-created", "path": "/orders/invoice" }] }
```

```json
// capabilities/analytics/config/topic-subscriptions.json
{ "subscriptions": [{ "topic": "orders-created", "path": "/orders/record-event" }] }
```

If `billing` is scaled across three processes, all three load the same `topic-subscriptions.json` and derive the same `groupId` — they form a single shared delivery group, and each `orders-created` message is delivered to only one of the three `billing` processes, while `analytics`, in its own independent delivery group, still receives its own full copy of that same message regardless.

## Next

- [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) — the `servers[]` entry, `maxDeliverAttempts`, and the stream-retention startup-order caveat.
- [operations/topic-server-operations-v2-2026-11-30.md](../operations/topic-server-operations-v2-2026-11-30.md) — running `TopicServer`, metrics, and dead-letter monitoring/replay.
- [architecture/topic-server-class-diagram-v5-2026-11-30.md](../architecture/topic-server-class-diagram-v5-2026-11-30.md) — the full class design and sequence diagrams behind this mechanism.
- [queue-messaging.md](queue-messaging.md) / [queue-setup-guide.md](queue-setup-guide.md) — the unchanged point-to-point mechanism this one sits alongside.
