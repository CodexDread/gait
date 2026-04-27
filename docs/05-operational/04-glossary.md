# Part 5 §4 — Glossary

**Status:** 🟥 Skeleton

Project-specific terminology. Add entries as terms get coined.

## Movement & Abilities

- **Ability** — A discrete movement action (pounce, wallrun, etc.). Implements the `Ability` interface; see Part 2 §1.
- **One-shot ability** — Fires and completes in a bounded duration (pounce, walljump, dash, roll, mantle).
- **Sustained-state ability** — Has a duration controlled by ongoing conditions (wallrun, slide).
- **Movement state** — The current high-level state of a player's movement system. See Part 1 §1.
- **Hunger cost** — Hunger consumed when an ability fires. Vanilla hunger; we just deduct.

## Network & Authority

- **Server-authoritative** — Server is canonical source of truth for movement state. See Part 1 §3.
- **Speculation** — Client applies an ability locally before server confirmation, for responsiveness. See Part 1 §5.
- **Reconciliation** — Server position-correction snapshots when client diverges. See Part 1 §5.
- **Companion server jar** — Server-side component that raises movement caps and validates ability requests. See Part 0 §3.

## Visual Layer

- **Rig spec** — The bone-name contract avatars implement to be GAIT-compatible. See Part 3 §1.
- **Bone tier** — Mandatory / recommended / optional. See Part 3 §1 §3.
- **Procedural posing** — Lua-driven per-tick bone transforms based on state, no animation file. See Part 3 §4.
- **Animation override** — Baked animation in the avatar's .bbmodel that GAIT plays instead of procedural posing.
- **Companion Lua library** — `gait_anims.lua`, the script GAIT ships for Figura avatars. See Part 3 §2.
- **State channel** — Per-tick state flow from Java to Lua via Figura pings.
- **Compliant avatar** — A Figura avatar matching the rig spec at tier 1 and 2.
- **Delta-from-rest** — Pose math operates on deltas from each bone's rest pose, supporting non-Vixen anatomies.

## Distribution

- **Vanilla Vixen** — Stock Vixen as published by Gilgames32. The baseline GAIT target.
- **GAIT-fork Vixen** — Development fork with optional/recommended bones added. Not redistributed.
- **Path 1 architecture** — GAIT works against vanilla Vixen via fallbacks; optional bones are genuinely optional. See Part 4 §4.
- **The modpack** — The unnamed furry-centric Souls-like modpack GAIT ships in. See Part 4 §3.
