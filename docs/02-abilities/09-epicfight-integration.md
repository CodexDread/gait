# Part 2 §9 — EpicFight Integration

**Status:** 🟥 Skeleton

## Purpose

Document GAIT's interaction with EpicFight. Two surfaces: **respect** (when EF state should block GAIT abilities) and **trigger** (when GAIT abilities should produce EF-aware damage).

## Soft-dependency pattern

GAIT compiles against EpicFight's public LGPL API but tolerates EF being absent at runtime. Implementation: an `EpicFightAdapter` class with a real implementation when EF is present and a stub adapter otherwise. All EF-touching code goes through the adapter; nothing in GAIT directly references EF classes.

## Respect surface

GAIT denies ability requests when:

- Player is mid-attack-recovery (EF `PlayerPatch.isAttacking()` or similar).
- Player is in stagger / hit-stun.
- Player is in a locked-target strafe state where free movement would break combat consistency.

The exact list is configurable per the modpack's EF-Nightfall tuning. Default list to be determined during Phase 2 testing.

## Trigger surface

GAIT abilities that deal damage (pounce-strike, slide-leg-strike, charge-dash) construct damage via EpicFight's damage source pipeline when EF is present:

- Damage scales with EF combat capability bonuses.
- Hit-spark VFX from EF-Nightfall fire correctly.
- Boss aggro and target-tracking treats the hit as a player attack.

When EF is absent, fall back to vanilla `LivingEntity#hurt` with a custom damage source.

## Open questions

- What's the canonical list of EF states that block GAIT abilities? (Tuning concern, deferred to Phase 2.)
- Per-weapon variation: should heavy-weapon-equipped players have *more* movement restriction (no slide), or is that overdesign?
- EF-Nightfall is closed-source. We can target only the public EF API. Are there things we'd want from Nightfall specifically that we need to work around?
- Do GAIT abilities count as "attacks" for EF combo state? E.g., does pounce-strike continue an EF combo, or break it?
