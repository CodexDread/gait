# Part 1 §3 — Authority Model

**Status:** 🟥 Skeleton (decision seeded from planning conversation)

## Purpose

Document GAIT's server-authoritative movement model and the rationale.

## Decision

**Server-authoritative.** Locked. The server runs a parallel copy of the movement state machine and is the canonical source of truth for "did this ability fire and what did it do."

## Rationale

For a Souls-like modpack with serious combat investment (EpicFight-Nightfall integration), client-authoritative movement creates anti-cheat and PvE consistency problems. Server-authority is more engineering work but produces predictable damage, predictable boss aggro, and resists trivial cheating.

For pure friend-group multiplayer, client-auth would be simpler. We're choosing the more rigorous path because it's also the path that scales if GAIT is ever used outside the original modpack context.

## Companion server jar

A server-side mod jar accompanies the main GAIT mod. It:

- Raises vanilla movement-cap thresholds for clients running matching GAIT versions (so server-side anti-cheat doesn't reject legitimate parkour).
- Negotiates the version handshake on client join.
- Runs the server-side state machine and validates ability requests.

*Open question: is this actually a separate jar, or just a server-side branch in the main jar? See Part 0 §3 for the artifact decision.*

## Flow per ability request (one-shot abilities)

1. Client checks local cooldown and hunger.
2. Client sends `RequestAbility(POUNCE, look_vec, tick_timestamp)`.
3. Client speculatively applies the ability locally for responsiveness.
4. Server validates: ability exists, off cooldown, hunger sufficient, not in cutscene-lock, not in EpicFight stagger, not in creative-fly, world position plausible.
5. Server applies velocity to its server-side player entity, broadcasts `AbilityFired(playerID, POUNCE, params)` to all clients in range.
6. Originating client confirms its prediction matched.
7. Remote clients apply the velocity to their copy of that player and trigger the visual ping.
8. If the server denied, it sends `AbilityDenied(reason)` to the originating client only, which rolls back its speculative state — see Part 1 §5.

## Flow for sustained-state abilities (wallrun, slide)

1. State entry follows the same flow as one-shot.
2. While in sustained state, server ticks the state forward and runs the same wall-detection / collision logic the client runs.
3. Periodic position reconciliation: if server position diverges from client predicted position by more than a threshold (e.g., 1 block), server sends a corrective snapshot. See Part 1 §5.
4. State exit (player leaves wall, slide ends, etc.) detected by either side, exit packet exchanged.

## Implementation staging

Phase 1: one-shot ability authority only (pounce, dash, roll). No sustained-state mirroring yet.
Phase 2: sustained-state authority for wallrun and slide.
Phase 3: full position reconciliation and divergence correction.

Each stage is shippable.

## Open questions

- Reconciliation divergence threshold — 1 block? 0.5? Tunable in config?
- Frequency of sustained-state position snapshots from server to client? Per tick? Every 5 ticks?
- What's the correct behavior on server-side crash mid-ability? Likely the client times out the speculative state and reverts to grounded.
