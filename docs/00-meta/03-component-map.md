# Part 0 §3 — Component Map

**Status:** 🟥 Skeleton

## Purpose

Enumerate every artifact GAIT produces and ships. For each, what it does, where it runs, what it depends on, what its release cadence is.

## Key questions to answer

- What jars / files does GAIT actually distribute?
- What versioning scheme do they share or diverge on?
- What's the minimum installation footprint for a player?
- What's the minimum for a server?

## Dependencies

References §2 for the architecture context.

## Content outline

1. **`gait-<version>.jar`** — the main mod. Runs on both client and dedicated server (Forge "BOTH" sided mod). Java 17, Forge 47.x. Hard deps: Figura. Soft deps: EpicFight, Better Combat, GeckoLib (when we add bundled GeckoLib model later).

2. **`gait-server-<version>.jar`** — companion server jar. Server-side only, raises movement caps for clients running matching GAIT version, manages handshake. *Open question: is this actually a separate jar, or just a server-side branch in the main jar?*

3. **`gait_anims.lua`** — Figura companion script. Ships inside the main jar's resources, exposed to Figura via... *(open question: how exactly do Figura avatars import a Lua library that ships inside another mod's jar? Some patterns: have GAIT extract it to a known Figura-readable path on first run; document it as a copy-paste install for avatar authors; maintain it separately as a Modrinth Figura library.)*

4. **`rig-spec.json`** — machine-readable version of the rig spec (Part 3 §1). Distributed alongside the human-readable markdown. Used by tooling and by the Java mod for rig validation at avatar-load time.

5. **Resource pack contributions** — sound events, particle definitions, GUI textures (keybind config screen). Bundled in the main jar.

6. **The Vixen fork (development only).** Not shipped by GAIT. Used during dev to test optional bones; eventually proposed upstream. See Part 4 §4.

7. **Modpack distribution package.** Not GAIT itself, but the assembled CurseForge modpack the friend group plays. Documented in Part 4 §3.

## Open questions

- Single jar with side-conditional code, or separate client/server jars?
- Lua library distribution mechanism — bundled-and-extracted, separate Modrinth release, or instructions for manual install?
- Are we publishing the rig-spec as JSON Schema for tooling, or just as documentation?
