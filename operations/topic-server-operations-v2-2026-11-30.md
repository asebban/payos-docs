Created: 2026-11-30
Last updated: 2026-11-30
Version: 2 — supersedes v1: adds §1's account of `TopicServer` no longer blocking the thread that starts it, and why that matters for `servers[]` ordering — found via a real run, not by the mocked test suite (see [configuration/servers.md's ordering caveat](../configuration/servers.md#ordering-a-blocking-protocol-must-be-last)).

# Running the topic-broadcast (pub/sub) transport

Operating `TopicServer` (module `payos-server-topic`) in production: what it is, how it starts and stops, the metrics it emits, monitoring and replaying its dead-letter destinations, and two startup-order caveats that silently defeat it if missed — one NATS-level (stream retention), one at the `BootServer`/`servers[]` level (thread blocking). This assumes familiarity with [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) and [developer/topic-broadcast-guide-v2-2026-11-30.md](../developer/topic-broadcast-guide-v2-2026-11-30.md).

## 1. What's running

`TopicServer` is a transport, started like any other `servers[]` entry (`protocol: "topic"`), discovered by SPI exactly like `HttpServer`/`TcpServer`/`QueueServer` — no special-casing in `Servers`/`ServerProviderLoader`. It has its own lifecycle (start/stop, its own connection to the broker, its own metrics) but is a thin shim: nearly all real state and behavior — the live `IQueueClient`, every live subscription (static and dynamic alike), and the shared per-message handler — lives in a kernel-side singleton, `TopicSubscriptionRegistry`, used identically by `TopicServer` at boot and by the `$Topic` script binding at runtime. At most one `TopicServer`/`servers[]` `topic` entry is supported per process; a second one fails fast at startup (`IllegalStateException` from the registry's `init(...)`).

On `start()`: connects its own `IQueueClient` (same `type` resolution as `queue-service`, a separate connected instance), hands that connection to `TopicSubscriptionRegistry.init(...)`, then walks every application in the bundle and subscribes each of its `topic-subscriptions.json` entries (`loadBundleSubscriptions()`) — this is also the point where a duplicate `(topic, app, path, method)` triplet within one application's own file fails startup (see [developer/topic-broadcast-guide-v2-2026-11-30.md §3.1](../developer/topic-broadcast-guide-v2-2026-11-30.md)). All of this runs synchronously, so a failure here still propagates as a real exception, caught and logged by `BootServer.startServers()` exactly like any other transport's startup failure.

**`start()` then returns — it does not block the thread that called it.** The "keep the process alive" wait loop runs on a dedicated, non-daemon thread (`"topic-server-wait"`) started just before `start()` returns, not on the caller's own thread. This matters because `BootServer.startServers()` starts every `servers[]` entry *synchronously, one after another, on a single thread* — see [configuration/servers.md's ordering caveat](../configuration/servers.md#ordering-a-blocking-protocol-must-be-last) for the full mechanism and why `queue` (which still blocks its caller forever, a separate, not-yet-fixed `payos-server-queue` issue) must always be the last `servers[]` entry when both are configured together. Earlier builds of `TopicServer` copied `QueueServer`'s blocking pattern directly; a real run with `topic` placed after `queue` in `servers[]` showed the actual symptom: no error anywhere, simply no `TopicServer` log lines at all, because the thread that would have started it never got that far.

On `stop()`: cancels every live subscription handle — static and dynamic, no distinction — shuts down its virtual-thread worker pool (10-second graceful await before a forced `shutdownNow()`), then disconnects the broker connection; this wakes the `"topic-server-wait"` thread via the same `notifyAll()` as before, unchanged by the fix above.

Message processing is deported off the broker's own delivery thread onto a dedicated `Executors.newVirtualThreadPerTaskExecutor()` (one task per message, unbounded in thread count since virtual threads are cheap) specifically so that one slow or blocked delivery group's handler (I/O-bound: `$DB`, `$Queue`, outbound calls) never delays delivery to any other group subscribed to the same topic — concurrency is therefore bounded by downstream resources (DB connection pool, etc.), not by a thread count to size here.

## 2. Deployment

`payos-server-topic` is a `ServerProvider`, not a service adapter — it is resolved via `ServiceLoader<ServerProvider>`/`PayOSConfig.getServerClassLoader()`, a classloader distinct from `service-adapters-dir` (that one is for database/queue/secret/webhook adapters only). In practice this means either an ordinary Maven dependency already shaded into `payos-runtime`, or a JAR dropped into the separate `servers-dir` (see `configuration/json-configuration-reference.md` and [architecture/extensibility.md](../architecture/extensibility.md) for `servers-dir`'s resolution order). Add a `topic`-protocol entry to `servers[]` (see [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) for the full key reference, including `type`/`maxDeliverAttempts`). No other wiring is required — `TopicServer`'s `ServerProvider` is discovered the same way `QueueServerProvider`/`TcpServerProvider`/`HttpServerProvider` already are.

**Publishing into a topic from this same process still requires a `queue`-protocol `servers[]` entry too**, independent of the `topic`-protocol entry — `$Queue.publish(...)` writes a Transactional Outbox row, drained by the dispatcher paired with the `queue` entry, regardless of whether the destination it writes to is a broadcast topic or a point-to-point queue. A process that only ever *subscribes* to topics (never publishes) does not need a `queue` entry; a process that does both needs both entries.

## 3. The stream-retention startup-order caveat

**This is the single most important operational fact about this feature, and it is easy to miss.** A topic's underlying NATS JetStream stream is created lazily, by whichever call reaches that destination name first — `$Topic.subscribe(...)`/a `topic-subscriptions.json` entry creates it with `RetentionPolicy.Limits` (the retention that allows several independent delivery groups), but a `$Queue.publish(...)` call reaching that same destination name first creates it with `RetentionPolicy.WorkQueue` instead (the point-to-point retention, which removes a message from the stream the moment *any one* consumer acks it). Once a stream exists, its retention policy is never changed in place by either code path — only a manual NATS-side stream deletion and recreation fixes it.

**Symptom**: a topic that was supposed to broadcast to several delivery groups instead behaves like point-to-point — only one delivery group ever receives each message, the others see nothing, with no error logged anywhere (JetStream silently removes the message once the first group acks it; the other groups' pull consumers simply never get it).

**Prevention**: for every topic name, make sure at least one subscriber (`topic-subscriptions.json` entry or `$Topic.subscribe(...)` call) exists and has run before the first publish to that exact destination name — in practice, this means `TopicServer` should finish its boot-time `loadBundleSubscriptions()` before any process starts publishing to a newly-introduced topic name. Never reuse a topic name that an existing `queue`-protocol destination already publishes to or consumes from.

**Diagnosis**: inspect the stream directly with the NATS CLI/admin API (`nats stream info <topic>`) and check `Retention`. `Limits` is correct for a broadcast topic; `WorkQueue` means it was created by a publish that beat every subscriber to it.

**Recovery**: delete the stream (`nats stream rm <topic>` — this discards any messages currently queued on it) and let it be recreated correctly by letting a subscriber reach it first this time, then resume publishing. There is no in-place migration.

## 4. Metrics

See [metrics-catalog-v4-2026-11-30.md](metrics-catalog-v4-2026-11-30.md) for the full, exhaustive inventory (every metric name, type, and tag set) — summarized here for the signals that matter operationally:

| Metric | What it tells you |
| --- | --- |
| `payos.topic.connection.state` | Whether this process's `TopicServer`-owned broker connection is currently up. Alert on `== 0` sustained. |
| `payos.topic.messages.consumed` / `payos.topic.consume.duration` | Per-delivery-group throughput and latency, tagged by `topic`/`group_id`/`outcome`. |
| `payos.topic.delivery.exhausted` | **The actual dead-letter signal** — increments exactly once per message that exhausted `maxDeliverAttempts` and was republished to its group's DLQ destination. Alert on any sustained rate; a DLQ publish itself reuses the ordinary JetStream publish metrics (`payos.queue.publishes`/etc., tagged `operation=publish_jetstream`) and is not separately distinguishable there. |
| `payos.queue.subscribe.failures` (`client=nats`, `operation=subscribe_topic`) | A delivery-group subscription failed to establish at startup (or at a later `$Topic.subscribe(...)` call). |
| `payos.queue.nacks` (`operation=consume_topic`) | A delivery attempt failed and was nacked (not yet exhausted) — expected at some background rate for transient failures; a persistently high rate on one `group_id` usually means that group's handler is broken, not the broker. |

## 5. Monitoring and replaying dead-letter messages

There is no dedicated DLQ consumer or admin UI shipped for this mechanism (v1, by design — see [developer/topic-broadcast-guide-v2-2026-11-30.md §6](../developer/topic-broadcast-guide-v2-2026-11-30.md)). A dead-lettered message is published to a plain destination named `sanitize(topic) + "-" + sanitize(groupId) + "-dlq"` with its original payload, original metadata, plus `failureReason` and `deliveredCount` added — inspect and replay it with whatever tooling you already use against an ordinary NATS JetStream destination (the NATS CLI, or a small one-off `payos-server-queue`-style consumer). Because `groupId` is derived deterministically (see [developer/topic-broadcast-guide-v2-2026-11-30.md §3.1](../developer/topic-broadcast-guide-v2-2026-11-30.md)), the exact DLQ destination name for a given subscription is computable ahead of time from its `(topic, app, path, method)` — useful for pre-provisioning a monitoring consumer or an alert rule per subscription rather than discovering DLQ destination names after the fact.

No history table is kept beyond the DLQ message and the structured log line/metric at exhaustion time (§4) — if query-able history of exhausted deliveries becomes a real need, that would be a future extension, not something this mechanism provides today.

## Next

- [configuration/servers.md §Topic keys](../configuration/servers.md#topic-keys-topic) — the `servers[]` entry and its keys.
- [developer/topic-broadcast-guide-v2-2026-11-30.md](../developer/topic-broadcast-guide-v2-2026-11-30.md) — declaring subscriptions, the `$Topic` binding, and the script contract.
- [metrics-catalog-v4-2026-11-30.md](metrics-catalog-v4-2026-11-30.md) — every metric this mechanism emits.
- [architecture/topic-server-class-diagram-v5-2026-11-30.md](../architecture/topic-server-class-diagram-v5-2026-11-30.md) — the full design.
