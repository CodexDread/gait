# Part 5 §2 — Testing Strategy

**Status:** 🟥 Skeleton

## Purpose

How we know GAIT works. Limited automated test surface (Minecraft modding doesn't unit-test cleanly), so most testing is manual playtest with rigorous tracking.

## Content outline

1. **Unit tests.** What's testable in isolation: pose math, validation logic, packet serialization. Run via Gradle.
2. **Integration tests.** Limited. Spawn a fake server, simulate a client, exercise handshake.
3. **Manual playtest checklist.** Per-ability checklist. Per-phase gate-out checklists.
4. **Multiplayer playtest.** Two-client setup, four-client (friend group) setup. What to look for.
5. **Mod-compat testing.** Per Part 4 §5 — running with target modpack.
6. **Performance regression testing.** See Part 5 §3.

## Open questions

- Automated CI for the unit-testable parts via GitHub Actions?
- Fixed playtest map for repeatable testing? Build it ourselves or reuse one?
