# Extensions & service adapters

PayOS loads plugin code from the filesystem at runtime through dedicated classloaders. Two
plugin families exist: **service adapters** (SPI service backends — database, queue, secrets) and
**extensions** (Java libraries, historically callable from scripts via `Java.type()`). A third,
transport plugins for TCP, is configured per server. This page covers the discovery paths and
classloader hierarchy; the design rationale is in
[architecture/extensibility.md](../architecture/extensibility.md).

> **Extensions are no longer reachable from scripts (2026-12-21).** `Java.type()` is fully
> blocked for every class, so a JAR placed in `extensions-dir` is still loaded into a
> classloader, but no script can resolve any of its classes anymore. See
> [developer/java-extensions.md](../developer/java-extensions.md) for what this changes and what
> options remain.

> **Not to be confused with the connector *framework*.** The "service adapters" on this page are
> SPI backend plugins (database/queue/secret factories) selected by `service-adapters-dir` and
> already wired into `BootServer`. PayOS also has a separate, newer **connector framework** for
> business/payment connectors invoked from scripts via `$Connector(...)`, configured through
> `connectors.json` and a `META-INF/connector.properties` descriptor — see
> [connector-framework-parameters-v5-2026-12-09.md] (connector-framework-parameters-v5-2026-12-09.md).
> Until 2026-08-11 the two mechanisms shared the word "connector"; the service-adapter loader was
> renamed to remove that clash rather than continue documenting around it.

## Discovery paths

| Plugin family | Bootstrap key | Env var | System property |
| --- | --- | --- | --- |
| Service adapters (SPI backends) | `service-adapters-dir` | `PAYOS_SERVICE_ADAPTERS_DIR` | (set) |
| Extensions (script-callable Java) | `extensions-dir` | `PAYOS_EXTENSIONS_DIR` | (set) |
| TCP codec/handler plugins | `tcp-handlers-dir` (per server) | `TCP_HANDLERS_DIR` | (set) |

**Resolution order for each:** system property → environment variable → bootstrap/server
key. This lets operators override locations per environment without editing the bundle.

```json
{
  "service-adapters-dir": "connectors",
  "extensions-dir": "extensions"
}
```

## Classloader hierarchy

PayOS layers classloaders so that application code can see extensions, which can see
service adapters, which can see the runtime:

```
application  →  extension  →  service-adapter  →  runtime
```

- `ServiceAdapterLoader` builds the service-adapter classloader from JARs in `service-adapters-dir`; the
  result is set via `PayOSConfig.setServiceAdapterClassLoader(...)`.
- `ExtensionLoader` builds the extension classloader from JARs in `extensions-dir`; set via
  `PayOSConfig.setExtensionClassLoader(...)`. This classloader is still installed as the GraalVM
  context host classloader, but it has no observable effect from a script anymore: `Java.type()`
  is fully blocked, so no lookup ever reaches this classloader to resolve against it.

## What goes where

| Put it in service adapters when… | Put it in extensions when… |
| --- | --- |
| It implements an SPI factory (`IDatabaseServiceFactory`, `IQueueClientFactory`, `ISecretProviderFactory`, `IWebhookDispatcherFactory`, `INotificationServiceFactory`, `ICacheStoreFactory`). | (No longer applicable — a script can't reach an extension class via `Java.type()` anymore. See [developer/java-extensions.md](../developer/java-extensions.md).) |
| It is selected by a config `type` (e.g. `nats`, `vault`, `http`). | — |
| It needs a JDBC driver or broker client. | — |

> **The session store is the one exception**: `ISessionStoreFactory` is discovered via a
> **standard** `ServiceLoader` (not the service-adapter classloader) rather than staged in
> `service-adapters-dir`, and selected by its own config key (`security.sessionStoreType`). See
> [security-oidc.md#distributed-session-storage](security-oidc.md#distributed-session-storage).
> In practice `session-service-redis` still only needs to be on the runtime classpath — already
> the case when it's a `payos-runtime` dependency, same as the standard service adapters below.
> (Until 2026-08-11 the webhook dispatcher was a second exception alongside the session store;
> `WebhookDispatchers` now resolves through the service-adapter classloader like every other
> factory, so it no longer is.)

## TCP transport plugins

For the `tcp` transport, decoder/encoder/handler plugins are scanned from `tcp-handlers-dir`.
The first concrete implementation of each interface wins; UTF-8 defaults apply otherwise. See
[servers.md](servers.md) and
[architecture/extensibility.md](../architecture/extensibility.md).

## Operational placement

Operators stage the right JARs (and their transitive dependencies) into these directories per
deployment. The fat runtime JAR already embeds the standard service adapters; additional or
alternative backends are dropped into `service-adapters-dir`. See
[operations/deployment.md](../operations/deployment.md).

## Next

- [Architecture: extensibility](../architecture/extensibility.md)
- [developer/java-extensions.md](../developer/java-extensions.md)
- [operations/deployment.md](../operations/deployment.md)
