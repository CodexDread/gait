# Part 1 §1 — Capability and State Machine

**Status:** 🟥 Skeleton

## Purpose

Define the per-player data container (Forge capability), the movement-state enum, and how they're synced and persisted.

## Key questions to answer

- What goes in the capability vs. what's transient per-tick state?
- Does the capability persist across logout? Which fields persist?
- How is the capability synced between client and server?
- What does the state machine look like (states, transitions, illegal transitions)?

## Content outline

1. **`MovementCapability` fields.** Current `MovementState`, current ability cooldowns, species declaration, hunger-cost accumulator, last server-confirmed position (for reconciliation), suspend reason if suspended.

2. **Persisted vs ephemeral.** Species declaration persists (survives logout). Cooldowns persist with timestamps so a player who logs out mid-cooldown doesn't get to skip it. Movement state itself does not persist — always resets to `Grounded` on join.

3. **`MovementState` enum.** `Grounded`, `Airborne`, `Pouncing`, `WallRunning`, `Sliding`, `Mantling`, `Dashing`, `Rolling`, `Suspended`. Each carries its own parameter struct (see Part 3 §1 §8).

4. **Transition matrix.** Which states can transition to which. E.g., `Grounded → any one-shot ability`, `Airborne → WallRunning if wall-detected`, `Suspended → Suspended only` (no abilities allowed while suspended), etc.

5. **Capability registration.** Forge 1.20.1 capability registration pattern, attaching to `Player` entity, NBT serialization for persisted fields.

6. **Sync strategy.** Capability changes that affect rendering or remote-client display sync via the network protocol (Part 1 §4). Local-only fields (suspended-reason text, debug counters) don't sync.

## Open questions

- Does the suspend reason need to sync to remote clients (so they can render a "this player is in a cutscene" indicator), or is it purely local?
- Do we expose `MovementState` to Forge events (`MovementStateChangeEvent`) for other mods to listen, or only via the public API surface (Part 4 §1)?
