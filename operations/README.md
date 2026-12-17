# Operations guide

For **operators** running PayOS in production: deployment, bundle encryption, secrets management, observability, and hot reload. This section assumes familiarity with the [architecture](../architecture/README.md) and the [configuration reference](../configuration/README.md).

## Contents

| Topic | Document |
| --- | --- |
| Deploying the runtime and bundles | [deployment.md](deployment.md) |
| Running the notification service daemon | [notification-service.md](notification-service.md) |
| Running the Task Scheduling System (TSS) — standalone or embedded, applying `jobs.json` changes without a restart (reconciliation, hot reload, `sync`), manual trigger from the command line or the secured admin HTTP endpoint, event-driven triggers (`queue`/`dependency`/`file-watch`) started per node and their cluster caveats, standalone-mode license validation and encrypted/token-resolved configuration (since 2026-11-20) | [task-scheduling-system-v25-2026-12-16.md](task-scheduling-system-v25-2026-12-16.md) |
| Starting TSS from A to Z (French) — every prerequisite, the TSS database scripts per vendor, the exact start command (Linux, Windows, extra JDBC driver), expected start-up log lines, and every command-line option, output and exit code | [tss-startup-and-cli-guide-v3-2026-12-16.md](tss-startup-and-cli-guide-v3-2026-12-16.md) |
| TSS standalone smoke-test walkthrough — one worked example against a real bundle, plus 3 findings a real run surfaced (one fixed) | [tss-standalone-smoke-test-walkthrough-v2-2026-10-08.md](tss-standalone-smoke-test-walkthrough-v2-2026-10-08.md) |
| Encrypting/packing bundles (`edc`) | [bundle-encryption.md](bundle-encryption.md) |
| Managing secrets (Vault, rotation, `spm`) | [secrets-management.md](secrets-management.md) |
| Logging, correlation, tenancy, audit | [observability.md](observability.md) |
| Pluggable, durable audit-trail capability | [audit-trail.md](audit-trail.md) |
| Exhaustive Micrometer/Prometheus metrics catalog | [metrics-catalog-v4-2026-11-30.md](metrics-catalog-v4-2026-11-30.md) |
| Running the topic-broadcast (pub/sub) transport (`payos-server-topic`) — deployment, the NATS stream-retention startup-order caveat, metrics, dead-letter monitoring/replay | [topic-server-operations-v2-2026-11-30.md](topic-server-operations-v2-2026-11-30.md) |
| Zero-downtime configuration reload | [hot-reload.md](hot-reload.md) |
| Guide of all CLI tools | [cli-tools-guide.md](./cli-tools-guide.md) |
| `payos-license-generator` setup guide — build, configure, run, collect the target machine's identifier, generate a signed license, scrape its Prometheus `/metrics`, and optionally enable persistence to any JDBC database (H2 by default), verified against a real build and real HTTP requests | [payos-license-generator-setup-guide-v8-2026-11-17.md](payos-license-generator-setup-guide-v8-2026-11-17.md) |

## Related references

- [Configuration reference](../configuration/README.md) — every key.
- [CLI tools](../cli-tools/README.md) — `apm`, `cpm`, `ppm`, `spm`, `edc`, `pdoc`.
- [Build & release](../build-and-release/README.md) — artifacts and versions.

## Operating model at a glance

- The runtime is a single fat JAR (`payos-runtime`) launched with `--bundle-path`.
- A **bundle** is rooted at `payos.json`; that entrypoint points to `configDir`, where the
  runtime configuration files (typically `bootstrap.json`) live alongside applications and
  plugin dirs.
- Services (DB, queue, secrets, webhooks) are **service-adapter JARs** chosen by configuration.
- Configuration changes are picked up live by the [config watcher](hot-reload.md).
- Every request is tenant- and correlation-scoped and audited
  ([observability](observability.md)).
