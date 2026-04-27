# Part 0 §4 — Phase Trajectory

**Status:** 🟥 Skeleton (content seeded from planning conversation)

## Purpose

The five phases of GAIT development, the gate-out condition for each, and which phase we're currently in. Phases are real gates — we don't start phase N+1 until N is signed off. This protects against scope creep.

## Current phase

**Phase 0** — Specification. This handbook is the deliverable.

## The phases

### Phase 0 — Contracts (current)

No code. Deliverable: this handbook in a state where Part 0, Part 1 §3–§4, Part 2 §1, and Part 3 §1 are at 🟨 Review or better.

**Gate-out condition:** All "stable contract" sections are reviewed and frozen for v1. Open questions resolved or explicitly deferred.

### Phase 1 — Movement core, headless

Forge MDK setup, capability, packet, mixin, keybind, **pounce** (the proof-of-pipeline ability), companion server jar with handshake. No visuals, no Figura integration. Vanilla Steve doing parkour.

**Gate-out condition:** Two clients on a dedicated server can each press the pounce key, both clients see correct movement on each other, server doesn't reject, no rubber-banding.

### Phase 2 — Wall detection foundation

Wall raycast subsystem. Wall-jump, wallrun, mantle, slide, air dash, roll all implemented. Server-authoritative for one-shot abilities; sustained-state authority added incrementally.

**Gate-out condition:** All seven abilities work, chain together responsively, no rubber-banding under normal play. Configurable parameters via config file.

### Phase 3 — Visual layer

Figura bridge, Lua companion library, animation override hooks, held-item render mixin, ping protocol driving Vixen's animations. Species declaration ping live.

**Gate-out condition:** A Vixen-wearing player visibly transitions through movement states correctly. Held items render on `RightItemPivot`. A spec-compliant non-Vixen avatar also works. Procedural fallbacks tested with an avatar that has no animation overrides.

### Phase 4 — Modpack assembly

Curated mod list finalized, audio layer integrated, particle/sound polish, resourcepack compositing, distribution packaging on CurseForge. Avatar-author guide extracted from this handbook.

**Gate-out condition:** A friend installs a single launcher entry and gets the full intended experience. Docs are public and an external avatar author can build a compatible avatar from them.

### Phase 5+ — Expansion

Armor auto-fit, more bundled species, additional ability layers (climb, glide, etc.), upstream Vixen PR for optional/recommended bones, possibly stamina system.

**Gate-out condition:** Each Phase 5 item is its own scoped feature with its own gate-out.

## Cross-cutting concerns

These touch every phase and are tracked separately:

- **Performance budget** — Part 5 §3
- **Mod compatibility** — Part 4 §5
- **Audio scope** — Part 4 §3 (modpack assembly)
- **Save/state persistence** — Part 1 §1 (capability)

## Open questions

- Are the gate-out conditions sufficient, or should each be more rigorous (specific test cases, performance numbers)?
- Phase 3 explicitly assumes Phase 2 is "done done." Is there a half-step where some abilities have visuals before others do?
