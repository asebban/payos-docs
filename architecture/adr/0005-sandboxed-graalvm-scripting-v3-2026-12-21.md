Created: 2026-06-05 (v1)
Last updated: 2026-12-21
Version: 3 — supersedes v2: `allowHostClassLookup` now denies **every** class unconditionally;
`Java.type()` is fully blocked for scripts, with no denylist/allowlist distinction left.

# ADR-0005 — Sandboxed GraalVM scripting, deny-by-default

**Status:** Accepted, with two corrections (§Amendment 2026-11-30, §Amendment 2026-12-21).

## Context

Business logic is authored in JavaScript and runs in a shared runtime that hosts many
tenants. Executing untrusted-by-default business code in-process is only acceptable if the
script cannot reach the filesystem, network, threads, processes, or sensitive host classes.

## Decision

Run scripts in a **GraalVM Polyglot** context configured **deny-by-default**:

- `allowAllAccess(false)`; grant only `allowHostAccess(HostAccess.ALL)` so scripts may call
  public methods on **explicitly injected** host bindings.
- `allowIO(IOAccess.NONE)`, `allowCreateThread(false)`, `allowNativeAccess(false)`,
  `allowCreateProcess(false)`.
- `allowHostClassLookup` denies **every** class — `Java.type()` is fully blocked, with no
  exceptions for JDK utility classes, extension-JAR classes, or PayOS's own classes (see
  §Amendment 2026-12-21; v1/v2 instead allowed everything except a denylist).
- Share a process-wide `Engine` and `Source` cache for performance, but use a **fresh
  per-request `Context`** for isolation.

Scripts interact with the platform **exclusively** through `$`-prefixed bindings. There is no
raw host-class-lookup escape hatch anymore.

## Consequences

- **Positive:** many tenants' code runs safely in one JVM; no ambient I/O; fast hot path via
  shared engine + source cache; no cross-request state leakage; the entire category of
  denylist-escape this ADR's own two amendments had to keep closing one vector at a time no
  longer exists, because there is no allowlist path left to escape through.
- **Negative:** capabilities that need real I/O must be provided as host bindings or
  connectors; the **extensions** mechanism (vetted third-party JARs callable via `Java.type()`,
  e.g. jPOS) no longer works for scripts at all — only a fixed set of JDK utility types is
  available, through the new `$Types` binding; some JavaScript libraries that assume Node.js
  APIs will not run.
- See [scripting-engine.md](../scripting-engine.md) and [extensibility.md](../extensibility.md).

## Amendment (2026-11-30) — v1's `allowHostClassLookup` blocklist did not actually deny filesystem, thread, or process access

