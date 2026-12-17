Created : 2026-09-30
Dernière mise à jour : 2026-12-16
Version : v26 — succède à v25 : documente le septième type de déclencheur, `file-watch` (§17.1, §17.2, §17.11) — détection par scrutation périodique d'un répertoire, sans état persisté entre deux redémarrages (contrairement à `dependency`, qui, lui, tient son état dans `tss_dependency_join`/`tss_dependency_state`). v25 (correction de `DriverDelegateResolver`, §6) reste valable.

# Diagramme de classes — Task Scheduling System (`payos-job-scheduler`)

**Audience :** architectes, tech leads, contributeurs à `payos-job-scheduler`, `database-service`, `payos-foundation`, `payos` (kernel), `payos-server-http` et `payos-connector-api`
**Périmètre :** les Stories 1.1 et 1.2 (§4-8, 10-11, y compris la résolution du gap AC1), **plus les Stories 2.1 et 2.2 de l'Epic 2** (§13 — package `history/`, détection de misfire, quota de concurrence par tenant, requêtes d'historique), **plus la Story 2.3** (§14 — package `metrics/`, émission `PayOSMetrics`, exposition HTTP Prometheus en mode standalone), **plus la Story 2.4** (§15 — masquage des données sensibles via `history/SensitiveDataScrubber`, réutilisation de `SensitiveFieldMasker`), **plus la gestion du cycle de vie des jobs** (§16, ajouté 2026-11-03 — packages `reconciliation/` et `admin/`, rechargement à chaud de `jobs/`, provisionnement des répertoires tenant depuis `jobs/template.json`, arguments stockés dans le `JobDataMap`, déclenchement manuel et `triggerType`), **plus le chargement de `service-adapters-dir` en mode standalone et la correction de la réconciliation des jobs plateforme** (§16.11, ajouté 2026-11-09), **plus la résolution de `tss-config.json` par rapport au répertoire de base** (§16.12, ajouté 2026-11-09), **plus les déclencheurs génériques** (§17, ajouté 2026-11-13 — packages `trigger`/`trigger.types`, six types de déclencheur dont les nouveaux `queue` et `dependency`, remplaçant le schéma cron unique et le déclenchement manuel décrits au §16 — voir aussi [ADR-0009 v5](adr/0009-task-scheduling-system-v5-2026-11-13.md)), plus les classes d'appui touchées dans `database-service`, `payos-foundation`, `payos` (kernel), `payos-server-http` et `payos-connector-api`.
**Trou comblé le 2026-11-13 :** les Stories 1.3, 1.4 et 1.5 de l'Epic 1 (jobs de niveau plateforme, `custom-jobs.json`, `ExclusiveScriptJob`/`@DisallowConcurrentExecution`) étaient `done` depuis la Story 1.2 mais n'avaient jamais été décrites ici — voir [§9](#9-historique-de-la-couverture--stories-13-15-documentées-en-retard) pour leur description et pour l'historique de ce retard.
**Document vivant :** ce diagramme sera mis à jour au fil des prochaines stories.

---

## Table des matières

1. [Objectif et méthodologie](#1-objectif-et-méthodologie)
2. [Légende](#2-légende)
3. [Vue d'ensemble](#3-vue-densemble)
4. [`payos-foundation` — le contrat `IDatabaseService`](#4-payos-foundation--le-contrat-idatabaseservice)
5. [`database-service` — l'implémentation Hibernate](#5-database-service--limplémentation-hibernate)
6. [`payos-job-scheduler/jobstore` — configuration du `JobStore` Quartz](#6-payos-job-schedulerjobstore--configuration-du-jobstore-quartz)
7. [`payos-job-scheduler/bootstrap` — points d'entrée et cycle de vie](#7-payos-job-schedulerbootstrap--points-dentrée-et-cycle-de-vie)
8. [`payos-job-scheduler/registration` et `execution` — chargement et exécution des jobs](#8-payos-job-schedulerregistration-et-execution--chargement-et-exécution-des-jobs)
9. [Historique de la couverture — Stories 1.3-1.5 documentées en retard](#9-historique-de-la-couverture--stories-13-15-documentées-en-retard)
10. [Flux d'exécution complet, pas à pas](#10-flux-dexécution-complet-pas-à-pas)
11. [Un piège de nommage à connaître](#11-un-piège-de-nommage-à-connaître)
12. [Références](#12-références)
13. [Stories 2.1 et 2.2 — le package `history/`, misfire, quota de concurrence](#13-stories-21-et-22--le-package-history-misfire-quota-de-concurrence)
14. [Story 2.3 — métriques (`metrics/`) et exposition HTTP standalone](#14-story-23--métriques-metrics-et-exposition-http-standalone)
15. [Story 2.4 — masquage des données sensibles (`history/SensitiveDataScrubber`)](#15-story-24--masquage-des-données-sensibles-historysensitivedatascrubber)
16. [Cycle de vie des jobs — réconciliation, rechargement à chaud, administration, provisionnement](#16-cycle-de-vie-des-jobs--réconciliation-rechargement-à-chaud-administration-provisionnement)
17. [Déclencheurs génériques — packages `trigger`/`trigger.types`](#17-déclencheurs-génériques--packages-triggertriggertypes-2026-11-11-à-2026-11-15)

---

## 1. Objectif et méthodologie

Ce document complète [ADR-0009](adr/0009-task-scheduling-system.md) (la décision) et `payos-job-scheduler/_bmad-output/planning-artifacts/architecture.md` (l'architecture narrative propre au module, tenue par le workflow BMad). Là où ces deux documents expliquent *pourquoi* TSS est structuré ainsi, celui-ci répond à une question différente — *quelles classes existent, où vivent-elles, et comment se relient-elles* — au niveau du code réellement écrit, pas du plan.

Chaque classe listée a été localisée par lecture directe du code source (pas d'inférence à partir des noms), dans les répertoires suivants :
- `payos-job-scheduler/src/main/java/ma/s2m/payos/scheduler/{jobstore,bootstrap,registration,execution}/`
- `database-service/src/main/java/ma/s2m/` (`DynamicDataAccessService` et sa classe imbriquée `TenantConfig`)
- `payos-foundation/src/main/java/ma/s2m/payos/database/IDatabaseService.java`
- `payos/src/main/java/ma/s2m/payos/database/DatabaseServiceInitializer.java` (kernel — nouveau dans ce périmètre depuis la résolution du gap AC1, voir §7)

Les classes de test (`*Test.java`) sont exclues du périmètre. Les classes `payos` (kernel) et Quartz apparaissent comme dépendances de contexte (TSS les appelle) mais ne sont pas elles-mêmes détaillées membre par membre — seules leurs méthodes effectivement utilisées par TSS sont montrées. `DatabaseServiceInitializer` suit la même règle : seule sa méthode `resolveTenantDatabaseConnections` (ajoutée pour TSS, voir §7) est montrée, pas le reste de sa surface (`initialize`, `initializePlatform`, etc.), qui reste un détail interne du kernel sans lien avec TSS.

À ce stade (fin Story 1.2, résolution du gap AC1 incluse), le périmètre compte **23 classes/interfaces/records de production** portées par TSS et ses dépendances directement modifiées pour lui (`IDatabaseService`, `DynamicDataAccessService`, `DatabaseServiceInitializer`) :

| Module | Classes |
| --- | --- |
| `payos-foundation` | `IDatabaseService`, `IDatabaseService.DedicatedTenantSession` (interface imbriquée) |
| `database-service` | `DynamicDataAccessService`, `DynamicDataAccessService.TenantConfig` (classe imbriquée) |
| `payos-job-scheduler` / `config` | `IJobConfigSpec` |
| `payos-job-scheduler` / `jobstore` | `DriverDelegateResolver`, `TssDataSourceConfig`, `JobStoreConfigurer` |
| `payos-job-scheduler` / `bootstrap` | `SchedulerBootstrap`, `StandaloneMain`, `RuntimeIntegrationHook`, `StandaloneConfigLoader`, `TenantDatabaseRegistryLoader` |
| `payos-job-scheduler` / `registration` | `JobDefinition`, `TenantConfig`, `TenantJobRegistry`, `JobConfigLoader` |
| `payos-job-scheduler` / `execution` | `JobDatabaseBinding`, `JobContext`, `ScriptExecutionDependencies`, `ScriptJob`, `ScriptJobFactory`, `FileSystemScriptLoader` |

`payos` (kernel) n'apparaît volontairement pas dans ce tableau : `DatabaseServiceInitializer` existait déjà avant TSS et reste une classe kernel ordinaire — seule sa nouvelle méthode `resolveTenantDatabaseConnections` (et le petit `record TenantDatabaseDescriptor` qu'elle retourne — renommé depuis `TenantDatabaseConnection` le 2026-10-02, le nom initial prêtant à confusion avec une connexion ouverte ou un `DataSource`) a été ajoutée pour TSS, et elle est montrée comme dépendance de contexte au même titre que `DatabaseBinding`/`ScriptingEngineFactory`.

---

## 2. Légende

| Stéréotype de module | Repository |
| --- | --- |
| `<<foundation>>` | `payos-foundation` |
| `<<kernel>>` | `payos` (référencé pour contexte — non restructuré par TSS, une méthode y a été ajoutée pour TSS) |
| `<<database-service>>` | `database-service` |
| `<<job-scheduler>>` | `payos-job-scheduler` |
| `<<quartz>>` | Bibliothèque externe `org.quartz-scheduler:quartz` (pas du code PayOS) |

Chaque classe porte aussi un stéréotype de nature (`<<interface>>`, `<<record>>`, aucun pour une classe concrète ordinaire).

| Notation mermaid | Signification |
| --- | --- |
| `A --|> B` | `A` hérite de `B` (extends) |
| `A ..|> B` | `A` implémente l'interface `B` |
| `A ..> B : label` | `A` utilise/instancie/dépend de `B` |
| `A *-- B` | `A` possède `B` en composition |
| `A o-- B` | `A` possède `B` en agrégation (référence à un objet qui existe indépendamment) |

---

## 3. Vue d'ensemble

```mermaid
classDiagram
    class IDatabaseService {
        <<interface>>
        <<foundation>>
    }
    class DedicatedTenantSession {
        <<interface>>
        <<foundation>>
    }
    class DynamicDataAccessService {
        <<database-service>>
    }
    class JobDatabaseBinding {
        <<job-scheduler>>
    }
    class JobContext {
        <<job-scheduler>>
    }
    class ScriptExecutionDependencies {
        <<record>>
        <<job-scheduler>>
    }
    class ScriptJob {
        <<job-scheduler>>
    }
    class ScriptJobFactory {
        <<job-scheduler>>
    }
    class FileSystemScriptLoader {
        <<job-scheduler>>
    }
    class TenantJobRegistry {
        <<job-scheduler>>
    }
    class JobConfigLoader {
        <<job-scheduler>>
    }
    class SchedulerBootstrap {
        <<job-scheduler>>
    }
    class StandaloneMain {
        <<job-scheduler>>
    }
    class RuntimeIntegrationHook {
        <<job-scheduler>>
    }
    class TenantDatabaseRegistryLoader {
        <<job-scheduler>>
    }
    class DatabaseServiceInitializer {
        <<kernel>>
    }
    class DatabaseBinding {
        <<kernel>>
    }
    class Job {
        <<interface>>
        <<quartz>>
    }
    class JobFactory {
        <<interface>>
        <<quartz>>
    }
    class Scheduler {
        <<interface>>
        <<quartz>>
    }

    IDatabaseService *-- DedicatedTenantSession : interface imbriquée
    DedicatedTenantSession --|> IDatabaseService
    DynamicDataAccessService ..|> IDatabaseService
    DynamicDataAccessService ..|> DedicatedTenantSession
    JobDatabaseBinding ..> IDatabaseService : délègue tout $DB
    JobContext *-- JobDatabaseBinding : construit $DB
    JobContext ..> DatabaseBinding : construit $PlatformDB (kernel, inchangée)
    ScriptExecutionDependencies o-- IDatabaseService : multiTenantDatabaseService, platformDatabaseService
    ScriptJob ..|> Job
    ScriptJob o-- ScriptExecutionDependencies : injectée au constructeur
    ScriptJob ..> DedicatedTenantSession : openDedicatedSessionFor(tenantId)
    ScriptJob ..> JobContext : crée par exécution
    ScriptJobFactory ..|> JobFactory
    ScriptJobFactory ..> ScriptJob : instancie avec dépendances
    SchedulerBootstrap ..> Scheduler : construit/démarre
    SchedulerBootstrap ..> ScriptJobFactory : installe via setJobFactory
    SchedulerBootstrap ..> TenantJobRegistry : planifie chaque job de
    JobConfigLoader ..> TenantJobRegistry : construit
    StandaloneMain ..> JobConfigLoader : charge jobs/
    StandaloneMain ..> TenantDatabaseRegistryLoader : résout le registre tenant
    StandaloneMain ..> DatabaseServiceInitializer : initializePlatform(settings) — $PlatformDB
    StandaloneMain ..> FileSystemScriptLoader : construit le scriptLoader (pool partagé)
    StandaloneMain ..> SchedulerBootstrap : start(...) puis registerScriptJobs(...)
    RuntimeIntegrationHook ..> JobConfigLoader : charge jobs/
    RuntimeIntegrationHook ..> TenantDatabaseRegistryLoader : résout le registre tenant
    TenantDatabaseRegistryLoader ..> DatabaseServiceInitializer : resolveTenantDatabaseConnections(settings)
    TenantDatabaseRegistryLoader ..> IDatabaseService : createDatabaseService (via IDatabaseServiceFactory, ServiceLoader)
```

Ce diagramme relie les classes pivots ; le détail complet de chacune est dans les sections suivantes.

---

## 4. `payos-foundation` — le contrat `IDatabaseService`

```mermaid
classDiagram
    class IDatabaseService {
        <<interface>>
        <<foundation>>
        +newParams() Map
        +list(query, params, firstResult, maxResults) List
        +list(query, params, maxResults) List
        +list(query, params) List
        +unique(query, params) Object
        +first(query, params) Object
        +executeUpdate(query, params) int
        +get(entityName, id) Map
        +getFresh(entityName, id) Map
        +save(entityName, entity) Object
        +update(entityName, entity) void
        +delete(entityName, entity) void
        +deleteById(entityName, id) void
        +findAll(entityName) List~Map~
        +find(query, params) List
        +setCurrentTenant(tenantId) void
        +clearCurrentTenant() void
        +beginRequestScope() boolean
        +endRequestScope() void
        +commitRequestScope() boolean
        +rollbackRequestScope() void
        +markRollbackOnly() void
        +setAutoCommit(autoCommit) void «deprecated»
        +isAutoCommit() boolean «deprecated»
        +beginTransaction() void «deprecated»
        +commitTransaction() void «deprecated»
        +rollbackTransaction() void «deprecated»
        +openDedicatedSessionFor(tenantId) DedicatedTenantSession
    }
    class DedicatedTenantSession {
        <<interface>>
        <<foundation>>
        +close() void
    }
    DedicatedTenantSession --|> IDatabaseService
    IDatabaseService *-- DedicatedTenantSession : interface imbriquée
```

**`IDatabaseService`** est le contrat unique derrière `$DB`/`$PlatformDB` côté kernel, et maintenant aussi derrière TSS — délibérément dépourvu de tout import Hibernate (ou de tout autre framework de persistance) dans ses signatures, pour qu'une implémentation puisse exister sans dépendre d'Hibernate.

**`openDedicatedSessionFor(String tenantId)`** (ajoutée pour Story 1.2) ouvre une session dédiée, manuellement transactionnable, pour un tenant donné — sans jamais exposer de type Hibernate à l'appelant. Implémentation par défaut : lève `UnsupportedOperationException` — seules les implémentations capables de router vers la base d'un tenant précis (comme `DynamicDataAccessService` en mode registre multi-tenant) la surchargent.

**`DedicatedTenantSession`** est une interface imbriquée : `IDatabaseService` + `close()`. C'est la seule différence avec l'interface parente — un appelant qui a ouvert une session dédiée doit pouvoir la refermer, et rien d'autre. `close()` doit annuler (rollback) toute transaction encore active avant de libérer la ressource — l'appelant n'a jamais besoin de sortir de cette interface pour s'en assurer.

*Historique de correction :* une première version de cet ajout exposait `openSessionForTenant(String): org.hibernate.Session` directement sur la classe concrète `DynamicDataAccessService`, puis sur une interface dédiée `TenantSessionSource` — deux approches qui couplaient structurellement `payos-job-scheduler` à une implémentation Hibernate. Voir `architecture.md` de `payos-job-scheduler` (section « Long-Running Job Execution & Manual Transaction Control ») pour le détail de cette correction en deux temps.

---

## 5. `database-service` — l'implémentation Hibernate

```mermaid
classDiagram
    class IDatabaseService {
        <<interface>>
        <<foundation>>
    }
    class DedicatedTenantSession {
        <<interface>>
        <<foundation>>
    }
    class DynamicDataAccessService {
        <<database-service>>
        -session Session
        -sessionFactory SessionFactory
        -tenantRegistry Map~String, TenantConfig~
        -tenantSessionFactories Map~String, SessionFactory~
        -platformScoped boolean
        -autoCommit boolean
        +DynamicDataAccessService(session)
        +DynamicDataAccessService(hibernateMappingFiles)
        +DynamicDataAccessService(tenantRegistry)
        +DynamicDataAccessService(platformConfig)
        +setCurrentTenantContext(tenantId) void$
        +clearCurrentTenantContext() void$
        +setCurrentTenant(tenantId) void
        +clearCurrentTenant() void
        +registerTenant(tenantId, tenantConfig) void
        +openDedicatedSessionFor(tenantId) DedicatedTenantSession
        +close() void
        ...CRUD IDatabaseService...
    }
    class TenantConfig {
        <<database-service>>
        -url String
        -username String
        -password String
        -driverClass String
        -dialect String
        -ddlAuto String
        -schema String
        -dataSource DataSource
        -hibernateMappingFiles String[]
    }
    DynamicDataAccessService ..|> IDatabaseService
    DynamicDataAccessService ..|> DedicatedTenantSession
    DynamicDataAccessService *-- TenantConfig : tenantRegistry (classe imbriquée)
```

**`DynamicDataAccessService`** a quatre modes de construction, tous déjà existants avant TSS (Story 1.1/1.2 n'en ajoutent aucun) :
1. **Session-backed** (`Session` explicite) — contrôle transactionnel manuel disponible.
2. **Fichiers de mapping Hibernate** — construit sa propre `SessionFactory`, aussi session-backed.
3. **Registre multi-tenant** (`Map<String, TenantConfig>`) — mode utilisé derrière `$DB` en requête API, et désormais aussi par TSS (`TenantDatabaseRegistryLoader` en construit un, voir §7) ; transaction possédée automatiquement par le runtime pour la durée de la requête.
4. **Config plateforme** (`TenantConfig` unique) — utilisé derrière `$PlatformDB`, filtrage tenant désactivé.

**`openDedicatedSessionFor(tenantId)`** (implémentation de l'interface, ajoutée pour TSS) ouvre une `Session` via le mécanisme interne déjà existant `openTenantSession`/`resolveTenantSessionFactory` (utilisés en interne par le mode 3), puis l'enveloppe dans **une nouvelle instance** de `DynamicDataAccessService` construite en mode 1 (session-backed) — c'est cette nouvelle instance, pas la `Session` brute, qui est retournée comme `DedicatedTenantSession`.

**`close()`** (implémentation de l'interface) n'a de sens que pour une instance session-backed — lève `IllegalStateException` sinon. Elle annule d'abord toute transaction encore active, puis ferme la `Session`.

**Découverte notable (Story 1.2) :** `CURRENT_TENANT` est un `ThreadLocal` **statique**, partagé par *toutes* les instances de `DynamicDataAccessService` sur un même thread — y compris une instance session-backed retournée par `openDedicatedSessionFor`. Appeler `save`/`get`/etc. sans avoir d'abord appelé `setCurrentTenant(tenantId)` sur cette instance échoue avec `IllegalStateException`, même en mode session-backed. C'est exactement pourquoi `ScriptJob` (§8) appelle `tenantSession.setCurrentTenant(tenantId)` avant toute opération `$DB`.

---

## 6. `payos-job-scheduler/jobstore` — configuration du `JobStore` Quartz

```mermaid
classDiagram
    class DriverDelegateResolver {
        <<job-scheduler>>
        +POSTGRESQL String$
        +ORACLE String$
        +resolve(vendor) String$
    }
    class TssDataSourceConfig {
        <<job-scheduler>>
        -jdbcUrl String
        -username String
        -password String
        -driverClassName String
        -vendor String
        -schema String
        -maxPoolSize int
        +getJdbcUrl() String
        +getUsername() String
        +getDriverClassName() String
        +getVendor() String
        +getSchema() String
        +getMaxPoolSize() int
    }
    class JobStoreConfigurer {
        <<job-scheduler>>
        +buildProperties(schedulerInstanceName, threadCount, dataSourceConfig) Properties$
    }
    class Properties {
        <<quartz>>
    }
    JobStoreConfigurer ..> TssDataSourceConfig : lit
    JobStoreConfigurer ..> DriverDelegateResolver : resolve(vendor)
    JobStoreConfigurer ..> Properties : construit
```

**`TssDataSourceConfig`** est la configuration de connexion propre à TSS, pour son propre schéma isolé (tables `QRTZ_*` + `tss_job_execution` à venir) — délibérément **pas** le `TenantConfig` de `DynamicDataAccessService` (voir [§11](#11-un-piège-de-nommage-à-connaître)), car ce schéma n'appartient ni à un tenant ni à la config plateforme.

**`DriverDelegateResolver`** décide seulement quel `DriverDelegate` Quartz utiliser (`PostgreSQLDelegate` pour PostgreSQL, `OracleDelegate` pour Oracle, `StdJDBCDelegate` générique sinon — en pratique H2) — Quartz embarque déjà tous ses délégués, cette classe ne fait que choisir. PostgreSQL a besoin de son propre délégué : le délégué générique lit/écrit `JOB_DATA` via `getBlob()`/`setBinaryStream()`, et le support BLOB de pgjdbc suppose une colonne `oid` (référence de large object) — face à une vraie colonne `bytea`, il tente de parser les octets stockés comme un identifiant numérique et échoue avec `PSQLException: Bad value for type long`.

**`JobStoreConfigurer`** assemble les `java.util.Properties` pour un `JobStoreTX` clustered, en pointant Quartz vers le `DataSource` autonome de TSS (via le `HikariCpPoolingConnectionProvider` déjà embarqué dans Quartz — aucun `ConnectionProvider` custom nécessaire) — jamais via `DynamicDataAccessService` (voir architecture.md « Why not reuse DynamicDataAccessService directly »).

---

## 7. `payos-job-scheduler/bootstrap` — points d'entrée et cycle de vie

```mermaid
classDiagram
    class SchedulerBootstrap {
        <<job-scheduler>>
        -scheduler Scheduler
        +start(schedulerInstanceName, threadCount, dataSourceConfig) SchedulerBootstrap$
        +isStarted() boolean
        +scheduler() Scheduler
        +registerScriptJobs(registry, dependencies) void
        +shutdown(waitForJobsToComplete) void
    }
    class StandaloneMain {
        <<job-scheduler>>
        -SCHEDULER_BASE_DIR_ARG String$
        +main(args) void$
        -registerJobs(bootstrap, jobsRootDir, payosConfigFile, schedulerBaseDir) void$
        -resolveSchedulerBaseDir(args) Path$
    }
    class RuntimeIntegrationHook {
        <<job-scheduler>>
        -bootstrap SchedulerBootstrap
        +start(schedulerInstanceName, threadCount, dataSourceConfig) void
        +isStarted() boolean
        +stop(waitForJobsToComplete) void
        -registerJobs() void
    }
    class StandaloneConfigLoader {
        <<job-scheduler>>
        -envLookup Function~String,String~
        -propertyLookup Function~String,String~
        -configFileContents JsonNode
        +load(schedulerBaseDir) StandaloneConfigLoader$
        +load(envLookup, propertyLookup) StandaloneConfigLoader$
        +load(envLookup, propertyLookup, schedulerBaseDir) StandaloneConfigLoader$
        ~resolveConfigFile(configuredPath, schedulerBaseDir) File$
        +resolve(key, jsonBlockName, jsonFieldName) String
    }
    class TenantDatabaseRegistryLoader {
        <<job-scheduler>>
        +loadPayOSSettings(payosConfigFile) Map$
        ~initializeServiceAdapters(bootstrapConfig, settings, bootstrapDirectory) void$
        +resolveForTenants(payosSettings, jobRegistry) Map~String, DatabaseTenantDefinition~$
        +createDatabaseService(tenantRegistry) IDatabaseService$
    }
    class IJobConfigSpec {
        <<interface>>
        <<job-scheduler>>
        +CONFIG_FILE_KEY String$
        +DEFAULT_CONFIG_FILE String$
    }
    class TenantJobRegistry {
        <<job-scheduler>>
    }
    class JobConfigLoader {
        <<job-scheduler>>
    }
    class ScriptExecutionDependencies {
        <<record>>
        <<job-scheduler>>
    }
    class FileSystemScriptLoader {
        <<job-scheduler>>
    }
    class DatabaseTenantDefinition {
        <<foundation>>
        +getUrl() String
        +getUsername() String
        +getPassword() String
        +getDriverClass() String
        +getDialect() String
        +getDdlAuto() String
        +getSchema() String
        +getMaxRequestsPerMinute() int
        +getDataSource() DataSource
        +getHibernateMappingFiles() String[]
    }
    class IDatabaseServiceFactory {
        <<interface>>
        <<foundation>>
        +create(tenantDefinitions) IDatabaseService
        +createPlatform(platformDefinition) IDatabaseService
    }
    class IDatabaseService {
        <<interface>>
        <<foundation>>
    }
    class DatabaseServiceInitializer {
        <<kernel>>
        +resolveTenantDatabaseConnections(settings) Map~String, TenantDatabaseDescriptor~$
        +initializePlatform(settings) IDatabaseService$
    }
    class TenantDatabaseDescriptor {
        <<record>>
        <<kernel>>
        +tenantId String
        +effectiveDatabaseName String
        +url String
        +username String
        +password String
        +driverClass String
        +dialect String
        +ddlAuto String
        +schema String
    }
    class PayOSConfig {
        <<kernel>>
        +settings Map$
        +getRuntimeBaseDirectory() Path$
        +getPlatformDatabaseService() IDatabaseService$
    }
    class Scheduler {
        <<interface>>
        <<quartz>>
        +setJobFactory(factory) void
        +scheduleJob(jobDetail, trigger) Date
        +start() void
        +shutdown(waitForJobsToComplete) void
    }
    class StdSchedulerFactory {
        <<quartz>>
    }
    class JobFactory {
        <<interface>>
        <<quartz>>
        +newJob(bundle, scheduler) Job
    }
    class JobRunShell {
        <<quartz>>
        +initialize(qs) void
        +run() void
    }
    class Job {
        <<interface>>
        <<quartz>>
        +execute(context) void
    }

    StandaloneMain ..> StandaloneConfigLoader : résout la config (3 niveaux)
    StandaloneMain ..> IJobConfigSpec : lit les clés (Database.*, Scheduler.*, Jobs.*)
    StandaloneConfigLoader ..> IJobConfigSpec : CONFIG_FILE_KEY, DEFAULT_CONFIG_FILE
    StandaloneMain ..> SchedulerBootstrap : start(...)
    StandaloneMain ..> JobConfigLoader : load(jobsRootDir)
    StandaloneMain ..> TenantDatabaseRegistryLoader : loadPayOSSettings + resolveForTenants + createDatabaseService
    StandaloneMain ..> DatabaseServiceInitializer : initializePlatform(payosSettings) — $PlatformDB
    StandaloneMain ..> FileSystemScriptLoader : construit (scriptLoader)
    StandaloneMain ..> ScriptExecutionDependencies : construit
    RuntimeIntegrationHook o-- SchedulerBootstrap : possède (0..1, une seule fois)
    RuntimeIntegrationHook ..> JobConfigLoader : load(jobsRootDir)
    RuntimeIntegrationHook ..> TenantDatabaseRegistryLoader : resolveForTenants(PayOSConfig.settings, ...) + createDatabaseService
    RuntimeIntegrationHook ..> PayOSConfig : settings, getRuntimeBaseDirectory(), getPlatformDatabaseService()
    RuntimeIntegrationHook ..> FileSystemScriptLoader : construit (scriptLoader)
    RuntimeIntegrationHook ..> ScriptExecutionDependencies : construit
    TenantDatabaseRegistryLoader ..> DatabaseServiceInitializer : resolveTenantDatabaseConnections(settings)
    DatabaseServiceInitializer ..> TenantDatabaseDescriptor : retourne, un par tenant
    TenantDatabaseRegistryLoader ..> DatabaseTenantDefinition : construit, un par tenant (resolveForTenants)
    TenantDatabaseRegistryLoader ..> IDatabaseServiceFactory : createDatabaseService — ServiceLoader
    IDatabaseServiceFactory ..> IDatabaseService : create(tenantDefinitions)
    SchedulerBootstrap ..> StdSchedulerFactory : construit
    SchedulerBootstrap *-- Scheduler
    SchedulerBootstrap ..> IJobConfigSpec : usingJobData(JobData.DATA_JOB_ID, ...)
    SchedulerBootstrap ..> TenantJobRegistry : registerScriptJobs(registry, ...)
    SchedulerBootstrap ..> ScriptExecutionDependencies : registerScriptJobs(..., dependencies)
    Scheduler o-- JobFactory : setJobFactory(...) — stockée sur QuartzScheduler, rien ne s'exécute encore
    JobRunShell ..> JobFactory : qs.getJobFactory().newJob(bundle, scheduler) au déclenchement d'un trigger
    JobRunShell ..> Job : run() appelle execute(context)
```

**`SchedulerBootstrap`** est le point de construction unique du scheduler Quartz — `StandaloneMain` et `RuntimeIntegrationHook` délèguent tous deux ici, pour que les deux modes de déploiement (processus autonome vs. embarqué dans `payos-runtime`) ne puissent jamais diverger.

**Le lien entre `Scheduler` et `JobFactory` (vérifié par désassemblage du jar Quartz 2.3.2, pas supposé) :** `scheduler.setJobFactory(factory)` (appelé par `SchedulerBootstrap.registerScriptJobs`) ne fait que stocker la référence dans un champ privé `jobFactory` sur `QuartzScheduler` (le moteur interne — `Scheduler` est l'interface publique, `StdScheduler` délègue) ; rien ne s'exécute à cet instant. Le lien s'active seulement plus tard, à chaque déclenchement d'un trigger : le thread interne du scheduler acquiert le trigger dû via le `JobStore`, construit un `TriggerFiredBundle`, et obtient un `JobRunShell` — un simple conteneur `(scheduler, bundle)`, sans `Job` instancié pour l'instant. C'est `JobRunShell.initialize(qs)` qui instancie réellement le job, en appelant exactement `qs.getJobFactory().newJob(firedTriggerBundle, scheduler)` — c'est **ce point précis** où `ScriptJobFactory.newJob(...)` s'exécute et construit le `ScriptJob` avec ses dépendances déjà injectées. Le `JobRunShell` (qui implémente `Runnable`) est ensuite soumis au pool de threads ; son `run()` construit le `JobExecutionContext` puis appelle `job.execute(jec)`, refermant la boucle vers `ScriptJob.execute(...)`.

**`registerScriptJobs(registry, dependencies)`** (ajoutée Story 1.2) installe d'abord un `ScriptJobFactory` (§8) sur le scheduler, puis planifie un couple `JobDetail`/`Trigger` par entrée de `registry`, avec pour `JobKey` le tuple `(scriptPath, tenantId)` — le même couple que le PRD a déjà établi comme identité unique d'un job, donc le modèle d'identité de Quartz l'impose gratuitement.

**`StandaloneMain`** est le point d'entrée du processus autonome — ne dépend que de ce module et de Quartz, aucune classe `payos-runtime` n'est référencée. La configuration passe par `StandaloneConfigLoader`. **Depuis la résolution du gap AC1 (2026-10-01), `main(...)` câble le pipeline complet :** résout le répertoire de base du scheduler (`--scheduler-base-dir`, argument CLI, par défaut le répertoire de travail du processus), démarre `SchedulerBootstrap`, charge `jobs/` via `JobConfigLoader`, puis — s'il existe au moins un job — charge le fichier de config PayOS (`TenantDatabaseRegistryLoader.loadPayOSSettings`), résout le registre tenant (`resolveForTenants`), résout `$PlatformDB` (`DatabaseServiceInitializer.initializePlatform(payosSettings)`, réutilisée telle quelle du kernel — corrigé 2026-10-02, le besoin existant aussi en mode standalone, pas seulement embarqué ; retourne `null`, pas une erreur, si `platform-database-service` n'est pas déclaré), construit `ScriptExecutionDependencies` et appelle `registerScriptJobs(...)`. Une erreur de câblage à cette étape **propage** (fail-fast) — TSS est l'unique responsabilité de ce processus.

**`RuntimeIntegrationHook`** est le point d'intégration pour un déploiement embarqué dans `payos-runtime` — mêmes garanties de construction que `StandaloneMain`, via `SchedulerBootstrap`. **Diffère de `StandaloneMain` sur un point clé :** il réutilise directement la configuration déjà chargée par l'hôte — `PayOSConfig.getRuntimeBaseDirectory()` (le `--bundle-path` de `payos-runtime`) pour `jobs/`/les scripts, et `PayOSConfig.settings`/`getPlatformDatabaseService()` pour le registre tenant — sans jamais relire de fichier lui-même. Une erreur de câblage ici est **journalisée, pas propagée** : TSS est un sous-système secondaire dans `payos-runtime`, une mauvaise configuration qui ne concerne que TSS ne doit jamais faire échouer le démarrage de tout le runtime.

**`TenantDatabaseRegistryLoader`** (nouvelle classe, résolution du gap AC1) construit ce qui alimente `$DB` côté TSS — **entièrement program-to-interfaces** (correction utilisateur, 2026-10-01 : la première version instanciait directement `ma.s2m.DynamicDataAccessService`, une classe concrète de `database-service`) :
- **`loadPayOSSettings(File)`** reproduit le comportement réel de `ConfigLoader.loadServerConfig` du kernel : le fichier passé (`payos.json`/`bootstrap.json`) n'est lu que pour sa clé `configDir` (défaut `"."`) — les vrais réglages (`database-service`, `multitenancy`, `applications`, ...) vivent dans les fichiers `*.json` de ce répertoire, pas forcément dans `payos.json` lui-même. Délègue le scan/fusion du répertoire à `ConfigLoader.loadConfigByDirectory` (la même méthode que le kernel, pas une réimplémentation), sans jamais appeler `ConfigLoader.loadServerConfig` lui-même — cette méthode déclenche aussi des effets de bord propres au boot du kernel (chargement des service adapters, initialisation du secret service/de la clé de chiffrement, chargement des `applications`) que TSS ne doit pas reproduire. **Exception depuis le 2026-11-09 :** le chargement des service adapters (`service-adapters-dir`) est reproduit, via le `ServiceAdapterLoader` du kernel, parce que les fournisseurs SPI et les fichiers de mapping livrés dans ces JARs en dépendent — voir §16.11. *Limite connue, documentée plutôt que silencieuse :* les URL `jdbc:h2:file:...` relatives ne sont pas renormalisées par rapport au répertoire de base du runtime (mécanisme privé du kernel, non réutilisable ici) — ne concerne que les déploiements H2 fichier avec chemin relatif, pas les bases réseau (PostgreSQL/Oracle/...) des déploiements multi-tenant réels.
- **`resolveForTenants(payosSettings, jobRegistry)`** appelle `DatabaseServiceInitializer.resolveTenantDatabaseConnections` (voir ci-dessous) pour **tous** les tenants déclarés dans `payosSettings`, puis ne conserve que ceux présents dans `jobRegistry` (les tenants qui ont réellement des jobs sous `jobs/`) — construisant pour chacun un `DatabaseTenantDefinition` (**type `payos-foundation`, neutre vis-à-vis du framework** — pas `DynamicDataAccessService.TenantConfig`), avec pour `hibernateMappingFiles` l'union des `mappingFiles` déclarés par les jobs de ce tenant (`TenantConfig.allMappingFiles()`, §8) et `maxRequestsPerMinute = -1` (« pas de limite » — un champ que `DynamicDataAccessService` ne lit de toute façon jamais lui-même, le quota étant un concern au niveau requête API, pas exécution de job). Lève `IllegalStateException` si un tenant de `jobRegistry` n'a pas d'entrée correspondante sous `multitenancy.tenants`.
- **`createDatabaseService(tenantRegistry)`** construit l'`IDatabaseService` réel à partir de ce `Map<String, DatabaseTenantDefinition>`, via `ServiceLoader<IDatabaseServiceFactory>` — **exactement le même mécanisme SPI, et le même fournisseur** (`DynamicDatabaseServiceFactory` de `dynamic-database-service`, déjà déclaré dans son `META-INF/services`), que `DatabaseServiceInitializer.createDatabaseService` utilise côté kernel. `payos-job-scheduler` ne nomme ainsi **plus jamais** l'implémentation concrète `database-service` nulle part dans son code de production — vérifié par grep (seuls des commentaires Javadoc expliquant cette absence mentionnent encore `DynamicDataAccessService`).

**`DatabaseServiceInitializer.resolveTenantDatabaseConnections(settings)`** (kernel, `payos` — méthode ajoutée pour TSS, 2026-10-01) est une extraction **pure, sans effet de bord**, de la logique de résolution tenant→base de données que `initialize()` exécutait déjà en interne, tenant par tenant : résolution d'une référence explicite par nom (`database-service.name`), repli sur la base par défaut si absente, puis lecture des champs de connexion (`url`/`username`/`password`/`driverClass`/`dialect`/`ddlAuto`/`schema`). Aucune construction de `DataSource`, aucune écriture dans `PayOSConfig`, aucun `ServiceLoader` — c'est pour cela qu'elle est sûre à appeler depuis `payos-job-scheduler`. `initialize()` a été refactorée pour appeler cette même logique extraite en interne (`resolveOneTenantConnection`) — comportement observable inchangé, vérifié par 11 nouveaux tests de régression (`DatabaseServiceInitializerTest`, cette classe n'avait aucune couverture avant). Ne résout **pas** les fichiers de mapping Hibernate — ce sous-système (`applications`/`authorized-tenants`) reste délibérément hors périmètre pour TSS (voir le choix hybride ci-dessous).

**`StandaloneConfigLoader`** résout chaque clé de config à travers trois niveaux, dans l'ordre : variable d'environnement → propriété système → fichier JSON. Les lookups sont injectés (`Function<String,String>`) plutôt que d'appeler `System.getenv`/`System.getProperty` directement, pour rester testable. Le fichier JSON est localisé par `resolveConfigFile` par rapport au répertoire de base du scheduler, que `StandaloneMain` lui transmet — voir §16.12.

**`IJobConfigSpec`** (`config/`, ajoutée post-Story 1.2 ; renommée depuis `ITSSConfigSpec` à la demande de l'utilisateur, le nom initial ne reflétant plus bien son périmètre une fois `JobsFile` ajoutée) centralise **tous** les noms de clés utilisés par TSS, de trois natures distinctes volontairement regroupées dans une seule interface :
- **Configuration externe** (`tss-config.json`, via `StandaloneConfigLoader`) — `Database` (`name = "database"`, puis `URL`/`USER`/`PASSWORD`/`DRIVER`/`VENDOR`/`SCHEMA`/`MAX_POOL_SIZE`, chacune avec son couple clé-env-ou-propriété + nom de champ JSON correspondant, ex. `URL = "TSS_DB_URL"` / `URL_JSON_FIELD = "dbUrl"`), `Scheduler` (`name = "scheduler"`, puis `INSTANCE_NAME`, `THREAD_COUNT`, avec leurs valeurs par défaut), et **`Jobs`** (`name = "jobs"`, ajoutée avec la résolution du gap AC1 — `ROOT_DIR`/`ROOT_DIR_JSON_FIELD`/`DEFAULT_ROOT_DIR` pour l'emplacement de `jobs/`, `PAYOS_CONFIG_FILE`/`PAYOS_CONFIG_FILE_JSON_FIELD`/`DEFAULT_PAYOS_CONFIG_FILE` pour le fichier de config PayOS — les deux résolus relativement au répertoire de base du scheduler, uniquement en mode standalone), plus `CONFIG_FILE_KEY`/`DEFAULT_CONFIG_FILE` au niveau racine.
- **Schéma de `jobs.json`** (via `JobConfigLoader`, §8, document totalement différent de `tss-config.json`, jamais lu via `StandaloneConfigLoader`) — `JobsFile` (`name = "jobs"`, la clé du tableau racine), avec `JobsFile.Entry` (`ID`, `PARALLELIZABLE`) puis deux blocs imbriqués `JobsFile.Entry.Implementation` (`name = "implementation"`, `TYPE`, `TYPE_SCRIPT`, `SCRIPT`, et **`MAPPING_FILES`** — `"mappingFiles"`, ajoutée avec la résolution du gap AC1, tableau optionnel de fichiers de mapping Hibernate pour ce job) et `JobsFile.Entry.Trigger` (`name = "trigger"`, `TYPE`, `TYPE_CRON`, `EXPRESSION`). Seules les valeurs MVP (`"script"`/`"cron"`) sont déclarées — les valeurs Growth-phase (`"java"`/`"queue"`) ne sont volontairement pas ajoutées tant qu'aucun code ne les lit, pour ne pas introduire de constantes mortes.
- **Clés internes** `JobData` — `jobId`/`tenantId`/`scriptPath` du `JobDataMap` Quartz (posées par `SchedulerBootstrap.registerScriptJobs` à la planification, relues par `ScriptJob.execute` à l'exécution — jamais sourcées d'une variable d'env/propriété/fichier, donc sans champ `name` : il n'y a pas de bloc JSON à nommer).

Modélisée sur le style de `IConfigSpec` du kernel (`payos-foundation`) — **y compris la convention `name` = clé du bloc JSON imbriqué** pour toute interface qui en représente un — mais **délibérément pas ajoutée à `IConfigSpec` lui-même** : ce dernier est le contrat du modèle `PayOSConfig`/`bootstrap.json` du kernel, un mécanisme de résolution complètement différent du modèle à trois niveaux propre à TSS en mode standalone, qui ne lit jamais `bootstrap.json` lui-même pour **sa propre** configuration (il le lit séparément, via `TenantDatabaseRegistryLoader`, uniquement pour le registre tenant). Coupler les clés de TSS à `payos-foundation` aurait entamé l'indépendance de déploiement de ce module.

**Le choix hybride (résolution du gap AC1) :** les identifiants de connexion de chaque tenant viennent de la config PayOS (`bootstrap.json`/fichiers du `configDir`, via `TenantDatabaseRegistryLoader`), mais les fichiers de mapping Hibernate viennent de `jobs.json`, déclarés par job (`JobsFile.Entry.Implementation.MAPPING_FILES`) — pas du sous-système `applications`/`authorized-tenants` du kernel, volontairement non reconstruit ici. Ce choix a été fait par l'utilisateur après que la vraie complexité du modèle de config tenant de PayOS (déclarations de bases nommées au niveau racine, référence par tenant, repli par défaut — pas un simple bloc inline par tenant comme supposé initialement) a été mise au jour.

---

## 8. `payos-job-scheduler/registration` et `execution` — chargement et exécution des jobs

```mermaid
classDiagram
    class JobDefinition {
        <<record>>
        <<job-scheduler>>
        +id String
        +tenantId String
        +scriptPath String
        +cronExpression String
        +parallelizable boolean
        +mappingFiles List~String~
    }
    class TenantConfig {
        <<job-scheduler>>
        -tenantId String
        -jobsByScriptPath Map~String, JobDefinition~
        +tenantId() String
        +jobs() Collection~JobDefinition~
        +jobForScriptPath(scriptPath) JobDefinition
        +allMappingFiles() Set~String~
    }
    class TenantJobRegistry {
        <<job-scheduler>>
        -tenantConfigs Map~String, TenantConfig~
        +forTenant(tenantId) TenantConfig
        +tenants() Map
        +allJobs() List~JobDefinition~
    }
    class JobConfigLoader {
        <<job-scheduler>>
        +load(jobsRootDir) TenantJobRegistry
    }
    class JobDatabaseBinding {
        <<job-scheduler>>
        -databaseService IDatabaseService
        +JobDatabaseBinding(databaseService)
        +beginTransaction() void
        +commitTransaction() void
        +rollbackTransaction() void
        +setAutoCommit(autoCommit) void
        +isAutoCommit() boolean
        ...CRUD délégué...
    }
    class JobContext {
        <<job-scheduler>>
        -jobId String
        -tenantId String
        -scriptPath String
        -firedAt Instant
        -db JobDatabaseBinding
        -platformDb DatabaseBinding
        +JobContext(jobId, tenantId, scriptPath, firedAt, tenantDatabaseService, platformDatabaseService)
        +getJobId() String
        +getTenantId() String
        +getScriptPath() String
        +getFiredAt() Instant
        +getDb() JobDatabaseBinding
        +getPlatformDb() DatabaseBinding
    }
    class ScriptExecutionDependencies {
        <<record>>
        <<job-scheduler>>
        +multiTenantDatabaseService IDatabaseService
        +platformDatabaseService IDatabaseService
        +scriptLoader Function~String,String~
    }
    class ScriptJob {
        <<job-scheduler>>
        -dependencies ScriptExecutionDependencies
        +ScriptJob()
        +ScriptJob(dependencies)
        +execute(quartzContext) void
        ~runJob(jobId, tenantId, scriptPath) void
        -cleanup(tenantSession, tenantContextSet, jobId, tenantId) void
        -invokeScript(scriptContent, scriptPath, jobContext) void
    }
    class ScriptJobFactory {
        <<job-scheduler>>
        -dependencies ScriptExecutionDependencies
        +ScriptJobFactory(dependencies)
        +newJob(bundle, scheduler) Job
    }
    class FileSystemScriptLoader {
        <<job-scheduler>>
        -baseDir Path
        +FileSystemScriptLoader(baseDir)
        +apply(scriptPath) String
    }
    class IDatabaseService {
        <<interface>>
        <<foundation>>
    }
    class DedicatedTenantSession {
        <<interface>>
        <<foundation>>
    }
    class DatabaseBinding {
        <<kernel>>
    }
    class IScriptingEngine {
        <<interface>>
        <<foundation>>
    }
    class ScriptingEngineFactory {
        <<kernel>>
    }
    class Job {
        <<interface>>
        <<quartz>>
    }
    class JobFactory {
        <<interface>>
        <<quartz>>
    }
    class IJobConfigSpec {
        <<interface>>
        <<job-scheduler>>
    }

    TenantJobRegistry o-- TenantConfig : par tenant
    TenantConfig o-- JobDefinition : par scriptPath
    JobConfigLoader ..> TenantJobRegistry : construit
    JobConfigLoader ..> TenantConfig : construit
    JobConfigLoader ..> JobDefinition : parse chaque entrée (y compris mappingFiles)
    JobConfigLoader ..> IJobConfigSpec : lit JobsFile.Entry.Implementation/Trigger.*
    ScriptJob ..> IJobConfigSpec : lit JobData.DATA_JOB_ID/DATA_TENANT_ID/DATA_SCRIPT_PATH du JobDataMap

    JobDatabaseBinding ..> IDatabaseService : délègue tout, y compris begin/commit/rollbackTransaction
    JobContext *-- JobDatabaseBinding : $DB
    JobContext ..> DatabaseBinding : $PlatformDB (réutilisée telle quelle du kernel)
    ScriptExecutionDependencies o-- IDatabaseService : les deux champs base de données
    ScriptExecutionDependencies ..> FileSystemScriptLoader : implémentation scriptLoader en production

    ScriptJob ..|> Job
    ScriptJob o-- ScriptExecutionDependencies
    ScriptJob ..> DedicatedTenantSession : openDedicatedSessionFor(tenantId)
    ScriptJob ..> JobContext : crée
    ScriptJob ..> IScriptingEngine : createNewEngine/evalScript/getMember
    ScriptJob ..> ScriptingEngineFactory : createNewEngine(...)
    ScriptJobFactory ..|> JobFactory
    ScriptJobFactory ..> ScriptJob : instancie avec dependencies injectées
```

### `registration/` — charger `jobs.json`

**`JobDefinition`** (record) : une entrée `jobs.json` supportée (`implementation.type: "script"` + `trigger.type: "cron"` uniquement — les autres combinaisons sont ignorées, pas rejetées, pour rester compatible avec un fichier qui mélange du contenu MVP et Growth-phase). **`mappingFiles`** (ajouté avec la résolution du gap AC1) : la liste, possiblement vide, des fichiers de mapping Hibernate que ce job déclare sous `implementation.mappingFiles` — un second constructeur à 5 arguments (sans `mappingFiles`) reste disponible pour la compatibilité ascendante, par défaut liste vide.

**`TenantConfig`** (`registration`, **à ne pas confondre** avec celle de `database-service` — [§11](#11-un-piège-de-nommage-à-connaître)) : la carte chemin-de-script → `JobDefinition` d'**un seul** tenant — un tenant déclare couramment plusieurs jobs. **`allMappingFiles()`** (ajoutée avec la résolution du gap AC1) retourne l'union, dédupliquée et dans l'ordre de première apparition, des `mappingFiles` de tous les jobs de ce tenant — c'est cette union que `TenantDatabaseRegistryLoader` (§7) passe au `DynamicDataAccessService.TenantConfig` du tenant.

**`TenantJobRegistry`** : le registre à travers **tous** les tenants — un `TenantConfig` par répertoire de tenant trouvé sous `jobs/`.

**`JobConfigLoader`** : parcourt `jobs/<tenantId>/jobs.json` (pas `custom-jobs.json` — Story 1.4). Le tenant est dérivé du nom de répertoire, littéralement — aucune vérification croisée avec un champ `tenant` déclaré dans le JSON pour l'instant. Tous les noms de clés qu'il lit (`jobs`, `id`, `parallelizable`, `implementation`/`type`/`script`/`mappingFiles`, `trigger`/`type`/`expression`, plus les valeurs `"script"`/`"cron"`) viennent de `IJobConfigSpec.JobsFile` — plus aucun littéral dispersé dans cette classe.

### `execution/` — exécuter un job

**`JobDatabaseBinding`** : le binding `$DB` propre à TSS (distinct du `DatabaseBinding` du kernel) — délègue toute la surface CRUD **plus** le contrôle transactionnel manuel (`beginTransaction`/`commitTransaction`/`rollbackTransaction`/`setAutoCommit`/`isAutoCommit`), volontairement exclu du `DatabaseBinding` du kernel pour les scripts API mais sûr ici puisqu'une exécution de job ne partage jamais sa transaction avec un autre script.

**`JobContext`** : l'objet de contexte passé à la fonction `execute(context)` du script — construit `$DB` (`JobDatabaseBinding`) et `$PlatformDB` (`DatabaseBinding` du kernel, réutilisée sans modification, `null`-safe si aucune base plateforme n'est configurée).

**`ScriptExecutionDependencies`** (record) : les dépendances partagées entre toutes les exécutions — `multiTenantDatabaseService`, `platformDatabaseService` (tous deux `IDatabaseService`, jamais un type Hibernate), et `scriptLoader` (chemin de script → contenu, injecté pour rester testable ; en production, `FileSystemScriptLoader`).

**`ScriptJob`** : l'adaptateur Quartz `Job`. `execute(JobExecutionContext)` est un adaptateur mince qui lit le `JobDataMap` puis délègue à `runJob(jobId, tenantId, scriptPath)` (package-visible, testable sans vrai `JobExecutionContext`). `runJob` ouvre une session dédiée (`openDedicatedSessionFor`), positionne le tenant ambiant, construit le `JobContext`, invoque le script, puis — **inconditionnellement**, dans un seul bloc `finally` sans chemin de sortie anticipée — ferme la session (ce qui annule toute transaction encore active) et efface le contexte tenant. C'est le point le plus critique en sécurité de Story 1.2 : Quartz réutilise ses threads de travail entre exécutions de tenants différents ; sauter ce nettoyage sur un chemin quelconque est une fuite de données inter-tenant, pas un bug mineur.

**`ScriptJobFactory`** : une `JobFactory` Quartz qui construit `ScriptJob` avec ses dépendances injectées par constructeur — nécessaire car la `JobFactory` par défaut de Quartz n'instancie les jobs que par réflexion sans argument. Installée une fois par `SchedulerBootstrap.registerScriptJobs(...)`.

**`FileSystemScriptLoader`** (nouvelle classe, résolution du gap AC1) : implémentation de production de `scriptLoader` — un pool de scripts **partagé**, résolu depuis un seul répertoire de base (`baseDir.resolve(scriptPath)`). Choix explicite de l'utilisateur : `scriptLoader` est typé `Function<String,String>`, sans paramètre `tenantId` — un répertoire de scripts par tenant n'était donc structurellement pas possible sans changer cette signature. Plusieurs tenants planifiant le même `scriptPath` lisent exactement le même fichier ; c'est le `JobKey` `(scriptPath, tenantId)` de `SchedulerBootstrap` (§7) qui permet malgré tout à ce script de s'exécuter selon des horaires différents, et contre le `$DB` d'un tenant différent, par tenant. Retourne `null` pour un fichier absent (pas une exception) — `ScriptJob` transforme déjà ce `null` en diagnostic explicite.

---

## 9. Historique de la couverture — Stories 1.3-1.5 documentées en retard

Les §4-8 et 10-11 couvrent les Stories 1.1 (infrastructure de clustering) et 1.2 (enregistrement + exécution d'un job script sur planification cron), y compris la résolution du gap AC1. Le §13 couvre les Stories 2.1 et 2.2 de l'Epic 2 (ajouté 2026-10-06). **Mise à jour 2026-11-13 : le trou ci-dessous (Stories 1.3-1.5, repéré entre le 2026-10-02 et le 2026-10-06) est désormais comblé** — les trois étaient déjà `done` et déjà utilisées par le code montré plus loin (§13/§16), seule leur description manquait ici :

- ~~**Câblage `registerScriptJobs` en production.**~~ **Résolu 2026-10-01.** `StandaloneMain`/`RuntimeIntegrationHook` chargent désormais `jobs/`, résolvent le registre tenant (`TenantDatabaseRegistryLoader` + `DatabaseServiceInitializer.resolveTenantDatabaseConnections`, kernel) et appellent `registerScriptJobs(...)` — voir §7 pour le détail complet et la Story 1.2 (note de résolution de la Task 5) pour l'historique de la décision (options considérées, choix hybride de l'utilisateur).
- **Story 1.3 — jobs de niveau plateforme.** `JobConfigLoader.load` lit, en plus de chaque répertoire tenant, un fichier unique `platform-jobs.json` à la racine de `jobs/` (jamais niché dans un répertoire tenant, puisqu'un job plateforme n'a pas de tenant dont dériver une identité) et l'enregistre sous `IJobConfigSpec.PLATFORM_LABEL` (`"platform"`) ; un répertoire tenant littéralement nommé `platform` est rejeté (log + ignoré, pas une erreur), ce nom étant réservé au groupe Quartz `JobKey`/`TriggerKey` des jobs plateforme. Côté exécution, `JobContext` choisit la classe de `$PlatformDB` sur `tenantId == null` : un job **tenant** reçoit `PlatformDatabaseBinding`, lecture seule (il lit une donnée de référence hors de son propre périmètre — les méthodes d'écriture sont absentes de la classe, pas seulement refusées à l'exécution) ; un job **plateforme** reçoit la sous-classe `PlatformJobDatabaseBinding`, qui ajoute `save`/`update`/`delete`/`deleteById`/`executeUpdate` (écrire sa propre donnée plateforme est exactement son rôle) — sans contrôle de transaction partagée : chaque écriture valide indépendamment dès son retour, donc une séquence de plusieurs écritures n'a aucune atomicité inter-appels.
- **Story 1.4 — `custom-jobs.json`.** Chargé en second, après `jobs.json` du même répertoire tenant, et fusionné dans la **même** table par `scriptPath` (`JobConfigLoader.mergeCustomJobs`) : une entrée dont le `scriptPath` correspond déjà remplace l'entrée `jobs.json` d'origine (log d'info), une nouvelle l'ajoute. Chaque entrée doit déclarer son propre champ `tenant`, revérifié contre le répertoire qui la contient — une entrée absente de ce champ ou visant un autre tenant est rejetée (log + ignorée), jamais appliquée ; c'est l'inverse de `jobs.json`, où le tenant est pris du nom du répertoire sans aucune vérification (choix délibéré de la Story 1.2). Un `custom-jobs.json` illisible (JSON invalide, erreur d'E/S) ne fait échouer que ce fichier : ses apports sont ignorés, le `jobs.json` du même tenant reste chargé normalement.
- **Story 1.5 — `parallelizable`.** `JobReconciler` (ligne `job.parallelizable() ? ScriptJob.class : ExclusiveScriptJob.class`, §16.3) choisit la classe Quartz concrète enregistrée pour chaque job : `ExclusiveScriptJob` est un `ScriptJob` sans aucune surcharge, portant uniquement l'annotation `@DisallowConcurrentExecution` — lue par `JobBuilder` sur la classe concrète exacte passée à `JobBuilder.newJob(...)`, puis appliquée par le `JDBCJobStore` clusterisé comme une exclusion mutuelle **à l'échelle du cluster**, pas seulement du nœud (FR15). Changer `parallelizable` sur un job existant remplace son `JobDetail` (donc sa classe concrète) à la prochaine réconciliation, sans perdre l'historique de ses exécutions passées.

Restent aussi, dans l'Epic 2 : émission `PayOSMetrics` (Story 2.3), masquage des données sensibles dans les logs/historique/métriques (Story 2.4).

**Mise à jour 2026-11-03 :** les Stories 2.3 et 2.4 sont désormais couvertes (§14, §15). Le §16 décrit la gestion du cycle de vie des jobs (réconciliation, rechargement à chaud, administration, provisionnement des tenants) ; il remplace aussi la logique d'enregistrement décrite au §7 et à l'étape 5 du §10 (`SchedulerBootstrap.registerOne` n'existe plus : tout passe par `JobReconciler`, qui porte désormais lui-même le choix `ScriptJob`/`ExclusiveScriptJob` décrit ci-dessus pour la Story 1.5).

Ce document sera mis à jour à chaque nouvelle story qui ajoute ou modifie des classes de production — l'écart ci-dessus (Stories 1.3-1.5 documentées sept semaines après leur statut `done`) montre que cette intention n'a pas toujours été suivie de façon fiable ; gardé ici comme rappel avant de faire confiance à ce document comme source unique de vérité sans vérifier le code pour une story récente.

---

## 10. Flux d'exécution complet, pas à pas

1. **Démarrage** — `StandaloneMain.main(args)` résout le répertoire de base du scheduler (`--scheduler-base-dir`, défaut : répertoire de travail du processus — ou, en mode embarqué, `RuntimeIntegrationHook.start(...)` utilise `PayOSConfig.getRuntimeBaseDirectory()`), résout la config (`StandaloneConfigLoader`), appelle `SchedulerBootstrap.start(...)`, qui construit les `Properties` via `JobStoreConfigurer` (lui-même appelant `DriverDelegateResolver`) et démarre un `Scheduler` Quartz clustered (`JobStoreTX`).
2. **Chargement des jobs** — `TenantJobRegistry jobRegistry = new JobConfigLoader().load(jobsRootDir)` (`jobsRootDir` résolu relativement au répertoire de base). Si aucun job n'est trouvé, rien d'autre ne se passe — pas une erreur (environnement standalone/dev sans `jobs/` encore).
3. **Résolution du registre tenant** — mode standalone : `TenantDatabaseRegistryLoader.loadPayOSSettings(payosConfigFile)` charge la config PayOS (fichier pointeur `payos.json` + fichiers du `configDir`, voir §7), puis `resolveForTenants(settings, jobRegistry)` appelle `DatabaseServiceInitializer.resolveTenantDatabaseConnections` (kernel) pour chaque tenant et construit un `DynamicDataAccessService.TenantConfig` (identifiants de connexion + union des `mappingFiles` déclarés dans `jobs.json`, via `TenantConfig.allMappingFiles()`). Mode embarqué : mêmes appels, mais directement sur `PayOSConfig.settings` déjà chargé par l'hôte — aucune relecture de fichier.
4. **Construction des dépendances** — `new DynamicDataAccessService(tenantRegistry)` (le `IDatabaseService` multi-tenant), `new FileSystemScriptLoader(baseDir)`, assemblés en `ScriptExecutionDependencies`.
5. **Planification** — `bootstrap.registerScriptJobs(jobRegistry, dependencies)` installe `ScriptJobFactory` et `MisfireExecutionListener`, puis délègue à `JobReconciler.reconcile(jobRegistry, STARTUP)` (depuis 2026-11-03, voir [§16](#16-cycle-de-vie-des-jobs--réconciliation-rechargement-à-chaud-administration-provisionnement)) : chaque `JobDefinition` absente de Quartz est planifiée (`JobDetail` `ScriptJob` ou `ExclusiveScriptJob` + `Trigger` cron, `JobKey` `(scriptPath, tenantId ou "platform")`), chaque job modifié est mis à jour, chaque job qui n'est plus déclaré est supprimé.
6. **Déclenchement** — à l'heure du cron, le thread interne du scheduler acquiert le trigger dû et obtient un `JobRunShell` ; `JobRunShell.initialize(qs)` appelle `qs.getJobFactory().newJob(bundle, scheduler)` — c'est-à-dire `ScriptJobFactory.newJob(...)` (construit `new ScriptJob(dependencies)`, les dépendances installées à l'étape 5) — puis `JobRunShell.run()` appelle `ScriptJob.execute(quartzContext)` (détail complet et vérifié : [§7](#7-payos-job-schedulerbootstrap--points-dentrée-et-cycle-de-vie)).
7. **Résolution** — `execute` lit `jobId`/`tenantId`/`scriptPath` du `JobDataMap` (et, depuis 2026-11-03, `arguments` et `triggerType`, voir §16.6) et appelle `runJob(...)`.
8. **Ouverture de session** — `runJob` appelle `dependencies.multiTenantDatabaseService().openDedicatedSessionFor(tenantId)`, obtenant un `IDatabaseService.DedicatedTenantSession` dédié à cette seule exécution, puis `tenantSession.setCurrentTenant(tenantId)`.
9. **Construction du contexte** — `new JobContext(jobId, tenantId, scriptPath, Instant.now(), tenantSession, platformDatabaseService)`, qui construit en interne `$DB` (`JobDatabaseBinding`) et `$PlatformDB` (`DatabaseBinding`, si configurée).
10. **Chargement du script** — `dependencies.scriptLoader().apply(scriptPath)` résout le contenu du script depuis le pool partagé (`FileSystemScriptLoader`, étape 4).
11. **Exécution** — `invokeScript` crée un moteur (`ScriptingEngineFactory.createNewEngine(ENGINE_GRAALVM_POLYGLOT)`), injecte `$DB`/`$PlatformDB` via `putMember`, appelle `evalScript(scriptContent, scriptPath)`, récupère la fonction `execute` via `getMember("execute")`, vérifie `canExecute()`, puis appelle `.execute(jobContext)` — jamais `executeScript()`, propre aux scripts API.
12. **Nettoyage (AC4, inconditionnel)** — que l'étape 11 réussisse, lève une exception du script (`PolyglotException`), ou que `$DB` n'ait jamais été touché : le bloc `finally` de `runJob` appelle `tenantSession.close()` (qui annule toute transaction encore active) puis `tenantSession.clearCurrentTenant()`.

---

## 11. Un piège de nommage à connaître

Deux classes distinctes, nommées `TenantConfig`, coexistent dans des packages différents — **ne pas les confondre à l'import** :

| Classe | Package | Rôle |
| --- | --- | --- |
| `ma.s2m.DynamicDataAccessService.TenantConfig` | `database-service` (classe imbriquée) | Descripteur de **connexion base de données** pour un tenant (URL, identifiants, dialecte, mappings Hibernate) |
| `ma.s2m.payos.scheduler.registration.TenantConfig` | `payos-job-scheduler` | Carte **chemin de script → `JobDefinition`** pour un tenant (rien à voir avec une connexion base de données) |

De même, `TssDataSourceConfig` (`payos-job-scheduler/jobstore`) ressemble par sa forme (URL/identifiants/pilote/dialecte/schéma) au `TenantConfig` de `database-service`, mais configure la base **propre à TSS** (schéma `QRTZ_*`), jamais une base tenant ou plateforme — les deux structures sont volontairement similaires pour la familiarité, sans lien de code entre elles.

Une troisième source de confusion possible, apparue avec la résolution du gap AC1 : `DatabaseServiceInitializer.TenantDatabaseDescriptor` (kernel, `payos` — renommé depuis `TenantDatabaseConnection` le 2026-10-02, précisément pour éviter cette confusion) n'est **ni** l'un ni l'autre des deux `TenantConfig` ci-dessus — c'est un simple porteur de données de connexion (url/username/.../schema), sans fichiers de mapping ni `DataSource`, que `TenantDatabaseRegistryLoader` (§7) convertit en `DatabaseTenantDefinition` (`payos-foundation`, en y ajoutant l'union des `mappingFiles` de `jobs.json`) — **jamais** directement en `DynamicDataAccessService.TenantConfig` : c'est `IDatabaseServiceFactory` (SPI, implémentée par `database-service`) qui fait cette dernière conversion, en interne, hors de la vue de `payos-job-scheduler`. Trois représentations distinctes d'une même « connexion tenant », chacune au bon niveau d'abstraction pour son appelant.

---

## 12. Références

- [ADR-0009 — Task Scheduling System](adr/0009-task-scheduling-system.md) (v1) et sa révision courante [ADR-0009 v5](adr/0009-task-scheduling-system-v5-2026-11-13.md), qui contient le diagramme de classes d'ensemble du module
- [Operations: Task Scheduling System](../operations/task-scheduling-system-v25-2026-12-16.md) — le pendant opérationnel de ce document : comment configurer et démarrer TSS (standalone ou embarqué), tss-config.json, jobs.json, résolution tenant/plateforme, limitations connues
- `payos-job-scheduler/_bmad-output/planning-artifacts/architecture.md` — architecture narrative complète du module, tenue par le workflow BMad (décisions, corrections, séquence d'implémentation)
- `payos-job-scheduler/_bmad-output/implementation-artifacts/1-1-resilient-clustered-scheduling-infrastructure.md` — Story 1.1 (infrastructure de clustering)
- `payos-job-scheduler/_bmad-output/implementation-artifacts/1-2-register-and-run-a-script-job-on-a-cron-schedule.md` — Story 1.2 (enregistrement + exécution), y compris le journal de correction architecturale (Debug Log) menant à `IDatabaseService.openDedicatedSessionFor`, et la note de résolution de la Task 5 (gap AC1 — choix hybride, extraction kernel, câblage complet)
- [Data architecture](data-architecture.md) — pour le fonctionnement complet de `DynamicDataAccessService` au-delà de ce que TSS en utilise
- [Connector framework class diagram](connector-framework-class-diagram-v1-2026-09-02.md) — document frère, même méthodologie, pour un autre sous-système

---

## 13. Stories 2.1 et 2.2 — le package `history/`, misfire, quota de concurrence

**Ajouté 2026-10-06.** Ce paragraphe couvre deux stories ensemble (2.1 puis 2.2, étroitement liées — 2.2 étend directement les classes que 2.1 introduit) plus un suivi same-day sur 2.2 (surcharge par tenant du quota de concurrence, demandée par l'utilisateur après la fin de la story elle-même). Ce paragraphe utilise `ExclusiveScriptJob` (Story 1.5) sans le détailler — voir [§9](#9-historique-de-la-couverture--stories-13-15-documentées-en-retard) pour sa description complète.

### 13.1 Vue d'ensemble — le package `history/`

Nouveau package, `ma.s2m.payos.scheduler.history` :

- `JobExecutionEvent` — enregistrement (record) immuable publié par `ScriptJob` à chaque étape d'une exécution.
- `ExecutionOutcome` — énumération : `SUCCESS`, `SCRIPT_ERROR` (Story 2.1), `MISFIRE`, `QUOTA_REJECTED` (Story 2.2).
- `JobExecutionListener` — interface d'abonnement (`onEvent(JobExecutionEvent)`), implémentée par `JobExecutionRepository`.
- `ConnectionSource` — interface fonctionnelle (`Connection getConnection()`), découplant `JobExecutionRepository`/`TenantConcurrencyQuotaGuard` de la façon dont la connexion JDBC est obtenue.
- `JobExecutionRepository` — DAO JDBC pur pour `tss_job_execution`.
- `MisfireExecutionListener` — `TriggerListener` Quartz détectant les misfires (Story 2.2).
- `ExecutionQuotaGuard` / `TenantConcurrencyQuotaGuard` — interface + implémentation du quota de concurrence par tenant (Story 2.2).

**Pourquoi `history/` et pas `execution/` pour `JobExecutionListener`/`MisfireExecutionListener`, contrairement à l'intuition initiale de la story :** `JobExecutionEvent` vit dans `history/` ; si le listener vivait dans `execution/`, `history/` (qui implémente le listener) dépendrait de `execution/`, alors que `execution/` dépend déjà de `history/` pour le type d'événement — une dépendance circulaire entre packages, pour aucun bénéfice. Garder les deux dans `history/` rend la dépendance strictement unidirectionnelle (`execution`/`bootstrap` → `history`, jamais l'inverse) et laisse `JobExecutionRepository` implémenter directement l'interface, sans classe d'adaptation.

### 13.2 `JobExecutionEvent` et `ExecutionOutcome`

```java
public record JobExecutionEvent(
        Type type,              // STARTED | COMPLETED | REJECTED
        String fireInstanceId,  // clé de corrélation — voir plus bas
        String jobId,
        String tenantId,        // null pour un job de niveau plateforme
        String scriptPath,
        String node,            // Scheduler.getSchedulerInstanceId()
        Instant timestamp,
        ExecutionOutcome outcome,     // null sur STARTED
        String failureMessage         // seulement si outcome == SCRIPT_ERROR
) {
    enum Type { STARTED, COMPLETED, REJECTED }
}
```

`fireInstanceId` est la clé de corrélation entre l'événement `STARTED` et l'événement `COMPLETED` d'une même exécution — Quartz génère une valeur fraîche et unique à chaque déclenchement (`JobExecutionContext.getFireInstanceId()`), déjà utilisée pour exactement ce besoin par `ConcurrencyControlEndToEndTest` (Story 1.5, voir [§9](#9-historique-de-la-couverture--stories-13-15-documentées-en-retard)). Deux déclenchements différents du même job ne collisionnent jamais ; les deux événements d'une même exécution partagent toujours la même valeur.

**Pourquoi un troisième type, `REJECTED`, et pas seulement `STARTED`/`COMPLETED` :** un misfire ou un rejet de quota signifie que le script **n'a jamais démarré du tout** — il n'y a ni session à ouvrir, ni paire `fireInstanceId` à corréler. Forcer l'un ou l'autre cas à passer par `recordStarted`+`recordCompleted` aurait soit inséré une ligne que rien ne complète jamais, soit (pire) déclenché la garde anti-perte-silencieuse ajoutée en revue de code de la Story 2.1 elle-même (`recordCompleted` lève désormais une exception si l'`UPDATE` ne touche aucune ligne), puisqu'aucune ligne `STARTED` n'existerait à mettre à jour. `REJECTED` est donc un écrit en un seul coup, déjà terminal (`recordRejected` — §13.4).

### 13.3 `ScriptJob` — extraction de `fireInstanceId`/`node`, publication en deux ou trois phases

`ScriptJob.execute(JobExecutionContext)` extrait désormais deux informations que le `JobDataMap` ne porte jamais (il ne contient que les données de déclaration — `jobId`/`tenantId`/`scriptPath`, posées une fois pour toutes à l'enregistrement) : `fireInstanceId` (ci-dessus) et `node` = `quartzContext.getScheduler().getSchedulerInstanceId()` (l'identité **du nœud**, pas `instanceName`, qui est partagé par tout le cluster — voir §7). Les deux sont transmis à `runJob`, dont la signature gagne donc deux nouveaux paramètres.

Déroulement complet de `runJob` (Story 2.2) :

1. **Garde `dependencies == null`** — inchangée (Story 1.2).
2. **Quota de concurrence** (Story 2.2, §13.5) — si `tenantId != null` et que le quota du tenant est dépassé : publie directement un événement `REJECTED`/`QUOTA_REJECTED` (avec le **vrai** `fireInstanceId` déjà reçu — contrairement au misfire, Quartz a bel et bien déclenché ce trigger ; TSS a simplement choisi de ne pas continuer, donc réutiliser l'id réel est exact, pas une approximation) puis lève `JobExecutionException`, **sans** jamais ouvrir de session tenant, charger le script, ni publier d'événement `STARTED`. Un job de niveau plateforme (`tenantId == null`) n'est jamais soumis à cette vérification — exemption par construction, pas un cas particulier codé en dur.
3. **Publication `STARTED`** (Story 2.1) — dès que possible, avant même l'ouverture de la session tenant.
4. Logique inchangée depuis la Story 1.2/2.1 : ouverture de session, construction du `JobContext`, chargement et exécution du script.
5. **`catch (Throwable t)`, pas seulement `Exception`** (correctif de revue de code, Story 2.1 round 1) — une `Error` (ex. `StackOverflowError` du moteur GraalVM) est désormais capturée pour que le `finally` calcule le bon `outcome` (`SCRIPT_ERROR`, pas `SUCCESS` par défaut), puis relancée telle quelle (jamais enveloppée) — Quartz gère déjà nativement une `Error` s'échappant d'un thread de travail.
6. **`finally`** (inconditionnel, AC4 — Story 1.2) : `cleanup(...)` puis publication `COMPLETED` (`SUCCESS` ou `SCRIPT_ERROR`).

Une publication qui échoue (`publishEvent`, interne à `ScriptJob`) est capturée et seulement journalisée — jamais propagée, jamais une cause de régression sur l'exécution elle-même ou sur `cleanup()`, par le même raisonnement que l'échec de fermeture de session (§10, étape 12) est déjà traité ainsi.

### 13.4 `JobExecutionRepository` — le DAO

```java
public final class JobExecutionRepository implements JobExecutionListener {
    JobExecutionRepository(ConnectionSource connectionSource) { ... }
    void recordStarted(JobExecutionEvent event)    // INSERT, completed_at reste NULL
    void recordCompleted(JobExecutionEvent event)  // UPDATE ... WHERE fire_instance_id = ?
    void recordRejected(JobExecutionEvent event)   // INSERT en un coup, déjà terminal
    List<JobExecutionEvent> findCurrentlyExecuting()                      // WHERE completed_at IS NULL
    List<JobExecutionEvent> findHistory(String tenantId, String scriptPath)  // toutes les lignes, triées
}
```

**Correction faite avant d'écrire le moindre code, pas après (point notable de discipline) :** la première intention de la Story 2.1 était de construire un second pool de connexions indépendant (`HikariDataSource` dédié), faute d'avoir trouvé d'objet `DataSource` réutilisable. Une relecture d'`architecture.md` (« `JobExecutionRepository` réutilise le **même** `DataSource` dédié que celui du `JobStore` de Quartz ») a motivé une vérification par `javap` sur le vrai jar Quartz, qui a confirmé que c'est réellement possible : `JobStoreConfigurer` enregistre déjà le pool de Quartz sous le nom `"tssDS"` auprès d'`org.quartz.utils.DBConnectionManager` (registre interne de Quartz) ; `DBConnectionManager.getInstance().getConnection(String)` est `public` et rend une connexion issue de ce pool exact. En production, `ConnectionSource` vaut donc `() -> DBConnectionManager.getInstance().getConnection(JobStoreConfigurer.DATA_SOURCE_NAME)` — jamais un second pool. `JobStoreConfigurer.DATA_SOURCE_NAME` a été rendu `public` pour cette seule raison. **Invariant réel, pas hypothétique :** ce nom n'est enregistré dans `DBConnectionManager` qu'une fois `SchedulerBootstrap.start(...)` déjà exécuté — vérifié sans risque, puisque les deux points d'enregistrement en production (`StandaloneJobRegistration`/`RuntimeIntegrationHook`) appellent toujours `SchedulerBootstrap.start(...)` avant de construire quoi que ce soit côté `history/`.

`findHistory(tenantId, scriptPath)` interroge par `(tenantId, scriptPath)` — la même identité unique que le `JobKey` de Quartz (§7), pas le champ `jobId`, non unique (plusieurs tenants peuvent déclarer un job avec le même `id`).

### 13.5 `MisfireExecutionListener` — détection réelle d'un misfire

`org.quartz.TriggerListener.triggerMisfired(Trigger)` est le vrai point d'entrée Quartz (confirmé par `javap`) : appelé quand l'heure de déclenchement prévue d'un trigger est passée sans que le job démarre (tous les threads occupés, ou cluster brièvement indisponible). Aucun `JobExecutionContext` n'existe à ce stade — le job n'a jamais démarré — d'où la publication d'un événement `REJECTED`/`MISFIRE` directement depuis ce listener, jamais via `ScriptJob`.

`fireInstanceId` n'a ici aucune valeur assignée par Quartz (rien n'a été déclenché) — un UUID est généré, délibérément reconnaissable comme synthétique. Le tenant est retrouvé en inversant le label de groupe Quartz (`trigger.getJobKey().getGroup()` — `"platform"` redevient `null`, jamais l'inverse ; voir §7 `displayTenant`) ; `jobId`/`scriptPath` sont relus depuis le `JobDataMap` du `JobDetail` (`scheduler.getJobDetail(trigger.getJobKey())`), puisque `triggerMisfired` ne reçoit que le `Trigger`, pas le `JobDetail`. Enregistré une fois par bootstrap dans `SchedulerBootstrap.registerScriptJobs`, à côté de `scheduler.setJobFactory(...)`.

### 13.6 Quota de concurrence par tenant — `ExecutionQuotaGuard`/`TenantConcurrencyQuotaGuard`

**Décision explicite de l'utilisateur, pas la recommandation par défaut :** FR21 (« quota rejection ») n'avait aucune conception nulle part — ni dans `architecture.md`, ni dans aucune story antérieure. PayOS dispose déjà d'un mécanisme de quota par tenant pour les requêtes HTTP (`ma.s2m.payos.multitenancy.TenantPolicyService`, bâti sur `ISlidingWindowCounter`, `payos-foundation`) — candidat naturel de réutilisation, présenté à l'utilisateur avec deux alternatives. L'utilisateur a explicitement choisi la plus simple : un plafond global de **concurrence** (combien d'exécutions en cours à la fois pour un tenant), pas une limite de **fréquence**, sans nouvelle dépendance ni modification du kernel partagé.

```java
public interface ExecutionQuotaGuard {
    boolean tryAcquire(String tenantId);  // true = dans le quota ; false = rejeté
}

public final class TenantConcurrencyQuotaGuard implements ExecutionQuotaGuard {
    TenantConcurrencyQuotaGuard(ConnectionSource cs, int globalDefault, Map<String, Integer> tenantOverrides) { ... }
    // tryAcquire : SELECT COUNT(*) FROM tss_job_execution WHERE tenant_id = ? AND completed_at IS NULL
    //              compare au plafond effectif = override du tenant (si > 0), sinon globalDefault
}
```

**Suivi same-day, après la fin de la story elle-même, à la demande explicite de l'utilisateur :** une surcharge par tenant, en plus du plafond global. Ajoutée comme nouveau champ racine de `jobs.json` (`maxConcurrentExecutions`, frère de `jobs`) — **jamais** `custom-jobs.json` (politique de niveau tenant, déclarée une seule fois, pas une préoccupation par job), **jamais** centralisée dans `tss-config.json` (lu uniquement en mode standalone — le mode embarqué ne le lit jamais du tout ; `jobs.json`, lui, est chargé de façon identique par les deux modes via `JobConfigLoader`, donc c'est le seul endroit où une surcharge fonctionne pareil dans les deux modes). `TenantConfig` gagne un champ `Integer maxConcurrentExecutionsOverride` nullable (constructeur à 3 arguments, celui à 2 arguments conservé) ; `JobConfigLoader` le lit et normalise absent/non-numérique/`<= 0` en `null` (« pas de surcharge ») ; `TenantJobRegistry.maxConcurrentExecutionsOverrides()` collecte la map `tenantId → surcharge`, partagée par `StandaloneJobRegistration` et `RuntimeIntegrationHook`. Le constructeur de `TenantConcurrencyQuotaGuard` a été changé directement, sans variante rétrocompatible — introduit le même jour, dans la même story, sans appelant externe à préserver.

### 13.7 `SchedulerBootstrap` — récupération après crash

**Trou vérifié dans le code, pas supposé :** `registerOne` n'appelait jamais `.requestRecovery(true)` — la récupération après crash en cluster de Quartz (`JobStoreSupport.recoverJobs()`) ne s'applique qu'aux jobs qui l'ont explicitement demandé ; aucun ne le faisait, donc le scénario même de l'AC3 de la Story 2.2 (« après un crash de nœud et une récupération de cluster ») ne pouvait pas se produire. Ajout d'une ligne : `.requestRecovery(true)` dans la chaîne `JobBuilder` de `registerOne`, pour `ScriptJob` et `ExclusiveScriptJob` (Story 1.5, voir [§9](#9-historique-de-la-couverture--stories-13-15-documentées-en-retard)) indifféremment.

Une fois activée, chaque re-déclenchement de récupération est un déclenchement Quartz authentiquement nouveau — son propre `fireInstanceId` frais, sa propre paire `STARTED`/`COMPLETED` — donc l'AC3 (« chaque tentative visible séparément, jamais fusionnée ») est satisfaite **par construction**, dans le même sens que l'AC2 de la Story 2.1 l'était déjà pour le caractère « cluster-wide » de la vue en direct. La ligne de la tentative qui a crashé reste pour toujours avec `completed_at IS NULL` — reflet exact, pas un bug, de ce qui s'est réellement passé.

**Constat empirique important, pas supposé :** deux tentatives réelles de simuler un crash de nœud via `Scheduler.shutdown(false)` (attentes réelles de 40 s puis 90 s, largement au-delà de la fenêtre de détection de nœud mort par défaut de Quartz, confirmée par `javap` : `clusterCheckinInterval` + 7500 ms, donc bien sous 20 s dans le pire cas) n'ont produit **aucune** récupération. Raison : `Scheduler.shutdown(...)`, quelle que soit la valeur de `waitForJobsToComplete`, reste un arrêt **ordonné** — Quartz nettoie sa propre ligne `SCHEDULER_STATE` en sortant, donc un nœud survivant ne le voit jamais comme mort. Un vrai crash sans nettoyage ne peut pas être simulé via l'API publique de `Scheduler` au sein d'une seule JVM — seules une manipulation SQL directe des tables internes de Quartz, ou un processus réellement séparé tué sans ménagement, le permettraient, toutes deux disproportionnées pour cette story. Le test retenu (`ClusterRecoveryEndToEndTest`) prouve donc honnêtement le mécanisme réel sur lequel repose la garantie de l'AC3 (unicité du `fireInstanceId` par déclenchement) plutôt que de simuler un scénario qu'il n'a pas pu reproduire.

### 13.8 Référence — table `tss_job_execution`

Comme pour les tables `QRTZ_*` de Quartz elles-mêmes, **TSS ne crée jamais cette table au démarrage** — un opérateur applique le DDL fourni (`src/main/resources/db/migration/tss_job_execution.sql`) une fois, avant de démarrer TSS contre un schéma neuf.

| Colonne | Signification |
| --- | --- |
| `fire_instance_id` | Clé primaire — id unique Quartz du déclenchement (synthétique pour un misfire). |
| `job_id`, `tenant_id`, `script_path`, `node` | Identité de l'exécution — `tenant_id` est `NULL` pour un job de niveau plateforme. |
| `started_at` / `completed_at` | Identiques pour un `MISFIRE`/`QUOTA_REJECTED` (rien n'a mesuré de durée réelle) ; `completed_at` reste `NULL` tant que l'exécution est en cours. |
| `outcome` | `SUCCESS`, `SCRIPT_ERROR`, `MISFIRE`, `QUOTA_REJECTED`, ou `ABANDONED` (ligne d'un nœud crashé, clôturée par l'exécution de récupération qui l'a remplacée — Story 2.2, suivi de revue round 1, `JobExecutionListener.onRecoveryStarted`). |
| `failure_message` | Tronqué en Java à 2000 caractères avant l'écriture (correctif de revue de code, Story 2.1 round 1) pour que jamais un message trop long ne fasse échouer l'écriture elle-même. |

Voir [configuration/task-scheduling-system-v15-2026-12-16.md](../configuration/task-scheduling-system-v15-2026-12-16.md) et [operations/task-scheduling-system-v25-2026-12-16.md](../operations/task-scheduling-system-v25-2026-12-16.md) pour les requêtes directes types.

### 13.9 Références (Stories 2.1/2.2)

- `payos-job-scheduler/_bmad-output/implementation-artifacts/2-1-live-and-point-in-time-view-of-job-executions.md` — Story 2.1, y compris la correction du design de pool de connexions et le déplacement de `JobExecutionListener`.
- `payos-job-scheduler/_bmad-output/implementation-artifacts/2-2-query-execution-history-and-failure-diagnosis.md` — Story 2.2, y compris la recherche sur le quota (`TenantPolicyService`/`ISlidingWindowCounter` écarté), le constat empirique sur la récupération après crash, et le suivi same-day sur la surcharge par tenant.
- [Developer guide: Task Scheduling System](../developer/task-scheduler-guide-v26-2026-12-16.md) — le guide développeur complet : configuration de TSS et des jobs par tenant, écriture de scripts de job, surface `context`/`$DB`/`$PlatformDB`/`$Parallel`, et le même sujet (outcomes & historique) du point de vue d'un auteur de script.
- [Configuration: Task Scheduling System](../configuration/task-scheduling-system-v15-2026-12-16.md) — référence de configuration (quota global/par tenant, récupération après crash).

## 14. Story 2.3 — métriques (`metrics/`) et exposition HTTP standalone

**Ajouté 2026-10-07.** Couvre la Story 2.3 (FR23, émission de métriques) et son suivi same-day (Task 7, demandé par l'utilisateur après avoir fait remarquer que TSS n'a aucun serveur HTTP) — les deux ensemble, comme pour §13.

### 14.1 Vue d'ensemble — nouveau package `metrics/`

Nouveau package, `ma.s2m.payos.scheduler.metrics` : une seule classe, `JobMetricsEmitter implements JobExecutionListener`. Second abonné au même flux `JobExecutionEvent` que `JobExecutionRepository` (`history/`) consomme déjà — exactement ce que le Javadoc de `JobExecutionListener` anticipait depuis la Story 2.1 (« a future `metrics.JobMetricsEmitter` »).

**Aucune nouvelle abstraction.** `JobMetricsEmitter` appelle directement la façade déjà existante de `payos-kernel`/`payos-foundation` : `ma.s2m.payos.events.metrics.MetricsRecorder.record(MetricSample)`, résolue statiquement vers `MicrometerMetricsRecorder` (backend Micrometer/Prometheus par défaut, remplaçable via SPI). Ni nouvelle interface, ni nouvelle dépendance pour cette seule partie — réutilisation pure, conforme au principe déjà énoncé dans `architecture.md` (« Reuses PayOS's existing... `PayOSMetrics`... no parallel implementations »).

### 14.2 `JobExecutionEvent` — nouveau champ `durationMillis`

```java
public record JobExecutionEvent(
        Type type, String fireInstanceId, String jobId, String tenantId, String scriptPath,
        String node, Instant timestamp, ExecutionOutcome outcome, String failureMessage,
        long durationMillis   // nouveau — toujours 0 sur STARTED/REJECTED
) { ... }
```

**Rétrocompatible, même précédent que chaque ajout antérieur à cet enregistrement** (Stories 2.1/2.2) : les usines `started(...)`/`rejected(...)` fixent toujours `0` ; l'ancienne surcharge `completed(...)` à 8 arguments garde `0` par défaut (tous les sites d'appel préexistants compilent sans changement) ; une nouvelle surcharge à 9 arguments porte la vraie valeur.

**Calculée une seule fois, par le publieur (`ScriptJob`), jamais par une corrélation d'événements séparée.** `runJob` capture désormais son `Instant` de départ dans une variable locale avant de publier `STARTED`, puis calcule `Duration.between(startedAt, Instant.now())` juste avant de publier `COMPLETED` — les deux instants sont déjà dans la même pile d'appel, le même thread. **Rejet délibéré de l'alternative plus évidente** (une map `fireInstanceId → startInstant` tenue par `JobMetricsEmitter` lui-même, à l'image de ce qu'un DAO peut faire via ses propres lignes de base) : une telle map fuirait une entrée par exécution crashée, puisque `onRecoveryStarted` (§13, le seul point d'entrée notifié pour un prédécesseur crashé) ne reçoit jamais le `fireInstanceId` de ce prédécesseur — seulement celui, nouveau, de la récupération. Calculer la durée une seule fois, avec les deux horodatages déjà en main, élimine ce risque sans aucun état supplémentaire.

`JobExecutionRepository.mapHistoryRow` (§13.4) calcule aussi désormais une vraie `durationMillis` à partir de ses propres colonnes `started_at`/`completed_at` lors de la reconstruction d'un événement `COMPLETED` pour `findHistory` — complétude directement dans le périmètre (le champ existe maintenant sur l'enregistrement ; toute reconstruction d'un événement `COMPLETED` doit le renseigner correctement), pas une extension de périmètre.

### 14.3 `JobMetricsEmitter` — forme des échantillons émis

Deux échantillons par événement terminal, jamais un seul :

| Échantillon | Type | Valeur/unité | Émis pour | Tags/champs |
| --- | --- | --- | --- | --- |
| `tss.job.execution.count` | `COUNTER` | `1.0` / `count` | `COMPLETED` et `REJECTED` (y compris `MISFIRE`/`QUOTA_REJECTED`) | `tenantId` (champ propre de `MetricSample`), `correlationId` = `fireInstanceId`, tags : `outcome`, `scriptPath`, `triggerType` |
| `tss.job.execution.duration` | `HISTOGRAM` | `durationMillis` / `ms` | `COMPLETED` seulement — un `REJECTED` n'a jamais démarré, rien à chronométrer | mêmes tags |

`onRecoveryStarted` (§13.6) est aussi surchargé — émet un `COUNTER` seul, `outcome=ABANDONED`, `correlationId` = le **nouveau** `fireInstanceId` de la récupération (celui du prédécesseur crashé n'est jamais connu à ce point d'entrée, même contrainte que `JobExecutionRepository`) — pour que les métriques restent symétriques avec la table d'historique, y compris pour la récupération après crash.

`triggerType` est une **constante littérale `"cron"`**, pas une valeur lue nulle part — `JobConfigLoader` ne charge aujourd'hui que `trigger.type: "cron"` (§8), et `JobDefinition` n'a aucun champ `triggerType` du tout (seulement `cronExpression`, puisque cron est la seule valeur jamais chargée). Une vraie consultation par job serait de la tuyauterie inventée pour une fonctionnalité qui n'existe pas encore — à remplacer par un vrai champ le jour où un second type de trigger existera.

**Correction, vérifiée par un vrai scrape et pas supposée : `tenantId`/`correlationId` sont portés par chaque `MetricSample`, mais aucun des deux n'atteint le texte Prometheus exposé par défaut.** Lecture directe de `MicrometerMetricsRecorder.record`/`MeterKey.from` (`payos` kernel) :

```java
private static final boolean TENANT_TAGS_ENABLED = Boolean.getBoolean("payos.metrics.tenant-tags-enabled");  // false par défaut
...
static MeterKey from(MetricSample sample) {
    if (TENANT_TAGS_ENABLED && sample.tenantId() != null) {
        tags.add(Tag.of("tenant_id", sample.tenantId()));   // jamais ajouté par défaut
    }
    sample.tags().entrySet()... // correlationId n'est lu nulle part dans cette méthode
}
```

`tenant_id` ne devient un tag que si la propriété système JVM `-Dpayos.metrics.tenant-tags-enabled=true` est positionnée — un réglage PayOS global, pas spécifique à TSS, désactivé par défaut. `correlationId` (`fireInstanceId`) n'est tout simplement jamais lu par cette implémentation — il reste disponible pour toute autre implémentation `IMetricsRecorder` enregistrée via SPI (ex. un transfert vers un backend de tracing), mais absent du texte Prometheus. Un vrai scrape (`JobMetricsEmitter` + `MicrometerMetricsRecorder` réels, pas un faux d'enregistrement) après une réussite et un rejet de quota sur `jobs/reconciliation.js` (tenant `acme-corp`, tags de tenant désactivés — le défaut) :

```
# TYPE payos_tss_job_execution_count_total counter
payos_tss_job_execution_count_total{outcome="QUOTA_REJECTED",scriptPath="jobs/reconciliation.js",triggerType="cron"} 1.0
payos_tss_job_execution_count_total{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",triggerType="cron"} 1.0
# TYPE payos_tss_job_execution_duration_seconds summary
payos_tss_job_execution_duration_seconds_count{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",triggerType="cron"} 1
payos_tss_job_execution_duration_seconds_sum{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",triggerType="cron"} 3.421
# TYPE payos_tss_job_execution_duration_seconds_max gauge
payos_tss_job_execution_duration_seconds_max{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",triggerType="cron"} 3.421
```

Aucun `tenant_id`, aucun `acme-corp`, aucun `fire-inspect-*` nulle part — confirme les deux points ci-dessus empiriquement. Note au passage, également visible ci-dessus : les noms logiques `tss.job.execution.count`/`tss.job.execution.duration` ne sont pas les noms littéralement exposés — préfixe `payos_`, points remplacés par des underscores, suffixe `_total` pour un `COUNTER`, et un `HISTOGRAM` à unité de durée (`ms`) devient un `Timer` Micrometer toujours exposé en **secondes**, en trois séries (`_seconds_count`, `_seconds_sum`, `_seconds_max`), jamais une série unique en millisecondes.

**Mise à jour (revue de code round 1, Story 2.3, 2026-10-07) : `tenant_id` est désormais présent par défaut — mais en mode standalone seulement.** La trouvaille ci-dessus était exacte au moment où elle a été écrite. Une décision prise plus tard dans la même revue (voir le fichier de la Story 2.3, section Review Findings) a d'abord fait positionner `System.setProperty("payos.metrics.tenant-tags-enabled", "true")` au démarrage dans **les deux** points d'entrée, `StandaloneMain` **et** `RuntimeIntegrationHook` — puis une seconde correction (discutée directement par l'utilisateur, hors cycle de revue formel, le même jour) a retiré cet appel de `RuntimeIntegrationHook` : en mode embarqué, cette classe est invitée dans la JVM de `payos-runtime`, partagée avec les métriques du kernel, des connecteurs et de l'audit trail — décider de la politique de cardinalité de métriques de tout l'hôte n'est pas de son ressort. Le flag ne reste positionné automatiquement qu'en mode standalone (`StandaloneMain`), où TSS possède 100% de sa propre JVM. En mode embarqué, `tenant_id` n'apparaît que si l'hôte (`payos-runtime`) a lui-même déjà activé ce flag. Un vrai scrape refait après ce correctif, en mode standalone, avec le flag ainsi activé :

```
payos_tss_job_execution_count_total{outcome="SUCCESS",scriptPath="jobs/reconciliation.js",tenant_id="acme-corp",triggerType="cron"} 1.0
```

`correlationId`/`fireInstanceId` reste, lui, absent du texte Prometheus dans tous les cas — ce point-là n'a pas changé, `MicrometerMetricsRecorder` ne lit toujours jamais ce champ.

### 14.4 `CompositeJobExecutionListener` — diffusion vers plusieurs abonnés

**Le vrai problème que cette classe résout :** `ScriptExecutionDependencies` n'a qu'un seul emplacement `executionListener`, et `MisfireExecutionListener` (§13.5) reçoit ce même listener directement à la construction. La Story 2.3 a besoin d'un second abonné (`JobMetricsEmitter`) sans ajouter un second paramètre à faire traverser `ScriptJob`, `MisfireExecutionListener` et chaque site de bootstrap.

Nouvelle classe, `history/CompositeJobExecutionListener implements JobExecutionListener`, construite à partir d'une `List<JobExecutionListener>` ordonnée. `onEvent`/`onRecoveryStarted` appellent chaque délégué dans un `try`/`catch` **propre à chaque délégué** — un délégué qui échoue n'empêche jamais les suivants d'être appelés (garantie plus forte que le `catch` déjà existant de `ScriptJob` autour de l'appel au listener composite dans son ensemble).

`StandaloneJobRegistration.registerJobs` et `RuntimeIntegrationHook.registerJobs` construisent désormais chacun un `JobMetricsEmitter` à côté du `JobExecutionRepository` existant, les enveloppent dans un seul `CompositeJobExecutionListener`, et passent celui-ci comme unique `executionListener` de `ScriptExecutionDependencies`. Aucun changement dans `MisfireExecutionListener`/`SchedulerBootstrap` — ils lisent déjà `dependencies.executionListener()`, qui atteint désormais les deux abonnés de façon transparente.

### 14.5 Task 7 — exposition HTTP en mode standalone

**Question posée par l'utilisateur après la fin des Tasks 1-6 : « comment les métriques sortent-elles, puisque TSS n'a aucun serveur HTTP ? » — un vrai trou a été trouvé, pas supposé.**

Enregistrer un échantillon et l'exposer en HTTP sont deux choses distinctes. `MetricsRecorder.record(...)` écrit dans un registre `PrometheusMeterRegistry` **statique, en mémoire du processus** (`MicrometerMetricsRecorder`) — rien dans cet appel ne démarre de serveur ni ne pousse quoi que ce soit.

- **Mode embarqué** (TSS dans `payos-runtime`) : rien à faire. `payos-server-http`'s own `HttpServer.handleMetrics()` (confirmé en lisant directement cette classe) scrute déjà exactement ce même registre statique — TSS partage la JVM de l'hôte, donc ses échantillons apparaissent automatiquement sur le même `/metrics`.
- **Mode standalone** : **vérifié, pas supposé** — `payos-job-scheduler` n'a aucune dépendance vers `payos-server-http`, et `StandaloneMain` ne démarre aucun serveur HTTP. Les échantillons de ce processus restaient donc enregistrés mais réellement inatteignables depuis l'extérieur. L'AC2 de la Story 2.3 (« apparaît aux côtés des autres métriques PayOS, pas dans un système séparé ») ne tenait donc pas réellement pour ce mode de déploiement tel que les Tasks 1-6 l'avaient laissé.

**Décision explicite de l'utilisateur, parmi trois options présentées** (documenter comme limitation ; ajouter un petit point de collecte HTTP ; reporter à une story séparée) : ajouter un petit serveur HTTP Prometheus en mode standalone uniquement, en gardant `PayOSMetrics`/`MetricsRecorder`/`MicrometerMetricsRecorder` entièrement inchangés.

**Changement cross-repo dans `payos` (kernel), confirmé nécessaire par `javap` :** le constructeur à un argument de `PrometheusMeterRegistry` crée son **propre** `PrometheusRegistry` privé (`new PrometheusRegistry()`), jamais le singleton global `PrometheusRegistry.defaultRegistry` — un vrai nouvel accesseur était donc indispensable, pas une simplification de confort :

```java
// payos-kernel, MicrometerMetricsRecorder — nouvelle méthode
public static PrometheusRegistry prometheusRegistry() {
    return PROMETHEUS_REGISTRY.getPrometheusRegistry();  // exactement le registre que scrapePrometheus() lit déjà
}
```

`payos-kernel` passé de `2.3.0-RELEASE` à `2.4.0-RELEASE`, installé localement (pas publié) — suite complète du kernel 583/583 verte après l'ajout.

**Nouvelle classe, `bootstrap.StandaloneMetricsServer` (ce module), `Closeable` :**

```java
public final class StandaloneMetricsServer implements Closeable {
    public static StandaloneMetricsServer start(int port) throws IOException {
        HTTPServer httpServer = HTTPServer.builder()
                .port(port)
                .registry(MicrometerMetricsRecorder.prometheusRegistry())
                .buildAndStart();
        return new StandaloneMetricsServer(httpServer);
    }
    public int port() { ... }     // le port réel, même si start(0) a laissé l'OS choisir
    public void close() { ... }   // arrête le serveur
}
```

`HTTPServer` vient d'une **nouvelle dépendance**, `io.prometheus:prometheus-metrics-exporter-httpserver:1.2.1` (le module d'export seul — pas une seconde copie de `micrometer-registry-prometheus`, déjà présent transitivement via `payos-kernel`). Nouvelle clé de configuration, `IJobConfigSpec.Scheduler.METRICS_HTTP_PORT` (`TSS_METRICS_HTTP_PORT`/`metricsHttpPort`, défaut `0` = désactivé — opt-in, même précédent que `MAX_CONCURRENT_EXECUTIONS_PER_TENANT`). Câblée **uniquement** dans `StandaloneMain` : démarrée si `metricsHttpPort > 0`, fermée dans le hook d'arrêt existant à côté de `bootstrap.shutdown(true)`. **`RuntimeIntegrationHook` n'est jamais touché** — garantie structurelle, pas une simple convention, que le mode embarqué ne peut jamais démarrer un second serveur redondant dans un processus hôte déjà servant.

**Correctif de revue de code (round 1) : un échec de bind n'arrête plus tout le processus.** La première version laissait l'`IOException` de `StandaloneMetricsServer.start(...)` se propager hors de `main()` sans aucun `try`/`catch` — un simple port déjà utilisé pour cette fonctionnalité secondaire et opt-in aurait fait planter la planification de jobs tout entière, et pire : si l'échec survenait *après* que `SchedulerBootstrap.start(...)` ait déjà réussi, le scheduler déjà démarré et ses connexions BD fuyaient, puisqu'aucun hook d'arrêt n'avait encore été enregistré. Corrigé en encadrant l'appel d'un `try`/`catch` qui journalise un `WARN` et continue sans exposition de métriques — même philosophie "fail-open" déjà appliquée partout ailleurs dans ce module (un `JobExecutionListener` qui échoue, un contrôle de quota qui échoue). Le hook d'arrêt lui-même enveloppe désormais aussi `metricsServerForShutdown.close()` dans son propre `try`/`catch`, au même titre que l'appel `bootstrap.shutdown(true)` juste à côté.

### 14.6 Référence

Voir [configuration/task-scheduling-system-v15-2026-12-16.md](../configuration/task-scheduling-system-v15-2026-12-16.md), [developer guide §12](../developer/task-scheduler-guide-v26-2026-12-16.md#12-metrics) et [operations guide](../operations/task-scheduling-system-v25-2026-12-16.md#metrics) pour la documentation orientée utilisateur/opérateur des mêmes mécanismes.

### 14.7 Références (Story 2.3)

- `payos-job-scheduler/_bmad-output/implementation-artifacts/2-3-metrics-emission-to-payosmetrics.md` — Story 2.3 complète, y compris Task 7 (suivi same-day sur l'exposition standalone) et la recherche sur `IMetricsRecorder`/`MetricSample`/`MetricsRecorder`.
- `payos/src/main/java/ma/s2m/payos/events/metrics/MicrometerMetricsRecorder.java` — façade Micrometer/Prometheus réutilisée directement ; nouvel accesseur `prometheusRegistry()` (Task 7).
- `payos-server-http/src/main/java/ma/s2m/payos/servers/impl/HttpServer.java` — confirme l'existence et le fonctionnement réel de `/metrics` en mode embarqué (`handleMetrics`, `isMetricsEnabled`, `isMetricsLocalOnly`).

## 15. Story 2.4 — masquage des données sensibles (`history/SensitiveDataScrubber`)

**Ajouté 2026-10-07.** FR24 : empêcher toute donnée tenant sensible d'atteindre `tss_job_execution.failure_message`, les lignes de log d'exécution, ou `PayOSMetrics`.

### 15.1 La tension centrale : `SensitiveFieldMasker` ne masque que des données structurées

**Recherche effectuée avant d'écrire la moindre Task — la convention standing « `SensitiveFieldMasker` est canonique » entre en collision avec un vrai décalage de forme.** Lecture complète de `SensitiveFieldMasker` (`payos-connector-api`) et de ses quatre sites d'appel existants (`AuditEvent`, `ApiProxy`, `ConnectorScriptHandle`, `ConnectorConfigurationEntry`) : les deux méthodes publiques, `mask(Map<String,Object>)` et `isSensitiveKey(String)`, sont **entièrement pilotées par le nom de clé** d'une structure `Map` — aucun scan du *contenu* d'une valeur, aucune regex, aucune heuristique. Cela fonctionne directement pour une donnée déjà structurée (ex. la map de tags de `JobMetricsEmitter`), mais pas du tout pour une chaîne libre sans aucune structure clé/valeur — exactement la forme de `tss_job_execution.failure_message` (un `Throwable#getMessage()` brut). Aucun précédent PayOS pour le scrubbing de texte libre n'existe ailleurs dans le code (confirmé : le masquage d'`AuditEvent` porte uniquement sur sa map `extra`, jamais sur le contenu de texte libre).

**Trois options présentées à l'utilisateur, décision explicite, pas la plus simple :** tronquer/généraliser les erreurs de script plutôt qu'une rédaction au niveau du contenu ; masquer uniquement les données structurées et documenter l'écart texte-libre comme une limitation acceptée ; un hybride — masquer intégralement les données structurées via `SensitiveFieldMasker` directement, et scruter le texte libre au mieux via un nouveau scanner réutilisant `isSensitiveKey` comme unique liste. L'utilisateur a choisi l'hybride.

### 15.2 `history/SensitiveDataScrubber` — scanner de texte libre, best-effort, assumé comme tel

```java
public final class SensitiveDataScrubber {
    // Réutilise SensitiveFieldMasker.isSensitiveKey(...) comme unique liste — jamais une seconde
    // liste parallèle, conformément à la convention standing.
    public static String scrub(String text) { ... }
}
```

Repère les fragments `key: value`/`key=value` dont la clé correspond à `SensitiveFieldMasker.isSensitiveKey(...)` ; seule la *valeur* est remplacée par `SensitiveFieldMasker.MASK`, jamais la clé ni le reste du message. Un message sans forme `key:`/`key=` du tout traverse inchangé, octet pour octet.

**Détail d'implémentation non trivial, découvert empiriquement, pas en théorie :** une première version de la regex (quantificateur glouton `+` suivi d'un lookahead négatif `(?![:=])` pour éviter qu'une « fausse » clé non sensible — par ex. le préfixe `"Error: "` que GraalVM ajoute systématiquement à tout message d'erreur de script, exactement le cas le plus fréquent que cette classe doit traiter — n'avale la vraie paire `key=value` qui la suit) a échoué silencieusement : le moteur de regex Java fait du *backtracking* sur un `+` glouton pour trouver une correspondance plus courte satisfaisant le lookahead (ex. `"passwor"` au lieu de `"password"`), produisant une correspondance tronquée et absurde plutôt que de rejeter la position entièrement. Corrigé en remplaçant le quantificateur glouton par un quantificateur **possessif** (`++`), qui interdit ce backtracking — une valeur candidate qui échoue au lookahead fait échouer tout le match à cette position, ce qui permet au scan de reprendre et de réussir sur la vraie clé un token plus loin. Vérifié par test : `scrub("Error: password=hunter2 invalid")` → `"Error: password=*** invalid"`.

**Limite assumée, documentée, jamais présentée comme une garantie :** un secret brut sans étiquette (`cardNumber:` ou équivalent absent) ne peut pas être détecté — limite inhérente à toute approche par motif sur texte libre, pas un bug à corriger plus tard.

**Écart résiduel assumé, découvert et documenté, pas corrigé :** masquer l'argument `{}` formaté d'un `logger.warn("...{}", ..., scrub(e.getMessage()), e)` ne masque pas la stack trace que SLF4J imprime à partir de l'argument `Throwable` brut final — cette stack trace affiche toujours le `getMessage()` original non masqué en première ligne. Les 6 sites d'appel concernés (`ScriptJob` ×4, `MisfireExecutionListener`, `CompositeJobExecutionListener`) journalisent tous des exceptions de la couche infrastructure/BD, pas du contenu auteuré par un script — le seul chemin vraiment à risque (une erreur levée par le script lui-même) est traité séparément, au point de capture unique de la §15.3, qui ne re-journalise jamais le `Throwable` original ensuite.

### 15.3 Masquage à la source — un seul point de capture, pas un par destination

**« Masqué avant persistance, pas après » (AC1) signifie un seul masquage, pas un recalcul indépendant à chaque consommateur.** `ScriptJob.runJob` capturait auparavant `t.getMessage()` deux fois indépendamment : une fois en ligne pour le message de la `JobExecutionException` levée, une fois dans le bloc `finally` pour `failureMessage`. Refactorisé pour calculer `String maskedFailureMessage = SensitiveDataScrubber.scrub(t.getMessage())` une seule fois dans le bloc `catch` (après `failure = t`, avant le court-circuit `Error` — une `Error` n'est jamais masquée ni persistée du tout, puisqu'elle est relancée telle quelle et n'atteint jamais le `finally`), réutilisé dans les deux endroits. Chemin le plus à risque, confirmé par les numéros de ligne exacts : `invokeScript`'s `PolyglotException` (lignes 275-280) enveloppe le texte d'erreur du script lui-même — contenu auteuré par le tenant, pas par PayOS — avant de devenir `t` dans le catch externe, confirmant que ce point de capture unique le couvre bien.

`JobExecutionRepository.recordCompleted`/`recordRejected` n'ont nécessité **aucun changement** — ils écrivent déjà tel quel ce que `JobExecutionEvent.failureMessage()` leur donne (plus le plafonnement de longueur existant, Story 2.1) ; une fois le point de capture de la §15.3 masqué, chaque chemin d'écriture en aval est masqué par construction, sans logique de masquage dupliquée dans `history/`.

### 15.4 Masquage défensif dans `JobMetricsEmitter`

`JobMetricsEmitter.tags(...)` passe désormais sa map par une nouvelle méthode `static Map<String,String> maskTags(Map<String,String>)` (package-private, délibérément testable directement — aucun des trois tags réels d'aujourd'hui, `scriptPath`/`outcome`/`triggerType`, n'est jamais sensible, donc un test passant uniquement par `tags(...)` ne pourrait jamais prouver que ce filet de sécurité est réellement actif plutôt que du code mort). `maskTags` appelle `SensitiveFieldMasker.mask(Map<String,Object>)` directement — le même appel en masse que `ConnectorScriptHandle.recordAuditEvent` utilise déjà pour un payload connecteur — après une conversion de type triviale (`Map<String,String>` → `Map<String,Object>` → retour, sûre car `mask()` ne change jamais le type `String` d'une valeur, seulement son contenu). Avec le jeu de tags réel d'aujourd'hui, c'est un no-op prouvé par test — couverture défensive pour AC2, pas une correction de bug actuelle.

### 15.5 Référence

Voir [developer guide §13](../developer/task-scheduler-guide-v26-2026-12-16.md#13-sensitive-data-masking) et [configuration/operations](../operations/task-scheduling-system-v25-2026-12-16.md) pour la documentation orientée développeur/opérateur des mêmes mécanismes.

### 15.6 Références (Story 2.4)

- `payos-job-scheduler/_bmad-output/implementation-artifacts/2-4-sensitive-data-masking-in-execution-logs-history-and-metrics.md` — Story 2.4 complète, y compris les trois options présentées à l'utilisateur et la découverte empirique du bug de backtracking regex.
- `payos-connector-api/src/main/java/ma/s2m/payos/connector/util/SensitiveFieldMasker.java` — le masqueur canonique réutilisé ; confirmé piloté uniquement par nom de clé, sans scan de contenu.
- `payos-foundation/src/main/java/ma/s2m/payos/events/audit/AuditEvent.java` lignes 439-487 — précédent `isSensitiveKeyName`/`Builder.field(...)` pour un masquage par champ avec échappatoire.
- `payos/src/main/java/ma/s2m/payos/scripting/ConnectorScriptHandle.java` ligne 343 — précédent le plus proche pour l'appel `mask(Map)` en masse de `JobMetricsEmitter`.

---

## 16. Cycle de vie des jobs — réconciliation, rechargement à chaud, administration, provisionnement

**Ajouté 2026-11-03.** Ce paragraphe couvre un ensemble de changements demandés ensemble, sans story BMad dédiée : modifier un job (cron, `parallelizable`, `arguments`) ou en supprimer un sans redémarrer, déclencher un job à la main (CLI et HTTP sécurisé), et créer automatiquement le répertoire `jobs/<tenantId>/` d'un nouveau tenant. Le principe directeur : **les fichiers de `jobs/` sont l'unique source de vérité**, et un seul composant (`JobReconciler`) aligne Quartz sur eux. La décision et ses conséquences sont dans [ADR-0009 v5](adr/0009-task-scheduling-system-v5-2026-11-13.md) ; le mode d'emploi est dans [operations §Changing jobs without a restart](../operations/task-scheduling-system-v25-2026-12-16.md#changing-jobs-without-a-restart) et [operations §Administration](../operations/task-scheduling-system-v25-2026-12-16.md#administration-manual-trigger-sync-and-list).

### 16.1 Vue d'ensemble — nouvelles classes

| Package | Classe | Rôle |
| --- | --- | --- |
| `reconciliation` | `JobReconciler` | Calcule l'écart entre les jobs déclarés (`TenantJobRegistry`) et les jobs enregistrés dans Quartz, puis ajoute, replanifie, met à jour ou supprime. Seule classe qui écrit des définitions de jobs dans Quartz. |
| `reconciliation` | `JobReconciler.Mode` | `STARTUP` (démarrage d'un nœud) ou `LIVE` (rechargement à chaud, `sync`). |
| `reconciliation` | `ReconciliationReport` (record) | Résultat d'une passe : `added`, `rescheduled`, `updated`, `deleted`, `skipped`, `failed`. |
| `reconciliation` | `JobsSynchronizer` | Une passe complète en mode `LIVE` : provisionner les répertoires tenant manquants, relire `jobs/`, réconcilier. Utilisé par le rechargement à chaud et par `sync`. |
| `reconciliation` | `JobsSynchronizer.TenantSource` (interface fonctionnelle) | Fournit les tenants déclarés dans la configuration PayOS, pour le provisionnement. |
| `registration` | `TenantDirectoryProvisioner` | Crée `jobs/<tenantId>/` pour chaque tenant déclaré qui n'en a pas, avec un `jobs.json` issu de `jobs/template.json` personnalisé (`{{tenantId}}`). |
| `bootstrap` | `JobsHotReloader` | Surveille `jobs/` avec le `ConfigWatcher` du kernel, regroupe les événements (2 s) et appelle `JobsSynchronizer.synchronize()`. |
| `admin` | `JobAdminService` | Implémentation unique des trois opérations `trigger`, `sync`, `list`, auditées. Partagée par la CLI et l'endpoint HTTP. |
| `admin` | `JobAdminService.JobSummary` (record) | Une ligne de `list` : tenant, script, id, cron, `parallelizable`, prochaine et précédente exécution (ISO-8601). |
| `admin` | `AdminHttpServer` | Endpoint HTTP d'administration (`com.sun.net.httpserver.HttpServer` du JDK, port dédié). |
| `admin` | `AdminAccessPolicy` (+ records `Decision`, `Caller`) | Authentifie un appel avec l'`ISecurityService` de PayOS et décide de ce que l'appelant peut faire. |
| `admin` | `AdminSettings` (record) | Port, rôle plateforme, rôle tenant ; valeurs par défaut et `disabled()`. |

Classes existantes modifiées : `SchedulerBootstrap`, `StandaloneMain`, `StandaloneJobRegistration`, `RuntimeIntegrationHook`, `TaskSchedulerRuntimeIntegration`, `JobConfigLoader`, `TenantJobRegistry`, `ScriptJob`, `JobExecutionEvent`, `MisfireExecutionListener`, `JobMetricsEmitter`, `IJobConfigSpec` (voir §16.6).

### 16.2 Diagramme de classes

```mermaid
classDiagram
    direction LR

    class JobReconciler {
        <<job-scheduler>>
        +JobReconciler(Scheduler scheduler)
        +reconcile(TenantJobRegistry registry, Mode mode) ReconciliationReport
        +groupOf(String tenantId)$ String
        +tenantOf(String group)$ String
        +jobKey(JobDefinition job)$ JobKey
    }
    class Mode {
        <<enumeration>>
        STARTUP
        LIVE
    }
    class ReconciliationReport {
        <<record>>
        List added
        List rescheduled
        List updated
        List deleted
        List skipped
        List failed
        +changedAnything() boolean
    }
    class JobsSynchronizer {
        <<job-scheduler>>
        +JobsSynchronizer(Path root, JobReconciler reconciler, TenantJobRegistry startupRegistry, TenantSource source)
        +synchronize() ReconciliationReport
        +jobsRootDir() Path
    }
    class TenantSource {
        <<interface>>
        +tenantIds() Collection
    }
    class TenantDirectoryProvisioner {
        <<job-scheduler>>
        +TEMPLATE_FILE_NAME$ String
        +TENANT_ID_PLACEHOLDER$ String
        +declaredTenantIds(Map payosSettings)$ Set
        +provision(Path jobsRootDir, Collection tenantIds)$ List
    }
    class JobsHotReloader {
        <<job-scheduler>>
        +start(JobsSynchronizer synchronizer)$ JobsHotReloader
        +close()
    }
    class JobAdminService {
        <<job-scheduler>>
        +JobAdminService(Scheduler scheduler, JobsSynchronizer synchronizer)
        +trigger(String tenantId, String scriptPath, String triggeredBy, String channel)
        +sync(String requestedBy, String channel) ReconciliationReport
        +list(String tenantFilter) List~JobSummary~
    }
    class JobSummary {
        <<record>>
        String tenantId
        String scriptPath
        String jobId
        String cronExpression
        boolean parallelizable
        String nextFireTime
        String previousFireTime
    }
    class AdminHttpServer {
        <<job-scheduler>>
        +start(AdminSettings settings, JobAdminService service)$ AdminHttpServer
        +port() int
        +close()
    }
    class AdminAccessPolicy {
        <<job-scheduler>>
        +AdminAccessPolicy(ISecurityService securityService, String platformRole, String tenantRole)
        +authenticate(Request request) Decision
    }
    class Caller {
        <<record>>
        String id
        String tenantId
        boolean platformAdmin
        +mayTrigger(String tenantId) boolean
        +maySync() boolean
        +mayList(String tenantId) boolean
    }
    class AdminSettings {
        <<record>>
        int httpPort
        String platformRole
        String tenantRole
    }
    class SchedulerBootstrap {
        <<job-scheduler>>
        +registerScriptJobs(TenantJobRegistry registry, ScriptExecutionDependencies deps) ReconciliationReport
        +removeUndeclaredJobs(TenantJobRegistry emptyRegistry, Path jobsRootDir)
        +reconciler() JobReconciler
    }
    class TenantJobRegistry {
        <<job-scheduler>>
        +allJobs() List
        +incompleteTenants() Set
    }
    class ConfigWatcher {
        <<kernel>>
    }
    class ISecurityService {
        <<foundation>>
        +check(Request request, List roles) Response
        +getCurrentPrincipal(Request request) Map
        +resolveTenantId(Map principal) String
    }
    class AuditLogger {
        <<kernel>>
        +logEvent(AuditEvent event)$
    }
    class Scheduler {
        <<quartz>>
    }

    SchedulerBootstrap *-- JobReconciler
    JobReconciler ..> Mode
    JobReconciler ..> TenantJobRegistry : état désiré
    JobReconciler ..> ReconciliationReport : retourne
    JobReconciler ..> Scheduler : scheduleJob / rescheduleJob / addJob / deleteJob
    JobsSynchronizer o-- JobReconciler
    JobsSynchronizer ..> TenantDirectoryProvisioner : avant chaque chargement
    JobsSynchronizer o-- TenantSource
    JobsSynchronizer ..> TenantJobRegistry : JobConfigLoader.load
    JobsHotReloader o-- JobsSynchronizer
    JobsHotReloader *-- ConfigWatcher
    JobAdminService o-- JobsSynchronizer
    JobAdminService ..> Scheduler : triggerJob / getJobKeys
    JobAdminService ..> JobSummary
    JobAdminService ..> AuditLogger : TSS_JOB_TRIGGERED, TSS_JOBS_SYNCHRONIZED
    AdminHttpServer o-- JobAdminService
    AdminHttpServer *-- AdminAccessPolicy
    AdminHttpServer ..> AdminSettings
    AdminHttpServer ..> AuditLogger : TSS_ADMIN_DENIED
    AdminAccessPolicy o-- ISecurityService
    AdminAccessPolicy ..> Caller
```

`StandaloneMain` et `RuntimeIntegrationHook` assemblent ces classes ; ils ne sont pas répétés dans le diagramme (voir §16.5).

### 16.3 `JobReconciler` — l'algorithme

`reconcile(registry, mode)` (`synchronized`) lit d'abord tous les jobs Quartz dont la classe est `ScriptJob` ou une sous-classe (les jobs d'autres classes sont ignorés, donc jamais supprimés), puis traite chaque `JobDefinition` de `registry.allJobs()` :

1. En mode `LIVE`, un job de tenant dont le groupe n'existe pas encore dans Quartz est ignoré (`skipped`) : la session base de données d'un tenant n'est ouverte qu'au démarrage d'un nœud, un tel job échouerait à chaque exécution. Il sera planifié au prochain démarrage (mode `STARTUP`).
2. Absent de Quartz : `scheduleJob(detail, trigger)` → `added`.
3. Tenant incomplet (`custom-jobs.json` illisible, voir §16.4) : le job existant n'est pas touché → `skipped`. Un job plateforme (`tenantId == null`) n'est jamais concerné : le test vérifie d'abord que le tenant n'est pas nul, car l'ensemble immuable `incompleteTenants()` (`Set.copyOf`) lève une `NullPointerException` sur `contains(null)` — défaut corrigé le 2026-11-06, qui faisait échouer chaque passe pour tout job plateforme déjà planifié.
4. `JobDetail` différent (comparaison `sameDetail` : classe, `requestsRecovery`, et les quatre clés `jobId`, `tenantId`, `scriptPath`, `arguments` du `JobDataMap`) : `addJob(detail, true, true)` remplace le job **en conservant ses triggers** → `updated`. C'est ce qui permet de basculer `parallelizable` (changement de classe `ScriptJob` ↔ `ExclusiveScriptJob`) sans perdre la planification.
5. Expression cron différente : `rescheduleJob(triggerKey, nouveauTrigger)` ; trigger absent : `scheduleJob(trigger)` → `rescheduled`.

Ensuite, chaque job Quartz qui n'est plus déclaré est supprimé (`deleteJob`, log WARN « no longer declared in any jobs file ») → `deleted`, sauf s'il appartient à un tenant incomplet (→ `skipped`). Une `ObjectAlreadyExistsException` (un autre nœud a enregistré le même job entre la lecture et l'écriture) n'est pas comptée comme un échec ; toute autre exception est consignée dans `failed` et la passe continue avec le job suivant.

Les helpers statiques fixent la convention de clés, utilisée aussi par `JobAdminService` : `groupOf(null)` = `"platform"` (jamais le groupe `DEFAULT` de Quartz), `jobKey(job)` = `JobKey(scriptPath, groupOf(tenantId))`, et le `TriggerKey` est identique.

`buildJobDetail` construit un `JobDetail` `ScriptJob` (ou `ExclusiveScriptJob` si `parallelizable = false`) avec `requestRecovery(true)` et un `JobDataMap` contenant `jobId`, `tenantId`, `scriptPath` et `arguments` (sérialisés en JSON, voir §16.6).

### 16.4 Garde-fous contre une suppression involontaire

Trois mécanismes empêchent qu'un registre vide ou partiel efface les jobs du cluster :

- **`TenantJobRegistry.incompleteTenants()`** (nouveau, alimenté par `JobConfigLoader`) : `mergeCustomJobs` retourne désormais `boolean`, `false` quand `custom-jobs.json` est illisible ; le tenant est alors marqué incomplet et le réconciliateur ne modifie ni ne supprime aucun de ses jobs existants (il ajoute seulement les manquants). Un `jobs.json` ou `platform-jobs.json` illisible, lui, fait échouer tout le chargement : la passe est abandonnée avant de toucher Quartz.
- **`SchedulerBootstrap.removeUndeclaredJobs(emptyRegistry, jobsRootDir)`** : appelé au démarrage quand aucun job n'est déclaré (pour supprimer les jobs devenus orphelins), il refuse d'agir si `jobsRootDir` n'existe pas — un chemin erroné ou un volume non monté ne doit pas vider le cluster.
- **`JobsSynchronizer.synchronize()`** lève une `IOException` si `jobs/` n'existe pas, pour la même raison.

### 16.5 Assemblage dans les deux modes de déploiement

**Standalone (`StandaloneMain`).** `main` choisit une commande (`resolveCommand`) : `run` (défaut), `sync`, `trigger`, `list`.

- `run` : provisionne les répertoires tenant (`TenantDirectoryProvisioner.provision` avec les tenants de `TenantDatabaseRegistryLoader.loadPayOSSettings(payosConfigFile)`, qui inclut les `IConfigLoader`), charge le registre, appelle la nouvelle surcharge `StandaloneJobRegistration.registerJobs(bootstrap, registry, ...)` (qui retourne `null` et appelle `removeUndeclaredJobs` si le registre est vide), démarre Quartz, puis, si des dépendances ont été construites, démarre `JobsHotReloader` (si `hotReloadEnabled`) et `AdminHttpServer` (si `admin.httpPort > 0`). Pour l'endpoint, `PayOSConfig.settings` reçoit la configuration PayOS rechargée, avec `security.sessionStoreType` forcé à `memory` (`settingsForAdminSecurity`) car le module de session Redis n'est pas embarqué dans le jar standalone. Le shutdown hook ferme le tout.
- `sync`, `trigger`, `list` (`runAdminCommand`) : construisent un `SchedulerBootstrap` **jamais démarré** — un client du job store du cluster, qui ne fait pas de check-in et ne déclenche aucun job — puis appellent `JobAdminService` sous le nom d'utilisateur système, canal `cli`. Codes de sortie : 0 succès, 1 `sync` avec des échecs, 2 erreur d'usage, 3 job inconnu.

**Embarqué (`RuntimeIntegrationHook`).** `registerJobs` provisionne les répertoires à partir de `PayOSConfig.settings` (configuration live de l'hôte), charge le registre, enregistre les jobs, puis construit un `JobsSynchronizer` avec un `TenantSource` qui relit `PayOSConfig.settings` à chaque passe. La nouvelle méthode `startOperations(hotReloadEnabled, adminSettings)`, appelée par `TaskSchedulerRuntimeIntegration` avec les clés `task-scheduler.scheduler.hotReloadEnabled` et `task-scheduler.admin.*`, démarre le `JobsHotReloader` et l'`AdminHttpServer` ; `stop` les ferme. TSS utilise **sa propre instance** de `ConfigWatcher`, distincte de celle de `BootServer` (privée et statique côté PayOS), et l'endpoint réutilise la configuration `security` de l'hôte.

### 16.6 Arguments et `triggerType` dans le `JobDataMap`

Nouvelles constantes `IJobConfigSpec.JobData` : `DATA_ARGUMENTS = "arguments"`, `DATA_TRIGGER_TYPE = "triggerType"`, `DATA_TRIGGERED_BY = "triggeredBy"`, `TRIGGER_TYPE_CRON = "cron"`, `TRIGGER_TYPE_MANUAL = "manual"`. Nouvelles clés de configuration : `IJobConfigSpec.Scheduler.HOT_RELOAD_ENABLED` et le bloc `IJobConfigSpec.Admin` (`httpPort`, `platformRole`, `tenantRole`).

- **Arguments.** Stockés en JSON dans le `JobDataMap` du job (donc dans la base Quartz partagée) : tous les nœuds exécutent un job avec les mêmes arguments, et une modification les atteint tous à la fois via la réconciliation. `ScriptJob.execute` les relit avec Jackson ; s'ils sont absents (job enregistré avant ce changement), il retombe sur `dependencies.jobArguments()`, le registre chargé au démarrage. Le script les reçoit par `context.getArguments()`.
- **Déclenchement manuel.** `JobAdminService.trigger` vérifie que le job existe (`NoSuchElementException` sinon), puis appelle `Scheduler.triggerJob(jobKey, data)` avec `triggerType = manual` et `triggeredBy`. Quartz fusionne ces données avec celles du job pour cette seule exécution ; n'importe quel nœud du cluster peut l'exécuter, avec les mêmes règles qu'une exécution planifiée (quota par tenant, `@DisallowConcurrentExecution`, historique, métriques).
- **`ScriptJob.runJob`** gagne une surcharge à 8 paramètres `(..., Map arguments, String triggerType)` ; l'ancienne surcharge à 6 paramètres délègue avec `(null, "cron")`.
- **`JobExecutionEvent`** gagne un dernier composant `triggerType` (les fabriques existantes valent `cron` par défaut) et `withTriggerType(String)`. `ScriptJob` étiquette ses événements, `MisfireExecutionListener` lit le type dans le `JobDataMap` du trigger, et `JobMetricsEmitter` prend le tag `triggerType` dans l'événement au lieu d'une constante. La table d'historique `tss_job_execution` n'a pas changé (aucune migration).

### 16.7 `TenantDirectoryProvisioner` et `JobsHotReloader`

**`TenantDirectoryProvisioner`** (classe utilitaire, uniquement statique) :

- `declaredTenantIds(settings)` retourne les clés de `multitenancy.tenants`.
- `provision(root, tenantIds)` ne fait rien si `root` n'existe pas, lit `template.json` une seule fois, ignore `platform` et les identifiants qui ne sont pas des noms de répertoire sûrs (`[A-Za-z0-9][A-Za-z0-9._-]*`), ne touche jamais un répertoire existant, crée le répertoire et y écrit `forTenant(template, tenantId)` en UTF-8 — ou le laisse vide sans modèle.
- `forTenant` remplace chaque `{{tenantId}}` dans le texte brut du modèle. `readTemplate` valide le modèle **après** substitution par un identifiant d'exemple (il doit être un objet JSON, sinon il n'est jamais copié) et signale par un WARN tout autre marqueur `{{...}}`, laissé tel quel.

**`JobsHotReloader`** : `start(synchronizer)` enregistre un `ConfigWatcher` sur la racine `jobs/` et sur chaque répertoire tenant présent au démarrage (le `WatchService` n'est pas récursif et ne signale que les fichiers `.json`). Chaque événement (re)programme une passe sur un exécuteur mono-thread après 2 s de calme (`DEFAULT_DEBOUNCE_MILLIS`), ce qui regroupe une rafale d'écritures en une seule réconciliation. `reload()` capture et journalise toute erreur : le scheduler continue tel quel. `close()` arrête le watcher et l'exécuteur.

### 16.8 `AdminHttpServer` et `AdminAccessPolicy`

Routes sous `/tss/admin` :

| Méthode et chemin | Opération | Réponses |
| --- | --- | --- |
| `GET /tss/admin/jobs[?tenantId=…]` | `list` | 200 `{"jobs": [...]}` |
| `POST /tss/admin/jobs/trigger`, corps `{"tenantId": "...", "scriptPath": "..."}` (`tenantId` absent = job plateforme) | `trigger` | 202 `{"status": "TRIGGERED", ...}`, 400 sans `scriptPath`, 404 job inconnu |
| `POST /tss/admin/sync` | `sync` | 200 avec le `ReconciliationReport` |

Pour chaque requête, `AdminHttpServer` place l'identifiant de corrélation (en-tête de PayOS ou UUID) dans le MDC, convertit l'échange en `Request` PayOS (en-têtes dans une `TreeMap` insensible à la casse, car `Request.getHeader` est sensible à la casse) et appelle `AdminAccessPolicy.authenticate` :

1. Pas d'en-tête `Authorization: Bearer …` → 401. Ce pré-contrôle est nécessaire car `check()` sans principal déclencherait une redirection de login OIDC.
2. `ISecurityService.check(request, [platformRole, tenantRole])` valide le jeton (JWKS, émetteur, expiration) et les rôles, et écrit les enregistrements d'autorisation de PayOS ; un refus devient 401 ou 403.
3. Le principal donne les rôles et `resolveTenantId(principal)` le tenant (dérivé du realm de l'émetteur). Un administrateur tenant sans tenant → 403.

`Caller` décide ensuite : un administrateur plateforme peut tout faire ; un administrateur tenant peut `list` et `trigger` sur son propre tenant uniquement (un `list` sans filtre est restreint à son tenant) et jamais `sync`. Un tel refus de périmètre donne 403 et l'événement d'audit `TSS_ADMIN_DENIED` (`operation`, `targetTenantId`, `channel`).

`JobAdminService` audite chaque opération avec `AuditLogger` : `TSS_JOB_TRIGGERED` (résultat `SUCCESS`, `FAILURE` ou `NOT_FOUND`) et `TSS_JOBS_SYNCHRONIZED` (`SUCCESS`, `PARTIAL` ou `FAILURE`), type de ressource `tss-job`, ressource `<groupe>/<scriptPath>`, champ `channel` (`cli` ou `http`). Un échec d'écriture d'audit est journalisé en ERROR mais ne transforme pas une action réussie en échec.

### 16.9 Tests

| Classe de test | Ce qu'elle prouve |
| --- | --- |
| `reconciliation/JobReconcilerTest` | Ajout sur un scheduler vide, job inchangé laissé tel quel, cron replanifié, bascule `parallelizable` qui change la classe en gardant le trigger, arguments stockés dans le `JobDataMap`, suppression d'un job non déclaré, tenant incomplet (ajouts seulement), mode `LIVE` qui ignore un nouveau tenant mais pas les jobs plateforme, cron invalide qui n'échoue que pour ce job, job plateforme déjà planifié replanifié sans échec (régression de la `NullPointerException`, §16.3). |
| `bootstrap/StandaloneConfigLoaderTest` (étendu) | `tss-config.json` par défaut lu dans le répertoire de base et non dans le répertoire de travail ; `TSS_CONFIG_FILE` relatif résolu sous le répertoire de base ; repli sur un fichier présent seulement dans le répertoire de travail ; fichier absent résolu sous le répertoire de base (§16.12). |
| `bootstrap/TenantDatabaseRegistryLoaderTest` (étendu) | Un fichier de mapping livré comme ressource dans un JAR de `service-adapters-dir`, déclaré avec un chemin relatif à `payos.json`, est visible du classloader des service adapters après `loadPayOSSettings`. |
| `bootstrap/JobsHotReloaderTest` | Un cron modifié est appliqué par `synchronize()` et par le rechargement à chaud, sans redémarrage ; un fichier illisible ou un `jobs/` absent ne touche pas Quartz ; un nouveau tenant est provisionné à chaud mais planifié au redémarrage. |
| `admin/AdminHttpServerTest` | 401 sans jeton, 403 hors périmètre, 202/404/400 pour `trigger`, `sync` réservé à la plateforme, filtrage de `list` (avec un `ISecurityService` factice). |
| `ManualTriggerEndToEndTest` | Un job déclenché à la main s'exécute immédiatement, avec les arguments stockés dans le `JobDataMap`. |
| `registration/TenantDirectoryProvisionerTest` | Copie du modèle, personnalisation `{{tenantId}}`, répertoire vide sans modèle, répertoires existants intacts, modèle invalide jamais copié, identifiants dangereux refusés, `jobs/` absent non créé. |
| `StandaloneMainTest`, `ScriptJobTest`, `JobConfigLoaderTest` (étendus) | Commandes CLI et codes de sortie ; arguments lus depuis le `JobDataMap` ; `incompleteTenants`. |

### 16.10 Limites connues

- Les jobs d'un nouveau tenant et un changement de `mappingFiles` exigent le redémarrage des nœuds (le `JobsSynchronizer` journalise un avertissement pour les `mappingFiles`).
- Le rechargement à chaud dépend des événements du système de fichiers, que NFS et les mises à jour de ConfigMap Kubernetes ne délivrent pas de façon fiable ; `sync` est alors la voie à suivre.
- Tous les nœuds doivent voir un contenu `jobs/` identique.
- Un tenant retiré de la configuration PayOS garde son répertoire ; au démarrage suivant, ses jobs sont refusés (« tenant non déclaré »).

### 16.11 Classloader des service adapters en mode standalone (2026-11-06)

**Problème constaté.** Sur un bundle réel, le TSS standalone échouait au démarrage avec `MappingNotFoundException: Mapping (RESOURCE) not found : mappings/PayosAuditEvent.hbm.xml`. La configuration plateforme listait deux mappings livrés comme ressources dans des JARs, et non comme fichiers :
- `PayosAuditEvent.hbm.xml` est livré dans le connecteur `payos-database-audit-trail` (répertoire `service-adapters-dir`) ;
- `PayosQueueOutbox.hbm.xml` est livré dans `payos-server-queue`, intégré au jar de `payos-runtime`.

Le runtime les trouve parce que `BootServer` construit le classloader des service adapters et en fait le classloader de contexte. `HibernateUtil` (`database-service`) cherche chaque mapping d'abord comme fichier, puis comme ressource du classpath via ce classloader de contexte. Le TSS standalone ne construisait pas ce classloader : `PayOSConfig.getServiceAdapterClassLoader()` retombait sur le classloader de contexte du thread, sans les JARs de `connectors/`.

**Corrections :**
- **`TenantDatabaseRegistryLoader.initializeServiceAdapters(bootstrapConfig, settings, bootstrapDirectory)`**, appelée par `loadPayOSSettings` avant la boucle des `IConfigLoader`, lit `service-adapters-dir` (dans `payos.json`, sinon dans les réglages fusionnés). Un chemin relatif est résolu par rapport au répertoire de `payos.json`, comme le `--bundle-path` du runtime, et non par rapport au répertoire de travail. Elle délègue ensuite à `ServiceAdapterLoader.initialize` du kernel, qui garde sa priorité propriété système → `PAYOS_SERVICE_ADAPTERS_DIR` → réglage. Le classloader n'est reconstruit que si le répertoire résolu change, car `sync` et le provisionnement des tenants relisent la configuration. Les `IConfigLoader` et `IDatabaseServiceFactory` de ces JARs sont désormais découverts en standalone, ce qui supprime la limite « seuls les fournisseurs inclus dans le jar standalone ».
- **`StandaloneJobRegistration.registerJobs`** installe `PayOSConfig.getServiceAdapterClassLoader()` comme classloader de contexte pendant `createDatabaseService` et `DatabaseServiceInitializer.initializePlatform`, puis restaure le précédent dans un `finally`. Les mappings ne sont lus qu'à la construction des `SessionFactory`, donc le changement n'a pas besoin de durer au-delà.
- **`payos-server-queue`** devient une dépendance `optional` de `payos-job-scheduler`, sans son `payos-kernel` transitif, uniquement pour embarquer `mappings/PayosQueueOutbox.hbm.xml` dans le jar standalone. `optional` évite de modifier l'arbre de dépendances de `payos-runtime`, qui l'intègre déjà, sur le même modèle que `tenant-config-loader-database`.

Le mode embarqué n'est pas concerné : `RuntimeIntegrationHook` s'exécute sur le thread principal de `BootServer`, dont le classloader de contexte est déjà celui des service adapters, et il réutilise les bases déjà ouvertes par l'hôte.

### 16.12 Emplacement de `tss-config.json` (2026-11-09)

**Avant.** `StandaloneConfigLoader.load()` ne recevait pas le répertoire de base du scheduler : `tss-config.json`, ou un `TSS_CONFIG_FILE` relatif, était cherché dans le répertoire de travail du processus, contrairement à `jobs/`, aux scripts et au fichier PayOS, tous résolus par rapport à `--scheduler-base-dir`. Un fichier introuvable était ignoré sans message, et le démarrage échouait ensuite sur `Missing required configuration 'TSS_DB_URL'`.

**Maintenant.**
- `StandaloneMain` résout d'abord le répertoire de base (`resolveSchedulerBaseDir`), puis appelle `StandaloneConfigLoader.load(schedulerBaseDir)`, pour `run` comme pour les commandes `sync`, `list` et `trigger`.
- `resolveConfigFile(configuredPath, schedulerBaseDir)` applique les règles dans l'ordre :
  - un chemin absolu est utilisé tel quel ;
  - sinon, le chemin (ou `tss-config.json`) est cherché sous le répertoire de base ;
  - s'il n'y est pas mais existe par rapport au répertoire de travail, c'est l'ancien emplacement : il est utilisé avec un `WARN` qui invite à le déplacer, pour ne pas casser les déploiements existants ;
  - à défaut, le chemin retenu est celui sous le répertoire de base.
- Quand ce fichier n'existe pas, `load` le journalise en INFO (`No TSS config file at '<chemin>'`). Ce n'est pas une erreur, car toutes les valeurs peuvent venir de l'environnement.
- La surcharge `load(envLookup, propertyLookup)`, utilisée par les tests, garde le répertoire de travail comme base.

Les URL H2 `file:` relatives et les chemins relatifs des fichiers de mapping restent résolus par rapport au répertoire de travail : ce comportement vient du kernel (`HibernateUtil`, JDBC) et n'est pas modifié ici.
- Une clé `default` sous `multitenancy.tenants` serait traitée comme un tenant par le provisionnement.
- En mode embarqué, l'ajout d'un tenant dans PayOS ne déclenche pas à lui seul une passe TSS : il est pris en compte à la prochaine modification de `jobs/`, au prochain `sync` ou au redémarrage.

## 17. Déclencheurs génériques — packages `trigger`/`trigger.types` (2026-11-11 à 2026-11-15)

**Ajouté 2026-11-13**, en quatre phases relisables séparément. Remplace le schéma cron unique de `JobDefinition` et le mécanisme de déclenchement manuel du §16 par une notion générique, `TssTrigger` : un job porte désormais un tableau `triggers`, de six types possibles (`cron`, `interval`, `once`, `manual`, `queue`, `dependency`), chacun tenant dans **une seule classe** (deux pour `dependency`, qui a besoin de SQL). Conception complète, diagrammes de séquence détaillés et justification de chaque décision : `payos-job-scheduler/docs/generic-triggers-implementation-plan-v4-2026-11-10.md`. L'historique complet de la conception, y compris une version antérieure à ~50 classes implémentée puis annulée pour cause d'illisibilité, est dans ce document ; il n'est pas répété ici.

L'ancien objet unique `jobs.json`/`trigger: {...}` n'est plus accepté : une entrée qui l'utilise encore est rejetée, avec un avertissement qui la nomme — les autres entrées du fichier chargent normalement. `JobDefinition.cronExpression` (§8, ci-dessus) et `JobAdminService.JobSummary.cronExpression` (§16.2, ci-dessus) sont donc **superseded** par, respectivement, une liste de `TssTrigger` et un tableau `TriggerSummary` ; ces deux schémas restent affichés plus haut comme un instantané de leur état avant cette section, non mis à jour rétroactivement (même convention que le trou connu du §9).

**Septième type ajouté le 2026-12-16 :** `file-watch`, qui fait passer le nombre de types possibles de six à sept (voir [§17.11](#1711-file-watch--détection-par-scrutation-dun-répertoire-ajouté-2026-12-16)) — une seule nouvelle classe, `FileWatchTrigger`, exactement sur le modèle d'extension décrit au [§17.10](#1710-ajouter-un-nouveau-type-de-déclencheur) (`EventTrigger`, une ligne dans `TriggerTypes.builtIns()`, rien d'autre à modifier dans le reste de TSS).

### 17.1 Vue d'ensemble — nouvelles classes

| Package | Classe | Rôle |
| --- | --- | --- |
| `trigger` | `TssTrigger` (interface) | `id()`, `type()`, `definition()` (JSON complet), `validate(owner, allJobs)` (défaut : rien). Tout le reste de TSS (chargeur, réconciliateur, `list`, runtime) ne manipule que cette interface. |
| `trigger` | `TemporalTrigger` (interface, étend `TssTrigger`) | `schedule()` (`ScheduleBuilder` Quartz), `startAt()`, `expired(now)`. Seul point où un déclencheur parle Quartz. |
| `trigger` | `EventTrigger` (interface, étend `TssTrigger`) | `start(TriggerContext)`, `stop()` (défaut : rien — le contexte referme déjà ce qu'il a ouvert). |
| `trigger` | `TriggerContext` | Instance par déclencheur actif sur un nœud. `jobId()`/`tenantId()`/`scriptPath()`/`triggerId()`/`label()`, `fire(eventId, triggeredBy, data, dedupKey)` → `FireResult` (`FIRED`/`DUPLICATE`/`FAILED`), `subscribe(destination, handler)` (ajouté phase 4), `onJobCompleted(listener)`, `database()`, `close()` (package-privé, appelé par le runtime). |
| `trigger` | `TriggerTypes` | Registre type → `parse(id, map)`. `builtIns()`, `register(type, parser)`, `parseAll(definitions)` (ids par défaut, doublons refusés, `manual` implicite ajouté), `toJson`/`fromJson` (stockage/relecture dans le `JobDataMap`, clé `triggers`). |
| `trigger` | `EventTriggerRuntime` | Un par nœud. `refresh()` (démarrage, fin de réconciliation locale, minuteur `eventTriggerRefreshSeconds`) aligne les `EventTrigger` démarrés en mémoire sur ce qui est déclaré ; `onEvent(JobExecutionEvent)` relaie les fins de job aux écouteurs `onJobCompleted` ; `manual(tenantId, scriptPath)` relit le `JobDetail` et rend le `ManualTrigger` du job, sans jamais appeler `refresh()` (c'est ce qui remplace le mode `MANUAL_ONLY` initialement prévu — la CLI ne démarre donc jamais de déclencheur) ; `close()`. |
| `trigger.types` | `CronTrigger`, `IntervalTrigger`, `OnceTrigger` (records) | Inchangés en substance par rapport au cron unique du §8 — simplement un `TemporalTrigger` par entrée du tableau au lieu d'un champ `cronExpression` unique. |
| `trigger.types` | `ManualTrigger` | `request(user, arguments)` → `FireResult`, lève `Refused` (énum interne `Reason` : `DISABLED`/`ARGUMENTS_NOT_ALLOWED`) si désactivé ou si des arguments sont passés sans `allowArguments`. |
| `trigger.types` | `QueueTrigger` (record) | `destination`, `attributeFilter`, `maxPayloadBytes` (défaut 64 Ko). `start` s'abonne via `context.subscribe` ; le handler vérifie le tenant (`sameTenant` — un job de tenant n'accepte qu'un message dont les métadonnées portent `tenantId` égal au sien ; un job plateforme accepte tout), le filtre d'attributs puis la taille, avant d'appeler `context.fire`. |
| `trigger.types` | `QueueClientConnector` | Non prévue à la conception initiale. Connecte le `IQueueClient` propre à TSS — jamais celui de l'application hôte, jamais via `ma.s2m.payos.queue.QueueClients` du kernel (dépend de `PayOSConfig`). `connect(type, host, port[, adaptersDir])` (standalone), `connectFromEnvironment()` (embarqué, env/propriété système seulement). `adaptersDir` (`TSS_QUEUE_ADAPTERS_DIR`) construit un `URLClassLoader` sur un répertoire de JARs connecteurs supplémentaires, en plus du classpath — même service que `service-adapters-dir` côté kernel, réimplanté indépendamment pour ne jamais dépendre de `PayOSConfig` ; ce `URLClassLoader`, quand il en construit un, est explicitement refermé juste après avoir instancié la fabrique (les classes déjà chargées restent utilisables après `close()` — nécessaire sous Windows, où un `URLClassLoader` non fermé garde le fichier JAR verrouillé). |
| `trigger.types` | `DependencyTrigger` (record) | `upstream`, `on` (`SUCCESS`/`COMPLETED`), `maxAge`. `start` enregistre un `onJobCompleted` qui filtre les amonts et l'issue, passe par `DependencyJoinTable.record(...)` (verrou pris), vérifie `isComplete`, et n'appelle `context.fire` qu'**après** la fermeture du bloc `try` qui tient le verrou — jamais pendant. `validate(owner, allJobs)` vérifie l'existence de chaque amont et l'absence de cycle. |
| `trigger.types` | `DependencyJoinTable` | Le SQL de l'état des dépendances. `record(upstreamKey, event)` : crée la ligne de verrou si absente (violation de clé ignorée), `SELECT ... FOR UPDATE`, écrit la case de l'amont, relit la feuille, rend un `Join` (`AutoCloseable` imbriqué : `isComplete`, `completions`, `clear`, `close()` qui valide et relâche le verrou). |
| `trigger.types` | `FileWatchTrigger` (ajoutée 2026-12-16) | `directory`, `pattern` (glob, optionnel), `pollInterval` (défaut `PT5S`), `minStablePeriod` (défaut `PT2S`). `start` planifie un `ScheduledExecutorService` (un thread démon par déclencheur actif) qui scrute `directory` à `pollInterval` ; pour chaque fichier régulier dont le nom correspond à `pattern` (ou tous, si absent), un état `Observation(size, modifiedAt, observedAt)` par nom de fichier suit sa stabilité — tant que `size`/`modifiedAt` changent d'un poll à l'autre, le fichier reste « candidat » ; une fois stable pendant `minStablePeriod`, `context.fire(fingerprint, "file:"+directory, Map.of("payload", {path, fileName, sizeBytes, lastModified}), dedupKey)` est appelé, où `fingerprint = size+"@"+modifiedAt` et `dedupKey` est un hachage SHA-256 de `id + fileName + fingerprint` (longueur bornée, quel que soit le nom/l'alphabet du fichier). Un fichier déjà vu avec le même `fingerprint` ne redéclenche pas tant qu'il n'est ni modifié ni retiré du répertoire ; les deux tables (`candidates`, `firedFingerprints`) sont élaguées (`retainAll`) à chaque poll pour oublier un fichier disparu. Voir [§17.11](#1711-file-watch--détection-par-scrutation-dun-répertoire-ajouté-2026-12-16) pour pourquoi aucun de ces deux états n'est persisté entre deux redémarrages. |
| `execution` | `TriggerBinding` | `$Trigger` dans le script. `getType()`/`getId()`/`getEventId()`/`getTriggeredBy()`/`getPayload()`/`getAttributes()`/`getUpstream()`. Pour une exécution cron, seuls type et id sont renseignés. Pour `file-watch`, `getPayload()` rend `{path, fileName, sizeBytes, lastModified}`. |

Classes existantes modifiées : `IJobConfigSpec` (bloc `Queue`, clé `Scheduler.EVENT_TRIGGER_REFRESH_SECONDS`, `JobsFile.Entry.LEGACY_TRIGGER`), `JobDefinition`, `JobConfigLoader`, `JobReconciler`, `JobsSynchronizer`, `SchedulerBootstrap`, `JobAdminService` (`list`, `TriggerSummary`), `AdminHttpServer`, `StandaloneMain`, `RuntimeIntegrationHook`, `ScriptJob`. Fichier SQL ajouté : `db/migration/tss_dependency.sql`. Hors de ce module : `queue-service-nats/NatsQueueClient.subscribe` gagne un `deliverGroup` (voir §17.4). **2026-12-16 :** `FileWatchTrigger` ajoutée en suivant exactement ce même point d'extension — une seule ligne modifiée ailleurs, `TriggerTypes.builtIns()` (`types.register(FileWatchTrigger.TYPE, FileWatchTrigger::parse)`), aucune autre classe de la liste ci-dessus n'a bougé.

### 17.2 Diagramme de classes

```mermaid
classDiagram
    direction TB

    namespace trigger {
        class TssTrigger {
            <<interface>>
            +id() String
            +type() String
            +definition() Map
            +validate(owner, allJobs)
        }
        class TemporalTrigger {
            <<interface>>
            +schedule() ScheduleBuilder
            +startAt() Instant
        }
        class EventTrigger {
            <<interface>>
            +start(TriggerContext context)
            +stop()
        }
        class TriggerContext {
            <<job-scheduler>>
            +fire(eventId, triggeredBy, data, dedupKey) FireResult
            +subscribe(destination, handler)
            +onJobCompleted(listener)
            +database() ConnectionSource
            ~close()
        }
        class TriggerTypes {
            <<job-scheduler>>
            +builtIns()$ TriggerTypes
            +register(type, parser)
            +parseAll(definitions) List
            +toJson(triggers)$ String
            +fromJson(json)$ List
        }
        class EventTriggerRuntime {
            <<job-scheduler>>
            +refresh()
            +onEvent(JobExecutionEvent event)
            +manual(tenantId, scriptPath) Optional~ManualTrigger~
            +close()
        }
    }
    TssTrigger <|-- TemporalTrigger
    TssTrigger <|-- EventTrigger
    EventTrigger ..> TriggerContext : reçoit au start
    EventTriggerRuntime --> TriggerTypes : lit les définitions
    EventTriggerRuntime --> EventTrigger : start / stop
    EventTriggerRuntime --> TriggerContext : un par déclencheur actif

    namespace trigger.types {
        class CronTrigger
        class IntervalTrigger
        class OnceTrigger
        class ManualTrigger {
            <<job-scheduler>>
            +request(user, arguments) FireResult
        }
        class QueueTrigger {
            <<job-scheduler>>
        }
        class QueueClientConnector {
            <<job-scheduler>>
            +connect(type, host, port, adaptersDir)$ IQueueClient
            +connectFromEnvironment()$ IQueueClient
        }
        class DependencyTrigger {
            <<job-scheduler>>
        }
        class DependencyJoinTable {
            <<job-scheduler>>
            +record(upstreamKey, event) Join
        }
        class FileWatchTrigger {
            <<job-scheduler>>
            +start(TriggerContext context)
            +stop()
        }
    }
    TemporalTrigger <|.. CronTrigger
    TemporalTrigger <|.. IntervalTrigger
    TemporalTrigger <|.. OnceTrigger
    EventTrigger <|.. ManualTrigger
    EventTrigger <|.. QueueTrigger
    EventTrigger <|.. DependencyTrigger
    EventTrigger <|.. FileWatchTrigger
    QueueClientConnector ..> QueueTrigger : lui fournit le IQueueClient
    DependencyTrigger --> DependencyJoinTable : utilise
    FileWatchTrigger ..> TriggerContext : fire(eventId, triggeredBy, data, dedupKey)

    namespace execution {
        class TriggerBinding {
            <<job-scheduler>>
            +getType() String
            +getId() String
            +getPayload() Object
            +getAttributes() Map
            +getUpstream() List
        }
    }

    class IQueueClient {
        <<foundation>>
    }
    class IQueueClientFactory {
        <<foundation>>
    }
    QueueClientConnector ..> IQueueClientFactory : ServiceLoader
    QueueTrigger ..> IQueueClient : context.subscribe
```

### 17.3 Deux familles, un seul point d'entrée vers Quartz

Un déclencheur **temporel** (`cron`/`interval`/`once`) ne fait que donner son calendrier une fois, à la réconciliation (`JobReconciler`, §16.3) : Quartz gère ensuite le cluster, la persistance et les ratés, sans aucune différence avec le mécanisme du §8/§16. Un déclencheur **événementiel** (`manual`/`queue`/`dependency`) est démarré et arrêté **en mémoire, indépendamment sur chaque nœud**, par `EventTriggerRuntime.refresh()` — au démarrage, après chaque réconciliation locale, et toutes les `eventTriggerRefreshSeconds` (défaut 30 s). Il décide lui-même, dans son propre `start(context)`, quand demander l'exécution via `context.fire(...)`, qui dépose dans Quartz un trigger ponctuel et persistant — jamais le déclencheur lui-même qui exécute le script. Un changement déclaré sur un nœud (hot reload, `sync`) atteint donc les autres nœuds au prochain de leurs rafraîchissements, pas instantanément.

### 17.4 `queue` — connexion propre à TSS, et limite du groupe de consommateurs

TSS ouvre sa propre connexion au broker (`QueueClientConnector`), jamais celle de l'application hôte. La découverte de fabrique passe par `ServiceLoader<IQueueClientFactory>`, directement — jamais via l'utilitaire `QueueClients` du kernel, qui dépend de `PayOSConfig`. Un consommateur JetStream durable sans groupe de livraison (`NatsQueueClient.subscribe`, avant correction) refusait l'abonnement d'un deuxième nœud à la même destination ; l'ajout d'un `deliverGroup(durableName)` (même nom que le consommateur durable) dans `queue-service-nats` fait que plusieurs nœuds se répartissent la charge au lieu d'échouer. Contrepartie assumée, pas corrigée : la souscription dépend uniquement de `destination`, jamais du job — deux déclencheurs `queue` de **jobs différents** sur la **même destination** se partagent donc eux aussi la charge (chaque message n'arrive qu'à l'un des deux), au lieu que chacun reçoive tous les messages. Une destination par job (ou par petit groupe de jobs censés se la partager) est la règle à suivre.

**Nommage de `destination` — confirmé contre un vrai broker, 2026-11-15.** `NatsQueueClient` n'accepte que lettres, chiffres, `_` et `-` : `destination` sert directement de nom de stream JetStream, qui ne peut pas contenir de `.` — un nom à la mode NATS (`payments.settled`, hiérarchie par points, idiomatique pour ce broker) fait échouer le démarrage du déclencheur (`destination '...' is invalid: only letters, digits, '_' and '-' are allowed`), journalisé et retenté comme tout autre échec de démarrage, jamais fatal. Règle à suivre avec ce connecteur : `payments-settled`, pas `payments.settled`.

### 17.5 `dependency` — le verrou cluster, pas-à-pas

`DependencyJoinTable.record(upstreamKey, event)` : `ensureJoinRow()` (crée la ligne de verrou si absente, violation de clé primaire ignorée) puis `SELECT ... FOR UPDATE` sur cette ligne — c'est ce `SELECT` qui est le verrou réel ; la tentative d'`INSERT` ne sert qu'à amorcer une ligne stable à verrouiller, une seule fois. Pendant que le verrou est tenu : écriture de la case de l'amont (`writeCell`), relecture de toute la feuille (`readCells`), construction d'un `Join` (`AutoCloseable`). `isComplete`/`completions`/`clear` s'exécutent toujours verrou tenu ; `Join.close()` (fin du bloc `try (...)`) valide la transaction et relâche le verrou — et c'est seulement **après**, en dehors du bloc `try`, que `DependencyTrigger` appelle `context.fire(...)`. Lancer le job verrou tenu aurait gardé une connexion bloquée pendant que Quartz en demande une deuxième au même pool ; plusieurs fins simultanées auraient pu épuiser le pool. Deux nœuds dont les fins d'amont arrivent au même instant (A sur le nœud 1, B sur le nœud 2) passent donc l'un après l'autre par ce verrou : un seul des deux voit la feuille complète et déclenche C.

### 17.6 `$Trigger` dans les scripts

`ScriptJob` construit un `TriggerBinding` à partir du `JobDataMap` de l'exécution (`triggerType`, `triggerId`, `eventId`, `triggeredBy`, `data` en JSON) et le publie sous `$Trigger`. Pour une exécution cron, seuls `getType()`/`getId()` sont renseignés ; pour `dependency`, `getUpstream()` rend une entrée par amont déclaré (`job`, `fireInstanceId`, `outcome`, `completedAt`, `completions`), copiée sous verrou avant que la feuille soit vidée. Pour `file-watch`, `getPayload()` rend `{path, fileName, sizeBytes, lastModified}` — `TriggerBinding` ne lit que les trois clés fixes `payload`/`attributes`/`upstream` du `data` stocké : un bug réel, trouvé et corrigé avant la fin de l'implémentation (voir [§17.11](#1711-file-watch--détection-par-scrutation-dun-répertoire-ajouté-2026-12-16)), venait d'avoir d'abord écrit les champs du fichier directement à la racine de `data` au lieu de les nicher sous `"payload"` — invisibles pour le script en l'état, bien que la journalisation serveur les montrait correctement.

### 17.7 Tests

| Classe de test | Ce qu'elle prouve |
| --- | --- |
| `trigger/TriggerTypesTest`, `trigger/EventTriggerRuntimeTest` | Parsing des six types, ids par défaut et doublons refusés, `manual` implicite, `toJson`/`fromJson`, démarrage/arrêt différentiel au `refresh()` (ajout, retrait, modification d'un déclencheur). |
| `ManualTriggerEndToEndTest` | Déclenchement accepté, désactivé, arguments interdits, job inconnu, en CLI comme en HTTP. |
| `trigger/types/DependencyTriggerTest`, `DependencyTriggerEndToEndTest` | Scénario A/B/C (§17.5), `maxAge`, `on`, validation (amont inconnu, cycle), deux fins simultanées (30 passes de concurrence, H2 seulement). |
| `trigger/types/QueueTriggerTest` | `attributeFilter`, tenant/plateforme, taille maximale, redélivrance acquittée sans relancer (`DUPLICATE`), échec de démarrage sans client connecté non fatal, parsing. |
| `trigger/types/QueueClientConnectorTest` | Recherche de fabrique insensible à la casse, type inconnu nommant les types connus, résolution d'environnement (priorité, port par défaut), repli sur le classpath sans `adaptersDir`, connecteur trouvé uniquement via `adaptersDir` (jamais sur le classpath seul, instance enveloppée, jamais le type concret) — voir §17.9 pour pourquoi la fermeture du classloader attend `disconnect()`. |
| `queue-service-nats` (suite propre au module) | `deliverGroup` : deux abonnements à la même destination se répartissent la charge au lieu que le second échoue (serveur NATS embarqué réel). |
| `trigger/types/FileWatchTriggerTest` (ajoutée 2026-12-16) | Un fichier stable déclenche une fois, avec le bon `payload` ; un fichier encore en cours d'écriture (taille qui change entre deux écritures) ne déclenche pas tant qu'il n'est pas stable ; un fichier inchangé ne redéclenche pas aux polls suivants ; seuls les fichiers correspondant à `pattern` déclenchent ; `parse` rejette les options invalides et `definition()`/`fromJson` font un aller-retour identique. |

Suite complète de `payos-job-scheduler` : 316 tests, 0 échec, au moment de l'implémentation des quatre phases ; 338 tests, 0 échec, après l'ajout de `file-watch` (2026-12-16).

### 17.8 Limites connues

- **Une destination, un groupe de consommateurs partagé, pour tout le cluster.** Deux jobs différents sur la même destination se partagent la charge (§17.4) plutôt que de recevoir chacun tous les messages.
- **Pas de source partagée entre deux déclencheurs `queue`.** Volontairement non traité : rare, et le groupe de consommateurs garde la livraison unique par abonnement (voir le document de conception, §9).
- **Lignes orphelines de dépendance.** Un job aval ou un déclencheur supprimé laisse ses lignes `tss_dependency_join`/`tss_dependency_state` en base, sans effet mais jamais nettoyées.
- **Tour perdu si `fire` échoue juste après le commit** (`dependency`) : la feuille est déjà vidée, l'occurrence est journalisée en erreur et non recomptée.
- **Verrouillage testé sous charge concurrente sur H2 uniquement** ; le comportement de `SELECT ... FOR UPDATE` est standard sur PostgreSQL et Oracle, non encore vérifié par un test de concurrence sur ces moteurs.
- **`file-watch` ne garde aucun état entre deux redémarrages d'un nœud.** Un fichier déjà traité (déjà fait `fire`) avant un arrêt se re-présente comme neuf au redémarrage s'il est toujours dans le répertoire surveillé — voir [§17.11](#1711-file-watch--détection-par-scrutation-dun-répertoire-ajouté-2026-12-16) pour pourquoi c'est un choix assumé, pas un oubli, et ce qu'il impose au script du job.

### 17.9 Deux corrections trouvées par un test réel, pas par la suite automatisée (2026-11-15)

**Ajouté 2026-11-15**, après une mise en service pour de vrai de `queue` (bundle `client2`, broker NATS réel, `TSS_QUEUE_ADAPTERS_DIR`) — ni l'une ni l'autre n'était couverte par la suite de tests (mocks/fakes), qui ne pouvait donc pas les voir.

**Le `URLClassLoader` d'`adaptersDir` était fermé trop tôt.** `QueueClientConnector.connect` le refermait juste après `factory.create()`/`client.connect(...)`, en supposant que toutes les classes dont le connecteur aurait jamais besoin étaient déjà chargées à cet instant. Faux pour `jnats` : `NatsJetStreamManagement` n'est chargée qu'au premier appel JetStream réel (le premier `subscribe` d'un déclencheur `queue`), bien après `connect()` — donc après la fermeture, d'où un `NoClassDefFoundError` au moment précis où `queue` essayait enfin de s'abonner. Corrigé en reportant la fermeture à `disconnect()` : `connect(...)` enveloppe désormais le client réel dans une petite classe interne, `AdaptersDirQueueClient` (`IQueueClient`, délègue tout, sauf `disconnect()` qui ferme aussi le classloader après avoir délégué) — le classloader vit donc aussi longtemps que la connexion elle-même, jamais moins. `SchedulerBootstrap.shutdown()` (seul appelant de `disconnect()`) n'a rien eu à changer.

**La connexion initiale au broker (mode standalone) tuait tout le nœud, pas seulement le déclencheur `queue`.** `StandaloneMain.runScheduler` appelait `connectQueueClient(...)` sans filet : une erreur de connexion (broker injoignable) remontait jusqu'à `main`, arrêtant le processus avant même l'enregistrement du premier job — `cron`/`interval`/`once`/`manual`/`dependency` inclus, aucun n'ayant de rapport avec `queue`. `RuntimeIntegrationHook.start` (mode embarqué) avait déjà la bonne règle (« sous-système secondaire » : échec journalisé, jamais propagé) — `StandaloneMain` ne l'appliquait pas. Corrigé pour appliquer la même règle dans les deux modes.

Les deux corrections ont été vérifiées directement (démarrage réel contre un broker NATS, avec et sans connexion disponible), pas seulement par la suite automatisée, qui reste verte (316 tests) après les deux — `QueueClientConnectorTest` a dû être ajusté pour appeler `disconnect()` avant que son répertoire temporaire ne soit nettoyé (sinon Windows refuse de supprimer le JAR encore ouvert).

### 17.10 Ajouter un nouveau type de déclencheur

**Ajouté 2026-11-15.** Fil rouge : un déclencheur `webhook`, qui lance le job à chaque appel HTTP authentifié sur une route donnée — le même exemple que §8 du document de conception, détaillé ici avec les vraies signatures.

**1. Choisir la famille.** `TemporalTrigger` quand Quartz connaît la date/l'intervalle à l'avance (`cron`/`interval`/`once`), `EventTrigger` quand le déclencheur écoute lui-même quelque chose et décide seul quand faire tourner le job (`manual`/`queue`/`dependency`, et `webhook` ici — personne ne sait *a priori* quand un appel HTTP arrivera).

**2. Écrire la classe.** Un `record` si l'état est immuable (comme `CronTrigger`/`QueueTrigger`/`DependencyTrigger`), une classe sinon (comme `ManualTrigger`, qui garde un `TriggerContext` en champ mutable) — implémentant `EventTrigger` ou `TemporalTrigger`, jamais `TssTrigger` directement :

```java
public record WebhookTrigger(String id, String path) implements EventTrigger {
    public static final String TYPE = "webhook";
    public static final String PATH = "path";

    public static WebhookTrigger parse(String id, Map<String, Object> definition) {
        return new WebhookTrigger(id, TriggerTypes.requiredString(definition, PATH, TYPE, id));
    }

    @Override public String type() { return TYPE; }

    @Override public Map<String, Object> definition() {
        return TriggerTypes.definition(id, TYPE, PATH, path);
    }

    @Override public void start(TriggerContext context) throws Exception {
        context.registerRoute(path, body ->
            context.fire(UUID.randomUUID().toString(), "webhook:" + path, Map.of("payload", body), null)
                != TriggerContext.FireResult.FAILED);
    }
}
```

- **`parse(id, definition)`** : chaque option passe par un lecteur de `TriggerTypes` — `requiredString`/`optionalString`, `requiredDuration`/`optionalDuration`, `requiredInstant`, `optionalInt`, `optionalBoolean`, `optionalStringMap` — jamais une lecture JSON à la main, pour que toute erreur soit rapportée de la même façon par tous les types : `TriggerTypes.invalid(type, id, message)` produit `"trigger 'nightly' (cron): 'expression' is required"`.
- **`definition()`** : l'inverse exact de `parse`, construit avec `TriggerTypes.definition(id, type, clé, valeur, ...)` (variadique, paires clé/valeur) — c'est ce qui est stocké sur le job dans Quartz (`JobData.DATA_TRIGGERS`), affiché par `list`, et comparé par `JobReconciler` pour détecter qu'un déclencheur a changé.
- **`start(context)`** (événementiel seulement) : s'abonne via une primitive déjà sur `TriggerContext` — `fire`, `subscribe`, `onJobCompleted` — ou une nouvelle si aucune ne convient (point 4). Une exception laisse le déclencheur inactif ; `EventTriggerRuntime` la journalise et retente au prochain `refresh()`, jamais fatal pour le nœud.
- **`schedule()`** (temporel seulement, pas `start`) : renvoie un `ScheduleBuilder` Quartz — voir `CronTrigger`/`IntervalTrigger`/`OnceTrigger` pour les trois façons de le construire.
- **`validate(owner, allJobs)`** : seulement si le déclencheur a besoin de connaître les *autres* jobs déclarés, comme `DependencyTrigger` (chaque amont doit exister, pas de cycle) — ne rien surcharger sinon, le défaut (`TssTrigger`) ne fait rien.

**3. Une ligne dans `TriggerTypes.builtIns()`** : `types.register(WebhookTrigger.TYPE, WebhookTrigger::parse);`. Rien d'autre ne change dans `JobConfigLoader`, `JobReconciler`, `EventTriggerRuntime`, `JobAdminService`/`list` ou `ScriptJob` — tous ne travaillent que sur `TssTrigger`/`TemporalTrigger`/`EventTrigger`, jamais sur un type concret (c'est tout l'intérêt de la conception v4 par rapport à la v3, voir §9 du document de conception).

**4. Nouvelle primitive sur `TriggerContext`, seulement si vraiment nécessaire.** `fire`/`onJobCompleted`/`database` existent depuis la phase 2 ; `subscribe` n'a été ajouté qu'en phase 4, uniquement parce que `queue` en avait besoin et qu'aucune primitive existante ne convenait — jamais ajoutée par anticipation. `webhook` aurait de la même façon besoin d'une méthode comme `registerRoute(path, handler)`, à n'ajouter qu'à ce moment précis : chaque primitive doit avoir un appelant réel avant d'exister.

Exactement sur le modèle de `subscribe` (§4.3, classe `TriggerContext`), qui délègue à `runtime.queueClient()` :

```java
public synchronized void registerRoute(String path, Function<String, Boolean> handler) throws Exception {
    WebhookHttpServer server = runtime.webhookServer();
    if (server == null) {
        throw new IllegalStateException("no webhook HTTP server started: a webhook trigger needs TSS_WEBHOOK_HTTP_PORT configured");
    }
    RouteHandle handle = server.addRoute(path, body -> {
        boolean accepted;
        try {
            accepted = Boolean.TRUE.equals(handler.apply(body));
        } catch (RuntimeException e) {
            LOG.error("Trigger '{}' of job '{}' failed to handle a call on '{}': {}", triggerId, label(), path, e.getMessage(), e);
            accepted = false;
        }
        return accepted ? 202 : 500; // the HTTP status returned to the caller
    });
    routes.add(handle);
}
```

`WebhookHttpServer` lui-même est un nouveau listener HTTP propre à TSS (même logique que `IQueueClient` pour `queue` : jamais le serveur HTTP de l'hôte, jamais `AdminHttpServer`), démarré une fois par nœud sur un port dédié (`TSS_WEBHOOK_HTTP_PORT`, même famille de clé que `TSS_QUEUE_*`), et injecté dans `EventTriggerRuntime` à la construction, comme `queueClient` l'est déjà. `TriggerContext.close()` doit refermer les routes ouvertes par ce déclencheur — sur le modèle de `subscribe`, dont chaque `SubscriptionHandle` est annulée dans `close()` — mais jamais arrêter `WebhookHttpServer` lui-même, qui est partagé par tous les déclencheurs `webhook` du nœud.

**Qui appelle quoi, et quand — la question qui se pose vraiment pour ce genre de primitive :**

1. **À l'enregistrement, pas au déclenchement.** `WebhookTrigger.start(context)` tourne une fois par nœud, dans `EventTriggerRuntime.refresh()` (démarrage, ou après qu'un `queue`/`manual`/`dependency`/`webhook` déclaré a changé — voir §17.3). Il appelle `context.registerRoute(path, ...)`, qui installe la route dans le `WebhookHttpServer` **de ce nœud**. À cet instant, rien ne se déclenche : la route devient seulement joignable. Comme tout déclencheur événementiel, **chaque nœud du cluster qui porte ce job enregistre indépendamment la même route**, sur son propre port.
2. **Le déclenchement a lieu plus tard, à chaque appel HTTP réel, sur le nœud qui le reçoit.** Quand un appelant externe envoie effectivement une requête sur `http://<ce nœud>:<port>/<path>`, c'est le thread de traitement HTTP de `WebhookHttpServer` (son propre pool, jamais un thread Quartz) qui invoque le gestionnaire enregistré — ici, la lambda écrite dans `start` (`body -> context.fire(...)`). **C'est à ce moment précis, et seulement à ce moment, que `context.fire(...)` est appelé** — une fois par appel HTTP réel, jamais à l'enregistrement.
3. **`fire(...)` ne lance pas le script — il dépose juste un déclencheur Quartz ponctuel et persistant**, exactement comme pour `manual`/`queue`/`dependency` (§17.3). Le thread HTTP rend sa réponse (202/500 selon `FireResult`) immédiatement après, sans attendre l'exécution du job.
4. **L'exécution du script se fait ailleurs, de façon asynchrone — pas forcément sur le nœud qui a reçu l'appel HTTP.** Le `JDBCJobStore` clusterisé de Quartz attribue ce déclencheur ponctuel au premier nœud qui l'acquiert (verrouillage de ligne standard), qui peut être un autre nœud que celui qui a reçu la requête HTTP d'origine.

**Une vraie différence avec `queue`, à ne pas manquer.** Le groupe de livraison JetStream (`deliverGroup`, §17.4) garantit qu'un message n'arrive qu'à un seul nœud abonné. HTTP n'a aucune arbitration équivalente : si l'émetteur du webhook retente le même appel sur un autre nœud (cas fréquent — la plupart des fournisseurs de webhooks retentent après un timeout), **les deux nœuds appelleront chacun `fire(...)` pour le même événement logique**. C'est exactement ce que le paramètre `dedupKey` de `fire` sert à résoudre : si le webhook porte son propre identifiant de livraison (beaucoup en fournissent un, en en-tête), `start` doit le passer comme `dedupKey` au lieu de `null` — les deux appels entrent alors en collision sur la même clé de déclencheur Quartz, et le second est reconnu comme `FireResult.DUPLICATE` plutôt que de lancer le job une seconde fois.

**5. Tests.** Un test de parsing (options valides/invalides, `id` par défaut, round-trip `definition()`/`fromJson`) et un test de bout en bout du `start`/`fire` — avec un faux de ce que le déclencheur écoute si cela demande une vraie infrastructure externe (voir `FakeQueueClient`/`FakeQueueClientFactory`, §17.7, enregistrés pour les tests uniquement via `META-INF/services`). **Si le type ouvre sa propre connexion externe** (comme `queue`), prévoir en plus un test d'intégration réel contre la vraie dépendance avant de considérer le travail fini — une suite entièrement mockée n'aurait pas pu détecter les deux bugs du §17.9, trouvés uniquement par un démarrage réel contre un vrai broker.

**6. Documentation, trois endroits, pas un seul.** La table et la section détaillée du [guide développeur](../developer/task-scheduler-guide-v26-2026-12-16.md#trigger-types) (options, exemple, ce que `$Trigger` porte pour ce type) ; la section correspondante de la [référence de configuration](../configuration/task-scheduling-system-v15-2026-12-16.md#trigger-types--every-option-every-example) si le type a sa propre configuration (comme `queue` avec `TSS_QUEUE_*`) ; et ce document (§17.1 pour la table des classes, §17.2 pour le diagramme).

### 17.11 `file-watch` — détection par scrutation d'un répertoire (ajouté 2026-12-16)

**Ajouté 2026-12-16**, en suivant exactement la recette du §17.10 — `FileWatchTrigger` est un `EventTrigger` de plus, pas une nouvelle famille : une seule classe, une ligne dans `TriggerTypes.builtIns()`, rien d'autre modifié dans `JobConfigLoader`/`JobReconciler`/`EventTriggerRuntime`/`JobAdminService`/`ScriptJob`.

**Pourquoi scruter plutôt que `java.nio.file.WatchService`.** `WatchService` ne porte aucune garantie de livraison sur un montage réseau (SMB/NFS), exactement le genre de répertoire qu'un `file-watch` réel surveille le plus souvent (dépôt par un système tiers) — et de toute façon, une vérification de stabilité taille/date est nécessaire quel que soit le mécanisme de détection choisi (un évènement de création arrive alors que le fichier est encore en cours d'écriture ou de copie). Une fois cette vérification obligatoire, la scrutation périodique devient le choix le plus simple qui marche partout, pas un pis-aller.

**La machine à état par fichier, précisément.** Deux structures en mémoire, par déclencheur actif : `candidates` (nom de fichier → `Observation(size, modifiedAt, observedAt)`) et `firedFingerprints` (nom de fichier → `fingerprint` déjà déclenché). À chaque poll, pour chaque fichier régulier dont le nom correspond au `pattern` (ou tous, si absent) :
1. Si son `fingerprint` (`size+"@"+modifiedAt`) est déjà dans `firedFingerprints` pour ce nom, ignoré — déjà traité, rien n'a changé depuis.
2. Sinon, si `size`/`modifiedAt` diffèrent de la dernière observation enregistrée (ou qu'il n'y en a pas encore), le fichier devient/reste « candidat » : `candidates` est mis à jour avec l'observation courante et `observedAt = maintenant`, puis le poll s'arrête là pour ce fichier.
3. Sinon (`size`/`modifiedAt` inchangés depuis l'observation précédente), le fichier est stable depuis `maintenant - observedAt` : si cette durée est `< minStablePeriod`, rien ne se passe encore ; si elle est `>= minStablePeriod`, `context.fire(...)` est appelé, et en cas de succès (`FireResult != FAILED`) le fichier passe dans `firedFingerprints` et sort de `candidates`.

Après chaque poll, les fichiers qui ne sont plus présents dans le répertoire (renommés, déplacés, supprimés) sont retirés des deux tables (`retainAll(seen)`) — un fichier qui réapparaît plus tard sous le même nom est donc revu comme neuf.

**Le `dedupKey` passé à `fire(...)` est déterministe, pas aléatoire.** `FILE_KEY_PREFIX + id + "#" + sha256Hex(fileName + "|" + fingerprint)` — un hachage SHA-256 plutôt qu'une concaténation brute du nom de fichier, pour borner la longueur du nom du trigger Quartz qui en résulte quels que soient la longueur ou l'alphabet du nom de fichier réel (Quartz nomme ses triggers avec cette chaîne). C'est ce `dedupKey` déterministe, et lui seul, qui porte la sécurité cluster de ce type de déclencheur : deux nœuds qui scrutent le même répertoire réseau partagé et détectent chacun la stabilité du même fichier au même instant appellent tous les deux `context.fire(...)` avec le **même** `dedupKey` — Quartz n'en retient qu'un (`FireResult.FIRED`), l'autre reçoit `FireResult.DUPLICATE` sans jamais lancer le job une seconde fois. Exactement le même mécanisme que `queue`/`dependency`/`webhook` (§17.3), pas un nouveau.

**Aucun état persisté entre deux redémarrages — un choix assumé, documenté dans le code lui-même.** Contrairement à `dependency`, qui tient son état dans `tss_dependency_join`/`tss_dependency_state` (une vraie base, survit à un redémarrage), `candidates` et `firedFingerprints` ne vivent qu'en mémoire du processus. Un redémarrage de nœud les vide entièrement : un fichier déjà traité avant l'arrêt, toujours présent dans le répertoire surveillé, est donc revu comme neuf et redéclenché au redémarrage — ce n'est pas un bug, c'est la contrepartie délibérée d'avoir évité une table de base de données dédiée rien que pour cet usage (voir la discussion de conception qui a mené à ce choix : question posée explicitement à l'équipe, mémoire locale préférée à une table partagée). **La conséquence concrète pour qui écrit le script du job : il doit lui-même déplacer, renommer ou supprimer le fichier une fois le traitement terminé** — c'est cette action, pas TSS, qui empêche un redéclenchement au prochain redémarrage ou au prochain poll d'un fichier déjà traité avec succès. Un script qui laisse le fichier en place par erreur voit ses fichiers déjà traités se représenter à chaque redémarrage, sans aucun signal d'erreur au moment du redémarrage lui-même (le comportement est silencieux, cohérent avec le reste de TSS : un déclencheur événementiel ne journalise jamais qu'« il a démarré »).

**Un bug réel trouvé avant la fin de l'implémentation, pas après.** La première version de `handle()` plaçait les informations du fichier (`path`/`fileName`/`sizeBytes`/`lastModified`) directement à la racine du `data` passé à `context.fire(...)`. La lecture de `TriggerBinding` (§17.1, classe `execution/TriggerBinding`) a montré qu'elle ne lit que trois clés fixes du `data` stocké — `payload`/`attributes`/`upstream` — jamais la racine elle-même : un script n'aurait donc jamais pu voir quel fichier avait déclenché l'exécution via `$Trigger.getPayload()`, alors même que la ligne de log serveur affichait ces informations correctement (elles venaient d'ailleurs, pas de `$Trigger`). Corrigé en nichant la carte du fichier sous une clé `"payload"` (`Map.of("payload", file)`) avant l'appel à `fire(...)` ; les trois assertions de test concernées ont été corrigées en même temps, et la suite complète du module (338 tests) revérifiée verte après coup — trouvé et corrigé dans le même tour de travail que l'implémentation, jamais signalé par l'utilisateur.

**Test réel contre de vrais fichiers sur disque, pas seulement la suite automatisée.** Un bundle de test manuel autonome (H2, pas de dépendance externe) a été construit et exécuté réellement : `payos-job-scheduler/file-bundle/` — jar standalone construit, schéma Quartz/TSS appliqué via `org.h2.tools.RunScript`, TSS démarré, un `.csv` déposé dans le répertoire surveillé, le job observé se déclencher une seule fois avec le bon `payload` dans les logs, un `.txt` à côté correctement ignoré (`pattern`). Cette exécution réelle a aussi fait remonter un piège PowerShell sans rapport avec `file-watch` lui-même (passer `-password ""` à un exécutable natif depuis PowerShell fait disparaître silencieusement l'argument vide, décalant tous les arguments suivants d'un cran) — documenté dans le `README.md` du bundle, pas ici, puisqu'il concerne l'outil `org.h2.tools.RunScript`, pas TSS.
