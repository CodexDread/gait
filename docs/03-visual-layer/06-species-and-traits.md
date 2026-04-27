# Part 3 §6 — Species and Traits

**Status:** 🟥 Skeleton

## Purpose

The species declaration system — how avatars declare what they are, and how that affects movement tuning.

## Key questions to answer

- What's the canonical list of v1 species? (Or is it open-ended?)
- What's the schema for trait modifiers?
- Server-side validation: do we accept any species name, or only known ones?
- How does this interact with player progression (if any)?

## Content outline

1. **Declaration ping.** `pings.gait_setSpecies("fox", "light", traits_table)`.
2. **Schema.** Species name (string), weight class (enum: light/medium/heavy), trait modifiers (table of modifier name → multiplier or additive).
3. **Trait list.** `pounce_distance`, `wallrun_grip`, `slide_friction`, `dash_distance`, `mantle_height`, etc. Each has a baseline of 1.0 and a documented sane range.
4. **Server application.** Server caches per-player species + traits. Applies modifiers when calculating ability parameters.
5. **Persistence.** Survives logout (capability NBT).
6. **Validation.** Trait modifiers clamped to sane ranges to prevent abusive avatars (e.g., 1000x dash distance).

## Open questions

- Open species list (any string accepted) vs. curated list?
- Should weight class affect collision (heavy = bigger hitbox)? Probably no, vanilla handles hitbox; we only affect movement.
- Combat damage modifiers tied to species, or strictly movement-only?
- What if a player swaps avatars mid-session? Re-declare species, server updates trait cache. Easy. Worth documenting explicitly.
