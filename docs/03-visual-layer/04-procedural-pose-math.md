# Part 3 §4 — Procedural Pose Math

**Status:** 🟥 Skeleton

## Purpose

The vector / quaternion math the Lua library uses to compute poses from movement state, when no animation override exists.

## Key questions to answer

- Delta-from-rest math implementation details.
- Per-state pose specifications (numeric tuning).
- Blend handling between states.
- How rest poses are read at avatar load.

## Content outline

1. **Reading rest poses.** At library init, read each tracked bone's rest rotation/position/scale and cache.
2. **Delta application.** Each pose driver computes a delta and the library writes `bone:setRot(rest + delta)` (math depends on Figura's rotation representation — Euler vs quaternion).
3. **Per-state pose drivers.** One pseudocode block per state (Pouncing, WallRunning, Sliding, etc.).
4. **Blend.** Inter-state transitions blend deltas linearly over N ticks via lerp.
5. **Edge cases.** State changes mid-blend, suspension, parameter updates without state change.

## Open questions

- All the actual numeric tuning values — these only firm up when we can see them in motion. Phase 3.
- Does the library expose an "intensity" parameter the avatar can multiply pose deltas by? E.g., "this avatar wants subtler tilts than default."
