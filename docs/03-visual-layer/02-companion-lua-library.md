# Part 3 §2 — Companion Lua Library

**Status:** 🟥 Skeleton

## Purpose

Architecture of `gait_anims.lua`, the Lua library GAIT ships for Figura avatars to import.

## Key questions to answer

- What's the public API surface avatar authors call?
- What's the internal architecture (state machine? event-driven? per-tick poll?)
- How does it coexist with the avatar's own scripts (Vixen's `init.lua`, `anim.lua`, `tail.lua`, `items.lua`)?
- Distribution: bundled in jar? Separate Modrinth release? Manual install?

## Content outline

1. **Public API.** `gait.subscribe()`, `gait.getCurrentState()`, `gait.registerOverride(ability, anim_name)`, etc. Author-facing surface.
2. **Internal architecture.** Subscribes to GAIT pings, maintains current state per-render-tick, dispatches to pose drivers.
3. **Pose drivers.** One driver per movement state. Each reads parameters and writes bone deltas.
4. **Coexistence.** Vixen's `tail.lua` writes to `Tail.Actual` and `Tail.Target`; GAIT writes to `Tail`. Items handled by Vixen's `items.lua`. We don't override Vixen's wheel/sleep/sit logic.
5. **Distribution.** See [Part 0 §3](../00-meta/03-component-map.md) — open question.

## Open questions

- Public API design: minimal (just hooks) or rich (helpers for common pose math)?
- Should the library expose its own ping namespace for avatars to send custom info back, or is that scope creep?
- License header on the file — MIT, our copyright. Style for credits to GSAnimBlend authors / Vixen pattern inspiration?
