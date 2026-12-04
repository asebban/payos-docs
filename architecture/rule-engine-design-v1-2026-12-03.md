# A Drools-backed Rule Management System (RMS) for PayOS

**Created:** 2026-12-03
**Last updated:** 2026-12-03
**Version:** v1 — initial design and implementation.
**Audience:** runtime team, Tech Lead, anyone picking this work back up later.

---

## 1. Why

Several PayOS capabilities need business rules that change more often than code — fraud-style thresholds, approval routing, scoring — expressed as short, declarative conditions rather than hand-written script logic, and editable without a redeploy. Rather than let every app grow its own ad-hoc `if`/`else` scripting pattern for this, PayOS adds one platform-level rule engine, reachable from scripts through a single new binding, `$Rules`. The chosen engine is Drools (Apache KIE).

## 2. Scope decisions

Three decisions were made up front, each confirmed explicitly before implementation:

- **Consumer:** scripts only, through the `$Rules` binding (`RulesBinding`) — available in both API scripts and hook scripts, the same way `$WebHooks` is. Not a separate HTTP endpoint, not a TSS job binding (not needed yet).
- **Rule source:** `.drl` files on disk, one directory per application, not rules authored through an admin UI or stored in the database. Keeps rules under the same version control and deployment flow as the rest of an app's resources.
- **Isolation:** one compiled rule engine per application id. Each `evaluate()` call runs on a brand-new [stateless KIE session](#6-stateless-sessions-and-isolation), so there is no shared working memory to isolate across tenants or calls in the first place — isolation is structural, not something extra to get right.

## 3. SPI: `IRuleEngine` / `IRuleEngineFactory`

Defined in `payos-foundation`, package `ma.s2m.payos.rules.api`, mirroring the SPI shape already used for `IHsmFactory`/`IWebhookDispatcherFactory`/`ISecretProviderFactory`:

| Type | Shape | Purpose |
| --- | --- | --- |
| `RuleFact` | `record RuleFact(String type, Map<String, Object> attributes)` | One fact to evaluate: a declared-type name plus its field values. |
| `RuleSource` | `record RuleSource(String appId, Path file)` | One `.drl` file plus the app it came from — carried explicitly because `rules.path` is per-app configurable, so a compile-error message can't always recover the owning app from the file's location alone. |
| `IRuleEngine` | `extends AutoCloseable`; `List<Map<String, Object>> evaluate(List<RuleFact> facts)`; `void close()` | One compiled, merged rule base for one application. |
| `IRuleEngineFactory` | `String type()`; `IRuleEngine load(List<RuleSource> sources)` | Compiles a list of sources into an `IRuleEngine`. Implementations are discovered via `ServiceLoader`, exactly like `IHsmFactory`. |
| `RuleCompilationException` | unchecked, `(String message)` / `(String message, Throwable cause)` | Thrown by `load(...)` on any compile failure; never thrown for a missing/unregistered factory, which is a warn-and-no-op case instead (see §7). |

The only implementation today is `payos-rule-engine-drools` (`DroolsRuleEngineFactory` / `DroolsRuleEngine`), `type() == "drools"`.

## 4. Inheritance: aggregating a whole `extends` chain, not resolving to one file

PayOS applications can `extends` other apps/capabilities, and `ResourceLocator.locate(...)` already walks that chain — but it stops at the **first** match, because it targets one specific resource (e.g. a particular script file) that should resolve to exactly one winner. Rules are different: every `.drl` file reachable through the chain should be loaded, not just the first directory that has one. This needed a second traversal mode, not a parameter on the first:

- `ResourceLocator.resolveChain(Application application, String requestingAppId)` — new method, returns every `Application` reachable from `application` through `extends`, self included, visited once each (cycle-safe via a `visited` set), applying the exact same activation (`IActivationStore.isActive`) and license-entitlement (`LicenseContext.entitledCapabilityIds()`) checks as `locate(...)` at each step.
- `RuleEngines.collectSources(Application)` calls `resolveChain(...)`, then lists every `*.drl` file (sorted) under each visited app's own [rules directory](#5-a-configurable-rules-directory-per-app), tagging each with its owning app id.

`resolveChain` deliberately duplicates `locate`'s traversal/checks (~25 lines) rather than refactoring the existing, well-tested recursive `locate` method to serve both modes — a conscious choice to keep a known-working path untouched.

## 5. A configurable rules directory per app

`IApplication.RULES_PATH = "rules.path"` (per-app config key) and `IApplication.DEFAULT_RULES_PATH = "rules"` (used when the key is absent/blank). `RuleEngines.rulesDirectoryOf(app)` resolves to `Path.of(app.getBasePath(), rulesPath)`. An app with no `.drl` file anywhere in its resolved directory simply has no rule engine — not an error, not a warning.

## 6. One merged `KieBase` per application, compile conflicts are boot-hard, hot-reload-tolerant

Every `.drl` file collected across the whole chain (§4) is compiled into a **single** `KieFileSystem`/`KieBuilder`/`KieBase` per requesting application — confirmed as the intended shape, not an accidental simplification. `DroolsRuleEngineFactory.load(sources)` writes each source under a namespaced virtual path (see §9) and calls `KieBuilder.buildAll()`; any `Message.Level.ERROR` in the results is wrapped into a `RuleCompilationException` naming every `(appId, file)` pair involved, never just "a `.drl` failed somewhere."

Severity of a compile failure is decided by the **caller**, not by `RuleEngines`/`RuleEngineServiceInitializer` themselves — the same idiom already used by `RuntimeCompatibilityAuditor`:

- `RuleEngineServiceInitializer.audit(settings)` is a pure function: it calls `RuleEngines.refresh(application, type)` for every configured application, catches `RuleCompilationException`/`ApplicationException`/`RuntimeException` per app, and returns the accumulated issues as a plain `List<String>` — it never aborts and never decides what the list means.
- `BootServer.main` treats any non-empty list as fatal: logs every issue, increments `runtime.startup.failures`, and calls `System.exit(1)` — a cold boot never starts serving traffic with a broken rule base.
- `BootServer.reloadConfiguration()` (hot reload) only logs each issue (`"Rule engine hot reload rejected — ..."`) and keeps going. This is safe because `RuleEngines.refresh(...)` throws **before** ever touching `enginesByAppId` — a failed recompilation leaves an app's previously-compiled engine (if any) serving `$Rules.evaluate(...)` exactly as before, untouched.

### Known limitation: "same fact name in two apps must fail boot" is enforced per Drools' own package-qualified type identity, not per bare simple name

The original requirement was: *if the same fact name is declared in two different applications, the runtime must fail to boot with a clear message about the conflict.* What actually enforces this is Drools' own compiler: when two `.drl` sources merged into the same `KieBase` `declare` the same **fully-qualified** type name with incompatible fields, `KieBuilder` itself produces an `ERROR` message, which `DroolsRuleEngineFactory` turns into a `RuleCompilationException`. This only fires when both `.drl` files use the same DRL `package` (or both omit it, landing in the same default package) for the colliding type name. Two apps whose `.drl` files each declare their own `package` (as both the test fixtures and the worked `atomicity-test` example in this repo already do — `package smoke.rules`, `package atomicitytest.rules`) produce two **distinct**, non-conflicting fact types from Drools' point of view, even if their simple name is identical — no boot failure occurs. Worse, `DroolsRuleEngine.indexFactTypes()` indexes compiled `FactType`s by **simple name only** (`getSimpleName()`), first-registration-wins on a collision — so in that same-simple-name-different-package scenario, `$Rules.evaluate(...)` for that type name will silently resolve to only one of the two apps' intended shape, with no error at all. This has not been exercised by an end-to-end test; the gap is real, not just theoretical, in the current `.drl` files used both in the connector module's own tests and in the `client2` bundle smoke test (each already uses a distinct `package`). A future fix should either mandate a single shared (or absent) `package` across every `.drl` file compiled into the same merged `KieBase`, or add an explicit pre-build scan across the aggregated source text that fails on a duplicate simple-name `declare` regardless of package, independently of Drools' own conflict detection.

## 7. SPI loading and configuration-driven factory selection

`RuleEngines` (kernel, `ma.s2m.payos.rules`) is the static façade, structured exactly like `Hsms`:

- `enginesByAppId` — `ConcurrentHashMap<String, IRuleEngine>`, the only state. `resolve(appId)` just reads it.
- `factories()` — double-checked-locking `ServiceLoader<IRuleEngineFactory>` cache over `PayOSConfig.getServiceAdapterClassLoader()`; `register(...)` applies the same "first registration wins, warn on duplicate key" convention as `Hsms.register(...)`.
- `factory(String type)` — resolution logic, deliberately never guesses: an explicit, non-blank configured `type` always wins outright (an unknown type is simply "no match," never a silent fallback to a different registered one); with no `type` configured, exactly one registered factory is auto-picked, and two-or-more is left unresolved (`null`) rather than chosen arbitrarily — the caller (`refresh`) logs this as an ambiguity, naming the configured type and every registered type, and leaves `$Rules` a no-op for that app rather than guessing.

The configured type itself comes from `rule-engine.configuration.type` in `payos.json` (`IConfigSpec.RuleEngineService`, mirroring `hsm-service.configuration.type`/`Hsms.create(type, ...)` exactly) — **not** hardcoded, after an explicit correction during implementation of an earlier draft that had `factories.get("drools")` hardwired. See [configuration/rule-engine-service-v1-2026-12-03.md](../configuration/rule-engine-service-v1-2026-12-03.md) for the full key reference.

## 8. Hot reload: generalizing `ConfigWatcher` beyond `.json`

`ConfigWatcher` previously only reacted to `.json` file changes (hardcoded `fileName.endsWith(".json")`). It now takes a `Set<String> watchedExtensions` (new two-argument constructor; the original one-argument constructor still defaults to `{".json"}`, so `payos-job-scheduler`'s `JobsHotReloader` — the only other caller — is unaffected). `BootServer.startConfigWatcher(...)` adds each app's resolved rules directory to the watched-directories list and constructs `ConfigWatcher` with `{".json", ".drl"}`, so editing a `.drl` file now triggers `reloadConfiguration()` the same way editing a config JSON file already did.

## 9. Drools 10.x (Apache KIE) specifics

Pinned coordinates: `org.kie:kie-api:10.2.0`, `org.kie:kie-ci:10.2.0`, `org.drools:drools-engine:10.2.0`, `org.drools:drools-mvel:10.2.0` — all four confirmed to exist and resolve/compile/run via real builds in this environment.

- **`drools-engine` vs `drools-mvel`:** Drools 10.x deprecates `drools-mvel`/`drools-engine-classic` in favor of `drools-engine` (the "executable model") as the rule *execution* engine. DRL syntax, including `declare` and MVEL expressions, is unaffected by that deprecation per the official migration notes. What those notes don't mention: `KieBuilder`'s bean generation for `declare`d types (`TypeDeclarationBuilder.createBean` → `ClassBuilderFactory`) still routes through `drools-mvel` regardless of which engine executes rules afterward — omitting it fails the build with `MissingDependencyException: You're trying to compile a Drools asset without mvel`. Found only by actually building and running the smoke tests, not by reading the docs; `drools-mvel` is kept as an explicit, commented build-time dependency for exactly this reason.
- **Dynamically-typed facts, no Java domain classes:** facts are declared in DRL itself (`declare OrderFact amount : double currency : String flagged : boolean end`), not backed by hand-written Java classes. `DroolsRuleEngine` reads/writes them through Drools' own `FactType` API: `newInstance()`, `getSimpleName()`, `setFromMap(instance, Map)`, `getAsMap(instance)` — confirmed against the official 8.44.0.Final javadoc before use, and exercised by the module's own tests. `DroolsRuleEngine.indexFactTypes()` walks every `KiePackage` in the compiled `KieBase` once at construction time and indexes every `FactType` by simple name (first-wins on a collision — see the limitation in §6).
- **`KieServices.Factory.get()`**, not `KieServices.get()`, is the correct entry point in this version.

## 10. Stateless sessions and isolation

`DroolsRuleEngine.evaluate(...)` calls `kieContainer.getKieBase().newStatelessKieSession().execute(instances)` — a brand-new stateless session per call, with no persistent working memory carried between calls. This was chosen specifically because it makes per-tenant/per-app isolation trivial: there is nothing shared to leak across an evaluation, so no extra bookkeeping (session pooling, explicit disposal ordering, tenant-keyed session maps, …) was needed to satisfy the isolation requirement from §2.

## 11. The virtual `KieFileSystem` path convention is required by Drools, not a Maven-on-disk habit

`DroolsRuleEngineFactory.load(...)` writes each `.drl` source into the in-memory `KieFileSystem` under a virtual path of the shape `src/main/resources/rules/<appId>/<fileName>`. This looks like it's echoing a Maven project layout, but it is not optional convention-following: with no `kmodule.xml` customizing it, `KieModuleModelImpl`'s default `KieBaseModel` only scans resources under the `src/main/resources` prefix *inside* the `KieFileSystem` — anything outside it is silently invisible to `KieBuilder`. Confirmed empirically: removing the prefix made `KieBuilder` log `"No files found for KieBase defaultKieBase"` and every declared fact type vanish (`known types: []`), reproduced on demand by a quick edit-and-test cycle. This virtual path has no relationship whatsoever to the real on-disk file location (`<application.basePath>/<rules.path>/<fileName>`, resolved per §5) — that real path is only ever read by `DroolsRuleEngineFactory.readDrl(source)`, never by Drools itself, which only ever sees the in-memory `KieFileSystem`.

## 12. Benign startup noise, and the shading fix that removed it

`KieBuilderImpl.buildPomModel()` opportunistically tries to resolve the module's Maven GAV through an embedded Maven/Plexus/Sisu container. Against a purely programmatic `KieFileSystem` with no real `pom.xml`, this nearly always fails — an `ERROR`-level `ComponentLookupException`/`NoSuchElementException` stack trace around `MavenExecutionRequestPopulator` — before Drools itself catches the failure and falls back to its own internal, non-Maven pom parser (`"falling back to the internal one"`), after which the `KieBase` still builds successfully. This is Drools being defensive, not an integration bug — but it was needlessly noisy at every boot and hot reload: `payos-rule-engine-drools`'s shaded jar bundles `kie-ci`'s Maven/Plexus/Sisu dependencies, and several of the source jars repeat the same dependency-injection component index paths (Eclipse Sisu's `META-INF/sisu/javax.inject.Named`, legacy Plexus `components.xml`, assorted `META-INF/services/*` entries). Without explicit merge instructions, `maven-shade-plugin` keeps only the last-processed jar's copy of each path, dropping most of the Plexus component registrations — which is what actually produced the `NoSuchElementException`. Fixed by adding `ServicesResourceTransformer`, `ComponentsXmlResourceTransformer`, and an `AppendingTransformer` for `META-INF/sisu/javax.inject.Named` to the module's `maven-shade-plugin` configuration.

## 13. Module layout and deployment

| Module | Package | Files |
| --- | --- | --- |
| `payos-foundation` | `ma.s2m.payos.rules.api` | `RuleFact`, `RuleSource`, `IRuleEngine`, `IRuleEngineFactory` |
| `payos-foundation` | `ma.s2m.payos.rules.exception` | `RuleCompilationException` |
| `payos-foundation` | `ma.s2m.payos.applications.IApplication` | `RULES_PATH`, `DEFAULT_RULES_PATH` constants |
| `payos-foundation` | `ma.s2m.payos.config.IConfigSpec` | `RuleEngineService` config-key block |
| `payos` (kernel) | `ma.s2m.payos.rules` | `RuleEngines`, `RuleEngineServiceInitializer` |
| `payos` (kernel) | `ma.s2m.payos.scripting` | `RulesBinding` (the `$Rules` object) |
| `payos` (kernel) | `ma.s2m.payos.resources.locator.ResourceLocator` | `resolveChain(...)` (new method, alongside the existing `locate(...)`) |
| `payos` (kernel) | `ma.s2m.payos.config.ConfigWatcher` | generalized `watchedExtensions` |
| `payos-rule-engine-drools` *(own module/repository; not yet committed anywhere — pending explicit go-ahead)* | `ma.s2m.payos.rules.drools` | `DroolsRuleEngineFactory`, `DroolsRuleEngine` |

`payos-rule-engine-drools` is built as a shaded jar (Drools/KIE dependencies bundled; `payos-kernel`/`payos-foundation` excluded, provided by the host at runtime) and deployed by dropping it into the bundle's `service-adapters-dir` (`connectors/`) — the exact same SPI-loader deployment mechanism already used by `payos-hsm-payshield`, `payos-database-audit-trail`, `queue-service-nats`, and `tenant-config-loader-database`. No change to `payos-runtime`'s own dependency set was needed.

## 14. `$Rules` binding

`RulesBinding` (`ma.s2m.payos.scripting`) is constructed with the current application's id and injected as `$Rules` right after `$WebHooks`, in both `HookEngine` and `ApiResourceHandler`. `evaluate(List<Map<String, Object>> facts)` — each input map shaped `{ type, attributes }` — converts to `RuleFact` records, resolves the app's compiled engine via `RuleEngines.resolve(appId)`, and delegates. Unlike `$Topic` (which throws `IllegalStateException` immediately if no `TopicServer` is configured), **`$Rules` is a pass-through no-op when no engine is compiled for the app** (no `.drl` anywhere in its chain, or no matching factory registered) — it returns the input facts unchanged, logged at `DEBUG`, never an exception. This was a deliberate choice: an app without rules configured should behave exactly as if `$Rules` were never called, not fail.

## 15. Verification

`payos-rule-engine-drools` carries 5 unit tests (`DroolsRuleEngineFactoryTest`): a rule firing and mutating a fact, a non-matching fact left unchanged, an unknown fact type throwing `IllegalArgumentException`, an empty source list rejected, and a DRL syntax error wrapped as a `RuleCompilationException` naming the owning app. The full `payos` kernel test suite (698 tests) passes unchanged after every change described here.

End-to-end, this was also verified against a real running bundle (`payos-bundles/client2`): `apps/atomicity-test/rules/order.drl` declares `OrderFact(amount, currency, flagged)` with a rule flagging orders over 10000; `apps/atomicity-test/api/rules-test.js` (routed via `config/mappings.json`) calls `$Rules.evaluate(...)` and returns both the input and output fact lists; `payos.json` sets `rule-engine.configuration.type` to `"drools"`. `POST /atomicity-test/api/rules-test` with `{"amount": 20000}` returned `flagged: true`; with `{"amount": 5000}`, `flagged: false`.

## 16. Open items

- `payos-rule-engine-drools` has no git repository/commits yet anywhere — intentional, pending an explicit decision.
- The same-simple-name-across-apps gap described in §6 is unresolved.
- No dedicated audit/metrics event is emitted for a rule evaluation today (`$Rules.evaluate(...)` is silent beyond its return value) — worth revisiting if rule outcomes ever need to be queryable after the fact, the way `$Audit`/`$Analytics` make other platform actions queryable.
- Only one factory type (`"drools"`) exists today, so the multiple-factories-no-explicit-type ambiguity path in `RuleEngines.factory(...)` is implemented but not yet exercised by a real second implementation.
