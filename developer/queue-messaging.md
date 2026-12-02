Created: 2026-10-16
Last updated: 2026-12-02
Version: 7 — supersedes v6: documents that TSS job scripts (`payos-job-scheduler`) now get this same `$Queue` binding too, backed by `$DB`/`$PlatformDB` instead of `atomicityScope` (see [TSS job scripts also get `$Queue`](#tss-job-scripts-also-get-queue)). v6's own change (`$Queue.createMessage(...)`) still applies.

# Queue messaging (`$Queue`)

When a [queue service](../configuration/queue-service.md) connector is registered, scripts receive the `$Queue` binding — a `QueueBinding`. Use it to publish messages to a message-oriented middleware (e.g. NATS) for asynchronous integration. This page covers usage from JavaScript; the connector configuration is in [configuration/queue-service.md](../configuration/queue-service.md), and the queue transport (consuming requests *from* a queue) is in [architecture/extensibility.md](../architecture/extensibility.md).

`QueueBinding` is deliberately narrow, mirroring how `CacheBinding`/`SlidingWindowBinding` narrow their underlying services rather than exposing the raw interface: it exposes only the `publish(...)` family below and `isConnected()`. `subscribe(...)`, `connect(...)`, and `disconnect()` are not exposed at all — see the warning below for why.

## Two distinct concepts

| Concept | Mechanism | Doc |
| --- | --- | --- |
| **Publishing from a script** | `$Queue.publish(destination, message[, replyTo])` | this page |
| **Serving requests delivered over a queue** | the `queue` transport (`payos-server-queue`) | [architecture/extensibility.md](../architecture/extensibility.md) |

This page is about the first: emitting messages from your API logic.

## The `publish(...)` overloads

`IQueueClient.publish(...)` itself has four overloads, but `$Queue` exposes a different set — also four, all destination-based, none of them the legacy implicit-default-topic ones. The two legacy overloads (`publish(message)`, relying on a topic fixed at the connector's own `connect(host, port, topic)` time, and `publish(message, replyTopic)`) were removed from this binding entirely, not merely left available: with no durable `destination` string to route an outbox row by, a call through either could never carry the Transactional Outbox guarantee described below, and a binding where some calls are covered and others silently aren't would be worse than one with a single, consistent family. `IQueueClient` itself still has those two methods — only the script-facing `$Queue` binding dropped them. `IQueueClient` does **not** have a plain-`Map`/object overload at all — only `publish(destination, QueueMessage)` and `publish(destination, QueueMessage, replyTo)` (the latter a `default` method that merges `replyTo` into the message's metadata and delegates to the former); the plain-`Map` ergonomics below are a `$Queue`-only convenience, built on top of `QueueMessage` under the hood by `QueueBinding` itself.

| Method | `message` | Purpose |
| --- | --- | --- |
| `publish(destination, message)` | plain `Map`/object | Simplest form — no `QueueMessage` to construct. `message` is serialized to JSON as the payload; an id is generated for you. |
| `publish(destination, message, replyTo)` | plain `Map`/object | Same, plus sets the `"replyTo"` metadata entry `QueueServer` reads to route a reply (§4.4 of the setup guide). |
| `publish(destination, message)` | `QueueMessage` | Use this when you need to control the message id or pre-populate metadata yourself. Whatever metadata the `QueueMessage` already carries is preserved as-is. |
| `publish(destination, message, replyTo)` | `QueueMessage` | Same, plus sets (or overrides) the `"replyTo"` entry in that `QueueMessage`'s metadata. |
| `createMessage(id, payload, metadata)` | — | Builds the `QueueMessage` the two rows above take — see below. Not a `publish(...)` overload itself. |
| `isConnected()` | — | Whether the underlying client is connected. |

All four `publish(...)` overloads return a `MessageHandle`. The plain-`Map` forms are the ones to reach for by default — reserve the `QueueMessage` forms (built via `createMessage(...)`) for when you need an explicit id or already have metadata to carry over.

```javascript
function execute(request, controlData) {
    // Simplest form: a plain object, no QueueMessage construction.
    var handle = $Queue.publish("payments.events", {
        type: "payment.created",
        id: controlData.id,
        tenant: $Tenant
    });

    return { id: controlData.id, outboxId: handle.getId() };
}
```

Request/reply, using the plain-`Map` form's `replyTo` parameter instead of building metadata by hand:

```javascript
$Queue.publish("orders.created", { orderId: controlData.orderId }, "orders.created.replies");
```

The `QueueMessage` form is still available when you need an explicit message id (e.g. for idempotent consumers) or already have metadata beyond `replyTo`. Build it with `createMessage(id, payload, metadata)` — `payload` is a plain object/map (JSON-serialized the same way the plain-`Map` overloads already do, never a pre-stringified string yourself), `metadata` a plain object/map of scalar values (string/number/boolean — `createMessage` coerces each to `String` itself, rather than leaving that to GraalVM's own object-to-Map interop, which has its own caveats — see [data-access.md](data-access.md)'s `new Date()` note):

```javascript
var message = $Queue.createMessage(controlData.id, { type: "payment.created", id: controlData.id },
    { source: "payments-api" });
$Queue.publish("payments.events", message, "payments.events.replies");
```

Either `id` or `metadata` can be `null` — `createMessage(null, payload, { tenantId: "acme" })` for "don't care about the id", `createMessage(controlData.id, payload, null)` for "no metadata".

## Transactional Outbox: how `publish(...)` actually works

None of the four overloads above call the broker during the request. Each writes a `payos_queue_outbox` row through whichever transaction this endpoint's `atomicityScope` names (`$DB` by default, or `$PlatformDB` for `atomicityScope: "platform"` — see [architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md)), so the publish commits or rolls back together with the rest of your script's database writes. A separate background component (`QueueOutboxDispatcher`, paired with the `queue` transport server) reads that table afterward and performs the real broker publish, retrying until success.

Concretely, this is what the call means:

- **Nothing is sent to the broker if your script's transaction doesn't commit** — a script that calls `publish(...)` and then throws has published nothing, full stop.
- **The call itself doesn't block on broker round-trip latency** — it's a local database write, not a network call to NATS.
- **Delivery happens after the request, not during it.** There is no overload left on `$Queue` for a synchronous, immediate broker call inside the request — if you genuinely need that, call `IQueueClient` directly from Java (outside the script sandbox), understanding you then own the atomicity trade-off yourself.
- **A message can be delivered more than once.** A crash landing between "published to the broker" and "marked dispatched" republishes on the next cycle — your consumer must tolerate an occasional duplicate.
- **The `MessageHandle` returned echoes the outbox row's id**, not a broker-assigned message id — the real broker publish, and whatever id the broker assigns, happens later, out of band.
- **This requires `atomicityScope` to resolve to a configured database.** If the endpoint's `atomicityScope` names a database that isn't configured, every `publish(...)` overload throws `IllegalStateException` immediately rather than publishing unprotected.

`QueueBinding` (`ma.s2m.payos.scripting.QueueBinding`, `payos` repo) exposes only the members
above — no `subscribe(...)`, no `connect(...)`/`disconnect()`. See `IQueueClient.java` and
`QueueMessage.java` for the full underlying interface (relevant if you're implementing a new
`IQueueClient` connector, not for script authors).

> Message delivery through a MoM client is **asynchronous**. Do not assume a synchronous
> callback after `publish`.

> ⚠️ **There is no way to subscribe from a script, by design.** A subscription's lifetime must
> match the *process*, not a single script execution — calling `subscribe(...)` on the underlying
> `IQueueClient` from inside a request-scoped script would capture the JS callback in the
> underlying NATS JetStream `Dispatcher`, which invokes it later, asynchronously, on a broker
> client thread — indefinitely pinning the whole per-request GraalVM `Context` in memory (it is
> never explicitly closed), and the underlying JetStream subscription is durable, so a second
> invocation of the same script would likely fail outright (duplicate durable-consumer name).
> This is exactly why `$Queue` doesn't expose `subscribe(...)` at all. Consuming a queue —
> including receiving a reply on a `replyTo` destination — always means a dedicated
> `payos-server-queue` instance (a `protocol: "queue"` entry in `servers[]`, subscribed exactly
> once at boot, in Java, for the life of the process). See
> [Queue setup guide §4](queue-setup-guide.md#4-configurer-et-utiliser-le-côté-consumer) for the
> consumer-side setup, and
> [§4.4](queue-setup-guide.md#44-réponse-et-pattern-requêteréponse-optionnel) for the correct
> reply pattern.

## TSS job scripts also get `$Queue`

A Task Scheduling System job script (`payos-job-scheduler`) gets this exact same `QueueBinding` as `$Queue`, with one difference: there is no `atomicityScope` to resolve there, so the Transactional Outbox write goes through whichever database binding backs that execution's own write session instead — `$DB` for a tenant-scoped job, `$PlatformDB` for a platform-level one. Everything else above (the overload set, no `subscribe(...)`, the "nothing sent if the transaction doesn't commit" semantics) applies unchanged. See the [TSS developer guide §3](task-scheduler-guide-v24-2026-12-02.md#3-db-platformdb-and-queue--the-full-binding-surface).

## Registration

The queue client is created from configuration at bootstrap and registered with
`PayOSConfig.setQueueClient(client)`, which makes it available as `$Queue`. The shipped
connector is `queue-service-nats` (`type = "nats"`). See
[configuration/queue-service.md](../configuration/queue-service.md).

## Correlation propagation

Carry the request's correlation and tenant identifiers in your message payloads so async
consumers remain traceable to the originating request:

```javascript
var ctx = $Request.getContextData();
$Queue.publish("payments.events", {
    type: "payment.created",
    correlationId: ctx.get("correlationId"),
    tenant: $Tenant,
    payload: controlData
});
```

See [operations/observability.md](../operations/observability.md).

## If `$Queue` is missing

`$Queue` is injected only when a queue client is registered. Configure the
[queue service](../configuration/queue-service.md) and place the `queue-service-nats`
service-adapter JAR on the [service-adapters path](../configuration/extensions-connectors.md).

## Next

- [Architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md) — the full Transactional Outbox mechanism and the dispatcher that drains it.
- [Queue setup guide (de A à Z)](queue-setup-guide.md) — configuring and using both the publisher and consumer sides end to end, with a full worked example.
- [Configuration: queue service](../configuration/queue-service.md)
- [Architecture: extensibility (queue transport & connectors)](../architecture/extensibility.md)
