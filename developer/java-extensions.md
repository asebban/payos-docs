# Java extensions

> **Blocked since 2026-12-21.** `Java.type()` is now fully disabled for scripts (see
> [architecture/scripting-engine.md](../architecture/scripting-engine.md)), so the workflow this
> page used to describe — calling into a vetted library or protocol stack (e.g. jPOS for ISO
> 8583) from a script via `Java.type("org.jpos.iso.ISOMsg")` — **no longer works**. This page is
> kept to explain what changed and what, if anything, still applies.

## What still works

- The **extensions directory** mechanism (an admin drops JARs in a configured directory,
  resolved via system property / `PAYOS_EXTENSIONS_DIR` / bootstrap key) still scans JARs and
  builds a classloader at startup — see
  [configuration/extensions-connectors.md](../configuration/extensions-connectors.md). Nothing in
  that packaging/loading step changed.
- A fixed set of JDK utility types (a real `UUID`, a `Date` Hibernate can persist, a mutable
  `List`, `LinkedHashMap`, `Long`, `Instant`, `Calendar`/`GregorianCalendar`, `SecureRandom`,
  `Timestamp`) is reachable from scripts through the **`$Types`** binding instead — see
  [scripting-bindings.md#types](scripting-bindings.md#types).

## What no longer works

- Scripts can no longer resolve **any** host Java class via `Java.type(...)` — not a JDK
  utility class, not a PayOS class, and not a class from an extension JAR loaded through the
  mechanism above. `allowHostClassLookup` denies every lookup unconditionally before the
  extension classloader is ever consulted (see
  [architecture/scripting-engine.md](../architecture/scripting-engine.md)).
- Concretely, this example from the previous version of this page **no longer executes**:

  ```javascript
  function execute(request, controlData) {
      var ISOMsg = Java.type("org.jpos.iso.ISOMsg"); // throws — Java.type() is blocked
      var msg = new ISOMsg();
      msg.setMTI("0200");
      msg.set(2, controlData.pan);
      msg.set(4, controlData.amount);
      return { mti: msg.getMTI(), field2: msg.getString(2) };
  }
  ```

- There is currently **no replacement mechanism** for reaching an arbitrary extension-JAR class
  (a third-party library, a protocol stack such as jPOS) from a script. `$Types` only covers the
  fixed JDK list above.

## If you need to reuse a Java library from a script today

There is no general-purpose escape hatch anymore. Options, in order of preference:

1. **Use `$Types`** if the need is one of the covered JDK types.
2. **Add a new, narrowly-scoped kernel binding** (the same pattern as `$Types`/`$Errors`):
   a class exposing only the specific operations a script needs, with the library itself still
   living behind the binding, never named directly by the script. This is the only way to expose
   new Java functionality to scripts going forward.
3. **Use a connector** (SPI) if the need is really a pluggable backend service (DB, queue,
   secrets, webhooks) rather than a one-off library call — see
   [extensibility.md](../architecture/extensibility.md).

## Next

- [Architecture: scripting engine](../architecture/scripting-engine.md) — the sandbox change and
  the `$Types` binding.
- [Scripting bindings reference](scripting-bindings.md#types) — `$Types` API.
- [Configuration: extensions & connectors](../configuration/extensions-connectors.md) — the
  still-functioning JAR loading/packaging step, now inert for scripts.
- [Architecture: extensibility](../architecture/extensibility.md)
