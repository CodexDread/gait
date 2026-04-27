# Part 0 §5 — License, Naming, Distribution

**Status:** 🟥 Skeleton

## Purpose

The legal, naming, and release-channel decisions. These are mostly settled but worth documenting clearly because they affect contributor decisions daily.

## Decisions made

### License

- **GAIT Java code** — MIT. Modding-scene default, GPL-compatible, allows commercial inclusion in modpacks.
- **GAIT Lua library** — MIT. Same reasoning, plus matches Vixen's Lua licensing for consistency.
- **GAIT documentation (this handbook)** — MIT, same as code. (Could be CC BY 4.0 if we want strict separation; decision deferred.)
- **Vixen** — separate project, separate license (CC BY-SA 4.0 for art, MIT for Lua). GAIT does **not** redistribute Vixen content.
- **EpicFight integration code** — targets the public LGPL EpicFight API. EpicFight-Nightfall is closed-source non-commercial-redistribution and we don't fork or copy from it.

### Project name

**GAIT** — locked. Confirmed unique on Modrinth and CurseForge.

### Mod ID and namespacing

- Mod ID: `gait`
- Translation key prefix: `gait.`
- Capability namespace: `gait:movement`
- Packet channel: `gait:main`
- Default Java package: *(open — `dev.gait`, `net.gait.movement`, or other; pick during scaffold)*

### Distribution

- **During development:** Discord, friend group only. No public release.
- **At v1.0:** CurseForge primary, Modrinth mirror. Public.
- **Versioning:** SemVer for the Java mod. Lua library and rig spec carry their own version numbers that may or may not lockstep with the mod — deferred decision.

## Open questions

- Java package name?
- Should the Lua library have its own SemVer track, or always lockstep with the mod?
- Should the rig spec be its own versioned artifact (like a JSON Schema) or part of the mod's version?
- Is documentation MIT or CC BY 4.0?
- Modpack distribution: same channels as GAIT, or a separate process?
