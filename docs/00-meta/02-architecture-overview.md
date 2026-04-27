# Part 0 §2 — Architecture Overview

**Status:** 🟥 Skeleton

## Purpose

The high-level picture of how GAIT's pieces fit together. Anyone reading this section should come away with a mental map of the system.

## Key questions to answer

- What are the major components and how do they communicate?
- Where does state live (client, server, both)?
- What's the lifecycle of a single ability use, end to end?
- What's the lifecycle of a player joining a GAIT-enabled server?

## Dependencies

None at skeleton stage. Will reference §3 (component map) and Part 1 (network protocol) once those exist.

## Content outline

1. **Component diagram (textual or ASCII).** Five boxes: GAIT client mod, GAIT server mod, vanilla Minecraft, Figura runtime, Vixen avatar (as Lua scripts running inside Figura). Arrows for data flow.

2. **State ownership.** Server owns canonical movement state. Client predicts. Lua reads ping-derived state from Java mod. Figura owns avatar rendering. Item rendering is Java with Figura bone-transform reads.

3. **Lifecycle: ability use.** End-to-end trace of a pounce keypress, from KeyMapping → packet → server validation → broadcast → client+remote-client visual response → Lua animation trigger → frame render with Figura pose. This becomes the canonical reference for all ability flows.

4. **Lifecycle: player join.** Connection handshake → version check → species declaration ping from Vixen's `init.lua` → server applies species traits → first state sync. Documents what happens before the player can use any ability.

5. **Major design lock-ins (one-liners with links to detail sections).**
   - Server-authoritative movement (Part 1 §3)
   - Figura as visual layer with optional procedural fallback (Part 3)
   - Companion server jar required for parkour-cap raise (Part 1 §3)
   - Vixen as reference avatar, not a hard dependency (Part 4 §4)

## Open questions

- Should this section include an actual rendered diagram (PNG/SVG), or is ASCII art sufficient? Maintenance cost vs clarity.
