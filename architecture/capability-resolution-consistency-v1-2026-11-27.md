# Capability resolution consistency: direct-call activation, circular-`extends` protection, and multi-level menu inheritance

**Created:** 2026-11-27
**Last updated:** 2026-11-27
**Version:** v1

Three related fixes to the four mechanisms that walk an application's `extends[]` chain — `ResourceLocator` (API/UI resource lookup), `MenuHandler` (menu entries), `HookEngine` (pre/post-script hooks, and separately, webhook collection), `I18nService` (translations) — found while reviewing `ResourceLocator`'s capability-activation check.

## 1. Gap: a deactivated capability was still reachable by calling it directly

`IActivationStore.isActive(capabilityId, requestingAppId, tenantId)` existed and was already checked correctly for a capability reached via another application's `extends[]` — in all four mechanisms. What none of them checked was the **directly-requested** application itself: if `APP` is a capability and is deactivated for itself, calling `APP` directly (not through another app's `extends[]`) still worked, because the activation check lived only inside the recursive "walk the extends chain" branch, never at the entry point.

Concretely, before this fix: an anonymous or authenticated caller addressing a deactivated capability's own `appId` directly could still reach its API/UI resources (`ResourceLocator`) and its own menu entries (`MenuHandler`). `HookEngine.resolve(...)` and `I18nService`'s `collectInto(...)` already self-checked correctly — their very first recursive call already ran through the same activation-check branch used for every subsequent one, so this gap was specific to `ResourceLocator` and `MenuHandler`.

**Fix** — both now check self-activation before doing anything else:

```java
// ResourceLocator.locate(Application, Resource) — the public entry point
if (IApplication.CATEGORY_CAPABILITY.equals(application.getCategory())) {
    IActivationStore store = PayOSConfig.getActivationStore();
    if (store != null && !store.isActive(application.getId(), application.getId(), tenantId)) {
        return null;   // capability deactivated for itself, called directly — not found
    }
}
```

`MenuHandler.handle(...)` does the same, but with a behavior choice worth calling out explicitly: when the directly-called capability is inactive for itself, the **entire** menu response is now empty, not a partial result that still surfaces whatever it extends. This aligns it with `ResourceLocator`'s "not found at all" posture rather than leaving a half-populated, confusing response.

**Deliberately not extended**: the license-entitlement check (`LicenseContext.entitledCapabilityIds()`) stays `extends[]`-chain-only, exactly as before — a capability a client isn't licensed for is never installed reachable in the first place (`cpm --install` already refuses it), so there was no equivalent self-check gap to close there. Flagged as an open question if that reasoning needs revisiting later, not acted on in this pass.

## 2. Gap: a circular `extends` chain crashes the process

None of the four mechanisms had cycle protection. `A.extends = [B]`, `B.extends = [A]`, with the requested resource absent from both, recurses without bound — `StackOverflowError`, not a clean error.

**Fix** — a `Set<String> visited`, seeded fresh at each public entry point, threaded unchanged through every recursive call, checked with a single `visited.add(application.getId())` (returns `false` on a repeat — detects and marks in one call):

| Mechanism | Method(s) protected |
| --- | --- |
| `ResourceLocator` | `locate(Application, Resource, String, Set<String>)` (private, recursive) |
| `HookEngine` | `resolveHook(...)`/`resolveHookFromList(...)` — the hooks path |
| `HookEngine` | `collectWebhooksInto(...)` — a **second, independent** traversal (webhook collection), easy to miss since it doesn't share a call path with the hooks one above |
| `I18nService` | `collectInto(...)` — needed a `Logger` added to the class, which it didn't have before |

On a detected cycle: a `logger.warn(...)` naming the application id, then the same "not found/nothing contributed" return every one of these mechanisms already uses for an inactive or unentitled capability (`return null` / plain `return`) — a diagnosable failure instead of a crash.

`MenuHandler` did **not** need this guard at the time — see §3.

## 3. `MenuHandler` was limited to one level of `extends` — now fully recursive

Unlike the other three mechanisms, `MenuHandler` only ever merged the **direct** extends of the requested application; an app two levels removed (`A extends B extends C`) never contributed its menu entries at all, silently. No documented reason was found for this — the same commit that introduced `MenuHandler` also introduced a fully recursive, cycle-guarded `extends` walker for Hibernate mapping inheritance (`DatabaseServiceInitializer#collectMappingsWithInheritance`), so the shallow design wasn't a knowledge gap, just an unexplained scope choice for this one feature.

**Fix**: `MenuHandler` now walks the full chain via a new recursive `collectInto(...)`, with prefixes **composed across capability boundaries** rather than always being the direct extend's own id:

- Crossing into capability `B` then capability `C` prefixes `C`'s entries `"B/C/..."` (and `parentId` the same way, unless it already looks like an absolute cross-capability reference) — ids stay globally unique and traceable to their origin chain.
- A non-capability application contributes under whatever prefix its caller already had — it introduces no namespace boundary of its own.
- For any existing single-level configuration, the produced prefix is unchanged (`compose(null, extId) == extId`) — fully backward compatible.
- Gained the same `visited`-set cycle guard as the other three, now that it is genuinely recursive.

## Verification

All four fixes verified together, same session:

- `payos` kernel: 663 tests, 0 failures/errors across every run (one unrelated, pre-existing timing-flaky test — `LicenseAuthenticityValidatorTest` asserting `issued_at` is in the past — confirmed to pass cleanly in isolation).
- No dedicated regression test was added for the direct-call-activation or circular-`extends` scenarios specifically — carried forward as a gap, not silently assumed covered.

## Related

- [architecture/tenant-identity-resolution-plan-v6-2026-11-25.md](./tenant-identity-resolution-plan-v6-2026-11-25.md) §10 — a related consistency fix found the same way (a check applied on the `extends`/inheritance-adjacent lenient path but not on the direct-call path), for tenant authorization rather than capability activation.
- [architecture/license-validation-architecture-v5-2026-11-20.md](./license-validation-architecture-v5-2026-11-20.md) §16 — the license-entitlement check this document's §1 deliberately leaves untouched.
