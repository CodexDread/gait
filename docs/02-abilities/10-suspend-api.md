# Part 2 §10 — Suspend API

**Status:** 🟥 Skeleton

## Purpose

The hooks external mods (cutscenes, dialogue systems, quest mods) use to freeze GAIT movement temporarily.

## Three integration paths

GAIT exposes three ways to enter the `Suspended` state, because different mod ecosystems integrate differently:

1. **Java API.** `MovementCapability.suspend(reason)` / `.resume()`. Direct call from native Forge mods.
2. **Forge events.** `MovementSuspendedEvent` / `MovementResumedEvent`. For event-driven mods that prefer not to call our API directly.
3. **Scoreboard tag.** Setting tag `gait.suspended` on a player suspends them. Polled each tick. For KubeJS scripts and command-driven systems.

## Behavior while suspended

- All ability inputs are dropped.
- All in-progress sustained abilities abort gracefully (wallrun ends, slide ends — no mid-state freeze with weird velocity).
- State transitions to `Suspended`. Lua library responds by playing avatar's vanilla idle animations.
- Hunger costs do not deduct on dropped inputs.

## Resume behavior

- State transitions back to `Grounded` (assuming player is on ground at resume) or `Airborne`.
- Cooldowns continue to count down during suspension.
- A short post-resume input grace period (~5 ticks) prevents queued inputs from instantly firing.

## Open questions

- Should suspension include a reason string, and should that reason be visible to other mods (e.g., for displaying "in dialogue" UI)?
- Stacked suspensions: what if mod A suspends, mod B suspends, mod A resumes? Suspension count vs. simple boolean.
- Does the player retain the ability to *look around* while suspended? Probably yes (that's vanilla camera, not GAIT). Can they walk? Probably no — but that's vanilla movement, not GAIT, so we'd need a separate hook to disable that.
