# Part 1 §2 — Mixin Targets

**Status:** 🟥 Skeleton

## Purpose

Document every Minecraft class we mix into, the specific method, the injection type, and the rationale. Mixins are the highest-conflict surface with other mods, so we document them carefully and use the most neighborly injection type each case allows.

## Key questions to answer

- What's the minimum set of mixins we need?
- For each, can we use `@WrapOperation` (most neighborly) instead of `@Inject(cancellable=true)` or `@Overwrite` (least neighborly)?
- What known mods conflict with each mixin? How do we test?

## Anticipated mixins (will firm up during Phase 1)

1. **`LocalPlayer#aiStep`** — read input state per tick, drive the state machine. Likely `@Inject` at HEAD, non-cancelling.

2. **`LivingEntity#travel`** or **`Player#travel`** — apply velocity overrides during sustained-state abilities (wallrun, slide). Likely `@WrapOperation` around `Vec3 movement` calls.

3. **`ServerGamePacketListenerImpl#handleMovePlayer`** — server-side validation, position reconciliation. The companion server jar's primary surface.

4. **`ItemInHandRenderer#renderArmWithItem`** (client only) — held-item bridge, redirect item rendering to the avatar's `RightItemPivot` bone transform when the player has a Figura avatar. See Part 3 §5.

5. **`Player#hurt`** or `LivingEntity#hurt` — for ability-induced damage when pouncing into mobs (Part 2 §9).

## Mod compatibility notes

Mods that mix into the same surfaces and need testing:

- **Origins** — touches `aiStep` and player capabilities. Likely co-exists; needs verification.
- **Pehkui** — scales players, may interact with our wall detection raycasts.
- **EpicFight** — touches `travel`, replaces player renderer in combat mode. Needs careful integration; see Part 2 §9.
- **MineLittlePony / Figura** — replace player rendering. Figura is our visual layer, so by-design coexistence required. MineLittlePony likely conflicts with Figura already; not our problem unless someone asks.
- **Better Combat** — touches item-in-hand rendering and combat state. Needs testing.

## Open questions

- Should mixins live in their own subpackage (`mixin/`) or be co-located with the feature they support? (Forge convention is a separate `mixin/` package.)
- Do we need MixinExtras? It provides `@WrapOperation` which is much more neighborly than `@Redirect`. Free dependency essentially.
