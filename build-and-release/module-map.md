# Module map

The canonical list of PayOS modules — what each one is, the artifact it produces, and how it
fits together. Versions are in [versioning.md](versioning.md).

## Core

| Module | Artifact | Role |
| --- | --- | --- |
| `payos-parent` | parent POM | Java 21 + dependency version management. |
| `payos-bom` | `payos-core-bom` | BOM that pins platform versions for consumers (owns `payos-kernel.version`). |
| `payos-kernel` | `payos-kernel` | The rigid core: config, servers abstraction, resources, scripting, security, multi-tenancy, hooks, SPIs. Entry point `ma.s2m.payos.BootServer`. |
| `payos-runtime` | runnable fat JAR | Shades the kernel + transports + standard connectors into one executable (`BootServer`). |

## Transports (`ServerProvider` implementations)

| Module | Protocol(s) | Key types |
| --- | --- | --- |
| `payos-server-http` | `http`, `https` | `HttpServerProvider`, `HttpsServerProvider`, `HttpServer`, `SwaggerUIHandler`. |
| `payos-server-tcp` | `tcp` | `TcpServerProvider`, `TcpServer`; plugin interfaces `TcpMessageDecoder/Encoder/Handler`. |
| `payos-server-queue` | `queue` | `QueueServerProvider`, `QueueServer`. |
| `payos-server-topic` | `topic` | `TopicServerProvider`. |

## Service connectors (SPI implementations)

| Module | SPI | Type | Binding |
| --- | --- | --- | --- |
| `database-service` (`dynamic-database-service`) | `IDatabaseServiceFactory` | (kernel-managed) | `$DB` |
| `queue-service-nats` | `IQueueClientFactory` | `nats` | `$Queue` |
| `webhook-service-http` | `IWebhookDispatcherFactory` | `http` | `$WebHooks` |
| `secret-service-filesystem` | `ISecretProviderFactory` | `filesystem` | `$Secrets` |
| `secret-service-vault` | `ISecretProviderFactory` | `vault` | `$Secrets` |
| `payos-secret-api` | (SPI definitions) | — | (`ISecretProvider`, models, exceptions) |
| `session-service-redis` | `ISessionStoreFactory` | `redis` | `PayOSSessionStore` (OIDC sessions) |
| `payos-hsm-payshield` | `IHsmFactory` | `payshield` | Thales payShield 10K HSM adapter (`PayShieldHsmFactory`, `PayShieldHsm`). |
| `payos-analytics-queue` | `IAnalyticsRecorder` | `queue` | `QueueAnalyticsRecorder`, publishes analytics events to the broker bound via `$Queue`. |
| `payos-connector-terminal-routing-store-database` | `IConnectorTerminalRoutingStoreFactory` | `database` | `DatabaseConnectorTerminalRoutingStore` — durable connector DLQ/terminal-routing evidence, resolved via `ConnectorTerminalRoutingStores.resolve(type, config)`. |
| `payos-connector-terminal-routing-store-filesystem` | `IConnectorTerminalRoutingStoreFactory` | `filesystem` | `FilesystemConnectorTerminalRoutingStore` — connector DLQ/terminal-routing evidence in one configurable JSON-lines file, resolved via `ConnectorTerminalRoutingStores.resolve(type, config)`. |

> The session-store factory is the one exception, discovered via a standard `ServiceLoader`; the
> database/queue/secret/webhook service adapters are all loaded from `service-adapters-dir` via
> the service-adapter classloader. See
> [configuration/extensions-connectors.md](../configuration/extensions-connectors.md).
> `session-service-redis` is optional — omitting it from `payos-runtime`'s dependencies keeps
> `security.sessionStoreType` defaulting to the kernel's in-memory `ISessionStore`.

## Tooling

| Module | Command | Role |
| --- | --- | --- |
| `payos-pm` | `apm`, `cpm`, `ppm` | App/capability/product package managers. |
| `secret-service-filesystem` | `spm` | Filesystem secret manager CLI. |
| `payosv2-packer` | `edc` | Bundle encrypt/pack/unpack. |
| `pdoc` | `pdoc` | Static OpenAPI generator. |
| `payos-docshub` | `docshub` | Documentation aggregator. |
| `payos-license-generator` | — (standalone HTTP service) | License issuance service (`Main`, `LicenseGeneratorHttpServer`); loads an `ISecretProvider`/`IAsymmetricCryptoSecretProvider` via the service-adapter classloader to sign licenses. |

## What the runtime embeds

`payos-runtime` (1.8.0-RELEASE) shades:

- payos-kernel 1.8.0-RELEASE
- payos-server-http 1.2.0, payos-server-tcp 1.0.6, payos-server-queue 1.1.0-RELEASE
- dynamic-database-service 1.1.9-RELEASE
- queue-service-nats 1.1.0-RELEASE
- session-service-redis 1.0.0-RELEASE
- webhook-service-http 1.0.4-RELEASE
- payos-secret-api 1.0.0-RELEASE, secret-service-filesystem 1.1.0-RELEASE, secret-service-vault 1.1.0-RELEASE
- payos-notification-api 1.0.0-RELEASE, payos-notification-connector 1.1.0-RELEASE, connector-sdk 1.2.0-RELEASE

`secret-service-vault` is shaded directly into the runtime jar alongside `secret-service-filesystem` — it is a direct payos-runtime` dependency, not an additional/alternative service-adapter-jar-only backend. A different queue/DB backend would still be deployed as service-adapter JARs in `service-adapters-dir`.

## Dependency direction

```
consumers → payos-bom (versions)
runtime   → kernel + transports + connectors (shaded)
transports/connectors → kernel SPIs only (never depend on each other)
```

The kernel never depends on a connector implementation — only on its SPI interface.

## Next

- [versioning.md](versioning.md)
- [architecture/extensibility.md](../architecture/extensibility.md)
