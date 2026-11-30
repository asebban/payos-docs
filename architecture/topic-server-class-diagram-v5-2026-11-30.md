Created: 2026-11-30
Last updated: 2026-11-30
Version: 5 — supersedes v4: records a fourth implementation correction, also found by a real run against a live broker rather than designed in or caught by the mocked test suite — `TopicServer.start()` no longer blocks its caller forever the way `QueueServer.start()` does, because `BootServer.startServers()` starts every `servers[]` entry synchronously on one thread, and `topic` was placed after `queue` in a real bundle's config (see §3 and [configuration/servers.md's ordering caveat](../configuration/servers.md#ordering-a-blocking-protocol-must-be-last)).

# Topic server — class diagram and behaviors

Design-level class/behavior reference for the topic broadcast mechanism specified in [topic-broadcast-proposal-v2-2026-10-14.md](../../payos-server-queue/docs/topic-broadcast-proposal-v2-2026-10-14.md) (v22, all open questions resolved). This document does not re-justify the design choices — it only fixes the classes, their fields/methods, and the sequences between them, as a direct implementation reference.

**Implemented as of this version** — across `payos-foundation`, `queue-service-nats`, the `payos` kernel, and a new `payos-server-topic` repository/module (own git history, created exactly like `payos-server-queue`/`payos-server-tcp`/`payos-server-http`). Two small deviations from §6 surfaced only once real compilation/tests forced them — both documented in place below rather than silently diverging from this reference: `IQueueClient`'s new `subscribe(...)` overload ended up a default method instead of a required abstract one, and `Acknowledgement` gained a `deliveredCount()` member this document's earlier versions didn't anticipate. Everything else matches this document as originally written. For how to configure, use, and operate this mechanism (as opposed to its design), see [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic), [developer/topic-broadcast-guide-v2-2026-11-30.md](../developer/topic-broadcast-guide-v2-2026-11-30.md), and [operations/topic-server-operations-v2-2026-11-30.md](../operations/topic-server-operations-v2-2026-11-30.md).

**Class budget, by explicit request** : 4 new classes (one of them a thin SPI shim that cannot be avoided, one a thin script-binding shim that cannot be avoided), 1 nested record (not a separate file), and 3 existing classes extended in place. No class exists here purely to hold data or purely to wrap another class with no behavior of its own — every new class earns its place by owning either a lifecycle, a live piece of process state, or an unavoidable SPI contract.

## 1. New classes

| Class | Module / package | Role |
|---|---|---|
| `TopicSubscriptionRegistry` | `payos` kernel, `ma.s2m.payos.topics` | Owns all the real state and behavior: the live `IQueueClient`, the virtual-thread executor, every live `SubscriptionHandle`, `groupId` derivation, the per-message handling (build `Request`, dispatch, ack/nack/term/DLQ) |
| `TopicServer` | `payos-server-topic`, `ma.s2m.payos.servers.impl` | Thin `IServer` lifecycle shim — start/stop — delegating everything substantive to the registry. `start()` itself (connect, `init(...)`, `loadBundleSubscriptions()`) runs synchronously like `QueueServer`'s, but the "keep the process alive" wait loop runs on its own dedicated thread rather than blocking the caller — a correction found necessary by a real run, not designed in from the start (§3) |
| `TopicServerProvider` | `payos-server-topic`, `ma.s2m.payos.servers.providers` | SPI shim implementing `ServerProvider`, `protocol() = "topic"` — unavoidable, mirrors `QueueServerProvider`/`TcpServerProvider`/`HttpServerProvider` |
| `TopicBinding` | `payos` kernel, `ma.s2m.payos.scripting` | Script-facing `$Topic` binding — resolves the calling `appId` from context, exposes the 4+4 `subscribe`/`unsubscribe` overloads from proposal §5.6, each delegating to the registry's one real `subscribe`/`unsubscribe` method |

All the shared logic that proposal §5.6 asked to factor rather than duplicate — groupId derivation, idempotency, the live handle table, the per-message handler — lives in exactly one place, `TopicSubscriptionRegistry`, used identically by the static boot path (`TopicServer`) and the dynamic path (`TopicBinding`). Neither `TopicServer` nor `TopicBinding` contains any message-handling logic of its own.

### 1.1 Class diagram

Solid arrows are the new classes' own relationships (§1); dashed arrows are implementations/dependencies on existing, unmodified types; `IQueueClient`/`Acknowledgement`/`NatsQueueClient` carry a `<<modified>>` stereotype (§6) rather than appearing as plain existing types, since they gain a member here.

```mermaid
classDiagram
    class TopicSubscriptionRegistry {
        -IQueueClient queueClient
        -int maxDeliverAttempts
        -ExecutorService workerExecutor
        -Map~String, SubscriptionHandle~ liveHandles
        +getInstance() TopicSubscriptionRegistry
        +init(queueClient, maxDeliverAttempts)
        +loadBundleSubscriptions()
        +subscribe(callingAppId, topic, app, path, method) SubscriptionHandle
        +unsubscribe(callingAppId, topic, app, path, method) boolean
        -handleDelivery(subscription, message, ack)
        +shutdown()
    }

    class Subscription {
        <<record>>
        +String topic
        +String declaringAppId
        +String targetApp
        +String path
        +String method
        +groupId() String
        +effectiveApp() String
    }

    class TopicServer {
        -IQueueClient queueClient
        -int maxDeliverAttempts
        -boolean running
        +start(host, port)
        +stop()
    }

    class TopicServerProvider {
        +protocol() String
        +create(topicConfig) IServer
    }

    class TopicBinding {
        -TopicSubscriptionRegistry registry
        -String callingAppId
        +subscribe(topic, path)
        +subscribe(topic, path, method)
        +subscribe(topic, app, path, method)
        +unsubscribe(topic, path)
        +unsubscribe(topic, path, method)
        +unsubscribe(topic, app, path, method)
    }

    class ServerProvider {
        <<interface, unmodified>>
        +protocol() String
        +create(config) IServer
    }

    class Server {
        <<abstract, unmodified>>
        +processRequest(app, request) Response
    }

    class IQueueClient {
        <<interface, modified>>
        +subscribe(destination, groupId, maxDeliverAttempts, listener) SubscriptionHandle
        +publish(destination, message) MessageHandle
    }

    class Acknowledgement {
        <<interface, modified>>
        +ack()
        +nack()
        +term()
        +deliveredCount() int
    }

    class NatsQueueClient {
        <<modified>>
        +subscribe(destination, groupId, maxDeliverAttempts, listener) SubscriptionHandle
    }

    class SubscriptionHandle {
        <<interface, unmodified>>
        +cancel()
    }

    class QueueMessage {
        <<unmodified>>
        +getPayload() String
        +getMetadata() Map
    }

    TopicServerProvider ..|> ServerProvider
    TopicServerProvider --> TopicServer : creates
    TopicServer --|> Server
    TopicServer --> TopicSubscriptionRegistry : init() / loadBundleSubscriptions()
    TopicServer o-- IQueueClient : owns connection
    TopicBinding --> TopicSubscriptionRegistry : subscribe() / unsubscribe()
    TopicSubscriptionRegistry o-- IQueueClient : owns connection
    TopicSubscriptionRegistry --> Subscription : builds
    TopicSubscriptionRegistry "1" o-- "many" SubscriptionHandle : liveHandles
    TopicSubscriptionRegistry ..> QueueMessage : handleDelivery()
    TopicSubscriptionRegistry ..> Acknowledgement : ack() / nack() / term()
    NatsQueueClient ..|> IQueueClient
    NatsQueueClient ..> Acknowledgement : creates JetStreamAcknowledgement
```

## 2. `TopicSubscriptionRegistry` (`ma.s2m.payos.topics`)

Singleton with process lifetime, same accessor idiom already used in the kernel for `LicenseContext.getInstance()`.

**Fields**

- `private static volatile TopicSubscriptionRegistry instance` — the singleton.
- `private IQueueClient queueClient` — set once by `init(...)`, `null` until a `TopicServer` has started in this process.
- `private int maxDeliverAttempts` — set once by `init(...)`, the single process-wide retry-count knob (proposal §5.5 — not configurable per subscription, deliberately, to keep this one knob instead of many).
- `private final ExecutorService workerExecutor` — `Executors.newVirtualThreadPerTaskExecutor()`, created once, shut down by `shutdown()`.
- `private final ConcurrentHashMap<String, SubscriptionHandle> liveHandles` — keyed by the derived `groupId`, holds every active subscription, static and dynamic alike, indistinguishable once created.

**Nested record** (not a separate file)

```java
private record Subscription(String topic, String declaringAppId, String targetApp, String path, String method) {
    String groupId() {
        return targetApp == null
            ? declaringAppId + "-" + path + "-" + method
            : declaringAppId + "-" + targetApp + "-" + path + "-" + method;
    }
    String effectiveApp() {
        return targetApp == null ? declaringAppId : targetApp;
    }
}
```

**Methods**

- `static TopicSubscriptionRegistry getInstance()` — lazy-creates the singleton (no live `IQueueClient` until `init(...)` runs).
- `void init(IQueueClient queueClient, int maxDeliverAttempts)` — called once by `TopicServer.start(...)`. Throws `IllegalStateException` if called twice with a client already set (a second `TopicServer` instance in the same process is a configuration error, not a silent override).
- `void loadBundleSubscriptions()` — called once by `TopicServer.start(...)` right after `init(...)`. Iterates `PayOSConfig.settings.get(IApplication.APPLICATIONS)` (proposal §5.2), and for each application reads its own `subscriptions` config block (merged from `topic-subscriptions.json` the same way `mappings.json`/`api` already is). Within a single application's own list, rejects (throws, fails boot) a repeated `(topic, app, path, method)` triplet — duplicate detection is per-application only, since `groupId` already disambiguates across different declaring applications (proposal §5.1). For every surviving entry, calls the private `subscribe(Subscription)` below.
- `SubscriptionHandle subscribe(String callingAppId, String topic, String app, String path, String method)` — the one real entry point, called by both `loadBundleSubscriptions()` (callingAppId = the declaring app read from config) and `TopicBinding` (callingAppId = the calling script's resolved app, never a script-supplied parameter). Resolves `method` to `"POST"` if blank, builds a `Subscription` record, derives its `groupId()`. If `liveHandles` already has that key, returns the existing handle (idempotent, no new NATS subscription — proposal §5.6). Otherwise calls `queueClient.subscribe(topic, groupId, maxDeliverAttempts, this::handleDelivery_boundTo_thisSubscription)` (conceptually — in practice a small lambda capturing the `Subscription`), stores and returns the resulting `SubscriptionHandle`.
- `boolean unsubscribe(String callingAppId, String topic, String app, String path, String method)` — derives the same `groupId`, cancels and removes the handle if present, returns whether anything was actually cancelled (a no-op on a statically-declared or already-absent entry is not an error — proposal §5.6).
- `private void handleDelivery(Subscription subscription, QueueMessage message, Acknowledgement ack)` — the one shared per-message handler, detailed in §4 below.
- `void shutdown()` — cancels every entry in `liveHandles`, clears the map, shuts down `workerExecutor` (`shutdown()`/`awaitTermination`/`shutdownNow()`, same pattern as `NotificationQueueConsumer.workerExecutor`), clears `queueClient`. Called once by `TopicServer.stop()`.

## 3. `TopicServer` (`ma.s2m.payos.servers.impl`, `payos-server-topic`)

Extends `Server` (the same abstract base `QueueServer` extends), so `processRequest(...)` is inherited, not reimplemented.

**Fields**

- `private final IQueueClient queueClient`
- `private final int maxDeliverAttempts`
- `private volatile boolean running`

**Methods**

- `TopicServer(IQueueClient queueClient, int maxDeliverAttempts)` — constructor, mirrors `QueueServer`'s shape.
- `void start(String host, int port)` — connects `queueClient`, calls `TopicSubscriptionRegistry.getInstance().init(queueClient, maxDeliverAttempts)` then `.loadBundleSubscriptions()` synchronously (a failure anywhere in this sequence still throws and propagates normally), sets `running = true`, then starts a dedicated, non-daemon thread (`"topic-server-wait"`) that blocks on the wait-lock for the rest of the process lifetime — and **returns**, rather than blocking the calling thread the way `QueueServer.start(...)` does. **Found necessary by a real run, not designed in from the start**: `BootServer.startServers()` starts every `servers[]` entry synchronously on a single thread, so a `start()` that never returns (as an earlier version of this method, copied verbatim from `QueueServer`, did) silently prevents every entry declared after it in `servers[]` from ever starting — no error, no log line, nothing. See [configuration/servers.md's ordering caveat](../configuration/servers.md#ordering-a-blocking-protocol-must-be-last). `QueueServer` itself still has this latent bug as of this writing (out of scope here — a `payos-server-queue` fix, not a `payos-server-topic` one) — worked around operationally by always placing `topic` before `queue` in `servers[]`, never the other way around, now that `topic` no longer needs to be last.
- `void stop()` — sets `running = false`, calls `TopicSubscriptionRegistry.getInstance().shutdown()`, disconnects `queueClient`, releases the wait-lock (waking the `"topic-server-wait"` thread, which then exits).

Nothing else. No per-message logic, no `parseRequest`, no ack/nack — all of that lives in the registry.

## 4. `TopicServerProvider` (`ma.s2m.payos.servers.providers`, `payos-server-topic`)

```java
public final class TopicServerProvider implements ServerProvider {
    @Override public String protocol() { return "topic"; }
    @Override public IServer create(Map<String, Object> topicConfig) throws UnableToStartServerException {
        IQueueClient queueClient = QueueClients.create(getString(topicConfig, "type"));
        int maxDeliverAttempts = getInt(topicConfig, "maxDeliverAttempts", 5);
        return new TopicServer(queueClient, maxDeliverAttempts);
    }
}
```

Declared in `payos-server-topic/src/main/resources/META-INF/services/ma.s2m.payos.servers.ServerProvider` (one line, this class's fully-qualified name) — exactly the SPI wiring already settled in proposal §5.2.

## 5. `TopicBinding` (`ma.s2m.payos.scripting`, `payos` kernel)

Constructed per-request by `ApiResourceHandler`/`HookEngine.injectCommonBindings`, exactly like `QueueBinding`, and injected as `$Topic`.

**Fields**

- `private final TopicSubscriptionRegistry registry` — `TopicSubscriptionRegistry.getInstance()`, resolved once in the constructor.
- `private final String callingAppId` — resolved by the caller (`ApiResourceHandler`) from the current request's application, never from a script argument (proposal §5.6).

**Methods** — each a one-line delegation, `method` overloads resolving to `null`/`"POST"` default, `app` overloads resolving to `null`/`callingAppId`:

```java
public void subscribe(String topic, String path) { subscribe(topic, path, null); }
public void subscribe(String topic, String path, String method) { registry.subscribe(callingAppId, topic, null, path, method); }
public void subscribe(String topic, String app, String path, String method) { registry.subscribe(callingAppId, topic, app, path, method); }
public void unsubscribe(String topic, String path) { unsubscribe(topic, path, null); }
public void unsubscribe(String topic, String path, String method) { registry.unsubscribe(callingAppId, topic, null, path, method); }
public void unsubscribe(String topic, String app, String path, String method) { registry.unsubscribe(callingAppId, topic, app, path, method); }
```

If `registry` has no live `IQueueClient` yet (no `TopicServer` configured in this process's `servers[]`), `registry.subscribe(...)` throws `IllegalStateException` immediately — an explicit rejection rather than a silent no-op, same posture `QueueBinding` already takes when `atomicitySession` is `null`.

## 6. Existing classes extended, not new ones added

- **`IQueueClient`** (`payos-foundation`) — one new member, broker-agnostic (plain `int`, no NATS type leaking through): `subscribe(String destination, String groupId, int maxDeliverAttempts, AckMessageListener listener)`. Implemented as a **default** method throwing `UnsupportedOperationException` (overridden only by `NatsQueueClient`), not a required abstract one as originally sketched — a required abstract method would have broken roughly a dozen unrelated `IQueueClient` test fakes across other modules (`payos-job-scheduler`, `payos-service-notification`, `payos-analytics-queue`, `payos-notification-connector`, ...) for a capability none of them exercise; a default with a clear rejection keeps them compiling unchanged. A further default overload, `subscribe(String destination, String groupId, AckMessageListener listener)`, delegates with `maxDeliverAttempts = -1` (unlimited), so the point-to-point path (§2 of the proposal) is untouched.
- **`Acknowledgement`** (`payos-foundation`) — two new members, alongside the existing `ack()`/`nack()`: `void term() throws Exception;` (a broker without a distinct terminal concept may implement it as `ack()` — drop, no further redelivery — rather than `nack()`, which would imply another retry); and `default int deliveredCount() throws Exception { return 1; }`, added during implementation once it became clear `TopicSubscriptionRegistry.handleDelivery` needs a broker-agnostic way to read the current attempt count (§7.2 steps 7-8) without depending on jnats's `Message.metaData()` directly — a gap this document's original version didn't foresee (its class diagram only listed `ack`/`nack`/`term`). Only `NatsQueueClient`'s `JetStreamAcknowledgement` overrides it, as `(int) message.metaData().deliveredCount()`; `term()`, unlike this one, had to become a small required addition to the three existing test-fake `Acknowledgement` implementations (a far smaller blast radius than `IQueueClient`'s change, so kept as a required method rather than defaulted).
- **`NatsQueueClient`** (`queue-service-nats`) — implements the new `subscribe(destination, groupId, maxDeliverAttempts, listener)` overload using jnats 2.17's simplified pull-consumer API (`Connection.getStreamContext(...)` → `StreamContext.createOrUpdateConsumer(...)` → `ConsumerContext.consume(MessageHandler)`), confirmed against the jnats 2.17.0 source rather than assumed: `Limits` retention (proposal §4) for the stream, a **pull** durable consumer named `destination + "-" + groupId`, `ConsumerConfiguration.builder().maxDeliver(maxDeliverAttempts)` when `maxDeliverAttempts > 0` (`<= 0` is correctly omitted on the wire by the client library itself, meaning unlimited — no special-casing needed). This pull consumer never touches the shared push `Dispatcher` the existing `subscribe(destination, AckMessageListener)` reuses — it manages its own dispatch thread, returned as a `MessageConsumer` whose `stop()` + `close()` back the returned `SubscriptionHandle.cancel()`. `JetStreamAcknowledgement` (its existing nested class) gains `term()` (`message.term()`) and `deliveredCount()` (`(int) message.metaData().deliveredCount()`). `ensureStream(...)` gained a `RetentionPolicy` parameter so it can create a `Limits` stream for this new path while the two existing callers keep creating `WorkQueue` streams exactly as before. **A third correction a real end-to-end run against a live NATS broker found that the mocked test suite could not** (same category of gap as [job-scheduler-class-diagram-v24-2026-11-15.md §17.9](job-scheduler-class-diagram-v24-2026-11-15.md)): the durable consumer name was originally built as `destination + "-" + groupId` with `groupId` used as-is. `groupId` is kernel-derived from a `path` (`declaringAppId + "-" + path + "-" + method`), and a `path` always starts with `/` — NATS rejects `/`/`.`/`*`/`>`/whitespace in a consumer name outright, so every single topic subscription failed to start against a real broker (`Failed to subscribe to topic '...'`, a message that itself hid the real jnats-level cause because `TopicServer.start()`'s catch block logged only `e.getMessage()`, not `e` itself — fixed alongside). Fixed by sanitizing `groupId` the same way (`[^A-Za-z0-9_-]` → `_`) `TopicSubscriptionRegistry.sanitize(...)` already sanitizes `topic`/`groupId` for the dead-letter *destination* name (proposal §5.5) — but as a **separate** sanitization, deliberately not a shared helper: this one is a NATS durable-naming constraint specific to this connector, not a broker-agnostic one `IQueueClient.subscribe(...)`'s contract should encode.

## 7. Behaviors

### 7.1 Boot

1. `BootServer`/`Servers` resolves `TopicServerProvider` via SPI (§4), calls `create(topicConfig)`.
2. `TopicServer.start(host, port)` connects its `IQueueClient`, then `TopicSubscriptionRegistry.getInstance().init(queueClient, maxDeliverAttempts)`.
3. `loadBundleSubscriptions()` walks every application of the bundle, validates each application's own subscription list for duplicates, and calls `subscribe(...)` for every surviving entry — each becomes a live `SubscriptionHandle` in `liveHandles`.
4. `TopicServer` starts a dedicated thread that blocks on the wait-lock for the rest of the process lifetime, and `start()` returns — unlike `QueueServer`, whose equivalent method never returns at all (§3).

### 7.2 Per-message delivery — `TopicSubscriptionRegistry.handleDelivery(subscription, message, ack)`

Runs inside a virtual thread submitted to `workerExecutor`, never on the NATS `Dispatcher` thread (proposal §5.2).

1. Parse `message.getPayload()` as `Map<String, Object>` (Jackson). Parse failure → `ack.term()` immediately (not a transient error, redelivering it would fail identically every time) and return.
2. Build the `Request`: `path`/`method` from `subscription`, `app` = `subscription.effectiveApp()`, `body` = the re-serialized event JSON.
3. Copy every entry of `message.getMetadata()` into `request`'s context data and, for `tenantId`/`correlationId` specifically (resolved under either spelling — bare or `X-Tenant-Id`/`X-Correlation-Id`, proposal §5.5), also set them as real `Request` headers (`Request.HEADER_TENANT_ID`/`HEADER_CORRELATION_ID`). Generate a `correlationId` if neither spelling was present.
4. Add `topic`/`messageId` to the context data **after** the metadata copy, so they can never be shadowed by publisher-supplied metadata (proposal §5.3).
5. Call `Server.processRequest(request's app, request)`.
6. No exception → `ack.ack()`.
7. Exception, `message.metaData().deliveredCount() < maxDeliverAttempts` → `ack.nack()`.
8. Exception, `deliveredCount() >= maxDeliverAttempts` (last allowed attempt) → log an error-level entry and increment `PayOSMetrics` counter `topic.delivery.exhausted` (tagged `topic`/`groupId`; the log line carries `topic`/`groupId`/`messageId`/attempt count/exception message, **never the raw event body** — a future need to log a payload excerpt must go through `SensitiveFieldMasker`, not a bespoke denylist), then `queueClient.publish(sanitize(subscription.topic()) + "-" + sanitize(subscription.groupId()) + "-dlq", message)`, then `ack.term()`.

### 7.3 Dynamic subscribe/unsubscribe

1. A script calls `$Topic.subscribe(topic, path[, method])` or the cross-app 4-arg form.
2. `TopicBinding` resolves the omitted `method`/`app` defaults and calls `TopicSubscriptionRegistry.subscribe(callingAppId, topic, app, path, method)`.
3. The registry derives the same `groupId` a static entry with the same effective tuple would derive. If already present in `liveHandles` (whether created statically or dynamically before), returns the existing handle — no new NATS subscription, no error.
4. Otherwise, it creates one exactly as §7.1 step 3 does for a static entry, and stores it in the **same** `liveHandles` map. From this point on the subscription is indistinguishable from a static one, and is not tied to the calling script's own execution, which has already ended by the time any message arrives (proposal §5.6).
5. `$Topic.unsubscribe(...)` derives the same key and cancels/removes it if present; a no-op on a statically-declared or already-absent entry.

### 7.4 Shutdown

`TopicServer.stop()` → `TopicSubscriptionRegistry.shutdown()`: cancel every live handle (static and dynamic alike — there is no distinction to preserve), shut down `workerExecutor`, disconnect the queue client.

## 8. Explicitly not built

- No per-subscription `maxDeliverAttempts` override — one process-wide value (§2), to keep a single knob.
- No DLQ replay tooling — republishing from a `*-dlq` destination back to the original one is a manual operational action.
- No persistence for dynamic subscriptions across a restart — accepted for v1 (proposal §5.6/§9, decided).
- No new history table for topic deliveries — `PayOSMetrics` + `$Logger` only, same v1 posture as the rest of the proposal.
