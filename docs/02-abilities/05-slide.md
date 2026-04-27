# Part 2 — Slide

**Status:** 🟥 Skeleton

## Description

Triggered with crouch+sprint. Lower hitbox visually (procedural pose). Combat: low-profile leg-strike if connecting with mob legs.

## Key questions to answer

- Trigger inputs (keybind? auto-trigger condition? both?)
- Velocity / duration parameters and their defaults
- Hunger cost
- Cooldown
- EpicFight interaction (does it deal damage? does EF stagger interrupt it?)
- Animation override hook name (per Part 3 §3)
- Species trait modifiers that affect this ability

## Content outline (to fill in Phase 2)

1. **Trigger.** Default keybind, auto-trigger conditions.
2. **Validation.** What `canFire` checks beyond the framework defaults.
3. **Effect.** Velocity vector, state transition, duration.
4. **End conditions.** When does the state end?
5. **Combat behavior.** EpicFight integration, damage source, hitbox, stagger interaction.
6. **Tuning numbers.** Default values, expected ranges.
7. **Visual hooks.** Procedural pose summary, override animation name, particle/sound triggers.

## Open questions

- *(to fill during Phase 2 implementation as concrete questions arise)*
