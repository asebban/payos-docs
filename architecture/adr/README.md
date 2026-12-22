# Architecture Decision Records (ADRs)

An **Architecture Decision Record** captures a significant architectural decision together
with its context and consequences. ADRs are immutable once accepted: to change a decision,
add a new ADR that supersedes the old one.

This index lists the decisions that are already embedded in the PayOS codebase. Each ADR
below is written from the code as it exists today; they document *why* the platform is
shaped the way the [architecture](../README.md) section describes.

## Format

Each ADR follows a short template:

- **Status** — Accepted / Superseded.
- **Context** — the forces and constraints.
- **Decision** — what was decided.
- **Consequences** — the resulting trade-offs.

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [ADR-0001](0001-rigid-core-flexible-guest-layer.md) | Rigid core with a flexible JavaScript guest layer | Accepted |
| [ADR-0002](0002-spi-connectors-for-services.md) | Pluggable services via SPI connectors | Accepted |
| [ADR-0003](0003-transport-agnostic-request-model.md) | Transport-agnostic request/response model | Accepted |
| [ADR-0004](0004-structural-multi-tenancy.md) | Structural multi-tenancy with mandatory tenant/correlation IDs | Accepted |
| [ADR-0005 v3](0005-sandboxed-graalvm-scripting-v3-2026-12-21.md) | Sandboxed GraalVM scripting, deny-by-default; v3 blocks `Java.type()` entirely — `allowHostClassLookup` now denies every class unconditionally, closing the extensions-JAR escape hatch too — and adds the `$Types` binding as the replacement for the narrow legitimate uses scripts had | Accepted |
| [ADR-0005 v2](0005-sandboxed-graalvm-scripting-v2-2026-11-30.md) | Sandboxed GraalVM scripting, deny-by-default; v2 amends enforcement — `allowHostClassLookup`'s denylist, not `allowIO`/`allowCreateThread`/`allowCreateProcess`, is what actually blocks filesystem/thread/process access from `Java.type(...)`, and v1's denylist only ever excluded one class | Amended by v3 |
| [ADR-0005 v1](0005-sandboxed-graalvm-scripting.md) | Sandboxed GraalVM scripting, deny-by-default | Amended by v2 |
| [ADR-0006](0006-distributed-cache-over-sticky-sessions.md) | Distributed shared cache (Redis) over sticky sessions for cross-instance state | Accepted |
| [ADR-0007](0007-distributed-cache-middleware-selection.md) | Distributed cache middleware selection: Valkey over Redis, Dragonfly, Hazelcast/Ignite, NATS JetStream KV, Memcached | Proposed |
| [ADR-0008](0008-audit-trail-delivery-mechanism.md) | Audit trail delivery: buffered queue publish (blocks on backpressure, never drops) + autonomous listener + `IAuditTrailStore`, over local logging, transactional outbox, JetStream-as-store, and CDC | Proposed |
| [ADR-0009 v5](0009-task-scheduling-system-v5-2026-11-13.md) | Task Scheduling System: Quartz clustered scheduler (all job types) + Spring Batch as standard executor for Java batch jobs under a scoped TSS Spring exception; JobRunr, workflow engines, event-driven-only and cron rejected; v4 adds the implemented architecture (jobs-file reconciliation, hot reload, secured manual trigger, tenant provisioning) and a class diagram; v5 adds the generic trigger system (`queue`/`dependency` triggers, TSS's own broker connection) | Proposed |
| [ADR-0009 v1](0009-task-scheduling-system.md) | Centralized, distributed Task Scheduling System (TSS) for operational and business workloads | Superseded by v3 |

> To add a new decision, copy the format above into `NNNN-title.md`, increment the number,
> and add a row here.
