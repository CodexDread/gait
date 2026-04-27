# Part 0 §1 — Purpose and Scope

**Status:** 🟥 Skeleton

## Purpose

Define what GAIT is, what it isn't, who it's for, and the boundary between GAIT and the broader modpack it lives inside.

## Key questions to answer

- What is the elevator pitch?
- What problems does GAIT solve that existing mods (FastMove, ParCool) don't?
- Who is the target user — modpack player, modpack author, avatar author, mod developer?
- What's explicitly *not* in GAIT's scope (worldgen, mob retextures, audio overhaul, NPCs, etc.)?
- What's the relationship between GAIT-the-mod and the unnamed furry modpack it ships in?

## Dependencies

None. This is the root.

## Content outline

1. **Elevator pitch.** One paragraph. Movement-tech mod for Forge 1.20.1, designed for furry/anthro modpacks, integrates server-authoritatively with combat (EpicFight) and avatar systems (Figura/Vixen).

2. **Why it exists.** Trickster project's movement was Java mod + Figura avatar. The Vixen continuation rebuilt the avatar but not the movement. GAIT rebuilds the movement, generalized to any anthro avatar conforming to a published rig spec.

3. **In scope.** The seven v1 abilities (pounce, walljump, wallrun, slide, mantle, dash, roll). Combat integration with EpicFight. Server authority. Companion Lua library for procedural animation. Held-item bridge to Figura. Species-trait system tied to avatar.

4. **Out of scope (forever).** Worldgen.

5. **Out of scope (v1, possibly later).** Stamina system beyond hunger. Armor auto-fit. Custom item textures. NPC/mob retextures. Cutscene authoring tools (we provide hooks; we don't ship a cutscene system). Multi-version support — 1.20.1 only for now.

6. **Audience.** Modpack players (must work invisibly), modpack authors (must be configurable), avatar authors (must have a clear contract), GAIT contributors (must be navigable).

7. **Relationship to surrounding modpack.** GAIT is a self-contained mod, but several sister mods are planned for the same modpack (dialogue system, cutscenes, story progression). GAIT exposes integration hooks for those sister mods; it does not depend on them.

## Open questions

- Final modpack name? GAIT itself is named, but the modpack umbrella isn't.
- Public release of GAIT independent of the modpack — or always bundled?
