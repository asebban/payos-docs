Created: 2026-10-06
Last updated: 2026-12-16
Version: 26 — supersedes v25: documents the new `file-watch` trigger type (§2) — a job now fires when a matching file appears in a watched, polled directory, with a size-stability check so a file still being written or copied in is never picked up mid-write; added its row to the trigger-types table, a `file-watch` subsection alongside `queue`/`dependency`, and its `$Trigger.getPayload()`/`getEventId()`/`getTriggeredBy()` shapes. v25's `$Rules` binding still applies.

# Task Scheduling System: developer guide

A self-contained, start-to-finish guide to writing and configuring job scripts for the Task Scheduling System (`payos-job-scheduler`, "TSS") — a Quartz-backed, clustered scheduler that fires your script on a cron schedule, separate from the HTTP/TCP/queue request path the rest of this guide otherwise covers. This page covers everything you need as a developer: how to configure TSS itself, where your job's own configuration lives, every field your script's `execute(context)` function can use, a realistic batch-job example, and what happens to an execution that your script never even gets to run. The condensed config-key reference (for a quick lookup once you already know this material) is [configuration/task-scheduling-system-v15-2026-12-16.md](../configuration/task-scheduling-system-v15-2026-12-16.md); the full day-2 operational picture (clustering, deployment modes, starting/stopping) is [operations/task-scheduling-system-v25-2026-12-16.md](../operations/task-scheduling-system-v25-2026-12-16.md).

## 1. Configuring TSS itself (`tss-config.json`)

TSS is its own standalone deployable — it does **not** read `bootstrap.json` or go through `PayOSConfig`. Its own config file (default `tss-config.json`, overridable via the `TSS_CONFIG_FILE` environment variable or system property) is resolved relative to `--scheduler-base-dir` (the directory you pass when launching `payos-job-scheduler`'s own jar; defaults to the process's working directory) unless it is an absolute path. Builds before 2026-11-09 resolved it against the working directory: a file found only there is still used, with a `WARN` asking to move it. When no file is found, TSS logs `No TSS config file at '<path>'` and reads every value from environment variables and system properties. Full start-up procedure: [operations/tss-startup-and-cli-guide-v3-2026-12-16.md](../operations/tss-startup-and-cli-guide-v3-2026-12-16.md).

Every key below resolves across three tiers, in priority order: **environment variable** → **system property** (same name) → **a field in `tss-config.json`**, nested under the block named below. The first tier with a non-blank value wins — so you can override any single field with an env var without touching the file at all, which is exactly how you'd keep `TSS_DB_PASSWORD` out of the file entirely (see below).

### `database` block

TSS's own isolated schema (Quartz's own `QRTZ_*` tables, plus `tss_job_execution` — the history table this guide's §9 covers). **Never** a tenant or platform database — those are resolved separately (§2).

