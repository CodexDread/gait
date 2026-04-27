# Part 2 §1 — Ability Framework

**Status:** 🟥 Skeleton

## Purpose

The common contract every ability implements. New abilities post-v1 plug into this framework.

## Key questions to answer

- What's the common interface? (Likely `Ability` with methods `canFire`, `onFire`, `tick`, `onEnd`.)
- Where do cooldowns live? (Capability per-ability map.)
- How does hunger cost work? (Pre-validation; if hunger insufficient, request is denied.)
- How are abilities registered for moddability?

## Content outline

1. **The `Ability` interface** — pseudocode for the common contract.
2. **Ability lifecycle.** `canFire` (validation hook) → `onFire` (apply velocity, set state) → `tick` (for sustained-state) → `onEnd` (cleanup, restore state).
3. **Hunger cost system.** Each ability declares a hunger cost in its config. Server checks hunger before firing. Vanilla hunger system handles regen and depletion; we just consume.
4. **Cooldown system.** Each ability has a base cooldown in ticks. Server tracks per-player per-ability cooldowns in the capability. Cooldowns reduce by 1/tick.
5. **Configuration.** All ability parameters (velocity, hunger cost, cooldown, etc.) live in a config file the server loads. Modpack authors and players can tune.
6. **Registration.** Forge registry pattern — `AbilityRegistry` for other mods to add abilities post-v1.

## Open questions

- Is the registry public from v1, or do we lock it down until the API is stable?
- Per-ability config file, or one big config?
- Do abilities have a "category" (movement, combat, utility) for future stamina balancing?