**What v1 got right in decision, wrong in enforcement.** The Context settings listed above
(`allowIO(IOAccess.NONE)`, `allowCreateThread(false)`, `allowNativeAccess(false)`,
`allowCreateProcess(false)`) only gate GraalVM's own Truffle-level sanctioned APIs for I/O,
thread creation, and process creation — the mechanism a guest language with its own native
primitive for one of those (e.g. Python's `open()`) would go through. Plain JavaScript has no
such native primitives, so these four settings did nothing to stop a script that instead
reached the capability directly via `Java.type(...)` + raw host reflection — a completely
different code path that `allowHostAccess(HostAccess.ALL)` leaves wide open except for whatever
`allowHostClassLookup`'s predicate itself denies. v1's predicate denied exactly one class,
`java.lang.System`. `java.nio.file.Files`, `java.lang.Runtime`, `java.lang.Thread`, and every
other host class — file I/O, process execution, thread creation, raw reflection to bypass
encapsulation — were all fully reachable and functional from any script the entire time v1 was
"Accepted."

**Found via a real script**, not a security review: `s2m/upg-sdk-api/lib/secretsProvider.js`, in
a production bundle, reads and writes secret material directly to files via
`Java.type("java.nio.file.Files")`, entirely outside the audited `$Secrets`/`ISecretProvider`
path this platform otherwise requires for secrets. That script still needs to move to `$Secrets`
— this amendment closes the sandbox gap it was exploiting, but does not migrate the script
itself.

**Fix**: `PolyglotScriptingEngine.isHostClassLookupAllowed(String)` now denies by **package
prefix** for the capability surfaces that matter (`java.io.`, `java.nio.file.`, `java.nio.channels.`
for file I/O), not by individually naming classes — a denylist of individual classes is
inherently incomplete, since many classes can perform file I/O. It additionally denies, by exact
class name, `java.lang.Runtime`/`Process`/`ProcessBuilder` (process creation),
`java.lang.Thread`/`ThreadGroup` (thread creation), and `java.lang.ClassLoader`/`java.lang.reflect.Method`/
`Constructor`/`Field` plus the `java.lang.invoke.` package prefix (reflection capable of
bypassing this very denylist, e.g. via `setAccessible(true)` or a custom `ClassLoader` defining
fresh bytecode). `java.lang.reflect.Array` is deliberately left allowed — it only creates typed
arrays (used legitimately by a production script sizing a `SecureRandom` byte buffer) and grants
no access to private state.

**What remains open, by deliberate scope decision, not oversight**: `java.util.concurrent`
(`Executors`, `ThreadPoolExecutor`, `ForkJoinPool`, `CompletableFuture`'s default-executor async
methods) can also create threads, through a broader and more legitimately-useful package than
`java.lang.Thread` itself — blocking it wholesale risks breaking real async/utility code with no
real vetting done yet. Treat this as a known, narrower residual gap for thread creation
specifically, not a reason to doubt the file-I/O/process/reflection fixes above. **Superseded by
the amendment below**, which closes this residual gap too, along with every other class, by
denying host class lookup unconditionally rather than continuing to enumerate specific classes.

## Amendment (2026-12-21) — `Java.type()` fully blocked; `$Types` binding added

**Why a denylist was never going to be the final state.** Both the original decision and the
2026-11-30 amendment above took the same shape: find a capability a script could reach through
`Java.type(...)` that shouldn't be reachable, and add it to `isHostClassLookupAllowed`'s
denylist. The 2026-11-30 amendment explicitly flagged its own residual gap
(`java.util.concurrent`) as "known, narrower," not closed — a structural admission that a
denylist of a turing-complete host language's class surface is inherently open-ended. Rather
than continue finding and closing individual vectors, `allowHostClassLookup` now denies **every**
class unconditionally: `isHostClassLookupAllowed(String)` always returns `false`.

**Consequence for the extensions mechanism.** This also closes `Java.type()`'s reach into
admin-configured extension JARs (see [extensions-connectors.md](../../configuration/extensions-connectors.md)) —
the extension classloader is still built and installed as the context's `hostClassLoader`, but
no lookup ever reaches it anymore, since the predicate denies before the classloader is
consulted. A script that needs a third-party library (e.g. jPOS for ISO 8583) has no mechanism
to reach it today; see [developer/java-extensions.md](../../developer/java-extensions.md) for the
options that remain (a new narrowly-scoped kernel binding, or a connector).

**The `$Types` binding** (`TypesBinding`, in `ma.s2m.payos.scripting`) replaces the narrow,
legitimate uses of `Java.type()` that real scripts had — constructing a `UUID`, a `Date`
Hibernate can persist (a plain JS `new Date()` does not survive `$DB.save`/`update`, see
[data-access.md](../../developer/data-access.md)), a mutable `List`/`ArrayList`, a
`LinkedHashMap`, a `Long` (`Long.parseLong`, used by several production API scripts), an
`Instant`, a `Calendar`/`GregorianCalendar`, a `SecureRandom`, and a `java.sql.Timestamp` (also
found in use by production scripts, via `Java.type("java.sql.Timestamp")`, despite not being
part of the originally-requested type list — added so those scripts keep working once
`Java.type()` is blocked). Each `$Types` method returns an already-constructed host object
through an ordinary method return value — a path `allowHostAccess(HostAccess.ALL)` still
permits — rather than letting the script resolve a class itself. `$Types` is injected
unconditionally, like `$Errors`/`$Logger`. See
[scripting-bindings.md#types](../../developer/scripting-bindings.md#types).

See `PolyglotScriptingEngineSandboxTest` for the regression coverage (every previously-allowed
class, including JDK utility classes and an extension-style class name, now denied) and
`TypesBindingTest` for `$Types` itself.
