# Part 3 §5 — Held-Item Bridge

**Status:** 🟥 Skeleton

## Purpose

The Java-side mixin that reads Figura bone transforms and renders held items at `RightItemPivot` / `LeftItemPivot` instead of the vanilla hand position.

## Key questions to answer

- Which mixin target — `ItemInHandRenderer#renderArmWithItem`?
- How do we read Figura bone world-transforms from Java? (Reflection? Public API?)
- Fallback when avatar lacks `RightItemPivot` (recommended-tier bone).
- First-person view: does the held item appear on a paw, or stay vanilla-style?

## Content outline

1. **Mixin target.** Likely `ItemInHandRenderer#renderArmWithItem` — overwrite hand position transform.
2. **Reading Figura bones.** Implementation approach: query Figura's avatar for the named bone, get its world transform, replace the hand transform with it.
3. **Fallbacks.** No avatar → vanilla. Avatar present but missing pivot → vanilla. Logged at debug level.
4. **First-person.** Vanilla floating-arm rendering — do we override to a floating paw? See open questions.
5. **Mouth-held items.** When Vixen's `items.lua` reparents `MouthIPivot`, we follow the same pivot transform. Coordination needed.

## Open questions

- First-person paw rendering: is it in scope for v1, or punted? Significantly more work because the first-person arm has its own model and animation system. Likely punt to Phase 5.
- How tightly coupled is this to Figura's specific version? See [Part 4 §4](../04-integration-distribution/04-vixen-interop.md) on Figura version pinning.
- Does this conflict with Better Combat's item-position adjustments?