| Key | JSON field | Default | Effect on scheduler behavior |
| --- | --- | --- | --- |
| `TSS_DB_URL` | `dbUrl` | *(required)* | Where TSS's own schema lives. Every clustered node must point at the **same** database — this is literally how Quartz clustering works (nodes coordinate through shared rows in this database, not through talking to each other directly). |
| `TSS_DB_USER` | `dbUser` | *(none)* | Username for the connection above. |
| `TSS_DB_PASSWORD` | `dbPassword` | *(none)* | Password. The environment variable wins priority either way; if it must live in the file, write `"dbPassword": "${TSS_DB_PASSWORD}"` rather than a literal value — see [§14](#14-secrets-encrypted-config-and-license-validation-standalone-mode). |
| `TSS_DB_DRIVER` | `dbDriver` | *(required)* | JDBC driver class, e.g. `org.postgresql.Driver`. |
| `TSS_DB_VENDOR` | `dbVendor` | *(generic ANSI SQL)* | `postgresql` selects Quartz's own `PostgreSQLDelegate`, `oracle` its `OracleDelegate`. PostgreSQL needs its own delegate, not an optional optimization: the generic delegate reads/writes `JOB_DATA` via `getBlob()`/`setBinaryStream()`, and pgjdbc's BLOB support assumes an `oid` (large-object reference) column — against a real `bytea` column it tries to parse the stored job-data bytes as a numeric id and fails with `PSQLException: Bad value for type long`. Any other value (including leaving it unset — in practice H2) falls back to Quartz's generic `StdJDBCDelegate`, which is fine for H2/most truly generic ANSI-SQL databases. |
| `TSS_DB_SCHEMA` | `dbSchema` | *(none)* | Schema name, if your database uses a non-default one. Affects the table-name prefix Quartz uses internally for every `QRTZ_*` table lookup. |
| `TSS_DB_MAX_POOL_SIZE` | `dbMaxPoolSize` | `5` | Size of TSS's own connection pool. This is the **same** pool `JobExecutionRepository` (the history-table DAO) and the per-tenant quota guard both reuse — it is not only for Quartz's own internal locking traffic. Too small a pool under heavy concurrent job load can itself become a bottleneck independent of `threadCount` below. |

### `scheduler` block

| Key | JSON field | Default | Effect on scheduler behavior |
| --- | --- | --- | --- |
| `TSS_SCHEDULER_INSTANCE_NAME` | `schedulerInstanceName` | `TSS-Cluster` | Every node that should cluster together (share job registration, fail over for each other) **must** use the identical value. A node with a different `instanceName` is a completely separate, independent scheduler — even if it points at the exact same database, it will not coordinate with the others at all. This is the single most common cause of "I have 3 nodes but they're not clustering" misconfigurations. |
| `TSS_THREAD_COUNT` | `threadCount` | `5` | How many job executions this **one node** can run truly concurrently. If more triggers fire than there are free threads, Quartz queues the extra ones; if a queued trigger waits long enough that its scheduled fire time falls outside Quartz's misfire threshold, **it becomes a genuine misfire** (see §10) even though nothing actually failed — the node was just busy. If your jobs routinely overlap or you see unexpected `MISFIRE` rows, raising this (or adding nodes) is usually the fix, not adding more quota headroom. |
| `TSS_MAX_CONCURRENT_EXECUTIONS_PER_TENANT` | `maxConcurrentExecutionsPerTenant` | `0` (disabled) | Global default for the per-tenant concurrency quota — §8 covers this in full. |
| `TSS_MAX_PARALLEL_WORKERS_PER_JOB` | `maxParallelWorkersPerJob` | `4` | Ceiling on how many worker threads a single `$Parallel.forEach` call may use to fan a **single execution's own batch** out — a completely different knob from the per-tenant quota above: that one limits how many whole job executions a tenant may have running at once, this one limits how much fan-out happens *inside* one of them. See §4. |
| `TSS_METRICS_HTTP_PORT` | `metricsHttpPort` | `0` (disabled) | **Standalone mode only** — see §12 for why. A positive value starts a tiny Prometheus scrape HTTP server on that port. |
| `TSS_HOT_RELOAD_ENABLED` | `hotReloadEnabled` | `true` | Applies your edits to `jobs.json`/`custom-jobs.json`/`platform-jobs.json` (new job, cron expression, `parallelizable`, `arguments`, removed job) about 2 s after you save, without restarting TSS. A brand-new tenant still needs a restart. See [operations §Changing jobs without a restart](../operations/task-scheduling-system-v25-2026-12-16.md#changing-jobs-without-a-restart). |

### Full `tss-config.json` example

```json
{
  "database": {
    "dbUrl": "jdbc:postgresql://db.internal:5432/tss",
    "dbUser": "tss_svc",
    "dbDriver": "org.postgresql.Driver",
    "dbVendor": "postgresql",
    "dbSchema": "tss",
    "dbMaxPoolSize": 10
  },
  "scheduler": {
    "schedulerInstanceName": "TSS-Cluster",
    "threadCount": 10,
    "maxConcurrentExecutionsPerTenant": 20,
    "maxParallelWorkersPerJob": 4
  },
  "jobs": {
    "rootDir": "jobs",
    "payosConfigFile": "payos.json"
  }
}
```

`dbPassword` is deliberately absent — set `TSS_DB_PASSWORD` as an environment variable at launch instead, or reference `"${TSS_DB_PASSWORD}"` in the file itself (see [§14](#14-secrets-encrypted-config-and-license-validation-standalone-mode)).

### `jobs` block — where your job files live

| Key | JSON field | Default | Effect |
| --- | --- | --- | --- |
| `TSS_JOBS_ROOT_DIR` | `rootDir` | `jobs` | The directory TSS walks for your job definitions — §2 covers its exact layout. Resolved relative to `--scheduler-base-dir`. |
| `TSS_PAYOS_CONFIG_FILE` | `payosConfigFile` | `payos.json` | The PayOS config file TSS reads your tenant's database credentials from — **standalone mode only**. Tenants contributed by a PayOS config loader plugin (e.g. `tenant-config-loader-database`, which declares tenants from a registry table in the platform database) are picked up too, exactly as the runtime sees them — see the [operations guide](../operations/task-scheduling-system-v25-2026-12-16.md#tenant-and-platform-database-resolution). In embedded mode (TSS running inside `payos-runtime`), this is never read; TSS reuses the host's already-loaded tenant configuration directly, so this key has no effect there at all. |

### Running TSS locally to try your script

```bash
cd payos-job-scheduler
mvn clean package
java -jar target/payos-job-scheduler-<version>-standalone.jar --scheduler-base-dir /path/to/your/test/bundle
```

To run your job right away instead of waiting for its cron expression, fire it manually from a second terminal while the scheduler runs — it executes once, with every rule of a scheduled run:

```bash
java -jar target/payos-job-scheduler-<version>-standalone.jar --scheduler-base-dir /path/to/your/test/bundle \
  trigger --tenant acme-corp --script jobs/reconciliation.js
```

Use `--platform` instead of `--tenant` for a platform-level job, and `list` to see every scheduled job with its next fire time. The same operations exist as a secured HTTP endpoint — see [operations §Administration](../operations/task-scheduling-system-v25-2026-12-16.md#administration-manual-trigger-sync-and-list).

`--scheduler-base-dir` is the one directory everything else (`tss-config.json`, `jobs/`, your script files, the PayOS config file) is resolved relative to. For local testing, H2 works fine as `TSS_DB_VENDOR` (or just omit it).

## 2. Configuring jobs for a tenant — file conventions

Every job TSS can fire is declared in one of three file types, all under `TSS_JOBS_ROOT_DIR` (default `jobs/`):

```
jobs/
├── platform-jobs.json              ← platform-level jobs (no tenant owner)
├── platform-rules/                 ← shared .drl files, folded into every tenant's $Rules too
│   └── *.drl
├── template.json                   ← optional model for a new tenant's jobs.json
├── acme-corp/
│   ├── jobs.json                   ← acme-corp's own jobs, editor-provided baseline
│   ├── custom-jobs.json            ← acme-corp's own overrides/additions (optional)
│   └── rules/                      ← acme-corp's own .drl files for $Rules (optional)
│       └── *.drl
└── beta-inc/
    └── jobs.json
```

- **One subdirectory per tenant**, named exactly as the tenant id. TSS walks every immediate subdirectory of the jobs root and treats each as a tenant — a directory literally named `platform` is rejected (that name is reserved).
- **`jobs.json`** — a tenant's own baseline job set. This is where you register a new job for a tenant in the normal case.
- **`custom-jobs.json`** (optional, same directory) — for overriding or adding to what `jobs.json` already declares, without editing that file directly. Loaded *after* `jobs.json`; a matching `scriptPath` is replaced, a new one is added. Every entry here must declare a `tenant` field matching the directory exactly, or it's rejected.
- **`template.json`** (optional, at the jobs root) — the model for new tenants. At startup, hot reload and `sync`, TSS creates `jobs/<tenantId>/` for every tenant declared in the PayOS configuration (`multitenancy.tenants`) that doesn't have one yet, with a `jobs.json` made from this file, every `{{tenantId}}` replaced by that tenant's id (e.g. `"arguments": {"folder": "/exports/{{tenantId}}"}`) — so declaring a tenant in PayOS is enough to give it its default jobs. An existing tenant directory is never touched, and editing `template.json` later doesn't change tenants already created. The new tenant's jobs are scheduled at the next restart (§ operations, [Safety rules](../operations/task-scheduling-system-v25-2026-12-16.md#safety-rules)).
- **`platform-jobs.json`** (optional, at the jobs root, not nested in any tenant directory) — jobs with no tenant owner at all. Only `platform-jobs.json` jobs get the read+write `$PlatformDB`; every tenant job's `$PlatformDB` is read-only (§3). A platform-level job also never gets `$Parallel` at all — see §4.
- **`rules/*.drl`** (optional, per tenant directory) and **`platform-rules/*.drl`** (optional, at the jobs root) — back `$Rules`, entirely independent of the kernel's own per-application rule bases and of `jobs.json`/`custom-jobs.json` themselves (a tenant with no job entries at all can still have a compiled rule base, and vice versa). See §3's `$Rules` entry for the full picture, including how `platform-rules` is folded into every tenant's own merged rule base.

Only `implementation.type: "script"` entries are loaded — a Java-class job is not a supported entry type. Each entry's `triggers` array is parsed independently per trigger `id`: an entry with an unknown trigger type, an invalid option, two triggers sharing an `id`, or the old single `trigger: {...}` object (removed, not deprecated — see below) is rejected as a whole, with a warning naming the problem; every other entry in the same file still loads.

### `jobs.json` — full schema

| Field | Required | Effect |
| --- | --- | --- |
| `maxConcurrentExecutions` | No | Top-level, sibling to `jobs` — this tenant's own override of the global concurrency quota. §8 covers this in full. |
| `jobs[].id` | Yes | Log-display identifier only. The job's real unique key is `(tenantId, scriptPath)`, not `id` — two different tenants (or a tenant and the platform) can reuse the same `id` with no conflict. |
| `jobs[].implementation.type` | Yes | Must be `"script"`. |
| `jobs[].implementation.script` | Yes | The script path. Resolved at execution time against a **shared, flat script pool** under the scheduler base directory — not nested per tenant. Two tenants can declare the exact same `script` path; they read the identical file, scheduled independently, each against their own `$DB`. |
| `jobs[].implementation.mappingFiles` | No | Array of Hibernate mapping files this job's script needs on `$DB`. A tenant's *effective* mapping-file set is the union across every one of that tenant's jobs — declare only what this specific job touches, you don't need to repeat mappings another of the tenant's jobs already declared. An entry that is not a file on disk is loaded as a classpath resource, including from the connector JARs of the PayOS `service-adapters-dir` — so a mapping shipped in a connector is declared by its resource path, e.g. `mappings/PayosAuditEvent.hbm.xml`. |
| `jobs[].triggers` | No | An array of triggers — what makes the job run. Absent or empty: the job exists but only runs when triggered by hand. Each entry needs a `type` and, for every type but the implicit `manual` one, an `id` unique within the job (defaults to `<type>-<index>`, e.g. `cron-0`, when omitted). See **Trigger types**, right below. |
| `jobs[].arguments` | No | A free-form JSON object handed to your script as `context.getArguments()` — see §6.1. Absent means an empty object; anything that isn't a JSON object is logged and ignored (the job itself still registers). |
| `jobs[].parallelizable` | No (default `true`) | **A completely different concurrency control from the quota in §8 — don't conflate them, and don't confuse it with `$Parallel` (§4) either; this is about whether the same job can have two whole executions running at once, not about fanning a batch out within one execution.** `false` makes Quartz guarantee this *one specific job* (`(tenantId, scriptPath)`) never runs twice at once, cluster-wide: if a trigger fires while the previous execution is still running, Quartz holds it until that execution finishes, then runs it — never rejected outright. If the hold lasts longer than Quartz's misfire threshold (60 s, Quartz's default, not overridden by TSS), that slot is recorded as a `MISFIRE` (§10) and Quartz then fires the job **once** to catch up — several slots missed during one very long execution collapse into a single catch-up run, not one run per missed slot. (Internally: `false` schedules the job as `ExclusiveScriptJob`, annotated `@DisallowConcurrentExecution`; `true`/omitted uses the plain `ScriptJob`.) The same script under two *different* tenants is two different jobs and is never serialized by this flag. The quota in §8, by contrast, is a per-**tenant** cap across *all* that tenant's jobs together, and a rejection under quota is an outright `QUOTA_REJECTED` — never queued, never retried automatically. |

```json
{
  "maxConcurrentExecutions": 3,
  "jobs": [
    {
      "id": "reconciliation-daily",
      "implementation": {
        "type": "script",
        "script": "jobs/reconciliation.js",
        "mappingFiles": ["/opt/payos-tss/model/Invoice.hbm.xml"]
      },
      "triggers": [{ "id": "cron", "type": "cron", "expression": "0 0 2 * * ?" }],
      "parallelizable": false,
      "arguments": { "batchSize": 100, "statuses": ["pending", "retry"] }
    },
    {
      "id": "cleanup-hourly",
      "implementation": { "type": "script", "script": "jobs/cleanup.js" },
      "triggers": [{ "id": "cron", "type": "cron", "expression": "0 0 * * * ?" }],
      "parallelizable": true
    }
  ]
}
```

### Trigger types

Every job can declare any number of triggers, of any mix of the seven types below — a report job firing both nightly on a cron schedule and the moment an upstream job finishes is one job with two trigger entries, not two jobs. `manual` is special: it's added automatically to every job that doesn't declare it, so you only write it out to change its default options (`enabled`/`allowArguments`, below). The others only ever run if you declare them.

| Type | Options | Family |
| --- | --- | --- |
| `cron` | `expression` (required, standard Quartz cron syntax), `timeZone` (default: the server's) | Temporal — Quartz itself tracks the schedule. |
| `interval` | `every` (required, ISO-8601 duration, at least `PT1S`) | Temporal. |
| `once` | `at` (required, ISO-8601 date-time). A date already in the past is never scheduled. | Temporal. |
| `manual` | `enabled` (default `true`), `allowArguments` (default `false`) | Event-driven — fires on a CLI/admin-endpoint request, see the [operations guide §Administration](../operations/task-scheduling-system-v25-2026-12-16.md#administration-manual-trigger-sync-and-list). |
| `queue` | `destination` (required), `attributeFilter` (object, default: no filter), `maxPayloadBytes` (default `65536`) | Event-driven — fires on a broker message, see **`queue`** below. |
| `dependency` | `upstream` (required, array of this tenant's job ids, or `platform:<id>` for a platform job), `on` (`SUCCESS` or `COMPLETED`, default `SUCCESS`), `maxAge` (ISO-8601 duration, default: no limit) | Event-driven — fires once every upstream job has completed, see **`dependency`** below. |
| `file-watch` | `directory` (required), `pattern` (glob, default: every file), `pollInterval` (ISO-8601 duration, default `PT5S`), `minStablePeriod` (ISO-8601 duration, default `PT2S`) | Event-driven — fires when a matching file appears in a watched directory, see **`file-watch`** below. |

A temporal trigger's schedule lives in Quartz itself, exactly like the old single `cronExpression` field did; an event-driven one (`manual`/`queue`/`dependency`) is started and stopped by each node of the cluster to match what's declared, and typically takes effect everywhere within `eventTriggerRefreshSeconds` (default 30 s — [configuration reference](../configuration/task-scheduling-system-v15-2026-12-16.md)) of a change, not instantly.

```json
{
  "jobs": [
    {
      "id": "settlement-report",
      "implementation": { "type": "script", "script": "jobs/settlement-report.js" },
      "parallelizable": false,
      "triggers": [
        { "id": "nightly", "type": "cron", "expression": "0 0 2 * * ?", "timeZone": "Africa/Casablanca" },
        { "id": "on-settled", "type": "queue", "destination": "payments-settled", "attributeFilter": { "currency": "MAD" } },
        { "type": "manual", "allowArguments": true }
      ]
    },
    {
      "id": "consolidate",
      "implementation": { "type": "script", "script": "jobs/consolidate.js" },
      "triggers": [
        { "id": "after-ab", "type": "dependency", "upstream": ["settlement-report"], "on": "SUCCESS", "maxAge": "PT1H" }
      ]
    }
  ]
}
```

#### `queue` — fire on a broker message

TSS connects to its own message broker, entirely independent of any queue connection the host PayOS application may already have (configured separately — see the [configuration reference](../configuration/task-scheduling-system-v15-2026-12-16.md#queue-block--tsss-own-broker-connection)); a `queue` trigger does nothing at all, and the job simply never fires that way, until an operator configures it.

- **`destination`** (required) — the queue/subject name. **A given destination is shared by one durable, cluster-wide consumer group**: several of your own cluster's nodes subscribing to it share the incoming load rather than each seeing every message (so the trigger still fires exactly once per message, cluster-wide) — but for the same reason, **two different jobs that both declare a `queue` trigger on the same destination also share that destination's messages between them**, each message going to only one of the two, never both. Give each job its own destination unless you specifically want several jobs to split one stream's load. **Naming is connector-specific — confirmed against a real broker, 2026-11-15**: `queue-service-nats` only accepts letters, digits, `_` and `-` (it uses `destination` directly as the JetStream stream name, which cannot contain `.`) — a dotted, subject-hierarchy name otherwise idiomatic for NATS (`payments.settled`) is rejected when the trigger tries to start (logged, retried, never fatal — same as any other failure to start). Use `payments-settled`-style names with this connector.
- **`attributeFilter`** (optional object) — every entry must match a metadata attribute on the message exactly, or the message is acknowledged without firing the job (so it's never redelivered for not matching).
- **`maxPayloadBytes`** (default 64 KiB) — a larger message is acknowledged (never redelivered) and logged, without firing the job.
- **Tenant visibility is fixed, not configurable.** A tenant job's `queue` trigger only fires for a message whose metadata carries a `tenantId` entry equal to that tenant's id — a message with no `tenantId`, or a different one, is not for it. A platform job's `queue` trigger (no owning tenant) fires for **every** message on the destination regardless of `tenantId` — this is its one deliberate integration point for a cross-tenant event stream.

#### `dependency` — fire after upstream jobs complete

- **`upstream`** (required) — the ids of the jobs this one waits on, each either a bare job id (same tenant) or `platform:<id>` for a platform job. A job may not depend on itself, directly or through a cycle; this is caught when the file loads, not at fire time.
- **`on`** — `SUCCESS` (default, only a clean `SUCCESS` counts) or `COMPLETED` (a `SCRIPT_ERROR` also counts).
- **`maxAge`** — an upstream completion older than this is ignored, as if it hadn't happened; default is no limit.
- The job fires once every upstream in `upstream` has completed **since the last time this job fired** — not once per completion. Several completions of the same upstream between two firings count as one, with only the most recent kept. See the [class diagram, §17](../architecture/job-scheduler-class-diagram-v26-2026-12-16.md) for the full mechanics (the cluster-wide lock, exactly-once semantics, and what the script sees through `$Trigger.getUpstream()` below).
- Needs `db/migration/tss_dependency.sql` applied to TSS's own database beforehand, same as `tss_job_execution.sql` — without it, every upstream completion is logged as an error and never counted.

#### `file-watch` — fire when a file appears in a directory

- **`directory`** (required) — an absolute path, watched flat (not recursively). Not required to exist when the job is declared: a missing directory is logged once and retried every poll, so it can be mounted later.
- **`pattern`** (optional) — a filename glob (`payment-*.csv`, `*.xml`); absent matches every regular file in the directory.
- **`pollInterval`** (default `PT5S`) — how often the directory is re-listed. This is a poll, not a native filesystem watch: it also works on network mounts where OS-level file events are unreliable, and polling is what the stability check below needs anyway.
- **`minStablePeriod`** (default `PT2S`) — a file must report the exact same size on every poll for at least this long before it counts as "arrived". A large file still being written or copied in is never picked up mid-write.
- **No persisted record across a restart.** Which version of a file already fired is kept in memory only, per node — **the job script is expected to move, rename or delete the file once it has processed it**, the usual drop-folder idiom. If it doesn't: a file left untouched keeps being seen as "already fired" until this node restarts, at which point it fires once more (its in-memory memory is gone); a file overwritten under the same name (new size or modification time) is always treated as a new arrival and fires again, restart or not.
- **Cluster-safe by construction, not by a shared table.** Several nodes polling the same shared directory each decide independently that a file is stable, but all compute the same deduplication key from the file's name, size and modification time, so `TriggerContext.fire`'s own duplicate check (the same mechanism `queue`/`dependency` rely on) lets only one of them actually run the job.
- `$Trigger.getPayload()` carries `{path, fileName, sizeBytes, lastModified}` for the file that fired the run — see below.

```json
{ "id": "on-drop", "type": "file-watch", "directory": "/data/drop/settlements", "pattern": "settlement-*.csv", "minStablePeriod": "PT5S" }
```

### `$Trigger` — which trigger fired this run, and with what

Every execution, whatever fired it, gets a `$Trigger` binding (`TriggerBinding`) — for a `cron`/`interval`/`once` run, only `getType()`/`getId()` are meaningful (`"cron"`/`"nightly"`); the rest reflect the event that fired it:

| Method | Value |
| --- | --- |
| `getType()` / `getId()` | The firing trigger's declared `type`/`id` (e.g. `"queue"` / `"on-settled"`). |
| `getEventId()` | An id identifying the event — the broker message's id for `queue`, the upstream `fireInstanceId` that completed the set for `dependency`, a generated UUID for `manual`, `"<sizeBytes>@<lastModifiedEpochMillis>"` for `file-watch`. |
| `getTriggeredBy()` | `"queue:<destination>"`, `"dependency:<upstreamKey>"`, `"file:<directory>"`, or the calling user/principal for `manual`. |
| `getPayload()` | The message payload for `queue`; the `arguments` passed to a manual trigger (see the [operations guide §Administration](../operations/task-scheduling-system-v25-2026-12-16.md#administration-manual-trigger-sync-and-list)); `{path, fileName, sizeBytes, lastModified}` for `file-watch`; absent for `dependency`. |
| `getAttributes()` | The message's metadata, for `queue`; absent otherwise. |
| `getUpstream()` | For `dependency` only — one entry per upstream job, in declaration order: `job`, `fireInstanceId`, `outcome`, `completedAt`, `completions` (how many times it completed since this job last fired). |

```javascript
// jobs/consolidate.js — fired by the "after-ab" dependency trigger
function execute(context) {
    var upstream = $Trigger.getUpstream();
    for (var i = 0; i < upstream.length; i++) {
        $Logger.info("{} finished with {} ({} completion(s))", upstream[i].job, upstream[i].outcome, upstream[i].completions);
    }
}
```

### `custom-jobs.json` — same schema, plus a required `tenant` field, no `maxConcurrentExecutions`

An entry here replaces the matching `jobs.json` entry **as a whole**, `arguments` included — there is no key-by-key merge of the two `arguments` objects, so repeat every argument the overriding entry needs.

```json
{
  "jobs": [
    {
      "id": "tenant-override-reconciliation",
      "implementation": {
        "type": "script",
        "script": "jobs/reconciliation.js",
        "mappingFiles": ["/opt/payos-tss/model/Invoice.hbm.xml"]
      },
      "tenant": "acme-corp",
      "triggers": [{ "id": "cron", "type": "cron", "expression": "0 30 2 * * ?" }],
      "parallelizable": false
    }
  ]
}
```

### `platform-jobs.json` — same schema, no `tenant` field, no `maxConcurrentExecutions`

```json
{
  "jobs": [
    {
      "id": "reference-data-refresh",
      "implementation": {
        "type": "script",
        "script": "jobs/refresh-reference-data.js",
        "mappingFiles": ["/opt/payos-tss/model/Currency.hbm.xml"]
      },
      "triggers": [{ "id": "cron", "type": "cron", "expression": "0 0 3 * * ?" }],
      "parallelizable": false
    }
  ]
}
```

## 3. `$DB`, `$PlatformDB`, and `$Queue` — the full binding surface

Both are bound as globals, exactly like an API script — but which one(s) are bound, and with which methods, depends on whether your job is tenant-scoped or platform-level.

### `$DB` (tenant-scoped jobs only — unbound entirely for a platform-level job)

| Method | Effect |
| --- | --- |
| `newParams()` | A fresh, empty param map to populate before `save`/entity operations. |
| `get(entityName, id)` / `getFresh(entityName, id)` | Load one entity by id; `getFresh` bypasses any session-level cache. |
| `findAll(entityName)` | Every row of an entity type (tenant-filtered automatically). |
| `find(query, params)` / `list(query, params[, maxResults][, firstResult, maxResults])` | Query execution, with or without pagination. |
| `unique(query, params)` / `first(query, params)` | Exactly-one-result / first-result query helpers. |
| `save(entityName, entity)` / `update(entityName, entity)` / `delete(entityName, entity)` / `deleteById(entityName, id)` | Writes. |
| `executeUpdate(query, params)` | Bulk update/delete by query. |
| `markRollbackOnly()` | Flags the current transaction to roll back, without throwing. |
| `beginTransaction()` / `commitTransaction()` / `rollbackTransaction()` / `setAutoCommit(boolean)` / `isAutoCommit()` | **Manual transaction control — available to job scripts, unlike API scripts.** An API script's transaction can be shared across several nested calls on the same thread, so none of them are allowed to end it early; a job execution owns its own session outright, with nothing else sharing it, so this restriction doesn't apply. This is exactly what you need for the batch pattern in §5. |
| `nativeList(table, selectColumns, whereFragment, tailClause, params)` / `nativeQuery(sql, params)` / `nativeUpdate(sql, params)` | Raw SQL via JDBC instead of HQL, for cases where ORM hydration overhead or query expressiveness (joins, aggregations) is the bottleneck — see [Native SQL](#native-sql-nativelistnativequerynativeupdate) below. |

### `$PlatformDB`

- **Tenant-scoped job:** **read-only** — `newParams`/`get`/`getFresh`/`findAll`/`find`/`list`/`unique`/`first`/`nativeList`/`nativeQuery` only. No `save`/`update`/`delete`/`deleteById`/`executeUpdate`/`nativeUpdate` — not just blocked at runtime, the methods don't exist on the binding at all. You're reading cross-tenant reference data, outside your own tenant's scope.
- **Platform-level job:** **read + write** — everything above, plus `save`/`update`/`delete`/`deleteById`/`executeUpdate`/`nativeUpdate`. No transaction-control methods, though (no `beginTransaction`/etc.) — each write auto-commits the moment it returns. **No cross-write atomicity**: several writes in sequence get no rollback across them if the script later throws — a partial sequence of commits stays committed. If you need all-or-nothing across multiple platform writes, use idempotent upserts or explicit cleanup in a `catch`, not an assumed rollback.

`$DB`/`$PlatformDB` are simply absent (`typeof $DB === 'undefined'`) rather than bound-but-empty when not applicable — check with `typeof` if a script might run in either context, though in practice a given script is written for one or the other, not both.

### Native SQL (`nativeList`/`nativeQuery`/`nativeUpdate`)

These three methods execute raw SQL via JDBC instead of HQL, returning plain column-labeled rows (`Map<String, Object>`) instead of Hibernate-hydrated entities — for cases where ORM hydration overhead, or query expressiveness HQL can't give you (joins, aggregations, window functions), is the bottleneck. They live on `IDatabaseService` itself, so both `$DB` and `$PlatformDB` can expose them, subject to the same read/write split as every other method on those bindings — see the table and bullets above for which ones you get where.

`nativeList(table, selectColumns, whereFragment, tailClause, params)` is the automatic-tenant-filter mode: give it a physical table name (not an HQL entity name), a column list (or `"*"` — `DISTINCT` works too, e.g. `"distinct customer_id"`), an optional WHERE condition, and an optional tail clause (`group by`/`having`/`order by`, appended verbatim after the WHERE; `null` or blank omits it — `LIMIT`/`TOP`/`FETCH` are deliberately out of scope since their syntax isn't portable across databases, use `nativeQuery` instead if you need one). On a tenant-scoped call, the kernel ANDs `tenant_id = :tenantId` onto your `whereFragment` automatically, the same way `list()` ANDs the tenant filter onto HQL — you never write that filter yourself. On a platform-scoped call (`$PlatformDB`), no tenant filter is added at all, since there is no tenant to filter by.

`nativeQuery(sql, params)` / `nativeUpdate(sql, params)` are the full, caller-authored SQL mode — write the entire statement yourself (joins, CTEs, aggregations, bulk writes). On a tenant-scoped call, isolation is enforced differently depending on what the statement is:

- `nativeQuery` and an `UPDATE`/`DELETE` passed to `nativeUpdate`: `sql`'s **WHERE clause** must reference a `:tenantId` named parameter — a `:tenantId` placeholder appearing only earlier in the statement (e.g. in a `SET` or `SELECT` list) does not satisfy this, since it never actually constrains which rows are read or written; the kernel binds it to the current tenant for you. `IllegalArgumentException` if there's no WHERE clause at all, or none of its `:tenantId` usages are inside it.
- An `INSERT` passed to `nativeUpdate`, in the common `INSERT INTO table (cols...) VALUES (...), (...)` shape: a `tenant_id` column and its value are **injected automatically** — the same way `save()` stamps `tenantId` onto an entity map — so you don't write `:tenantId` yourself at all; just don't declare a `tenant_id` column already (if you do, the kernel trusts your statement as-is and injects nothing). An `INSERT` in any other shape (`INSERT ... SELECT`, no explicit column list, ...) falls back to requiring `:tenantId` to appear somewhere in the statement, with no placement guarantee — prefer the supported shape when you can.
- Anything else (a `MERGE`, for instance): falls back to the same "appears somewhere" requirement as the `INSERT` fallback above.

On a platform-scoped call (`$PlatformDB`), none of the above applies — there is no tenant to enforce, so no placeholder or injection happens at all.

This is still a textual check, not a real SQL parser: it cannot verify a WHERE-clause `:tenantId` is `AND`ed rather than `OR`ed in, for instance. Treat it as catching the common mistake (forgetting the tenant filter entirely, or putting it in the wrong clause), not as a full guarantee.

Map keys in every result row are the SQL column labels (the physical column name, or the `AS` alias if you give one) — not business entity attribute names, since there is no entity mapping involved for raw SQL. Alias your columns explicitly (`select total_amount as amount`) if you want parity with the keys `$DB.list()` would give you for the same table, and be aware that unaliased column-name casing depends on the database engine (PostgreSQL lowercases unquoted identifiers, Oracle uppercases them, etc.) — HQL's entity-attribute names don't have that portability problem, raw SQL does.

### Native SQL is not available to API endpoint scripts

`DatabaseBinding`/`ReadOnlyDatabaseBinding` — API scripts' own `$DB`/`$PlatformDB`, documented in [data access](data-access.md) and [platform database usage](platform-database-usage.md) — deliberately do not delegate `nativeList`/`nativeQuery`/`nativeUpdate`. Native SQL is a risk the kernel takes only for scripts a platform operator authors and deploys as scheduled jobs, not ones reachable from arbitrary tenant HTTP traffic: a mistake (a hand-written join missing its `:tenantId` placeholder, say) is caught in review/testing here, rather than surfacing against a live request. If an API endpoint needs raw-SQL performance against data it owns, move that logic into a job and have the endpoint trigger or poll it, rather than expecting these methods on `$DB` inside `api/`.

### `$Logger`

Always bound, for every job, tenant-scoped or platform-level alike. Same `info(message)`/`warn(message)`/`error(message)`/`debug(message)` surface $Logger already follows everywhere else in PayOS (API scripts via `ApiResourceHandler`, hook scripts via `HookEngine`), each with the `{}`-placeholder overload for one or more arguments (e.g. `$Logger.warn("skipped {} of {} rows", skipped, total)`) — but unlike those, TSS's `$Logger` is **not** a bare SLF4J `Logger`: it's wrapped (`JobLoggerBinding`) specifically so every line a tenant-scoped job logs is automatically prefixed with `[tenant:<id>] `, with no need to interpolate `context.getTenantId()` yourself just to make a line traceable back to one tenant. A platform-level job (no owning tenant) gets lines unprefixed, exactly like the bare-`Logger` behavior this replaced. Lines still land in TSS's own process log under the executing class's logger name — there's no per-job or per-tenant log file, and `jobId`/`fireInstanceId` are still not auto-tagged; include those yourself if a line needs to be traced back to one specific execution, not just one tenant.

```javascript
function execute(context) {
    $Logger.info("starting reconciliation"); // -> "[tenant:acme-corp] starting reconciliation"
}
```

### `$Metrics` — emitting a custom Prometheus metric

Always bound, for every job, tenant-scoped or platform-level alike — unlike `$DB`/`$PlatformDB`, emitting a metric has no read/write split to restrict. Single method, the same shape as `payos-kernel`'s own `$Metrics` for API scripts:

```javascript
$Metrics.record(name, type, value, unit, tags);
```

- `name` — dot-namespaced, e.g. `"settlement.records.processed"`.
- `type` — `"counter"`, `"gauge"`, or `"histogram"` (case-insensitive).
- `value` — the sample value.
- `unit` — e.g. `"ms"`, `"count"`, `"bytes"`.
- `tags` — a plain object of low-cardinality, string-only key/value pairs; may be omitted/`null`.

Which `type` to use depends on what the number means, not on how you happen to compute it:

- **`counter`** — a value that only ever goes up over the process's lifetime (items processed, rows inserted, failures seen). Record the amount for *this* execution, not a running total you track yourself — Prometheus accumulates it across scrapes on its own.
- **`gauge`** — a value that can go up or down, true at the moment you record it (a queue depth you just read, a cache size, how many rows matched a condition right now).
- **`histogram`** — a distribution you want percentiles/buckets for, most commonly a duration. Compute the elapsed time yourself (there's no `$Metrics.startTimer()` — that's a host-side `PayOSMetrics` convenience this binding deliberately doesn't carry over) and record it once the work is done.

```javascript
function execute(context) {
    // counter -- how many rows this run processed, not a running total
    var processed = reconcileSettlements();
    $Metrics.record("settlement.records.processed", "counter", processed, "count", { jobId: context.getJobId() });

    // gauge -- a point-in-time reading, can go up or down between runs
    var pendingBacklog = countPendingSettlements();
    $Metrics.record("settlement.backlog.size", "gauge", pendingBacklog, "count", { jobId: context.getJobId() });

    // histogram -- a duration, timed by the script itself
    var startedAt = Date.now();
    callSlowDownstreamService();
    $Metrics.record("settlement.downstream.call.duration", "histogram", Date.now() - startedAt, "ms",
            { jobId: context.getJobId(), outcome: "success" });
}
```

Each call is independent — there's no requirement to emit all three types, or any at all; add a metric only where you actually want a dashboard or an alert on it.

This bypasses the `PayOSMetrics` fixed-shape facade entirely, same as `$Metrics` on the API side — there is no cardinality enforcement here: a script can publish any name, type, unit, and tag set it wants. Keep tags low-cardinality (a `jobId`, a `status`, not a raw record id or a timestamp) — a Prometheus-style backend degrades or falls over under high-cardinality or unbounded-value tags. `tenant_id` only appears on the exported series at all if the deployment has opted in (`-Dpayos.metrics.tenant-tags-enabled=true` — see [operations: metrics catalog](../operations/metrics-catalog-v4-2026-11-30.md)); this binding doesn't change that policy.

Unlike `$Metrics` on the API side, **tags passed here are masked** (the same `SensitiveFieldMasker` already used for `tss_job_execution` history rows and `JobMetricsEmitter`'s own host-side tags) before the sample is emitted — a tag value under a sensitive-sounding key (`password`, `token`, `apiKey`, ...) comes out as `***` rather than reaching Prometheus or any log line. This is a deliberate asymmetry: these tags are yours, not the host's, so the same defensive masking already applied elsewhere to free-form data applies here too.

Best-effort, matching `$Metrics`' own tolerance for loss: a bad call — including an invalid `type` string — is logged at `warn` and never thrown into your script, so a mistake here never fails the job.

Not available to API endpoint scripts' own `$DB`/`$PlatformDB` context — API scripts get their own, separate `$Metrics` (`payos-kernel`'s `MetricsBinding`, pre-filled with the request's `tenantId`/`correlationId` instead of just `tenantId`, and without tag masking); this is TSS's own counterpart (`JobMetricsBinding`), not a shared instance.

### `$Insight` — emitting a business/usage insight

Always bound, for every job, tenant-scoped or platform-level alike. TSS's own counterpart to API scripts' `emitInsight()` — but shaped as an ordinary binding your script *calls*, not a function your script *defines* for the host to call back (a job has no HTTP response for the host to read a return value out of, which is how API's `emitInsight()` works):

```javascript
$Insight.emit(insight);
```

`insight` is any JSON-serializable value — a plain object, array, string, number, or boolean. `null`/omitted is a no-op.

```javascript
function execute(context) {
    var summary = reconcileSettlements();
    $Insight.emit({ recordsReconciled: summary.count, discrepancies: summary.discrepancies });
}
```

Delivered the same way `emitInsight` actually delivers today: through the `Analytics` event-category facade (`AnalyticsRecorder`), as an event named **`"job_insight_emitted"`** — a different name from `emitInsight`'s own `"script_insight_emitted"`, so the two origins stay distinguishable on a dashboard. This is **not** a queue — older `payos-docs` pages describe a queue-based path for `emitInsight` that was replaced by the Analytics facade (kernel commit `4a182f4`) and is now dead code; this binding mirrors what `emitInsight` actually does today, not that stale description.

`correlationId` on the emitted event is this execution's own Quartz `fireInstanceId` — stable across every `$Insight.emit(...)` call within the same run, and the same id this execution's `tss_job_execution` history row uses, so an insight can be traced back to the run that produced it.

A platform-level job can call `$Insight.emit(...)`, but it's a silent no-op (debug log only) — an Analytics event requires a tenant to attribute it to, exactly why `emitInsight` itself skips publishing for an API request with no `X-Tenant-Id` header.

Like `$Metrics`, the payload is passed through `SensitiveFieldMasker` before emission (a `password`/`token`/`apiKey`-shaped key anywhere in `insight`, including nested objects, comes out as `***`) — this is your own data, not host-controlled, so the same defensive masking applies. Best-effort: a bad call is logged at `warn` and never thrown into your script.

### `$Queue` — publishing to a queue destination

The same kernel `QueueBinding` API scripts get for `$Queue` (full method reference: [queue-messaging.md](queue-messaging.md)) — `publish(destination, message[, replyTo])`, `createMessage(id, payload, metadata)`, and `isConnected()`. Bound only when a queue client is configured for this process via `PayOSConfig.setQueueClient(...)` (standalone TSS connects its own client at startup from the `queue` block of `tss-config.json`/env vars — see [queue-setup-guide.md](queue-setup-guide.md); embedded TSS shares the same client `payos-runtime`'s `BootServer` already configured) — `typeof $Queue === 'undefined'` otherwise, same absent-not-empty convention as `$DB`/`$PlatformDB`/`$Parallel`.

```javascript
function execute(context) {
    $Queue.publish("settlements.completed", { tenantId: context.getTenantId(), count: 42 });
}
```

**Same Transactional Outbox guarantee, backed by whichever database carries this execution's own write session** — `publish(...)` never calls the broker directly; it writes a `payos_queue_outbox` row through that session, and a separate dispatcher (`payos-server-queue`'s `QueueOutboxDispatcher`) publishes it to the broker only after that row's own transaction commits:

- **Tenant-scoped job:** the row goes through this execution's own `$DB` session — the same one your script's other `$DB` writes in this run share, so a `$Queue.publish(...)` call rolls back together with the rest of the execution if something later throws, whether inside an explicit `$DB.beginTransaction()`/`commitTransaction()` block or simply because the dedicated session is rolled back on close if a transaction is still open when the execution ends (see §3's `$DB` row above for the manual transaction-control methods).
- **Platform-level job:** the row goes through `$PlatformDB`'s own write session instead — the same read+write binding §3 already describes for a platform-level job, with the same "no transaction-control methods, each write auto-commits" caveat: a `$Queue.publish(...)` call commits on its own the moment it returns, with no rollback tie to a later platform write or `$Queue.publish(...)` call in the same execution.
- **No database configured for this execution at all** (a platform-level job with no platform database, for instance): `$Queue` is still bound, but `publish(...)` throws `IllegalStateException` immediately rather than publishing unprotected — exactly the same rejection `$Queue` gives an API script whose endpoint has no `atomicityScope` database.

`subscribe(...)`/`connect(...)`/`disconnect()` are not exposed here either, for the same reason API scripts don't get them: a subscription's lifetime must match the process, not one job execution. A job reacting to queue messages should declare a `queue`-type event trigger instead (§2 above) or use a dedicated `payos-server-queue` consumer, not an inline `$Queue.subscribe(...)` from script code.

### `$Rules` — evaluating TSS's own compiled rules

Always bound, for every job, tenant-scoped or platform-level alike — same single-method surface as the kernel's own `$Rules` for API scripts (`JobRulesBinding`, documented in full at [rule-engine-usage-v1-2026-12-03.md](rule-engine-usage-v1-2026-12-03.md) and [rule-engine-design-v1-2026-12-03.md](../architecture/rule-engine-design-v1-2026-12-03.md)):

```javascript
var results = $Rules.evaluate(facts);
```

`facts` is an array of plain objects, `{ type, attributes }` — `type` names a fact type `declare`d in a `.drl` file, `attributes` is that fact's field values. `$Rules.evaluate(...)` returns the same array shape with each fact's `attributes` updated by whichever rules fired.

**Entirely independent of the kernel's own `RuleEngines`** (keyed by application id, resolved per API-script app) — this is TSS's own registry (`TssRuleEngines`), keyed by tenant, backed by its own `jobs/<tenantId>/rules/*.drl` + `jobs/platform-rules/*.drl` files (§2), compiled through the same `IRuleEngine`/`IRuleEngineFactory` SPI and connector jar (e.g. `payos-rule-engine-drools`) the kernel uses, but through TSS's own independent lookup — the two never share a compiled rule base, even for the same tenant. A platform-level job gets the platform-rules-only engine; a tenant-scoped job gets that tenant's own `.drl` files merged with `platform-rules`.

```javascript
// jobs/reconciliation.js
function execute(context) {
    var facts = [
        { type: "SettlementFact", attributes: { amount: 15000, currency: "MAD", flagged: false } }
    ];
    var results = $Rules.evaluate(facts);
    if (results[0].attributes.flagged) {
        $Logger.warn("settlement flagged by $Rules: {}", JSON.stringify(results[0].attributes));
    }
}
```

**Disabled by default.** `$Rules.evaluate(facts)` is a pass-through no-op (returns `facts` unchanged) until an operator configures a TSS rule-engine type (`TSS_RULE_ENGINE_TYPE`/`ruleEngineType` under the `rules` block — see the [configuration reference](../configuration/task-scheduling-system-v15-2026-12-16.md#rules-block--rule-engine-tss-local-rules)) **and** the matching connector jar is reachable — in embedded mode, that means an actual classpath dependency of `payos-runtime` itself (dropping it into `service-adapters-dir` is not enough — TSS's own `ServiceLoader` lookup never sees that directory), or `TSS_RULE_ADAPTERS_DIR`/`ruleAdaptersDir` pointing at a directory of its own.

**Fault isolation is per tenant (or per `platform-rules`), not boot-hard.** A `.drl` compile failure for one tenant never aborts TSS startup and never affects any other tenant — unlike the kernel's own deliberate "a bad `.drl` fails the whole application's boot" choice. `$Rules` simply stays on that tenant's previous compiled rule base (or stays a no-op, if it never had one) until the next successful hot reload, logged clearly at `warn`. This applies identically at startup and on every hot reload — there is no boot-vs-reload distinction here, matching TSS's own established "a secondary subsystem never takes down the whole scheduler" philosophy (the same one a malformed `custom-jobs.json` or a failing quota check already follow).

**Hot reload.** Editing a `.drl` file under `rules/` or `platform-rules/` recompiles that tenant's (or the platform's) merged rule base the same ~2s after you save as a `jobs.json` edit — no restart needed, same mechanism as §1's `TSS_HOT_RELOAD_ENABLED`.

Not available to `$Parallel` workers (§4) — only `$Logger` and `$PlatformDB` are ambiently available inside `fn`; call `$Rules.evaluate(...)` in the calling script before or after the batch, not from inside a worker function.

## 4. `$Parallel` — processing a batch concurrently

A tenant-scoped job can fan a batch of items out across a small, bounded pool of worker threads, all within the one job execution, without the script itself ever creating a thread — that capability is deliberately not exposed to any PayOS script, tenant-scoped or not, for PCI-DSS reasons. `$Parallel` is the safe primitive that gives you the benefit (processing many items at once instead of one at a time in a loop) without that risk: every thread is created and owned entirely by TSS's own host code, never by your script.

### `$Parallel.forEach(items, fn[, options])`

| Part | Shape | Effect |
| --- | --- | --- |
| `items` | array | The batch to process. Split across a bounded worker pool (see "Configuring the worker ceiling" below) — never more workers than items, so a 2-item batch never starts more than 2 workers regardless of the configured ceiling. Each item is copied into its worker as plain data — numbers, strings, booleans, `null`, objects and arrays, nested to any depth, so an array of arrays works (each inner array is one unit of work handed to one worker). An item arrives as a foreign array/object: index it (`item[0]`, `item.length`) rather than relying on `Array.prototype` methods, or call `Array.from(item)` first. Pass ids rather than `$DB`/`$PlatformDB` entities or functions, which are not plain data. |
| `fn` | `function(item, $DB, extra)` | Called once per item, from whichever worker that item was assigned to. Its own `$DB` (the second parameter) is **not** the outer script's `$DB` — see below. `extra` is whatever you passed in `options.extra`, or `undefined` if you didn't. |
| `options.extra` | any JSON-serializable value, optional | Computed once by the calling script, handed identically to every worker call — the way to get a value from outside the batch into `fn` without relying on a closure (see below). |
| `options.failFast` | boolean, default `false` | `false` (default): every item is attempted regardless of earlier failures, and the returned array simply marks the failed ones. `true`: the moment one item fails, `$Parallel.forEach` itself throws instead of returning — see "Error handling" below. |
| Return value | array, same length and order as `items` | One entry per item: `{ item: <the original item>, result: <fn's return value> }` on success, or `{ item: <the original item>, error: <string> }` on failure. Blocks until every item has been attempted — `$Parallel.forEach` never returns early, this is "process a batch within one job run," not "fire something off in the background." |

```javascript
var results = $Parallel.forEach([101, 102, 103], function(orderId, $DB) {
    $Logger.info("processing order " + orderId);
    var order = $DB.get("Order", orderId);
    order.put("status", "processed");
    $DB.update("Order", order);
    return order.get("id");
});
// results: [ { item: 101, result: 101 }, { item: 102, result: 102 }, { item: 103, result: 103 } ]
```

**`$Logger` and `$PlatformDB` work inside `fn` too — the two bindings that don't need to be a parameter.** Unlike `$DB`, both are bound as the same kind of ambient global inside every worker's own isolated script as they are in the rest of your job — call them exactly as you already do elsewhere, no need to receive them through `fn`'s parameter list. This is deliberately safe to do, unlike exposing `$DB` this way: neither holds per-execution state (no session, no transaction) that two threads could step on. `$Logger` is a constant tenant-prefix string plus a delegate SLF4J logger; `$PlatformDB` is a stateless pass-through to the platform database service, which opens and closes its own short-lived session on every single call — so concurrent workers never share a session (see "`$PlatformDB` inside a worker" below). Anything else — `$Parallel` itself, `context`, or any variable from your script — is not available inside `fn`; if you see "`… is not defined`" there, that's why.

### `$PlatformDB` inside a worker

A worker sees the **same, read-only** `$PlatformDB` your tenant-scoped job sees (`newParams`/`get`/`getFresh`/`findAll`/`find`/`list`/`unique`/`first` — no write method exists on it, inside or outside a worker). It is undefined inside workers only when no platform database is configured at all, exactly as in the calling script.

```javascript
var results = $Parallel.forEach(orderIds, function(orderId, $DB) {
    var order = $DB.get("Order", orderId);
    var rate = $PlatformDB.first("FROM Currency WHERE code = :c", { c: order.get("currency") });
    order.put("amountEur", order.get("amount") * rate.get("rate"));
    $DB.update("Order", order);
    return order.get("id");
});
```

Two things to keep in mind:

- **Every call is its own session and transaction.** Two successive `$PlatformDB` reads inside one worker can observe different data if the platform database changes in between — the same as in the calling script.
- **Every call borrows a platform-pool connection for its duration.** With several workers per job and several jobs running at once, up to `threadCount × maxParallelWorkersPerJob` platform reads can be in flight together; the platform pool (`platform-database-service.configuration.max-pool-size`, HikariCP's default `10` when unset) bounds them, and excess calls wait for a free connection. For small reference data every item needs, reading it **once** in the calling script and passing it through `options.extra` (below) is still cheaper than one query per item.

### Each worker runs `fn` in its own isolated script — no closures over your outer variables

This is the part most likely to surprise you coming from ordinary JavaScript. In a normal loop, a function can read a variable declared outside it:

```javascript
var taxRate = 0.2;
items.forEach(function(item) {
    item.total = item.price * (1 + taxRate); // ordinary JS closure — fine in a normal loop
});
```

**This does not work inside `$Parallel.forEach`.** Each worker re-evaluates `fn`'s own source in its own freshly-sandboxed script engine — think of every worker as a separate program that only ever knows `fn`'s own source text, nothing else from the script around it. If `fn` tries to read `taxRate` from outside, that worker fails on that reference, exactly like calling an undefined variable. The fix is `options.extra`, computed once outside and handed to every worker as `fn`'s third parameter:

```javascript
var taxRate = 0.2;
var results = $Parallel.forEach(orderIds, function(orderId, $DB, extra) {
    var order = $DB.get("Order", orderId);
    order.put("total", order.get("price") * (1 + extra.taxRate));
    $DB.update("Order", order);
    return order.get("id");
}, { extra: { taxRate: taxRate } });
```

### The `$DB` your worker function receives is not the outer `$DB`

Your job's own `$DB` is backed by one database session, opened for that one execution — sessions are not safe to use from more than one thread at once, so sharing it across concurrently-running workers isn't an option. Each worker instead opens its **own** dedicated session the same way your job's own `$DB` was opened, and hands it to `fn` as the second parameter. This is why `fn`'s `$DB` has to arrive as a parameter rather than being ambiently available the way the outer `$DB` is — it genuinely is a different object per worker, not a shared reference.

### Error handling — `failFast`

By default, one item failing does not stop the others — the point is to get through the whole batch, not to treat the first bad row as fatal to every other row. **This also means a failing item is otherwise completely silent**: it doesn't throw, doesn't appear in your job's own log output on its own, and doesn't affect your job's `SUCCESS` outcome (§7) — the only place it shows up is the `error` field on that item's own entry in the returned array. Always inspect `results` for `error` entries if you care whether every item actually succeeded; don't assume "the call returned" means "every item worked":

```javascript
var results = $Parallel.forEach(orderIds, function(orderId, $DB) {
    var order = $DB.get("Order", orderId); // throws if orderId doesn't exist
    order.put("status", "processed");
    $DB.update("Order", order);
    return order.get("id");
});
for (var i = 0; i < results.length; i++) {
    if (results[i].error) {
        $Logger.warn("order {} failed: {}", results[i].item, results[i].error);
    }
}
```

Pass `{ failFast: true }` for the opposite behavior — the moment any item throws, `$Parallel.forEach` itself throws (surfacing as your job's own `SCRIPT_ERROR`, §7) instead of returning a results array at all. `failFast` stops each worker's own remaining items early; it does not reach into other workers already mid-item, since there is no safe point to interrupt a script execution partway through.

### Tenant-scoped jobs only

`$Parallel` is simply absent (`typeof $Parallel === 'undefined'`) for a platform-level job — there is currently no way to open a second, independent session against the platform database the way `$DB`'s dedicated-session mechanism works for a tenant's database, so there is nothing for a worker's own `$DB` to be backed by. If your platform-level job genuinely needs concurrent batch processing, say so — this is a gap that can be closed, not a permanent limitation, it just isn't built yet.

### Not available to API endpoint scripts

`$Parallel` is a TSS-only binding, injected by `ScriptJob` for job script executions specifically — it has no bearing on, and is never bound for, an API endpoint script's `execute(context)`, in either embedded or standalone TSS deployment. Running TSS embedded inside `payos-runtime` only means TSS's own classes share that JVM with the HTTP server; it does not merge the two scripts' binding sets. An API script and a job script are two entirely separate GraalVM contexts, each populated independently by its own handler.

### Configuring the worker ceiling

`TSS_MAX_PARALLEL_WORKERS_PER_JOB` / `maxParallelWorkersPerJob` (§1's `scheduler` block, default `4`) caps how many workers any single `$Parallel.forEach` call may use. It's a ceiling, not a request: asking to process 2 items never starts more than 2 workers regardless of this setting, and this setting is entirely separate from the per-tenant execution quota in §8 — that one bounds how many whole job executions a tenant can have running at once, this one bounds how much one single execution can fan out internally.

## 5. A realistic batch job

The pattern that actually matters for TSS: a job processing an entire table, with intermediate commits so a crash partway through doesn't lose all progress (and doesn't hold one open transaction for the job's whole, possibly long, runtime).

```javascript
// jobs/reconciliation.js
function execute(context) {
    var BATCH_SIZE = 100;
    var processed = 0;

    while (true) {
        var batch = $DB.list(
            "FROM Invoice WHERE status = :status",
            { status: 'pending' },
            BATCH_SIZE
        );
        if (batch.length === 0) {
            break;
        }

        $DB.beginTransaction();
        try {
            for (var i = 0; i < batch.length; i++) {
                var invoice = batch[i];
                invoice.put('status', 'reconciled');
                invoice.put('reconciledAt', new Date().toISOString());
                $DB.update('Invoice', invoice);
            }
            $DB.commitTransaction();
        } catch (e) {
            $DB.rollbackTransaction();
            throw e; // one bad batch fails the whole run — SCRIPT_ERROR, see §7
        }

        processed += batch.length;
    }

    context.getPlatformDb(); // e.g. record a shared "last reconciliation run" timestamp, if needed
}
```

Each batch is its own transaction — a crash after batch 3 of 10 leaves the first 30 rows genuinely committed as `reconciled`, not rolled back, and the next scheduled run picks up where this one left off (since the query only ever selects `status = 'pending'` rows). This is why `beginTransaction`/`commitTransaction` are available to job scripts specifically (§3) — a single implicit transaction for the whole run, as an ordinary API script gets, would hold a lock for the entire batch's duration and lose all progress on any mid-run failure. `$Parallel` (§4) is a different tool for a different shape of problem — reach for it when individual items are independent of each other and can genuinely run at once, reach for the batched-transaction pattern above when they need to be processed as one coherent, resumable sequence.

## 6. The `context` argument — every field

`context` (TSS's own `JobContext` — not the `request`/`controlData` pair an API script's `execute` gets) exposes:

| Method | Type | Value |
| --- | --- | --- |
| `getJobId()` | string | The job's declared `id` from `jobs.json` (log-display only — see §2's note on why it's not a unique key). |
| `getTenantId()` | string or `null` | The owning tenant, or `null` for a platform-level job. |
| `getScriptPath()` | string | This job's `implementation.script` value. |
| `getFiredAt()` | `Instant`/Date | When this execution actually started (not the originally-scheduled time — see §10 for why those can differ after a misfire catch-up). |
| `getDb()` | `$DB` binding, or `null` | `null` for a platform-level job. See §3. |
| `getPlatformDb()` | `$PlatformDB` binding, or `null` | `null` only if no platform database is configured at all for this deployment. See §3. |
| `getParallel()` | `$Parallel` binding, or `null` | `null` for a platform-level job. See §4. |
| `getQueue()` | `$Queue` binding, or `null` | `null` only if no queue client is configured for this process at all. See §3. |
| `getRules()` | `$Rules` binding | Never `null` — `evaluate(facts)` is a pass-through no-op when no TSS rule engine is configured, or no compiled rule base applies to this execution. See §3. |
| `getArguments()` | object | This job's declared `arguments` — never `null`, an empty object when none are declared. See §6.1. |

**Call these as methods.** The scripting engine exposes `context`'s Java methods, not bean-style properties: `context.getTenantId()` works, `context.tenantId` is `undefined` — so is `context.arguments`, which is a common slip with §6.1.

### 6.1 Passing arguments to a script (`arguments`)

A job entry's optional `arguments` object (in `jobs.json`, `custom-jobs.json` or `platform-jobs.json`) lets the same script be reused with different settings per job or per tenant, without hard-coding them in the script:

```json
{
  "jobs": [
    {
      "id": "export-daily",
      "implementation": { "type": "script", "script": "jobs/export.js" },
      "triggers": [{ "id": "cron", "type": "cron", "expression": "0 0 1 * * ?" }],
      "arguments": {
        "batchSize": 500,
        "dryRun": false,
        "target": { "folder": "/exports", "formats": ["csv", "json"] }
      }
    }
  ]
}
```

```javascript
// jobs/export.js
function execute(context) {
    var args = context.getArguments();
    $Logger.info("batch={} folder={} formats={}", args.batchSize, args.target.folder, args.target.formats.length);
    if (args.dryRun) {
        return;
    }
    // ...
}
```

- **Shape:** any JSON object — numbers, strings, booleans, `null`, nested objects and arrays. Access nested values with plain JS syntax (`args.target.formats[1]`, `args.target.formats.length`); an argument that isn't declared is simply `undefined`.
- **A fresh copy per execution.** Mutating `args` inside your script never leaks into the next execution, which starts again from the declared values.
- **When a change takes effect.** Arguments are stored with the job in the TSS database and refreshed by reconciliation: an edit is applied by hot reload a couple of seconds after you save (or by `sync`), and reaches every node of the cluster at once — no restart. The same goes for the cron expression and `parallelizable`. In a cluster, keep the `jobs/` content identical on every node (already the rule for everything else in it).
- **`${VAR}`/`${VAR:-default}`/`${file:/path}` tokens are expanded**, same syntax as PayOS's own configuration files — `"apiToken": "${API_TOKEN}"` in `arguments` reaches your script as the resolved value, not that literal string. See [§14](#14-secrets-encrypted-config-and-license-validation-standalone-mode).
- **Not visible inside `$Parallel` workers by itself** — pass what a worker needs through `options.extra` (§4).

## 7. The five outcomes

Every execution TSS records lands on exactly one of five outcomes:

| Outcome | Your `execute` function ran | Meaning |
| --- | --- | --- |
| `SUCCESS` | Yes | Completed without throwing. |
| `SCRIPT_ERROR` | Yes | Threw, or the engine couldn't find/execute an `execute` function at all. |
| `MISFIRE` | **No** | Quartz detected your trigger's scheduled fire time passed without ever actually starting the job — see §1's `threadCount` note and §10 below. |
| `QUOTA_REJECTED` | **No** | Your tenant already had too many of this job's executions in progress at once — see §8. |
| `ABANDONED` | Yes (but never finished) | Your job's owning node crashed mid-execution; a surviving node's recovery closed out the row on its behalf — see §11. |

The `MISFIRE`/`QUOTA_REJECTED` "no" cases matter for how you debug a job that silently "didn't run": there's nothing to catch in your script, nothing in your script's own logs — the rejection happened entirely before your code was ever reached, the same way a tenant's HTTP request can be rejected by `TenantPolicyService` before `execute` runs (see [Tenant quota enforcement](tenant-quota-enforcement.md), a genuinely different mechanism for a different kind of request — §8 explains the distinction fully).

## 8. Concurrency quota (`maxConcurrentExecutions`)

An operator can cap how many of your tenant's job executions may be in progress **at once**, cluster-wide — a concurrency cap, not a rate limit (nothing resets per minute; it's purely "how many right now"). If your tenant is at that cap when a new trigger fires, that execution is rejected outright (`QUOTA_REJECTED`) rather than queued or delayed.

- The operator sets a global default (`TSS_MAX_CONCURRENT_EXECUTIONS_PER_TENANT`, §1) applied to every tenant, and/or your own tenant's specific override (`maxConcurrentExecutions` in your `jobs.json`, §2) if your workload genuinely needs a different number than everyone else.
- A platform-level job is never subject to this — there's no tenant to meter.
- This counts **all** of your tenant's in-progress executions together, across every job — it's a per-tenant cap, not a per-job cap. (`parallelizable: false`, §2, is the per-*job* control — the two are independent and often used together, not alternatives to each other.)

Your own override lives at the top of your tenant's `jobs.json`:

```json
{
  "maxConcurrentExecutions": 2,
  "jobs": [
    {
      "id": "reconciliation-daily",
      "implementation": { "type": "script", "script": "jobs/reconciliation.js" },
      "triggers": [{ "id": "cron", "type": "cron", "expression": "0 0 2 * * ?" }],
      "parallelizable": false
    }
  ]
}
```

With the override above, if this tenant already has 2 executions in progress anywhere (this job or any other of theirs), a 3rd trigger firing — for this job or any other — is rejected with `QUOTA_REJECTED`, regardless of what the global default is set to.

### Not the same quota as HTTP requests

This is a completely separate mechanism from [tenant quota enforcement](tenant-quota-enforcement.md) (the `requestsPerMinute` limit on your tenant's HTTP/TCP requests, enforced by `TenantPolicyService`/`ISlidingWindowCounter`). Different counter, different config surface (`jobs.json`'s `maxConcurrentExecutions` vs. `multitenancy.tenants[].quota.requestsPerMinute`), different semantics (concurrency cap vs. rate limit). A tenant can be well within its HTTP request quota and still have a job rejected for `QUOTA_REJECTED`, or vice versa — they don't interact at all.

## 9. Querying your job's history

TSS has no network API — the database is the query interface. Every execution of your job — successful, failed, misfired, quota-rejected, or abandoned by a crashed node — is one row in `tss_job_execution`, keyed by `(tenant_id, script_path)`, the same identity Quartz's own scheduling already uses for your job:

```sql
SELECT fire_instance_id, node, started_at, completed_at, outcome, failure_message
FROM tss_job_execution
WHERE tenant_id = 'acme-corp' AND script_path = 'jobs/reconciliation.js'
ORDER BY started_at DESC
LIMIT 5;
```

A typical result, newest first:

| `fire_instance_id` | `node` | `started_at` | `completed_at` | `outcome` | `failure_message` |
| --- | --- | --- | --- | --- | --- |
| `c3f1...e2` | `node-b-1` | 09:02:00.010 | `NULL` | `NULL` | `NULL` |
| `9a4d...7f` | `node-a-3` | 08:02:00.004 | 08:02:03.512 | `SUCCESS` | `NULL` |
| `b7e2...11` | `node-a-1` | 07:02:00.000 | 07:02:00.000 | `QUOTA_REJECTED` | `NULL` |
| `5c90...a4` | `node-a-2` | 06:02:00.002 | 06:02:01.890 | `SCRIPT_ERROR` | `TypeError: Cannot read property 'id' of null` |

Reading this top to bottom: the newest run is still in progress (`completed_at` is `NULL`). The one before it succeeded in ~3.5 seconds. The one before that never ran at all — rejected for quota, `started_at`/`completed_at` identical, nothing to measure. The oldest shown threw a `TypeError` partway through, captured verbatim in `failure_message`. For a `MISFIRE`/`QUOTA_REJECTED`/`ABANDONED` row, `started_at`/`completed_at` semantics differ slightly from a normal `SUCCESS`/`SCRIPT_ERROR` row — see §7/§10/§11.

## 10. Misfires are often followed by a real run

Seeing a `MISFIRE` row does **not** necessarily mean your job didn't run that day. Quartz's default behavior for a missed cron fire is to catch up by firing the job again almost immediately once the miss is detected (see §1's `threadCount` note for the most common real-world cause) — so a `MISFIRE` row for the originally-scheduled slot is commonly followed, moments later, by a completely normal `STARTED`→`COMPLETED` pair (a new, separate `fire_instance_id`) for the catch-up run. This is expected, not a bug: the `MISFIRE` row accurately records that *that one specific scheduled slot* was missed; it doesn't claim the job never ran at all. If you need to know whether your job *eventually* ran for a given day, check for a `SUCCESS`/`SCRIPT_ERROR` row near the `MISFIRE` one, not just the `MISFIRE` row in isolation.

## 11. Multiple attempts for the same trigger firing

If a cluster node dies mid-execution, a surviving node picks the job back up automatically (Quartz's own clustered recovery — always on for every job, not something you or an operator configure). When that happens, you'll see **two** rows for the same job in quick succession: the original, crashed attempt and the recovered attempt (a normal `STARTED`→`COMPLETED` pair). They're never merged into one row — each firing gets its own identity (`fire_instance_id`), so your history always shows exactly what happened, attempt by attempt.

The original, crashed attempt's row ends up with outcome `ABANDONED`: the moment the recovery execution starts, it closes out its predecessor's row (which would otherwise sit permanently `completed_at IS NULL` — nothing else would ever tell it the node it was running on is gone). You're not meant to do anything about an `ABANDONED` row yourself; it's an automatic byproduct of recovery, recorded so the predecessor's row doesn't sit open forever and doesn't keep counting against your tenant's concurrency quota indefinitely.

## 12. Metrics

Every execution that finishes — `SUCCESS`, `SCRIPT_ERROR`, `MISFIRE`, `QUOTA_REJECTED`, or `ABANDONED` — also emits into PayOS's existing metrics infrastructure (`PayOSMetrics`, the same `IMetricsRecorder`/`MetricSample` category every other PayOS component already uses — see [Event category payload contracts](event-category-payload-contracts-v8-2026-09-14.md) §4). TSS adds no metrics-specific tooling of its own: your job's metrics appear alongside every other PayOS metric in whatever backend your deployment already scrapes (Micrometer/Prometheus by default), queryable with the same tools you already use.

Two samples per finished execution:

| Sample | Type | Value/unit | Emitted for | Tags/fields |
| --- | --- | --- | --- | --- |
| `tss.job.execution.count` | `COUNTER` | `1.0` / `count` | every finished execution, including `MISFIRE`/`QUOTA_REJECTED`/`ABANDONED` | `tenantId` (own field), `correlationId` = `fireInstanceId` (own field), tags: `scriptPath`, `outcome`, `triggerType` |
| `tss.job.execution.duration` | `HISTOGRAM` | elapsed ms | only `SUCCESS`/`SCRIPT_ERROR` (a rejected/misfired/abandoned execution never ran, so there's nothing to time) | same tags as above |

`triggerType` is `"cron"` for a scheduled run and `"manual"` for a run fired on demand (`trigger` command or admin endpoint). `outcome` is always one of the five values from §7. A platform-level job's samples carry `tenantId: null`, the same convention used everywhere else in this guide. `$Parallel` (§4) adds no metrics of its own — a batch processed through it is still just part of the one execution's own `SUCCESS`/`SCRIPT_ERROR` outcome and duration.

**`tenantId` reaches the scraped text as a `tenant_id` label; `correlationId` does not.** With the default Micrometer/Prometheus backend (confirmed by actually scraping it, not assumed):
- `tenantId` becomes a `tenant_id` tag whenever the JVM-wide system property `payos.metrics.tenant-tags-enabled` is `true`. This is a PayOS-wide flag, off by default for every component. Whether it's on depends on deployment mode:
  - **Standalone:** `StandaloneMain` sets it itself at startup (unless you've already set it explicitly yourself, in which case your own choice is respected) — standalone TSS owns 100% of its own JVM, so this can only ever affect TSS's own metrics. In practice, `tenant_id` is on for every normal standalone deployment without you doing anything.
  - **Embedded:** `RuntimeIntegrationHook` deliberately does **not** touch this flag at all — TSS is a guest in `payos-runtime`'s own JVM there, shared with the kernel's own metrics, connectors, and audit trail; deciding that host's metrics-cardinality policy isn't TSS's call to make. `tenant_id` appears on TSS's metrics in embedded mode only if the host (`payos-runtime`) has already enabled the flag for its own reasons — otherwise TSS's metrics simply have no `tenant_id` label, same as every other PayOS metric in that process.
- `correlationId` (`fireInstanceId`) is **never** exposed through `/metrics` today, regardless of that flag — `MicrometerMetricsRecorder` simply doesn't read that field at all. It still reaches any *other* `IMetricsRecorder` implementation your deployment might register via SPI (e.g. one that forwards to a tracing backend), but if you're reading Prometheus text, there is no `fireInstanceId` anywhere in it.

### What you'll actually see at `/metrics`

A real scrape, after one successful `jobs/reconciliation.js` execution for tenant `acme-corp` and one quota rejection for the same job, with tenant tagging on (standalone mode, or embedded with the host's flag already set):

```
# TYPE payos_tss_job_execution_count_total counter
payos_tss_job_execution_count_total{outcome="QUOTA_REJECTED",scriptPath="jobs/reconciliation.js",tenant_id="acme-corp",triggerType="cron"} 1.0
payos_tss_job_execution_count_total{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",tenant_id="acme-corp",triggerType="cron"} 1.0
# TYPE payos_tss_job_execution_duration_seconds summary
payos_tss_job_execution_duration_seconds_count{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",tenant_id="acme-corp",triggerType="cron"} 1
payos_tss_job_execution_duration_seconds_sum{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",tenant_id="acme-corp",triggerType="cron"} 3.421
# TYPE payos_tss_job_execution_duration_seconds_max gauge
payos_tss_job_execution_duration_seconds_max{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",tenant_id="acme-corp",triggerType="cron"} 3.421
```

Three things worth knowing, all visible above and none of them TSS-specific (every PayOS metric goes through this exact naming):

- Every metric name gets a `payos_` prefix and dots become underscores — the `tss.job.execution.count`/`tss.job.execution.duration` names from the table above are the *logical* `MetricSample` names, not literally what's in the scraped text.
- A `COUNTER` always gets a `_total` suffix.
- A `HISTOGRAM` recorded with a duration unit (`ms`, as both TSS samples are) becomes a Micrometer `Timer`, always exposed in **seconds**, as three separate series: `..._seconds_count`, `..._seconds_sum`, and a `..._seconds_max` gauge — never a single `..._duration_ms` series. To get average duration, divide `_sum` by `_count` over your query window, the same as any other Micrometer timer in PayOS.

### 12.1 How these metrics actually get exposed — embedded vs. standalone

Recording a sample and *exposing* it over HTTP are two different things. `MetricsRecorder.record(...)` writes into a **static, in-process** Prometheus registry (`MicrometerMetricsRecorder`'s own `PrometheusMeterRegistry`, one per JVM) — nothing about recording a sample starts a server or pushes anything anywhere. Something still has to scrape that registry and serve it as text over HTTP.

- **Embedded mode** (TSS running inside `payos-runtime`): no extra configuration needed. TSS shares the host's JVM, and `payos-server-http`'s own `GET /metrics` endpoint already scrapes that exact same static registry — TSS's job-execution metrics show up there automatically, next to every other PayOS metric, the moment `JobMetricsEmitter` records one. This is the normal, expected deployment for metrics.
- **Standalone mode** (TSS as its own process): there is **no HTTP server anywhere in that process** — `payos-job-scheduler` doesn't depend on `payos-server-http` at all. Without `TSS_METRICS_HTTP_PORT` set, recorded samples sit in that process's own in-memory registry and are never reachable from outside it — recorded, but not exposed. Set `TSS_METRICS_HTTP_PORT` (or `metricsHttpPort` in `tss-config.json`) to a positive port to start a tiny, purpose-built Prometheus HTTP server (`io.prometheus.metrics.exporter.httpserver.HTTPServer`, wired directly against the same registry `MicrometerMetricsRecorder.prometheusRegistry()` exposes) — point your scraper at `http://<standalone-host>:<port>/metrics` the same way you'd point it at any other Prometheus target. Everything about how a sample becomes a metric (naming, tags, counter/histogram mapping) stays identical either way — this setting only controls whether something is listening to serve it.

This is deliberately opt-in (`0` = disabled by default): a brand-new network listener on every standalone TSS node isn't something to turn on silently.

**A misconfigured port never crashes the scheduler.** If the configured port is already in use (or binding otherwise fails), TSS logs a warning and keeps running — job scheduling itself is completely unaffected, you simply won't have `/metrics` reachable for that run. Check the startup logs for `Failed to start the standalone metrics HTTP server` if the endpoint isn't responding.

## 13. Sensitive data masking

Before a script error's message ever reaches `tss_job_execution.failure_message` or a log line, TSS masks sensitive-looking fragments inside it — always on, no configuration, nothing to opt into. This applies equally to an error that bubbles up from inside a `$Parallel` worker (§4) — a per-item failure's message is masked the same way before it's ever recorded in that item's `error` field or logged.

**What gets masked:** any `key: value`/`key=value`-shaped fragment whose key name matches PayOS's one canonical denylist (`password`, `secret`, `token`, `apikey`, `privatekey`, `accesskey`, `credential`, `pan`, `cardnumber`/`creditcard`, `cvv`/`cvv2`/`cvc`, `pin`/`pinblock`, `ssn`, `iban`, `authorization`, `cookie` — the same list every other PayOS component uses, matched case-insensitively regardless of separator style). Only the *value* is replaced, with `***`; the key name and the rest of the message are left untouched.

```
throw new Error("password=hunter2 invalid")
```
becomes, in both `tss_job_execution.failure_message` and the exception message TSS's own logs carry:
```
password=*** invalid
```

**This is explicitly best-effort, not a guarantee — write defensively, don't rely on it to catch everything.** It's a pattern scanner, not a value-content scanner: a message with no recognizable `key:`/`key=` shape at all passes through completely unchanged. A bare, unlabeled secret with no key prefix — a raw card number pasted into a message with nothing like `cardNumber:` in front of it — is **not** caught; there's no way for a key-name-based mechanism to know an unlabeled value was ever sensitive. If your script constructs its own error messages, prefer including a recognizable field name when the value might be sensitive (`throw new Error("token=" + token)` rather than `throw new Error(token)`) — the former gets masked, the latter doesn't.

**Metrics are masked too, defensively** — `JobMetricsEmitter`'s tag map passes through the same canonical masking mechanism before every sample is recorded. Today's own tags (`scriptPath`, `outcome`, `triggerType`) never match the sensitive-key list, so this is normally invisible; it exists so a future tag addition doesn't accidentally bypass masking.

## 14. Secrets, encrypted config, and license validation (standalone mode)

Added 2026-11-20. Standalone TSS (`run` command — `sync`/`trigger`/`list` are unaffected, already gated on direct database access) now validates its license before reading `tss-config.json` at all, the same way `BootServer` does for `payos.json`, but with a lighter check of its own: `LicenseAuthenticityValidator` verifies signature, validity window, `issued_at`, the `licensee.client_id`/`key_envelope.key_id` binding, and machine fingerprint only when the license document declares `machine_bindings` at all — never entitlements or quotas, which TSS has none of its own to enforce. `PAYOS_LICENSE_DEV_MODE` (the same variable the kernel reads) controls it: unset or `true` (the default) is a no-op, exactly as before this version; `false` enables the real check. The editor secret provider connection needed to verify the signature is resolved purely from environment variables (`PAYOS_EDITOR_SECRET_TYPE`, `PAYOS_EDITOR_SECRET_CFG_*`, `PAYOS_EDITOR_ID`, `PAYOS_EDITOR_KEY_NAME`) — the same ones the kernel uses for its own pre-config license check, since `tss-config.json` isn't readable yet at this point in startup either.

A successful check also unwraps the license's `key_envelope` AES key and installs it on `CryptoService` — the same split-key-protected (`SplitKeyGuard`) in-memory key the kernel's own `BootServer` installs from a validated license. Two consequences, both new in this version:

1. **Every JSON file standalone TSS reads can now reference a `${VAR}`/`${VAR:-default}`/`${VAR:?message}`/`${file:/path}`/`${config:a.b}` token** instead of a literal value — `tss-config.json`, `jobs.json`/`custom-jobs.json`/`platform-jobs.json`, and the PayOS config file this module reads for tenant/platform database settings, resolved via the exact same `EnvVarResolver` the kernel's own `ConfigLoader` uses (see [configuration/env-var-resolution.md](../configuration/env-var-resolution.md)). This supersedes §1's and §6.1's earlier statements above that these files never expand placeholders. `template.json`'s own `{{tenantId}}` substitution is a separate, earlier step — see §2 — and the two never collide: `{{tenantId}}` is substituted once, into the materialized `jobs.json` text, before `${...}` tokens in that same text are ever resolved.
2. **Every one of those files, plus every job script (`.js`) `FileSystemScriptLoader` reads, can be shipped encrypted** with `payosv2-packer` (`P8G2` AES/GCM), decrypted via `CryptoService.decryptIfEncrypted` before being parsed/loaded. In dev mode (no license check), `CryptoService` has no key, so an actually-encrypted file fails to load with "Encryption key not configured" — the same failure mode the kernel has without a license.

Full mechanism: [architecture/license-validation-architecture-v5-2026-11-20.md §17](../architecture/license-validation-architecture-v5-2026-11-20.md#17-payos-job-scheduler-tss-standalone--licenseauthenticityvalidator). Operator procedure (preparing the license file and environment variables for a deployment): [operations guide](../operations/task-scheduling-system-v25-2026-12-16.md#license-validation-checked-before-any-configuration-file).

## Next

- [Configuration: Task Scheduling System](../configuration/task-scheduling-system-v15-2026-12-16.md) — condensed config-key reference, for a quick lookup once you know this material.
- [Operations: Task Scheduling System](../operations/task-scheduling-system-v25-2026-12-16.md) — deployment modes, clustering, starting/stopping, operational troubleshooting.
- [Architecture: Task Scheduling System class diagram](../architecture/job-scheduler-class-diagram-v26-2026-12-16.md) — internal design, every production class (French).
- [Architecture: License validation, §17](../architecture/license-validation-architecture-v5-2026-11-20.md#17-payos-job-scheduler-tss-standalone--licenseauthenticityvalidator) — `LicenseAuthenticityValidator`'s own design, in full.
- [Data access](data-access.md) / [Platform database usage](platform-database-usage.md) — the same `$DB`/`$PlatformDB` concepts as used by API scripts, for comparison.
- [Queue messaging](queue-messaging.md) / [Queue setup guide](queue-setup-guide.md) — the `$Queue`/`QueueBinding` API and Transactional Outbox mechanism §3's `$Queue` subsection reuses, and how a queue client gets configured in the first place.
- [Tenant quota enforcement](tenant-quota-enforcement.md) — the separate, HTTP-request-side quota mechanism.
