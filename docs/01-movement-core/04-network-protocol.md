# Part 1 §4 — Network Protocol

**Status:** 🟥 Skeleton

## Purpose

Specify every packet GAIT sends, in both directions, with payload shape and trigger condition.

## Key questions to answer

- What's the wire format? Forge `SimpleChannel` with custom payload classes?
- How is the version handshake structured?
- What's the upper bound on packet rate per player?
- How do we version the protocol for forward compatibility?

## Anticipated packets (will firm up during Phase 1)

### Client → server

- **`HandshakeC2S`** — sent on join. Contains GAIT mod version, supported protocol version, optional species declaration if known client-side.
- **`RequestAbility`** — sent on ability keypress. Contains ability ID, look vector, tick timestamp.
- **`StateExit`** — sent when client detects a sustained-state ending naturally (e.g., wallrun ended because no wall).

### Server → client

- **`HandshakeS2C`** — sent in response to `HandshakeC2S`. Contains accepted protocol version, server config (movement caps, enabled abilities).
- **`AbilityFired`** — broadcast to all clients in range. Contains player ID, ability ID, parameters needed for visual + state replication.
- **`AbilityDenied`** — sent only to originating client when validation fails. Contains reason code.
- **`StateSync`** — periodic sustained-state authority sync. Contains player ID, current state, parameters, server position.
- **`PositionCorrection`** — sent when server divergence threshold crossed.
- **`SuspendMovement` / `ResumeMovement`** — broadcast for cutscene/quest integration. See Part 2 §10.
- **`SetSpecies`** — server confirmation of species declaration; broadcast for remote clients to apply tuning.

### Client → Lua (via Figura ping)

These aren't network packets but are the bridge from Java to Lua. Documented here for completeness.

- **`pings.gait_setMovementState(state, params)`** — pushes state changes to the Lua library.
- **`pings.gait_clearMovementState()`** — convenience for return-to-Grounded.
- **`pings.gait_impactFx(params)`** — one-shot effect triggers (pounce landing, slide-ignite spark, wall contact).

### Lua → Java (via Figura ping)

- **`pings.gait_setSpecies(species, weight_class, traits_table)`** — sent on avatar load.

## Versioning

Protocol version is a single integer. Major version bumps on incompatible changes. Mod refuses connection if client and server protocol versions differ.

## Open questions

- Forge `SimpleChannel` vs. NeoForge's payload-based approach (we're 1.20.1 Forge, so SimpleChannel is the answer, but worth noting if we ever port).
- Do we encrypt or sign packets? Probably not — Minecraft doesn't, our threat model is "friend group dev server," but worth being explicit.
- Should `AbilityFired` carry the full velocity vector (server is authoritative, clients apply it as given), or just the ability params (clients re-derive velocity)? Former is more bandwidth, more deterministic; latter is leaner but risks divergence.
