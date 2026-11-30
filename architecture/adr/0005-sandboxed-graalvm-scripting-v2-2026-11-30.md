Created: 2026-06-05 (v1)
Last updated: 2026-11-30
Version: 2

# ADR-0005 — Sandboxed GraalVM scripting, deny-by-default

**Status:** Accepted, with a correction (§Amendment) — v1's enforcement did not match its own decision for one of the four stated capabilities until this version.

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
- `allowHostClassLookup` permits `Java.type()` except for a blocklist (e.g.
  `java.lang.System`); when an extension classloader is set, `Java.type()` can reach
  whitelisted extension classes.
- Share a process-wide `Engine` and `Source` cache for performance, but use a **fresh
  per-request `Context`** for isolation.

Scripts interact with the platform exclusively through `$`-prefixed bindings and whitelisted
`Java.type()` classes.

## Consequences

- **Positive:** many tenants' code runs safely in one JVM; no ambient I/O; fast hot path via
  shared engine + source cache; no cross-request state leakage.
- **Negative:** capabilities that need real I/O must be provided as host bindings,
  connectors, or vetted extensions; some JavaScript libraries that assume Node.js APIs will
  not run.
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
no access to private state. See `PolyglotScriptingEngineSandboxTest` for the full regression
suite, including end-to-end script execution attempts against each closed vector, not just the
predicate in isolation.

**What remains open, by deliberate scope decision, not oversight**: `java.util.concurrent`
(`Executors`, `ThreadPoolExecutor`, `ForkJoinPool`, `CompletableFuture`'s default-executor async
methods) can also create threads, through a broader and more legitimately-useful package than
`java.lang.Thread` itself — blocking it wholesale risks breaking real async/utility code with no
real vetting done yet. Treat this as a known, narrower residual gap for thread creation
specifically, not a reason to doubt the file-I/O/process/reflection fixes above.
