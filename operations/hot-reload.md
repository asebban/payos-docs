# Hot reload

PayOS applies configuration changes **without a restart**. A `ConfigWatcher` monitors the
configuration files and, on change, drives `BootServer.reloadConfiguration()` to atomically
swap the live settings and reinitialize services. This page explains what reloads, how it is
safe, and what to watch.

## How it works

```
ConfigWatcher (NIO WatchService over the config paths)
   CREATE / MODIFY / DELETE event
      → BootServer.reloadConfiguration()
           - reload + merge config (same pipeline as bootstrap)
           - atomically swap PayOSConfig.settings / applications / dataSources
           - reinitialize services (DB, queue, secrets, webhooks)
           - invalidate the hook cache
```

`PayOSConfig.settings` is a **volatile** map and the swap is atomic, so in-flight requests
either see the old or the new configuration consistently — never a half-applied state.

## Disabling hot reload

Hot reload is **enabled by default**. To disable it, set `config-hot-reload-enabled` to
`false` in `payos.json` or `bootstrap.json`:

```json
{
  "config-hot-reload-enabled": false
}
```

When disabled, the `ConfigWatcher` is not started and configuration changes require a full
restart.

### When to disable

- **High-security environments** where configuration changes must go through a controlled
  deployment pipeline with explicit restarts.
- **Production environments** where changes are managed exclusively via container orchestration
  or configuration management tools and automatic reload is not desired.
- **Debugging scenarios** where stable configuration is required to reproduce an issue.
- **Regulated environments** where all changes must be auditable through deployment records
  rather than runtime file modifications.

## What reloads

- **Settings** from `payos.json` (bundle entrypoint) and the merged runtime configuration files
  under `configDir` (typically `config/bootstrap.json`).
- **Applications** registry (`applications`).
- **Data sources** and service initializations.
- **Hooks** — the hook cache is invalidated so new/changed hooks take effect.
- **Rule base (`$Rules`)** — each app's `.drl` files (watched alongside config JSON, under its resolved `rules.path` directory) are recompiled per app; see [configuration/rule-engine-service-v1-2026-12-03.md §5](../configuration/rule-engine-service-v1-2026-12-03.md#5-boot-hard-vs-hot-reload-tolerant-compile-failures) for why a compile failure here is only logged rather than rejecting the whole reload. **TSS's own, separate `$Rules`** (`payos-job-scheduler`'s `jobs/<tenantId>/rules/*.drl` + `jobs/platform-rules/*.drl`) is watched and recompiled independently of this mechanism — never through `ConfigWatcher`/`BootServer` above, even in embedded mode — see [operations/task-scheduling-system-v24-2026-12-03.md §Hot reload](task-scheduling-system-v24-2026-12-03.md#hot-reload).

## Safe service reinitialization

When the database configuration changes, the previous Hibernate `SessionFactory` is **retired
gracefully**: it is closed after
`database-service.retired-session-factory-close-delay-seconds` to let in-flight work drain.
This avoids tearing connections out from under active requests. See
[configuration/database-service.md](../configuration/database-service.md).

**`platform-database-service` does not get the same grace period.** When it changes, the previous connection pool backing `$PlatformDB` is closed immediately and synchronously — there is no delayed-close equivalent yet. Avoid reloading configuration that changes `platform-database-service` while requests actively using `$PlatformDB` are in flight. See [configuration/platform-database-service.md](../configuration/platform-database-service.md).

## What to expect operationally

- Edits to watched files are picked up automatically — no `/stop` + relaunch needed for
  configuration changes.
- The watcher logs reload events; monitor these to confirm a change was applied.
- Avoid assumptions of static, one-time configuration in custom code — values can change at
  runtime. (Project convention: do not introduce static one-time config assumptions.)

## When a restart is still required

- Replacing **SPI service-adapter/extension JARs** (`service-adapters-dir`/`extensions-dir`) on the
  classpath — those classloaders are built at startup.
- Changing the set of **server listeners** in ways that require rebinding ports.

**Business/payment connector JARs (the `$Connector` framework)** are re-scanned and
re-initialized from scratch on every config-file change, via the same watcher/
`config-hot-reload-enabled` flag — `ConnectorFrameworkInitializer` closes every currently
active connector and isolated classloader, then rebuilds the registry from
`connectors.json` + `<runtimeBaseDir>/connectors/`. This is a full rebuild, not the graceful,
single-connector, drain-then-swap replacement `ConnectorRuntimeReloader` implements (validate
the replacement JAR reaches `READY`, drain in-flight calls against the *current* connector
only, then switch) — that finer-grained mechanism exists and is tested (see
[configuration/connector-framework-parameters-v3-2026-08-11.md](../configuration/connector-framework-parameters-v3-2026-08-11.md)
§4) but is not yet called from the config-watcher path described here.

For everything else, perform a controlled restart (e.g. `/stop` then relaunch, or your
service manager). See [deployment.md](deployment.md).

## Task Scheduling System jobs (`jobs/`)

The Task Scheduling System (TSS, `payos-job-scheduler`) reloads its own job declarations (`jobs/<tenantId>/jobs.json`, `custom-jobs.json`, `jobs/platform-jobs.json`) without a restart, with the same `ConfigWatcher` mechanism but **its own watcher instance**, separate from the one described above, in both standalone and embedded modes. A change to `payos.json` does not reload TSS jobs, and a change to `jobs/` does not trigger `BootServer.reloadConfiguration()`.

- About 2 s after the last change, TSS re-reads `jobs/` and reconciles its scheduler: new jobs are scheduled, changed cron expressions, `parallelizable` flags and `arguments` are applied, and jobs no longer declared are deleted. The change reaches every node of the cluster at once.
- A file that cannot be parsed abandons the pass; the scheduler keeps running as it was.
- Controlled by `task-scheduler.scheduler.hotReloadEnabled` (embedded) or `TSS_HOT_RELOAD_ENABLED` (standalone), on by default, independent of `config-hot-reload-enabled`. When it is off, or on volumes that do not deliver file events (NFS, Kubernetes ConfigMaps), run the TSS `sync` command instead.
- Still requires a TSS restart: the first jobs of a brand-new tenant, and a change of a tenant's `mappingFiles`.

See [operations §Changing jobs without a restart](task-scheduling-system-v24-2026-12-03.md#changing-jobs-without-a-restart).

## Next

- [deployment.md](deployment.md)
- [observability.md](observability.md)
- [architecture/runtime-architecture.md](../architecture/runtime-architecture.md)
