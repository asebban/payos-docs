Last updated: 2026-11-30
Version: 2 — supersedes v1 (unversioned): adds the `new Date()` interop caveat below, found independently twice against real bundles.

# Data access (`$DB`)

When a [database service](../configuration/database-service.md) is configured, scripts receive the `$DB` binding — an `IDatabaseService` backed by the `dynamic-database-service` connector (Hibernate-based). This page covers using `$DB` from JavaScript; the connector's configuration keys are in [configuration/database-service.md](../configuration/database-service.md), and the architectural model is in [architecture/data-architecture.md](../architecture/data-architecture.md).

## Tenant scoping is automatic

You never pass a tenant to `$DB`. The kernel binds the current tenant to the database service for the lifetime of the request (`setCurrentTenant` + `beginRequestScope`), so all access is scoped to the request's tenant and isolation mode automatically. See [multi-tenancy](../architecture/multi-tenancy.md).

## Querying

```javascript
function execute(request, controlData) {
    var accounts = $DB.find(
        "SELECT id, balance FROM account WHERE status = :status",
        {status: "ACTIVE"}
    );
    return { count: accounts.length, accounts: accounts };
}
```

## Writing

```javascript
function execute(request, controlData) {
    var id = $DB.save("account", {
        owner: $Principal.get("id"),
        balance: 0
    });
    $Response.setStatusCode(201);
    return { id: id };
}
```

> The exact method surface (`find`, `save`, `update`, `delete`, named operations) is provided by `DynamicDataAccessService`. See the connector's own reference, `database-service/docs/ DynamicDataAccessService.md`, for the complete API.

**A plain JS `new Date()` does not survive being embedded in the object passed to `$DB.save(...)`/`update(...)`.** GraalVM's interop coerces it into a generic `java.util.HashMap` of its own enumerable properties rather than a real `java.util.Date`, which makes Hibernate's flush fail with `class java.util.HashMap cannot be cast to class java.util.Date` for any property mapped as `type="timestamp"` (or `date`/`time`). Build a genuine host `Date` instead:

```javascript
$DB.save("account", {
    owner: $Principal.get("id"),
    balance: 0,
    createdAt: $Types.newDate()   // not new Date() — see scripting-bindings.md#types
});
```

(Until 2026-12-21 this used `var JavaDate = Java.type("java.util.Date"); new JavaDate()` — `Java.type()` is now fully blocked, so `$Types.newDate()` is the replacement.)

Found independently twice already (`atomicity-test`/`topic-test` in `client2`) — easy to miss since nothing fails until the write actually flushes, and the stack trace points at Hibernate, not at the script line that built the value.

## Data-model mapping files

An application can declare entity/data-model mappings through `mapping-files` in its [application configuration](application-model.md). These describe how logical entities map to the underlying schema, letting `$DB` resolve named operations. It is also possible to just put by convention the mapping files in `model/` sub-directory of the application.

## Transactions and request scope

Each request opens a database **request scope** before bindings are injected and closes it in the `finally` stage of the pipeline (`endRequestScope`). Work performed via `$DB` during the request participates in that scope — including every nested endpoint-to-endpoint call the request makes via `$Api.get/post/put/delete` (same thread, in-process) — so you never manage connections manually.

The same request scope now also carries **one transaction for the whole request**, opened automatically before your script runs and committed — or rolled back, if your script throws — exactly once, when the entry endpoint's response is ready. This holds across nested `$Api.*` calls too: an endpoint your script calls joins the same transaction and has no way to end it early or affect a caller further up the chain. There is no `beginTransaction`/`commitTransaction`/`rollbackTransaction` on `$DB` any more — a write is just a write; the platform decides when it becomes durable. See [database-service/docs/DynamicDataAccessService.md](../../database-service/docs/DynamicDataAccessService.md) §8 for the full mechanics.

One escape hatch remains: `$DB.markRollbackOnly()`. Any endpoint in the call chain — the entry endpoint or one it calls — can flag the shared transaction so it can only be rolled back, even if the entry endpoint's own script never sees an error and returns what looks like a success response. The platform then overrides that response with `409 Conflict` rather than let a caller believe a rolled-back write succeeded. It's asymmetric on purpose: a script can request a rollback from anywhere, but only the platform ever decides to actually commit or end the transaction.

This same transaction is also what `$Audit.logEvent(...)` and `$Queue.publish(destination, message)` join — by default, on any endpoint that doesn't declare `atomicityScope: "platform"` in `mappings.json`. If your endpoint uses `$PlatformDB` instead of `$DB` for its writes, declare `atomicityScope: "platform"` so `$Audit`/`$Queue` ride on the right transaction instead — see [architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md). Declaring `atomicityScope: "platform"` also removes `$DB` from the endpoint entirely (`typeof $DB === 'undefined'`), not just the transaction wiring.

## Schema and isolation

The schema and isolation behavior come from configuration, not script code:

- `database-service.schema` / per-tenant `default-database-schema`,
- `multitenancy.default-isolation-mode`,
- connection pool sizing (`max-pool-size`, `minimum-idle`),
- `ddl-auto` for schema management.

These are documented in
[configuration/database-service.md](../configuration/database-service.md) and
[configuration/multi-tenancy.md](../configuration/multi-tenancy.md).

## Raw SQL is not available here

`IDatabaseService` has a `nativeList`/`nativeQuery`/`nativeUpdate` surface (raw SQL via JDBC, for cases where ORM hydration overhead or HQL's expressiveness is the bottleneck), but `$DB` on an API endpoint script deliberately doesn't delegate it — only TSS job scripts get it, via the same binding's job-side counterpart. See [task-scheduler-guide.md §3](task-scheduler-guide-v26-2026-12-16.md#native-sql-nativelistnativequerynativeupdate) for the full method surface and reasoning. If an endpoint needs raw-SQL performance, move that logic into a job and have the endpoint trigger or poll it.

## If `$DB` is missing

`$DB` is injected only when a database service is configured. If your script references it
without a configured connector, the binding will be absent. Configure the
[database service](../configuration/database-service.md) and ensure the
`dynamic-database-service` service-adapter JAR (and its JDBC driver) are on the
[service-adapters path](../configuration/extensions-connectors.md).

## Next

- [Architecture: atomicity across `$DB`, `$Audit`, and `$Queue`](../architecture/atomicity-db-audit-queue-v10-2026-10-20.md) — `atomicityScope`, and how `$Audit`/`$Queue` ride on this same transaction.
- [Configuration: database service](../configuration/database-service.md)
- [Architecture: data architecture](../architecture/data-architecture.md)
- [Platform database usage (`$PlatformDB`)](platform-database-usage.md) — the tenant-independent counterpart to `$DB`, for reference/master data shared by every tenant.
