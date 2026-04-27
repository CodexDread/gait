# Part 3 §1 — Rig Specification

**Status:** 🟧 Draft (v0.1.2)

The skeletal contract GAIT's Java code reads from and writes to on Figura avatars. Avatar-author-facing guidance is extracted from this section in Phase 4 (see [Part 0 §4](../00-meta/04-phase-trajectory.md)).

---

## 1. Purpose

GAIT is a Forge 1.20.1 movement-tech mod. Its Java side computes movement state (wall-running, sliding, pouncing, etc.) and pushes that state into Figura via pings. The Figura side — a companion Lua library shipped with GAIT, plus the avatar's own scripts — translates that state into pose changes by reading and writing bone transforms.

This document defines:

- The bones GAIT's Java code expects to find on a compliant avatar, and what each is for.
- The bones the GAIT Lua library writes to, procedurally, when no baked animation overrides.
- The animation names the Lua library checks for as override hooks.
- The bone-naming policy and tier system that lets vanilla Vixen and richer GAIT-aware avatars coexist.

This document does **not** define:

- The pings themselves (see network protocol spec).
- Ability behavior, parameters, or balance (see ability spec).
- How avatar authors build a compatible avatar from scratch (deferred to Phase 4 author guide).

---

## 2. Design constraints

Three constraints shape every decision in this document.

**Vixen as reference avatar, vanilla.** GAIT's primary supported avatar is stock Vixen as published by Gilgames32. Any bone GAIT requires must already exist in vanilla Vixen, full stop. Bones we'd like but don't strictly need go in lower tiers and degrade gracefully when absent. This keeps GAIT installable against the Vixen most users will have.

**Optional upstream PR for polish bones.** GAIT may benefit from a small set of bones Vixen doesn't currently have (particle anchors, IK targets). These are kept strictly optional, and we'll propose them upstream to Vixen as a focused PR after GAIT itself is stable enough to demonstrate the use case. Until/unless that PR merges, GAIT must function fully without them. We do not require users to install a Vixen fork.

**Procedural fallback for everything dynamic.** The Lua companion library can pose any bone procedurally based on movement state, replacing the need for baked animations. Avatars opt into custom GAIT animations by name; absent that, procedural posing fills the gap. This means an avatar with zero GAIT-specific authoring still moves correctly when the mod is installed.

---

## 3. Bone tier system

Bones GAIT references fall into three tiers.

**Mandatory** — GAIT will not function without these. All are present in vanilla Vixen. If an avatar lacks any of these, GAIT logs a warning at avatar-load time and disables itself for that player; movement still works (vanilla Minecraft handles it) but no GAIT abilities fire visually.

**Recommended** — GAIT functions without them but visual quality drops noticeably. All are present in vanilla Vixen. Treated identically to mandatory in practice for Vixen-derived avatars; the distinction matters for non-Vixen avatars considering GAIT compatibility.

**Optional** — GAIT operates at full quality without them. These are bones the Java side will use *if present* for particle anchoring, IK, or polish FX. Most are not in vanilla Vixen and are candidates for the upstream PR. Their absence is silently handled — fallback anchors are used, no warning logged.

---

## 4. Mandatory bones

Every name listed here exists in vanilla Vixen. Spelling and casing must match exactly; GAIT does case-sensitive lookups.

| Bone name      | Parent     | GAIT use                                                                     |
| -------------- | ---------- | ---------------------------------------------------------------------------- |
| `root`         | (top)      | Root transform reference; whole-body tilts during slide and wallrun.         |
| `Head`         | `root`     | Head pitch overrides during pounce wind-up and roll recovery.                |
| `Body`         | `root`     | Torso tilt during wallrun, pose flatten during slide, lean during dash.      |
| `LeftArm`      | `root`     | Arm pose during wallrun (inside-wall arm raises), mantle (both arms reach).  |
| `RightArm`     | `root`     | Same as LeftArm, mirrored.                                                   |
| `LeftLeg`      | `root`     | Leg tuck during pounce, ground anchor during slide.                          |
| `RightLeg`     | `root`     | Same as LeftLeg, mirrored.                                                   |
| `LeftCalf`     | `LeftLeg`  | Lower-leg bend during slide, roll, and pounce tuck. Vixen's leg is split thigh/shin for animation quality, not anatomy.                                  |
| `RightCalf`    | `RightLeg` | Same as LeftCalf, mirrored.                                                  |
| `Tail`         | `root`     | Counter-rotation during dash and pounce, splay during wallrun.               |

**Notes on Tail.** Vixen has `Tail` with two children, `Actual` and `Target`, which Vixen's own `tail.lua` uses for spring physics — `Target` is where the resting rotation should be, `Actual` lerps toward it. GAIT writes to `Tail` itself (parent), letting Vixen's tail physics continue to operate downstream. We do not write to `Actual` or `Target`. This is a polite-coexistence choice; it means GAIT-driven tail poses inherit Vixen's spring response naturally.

**Notes on the leg/calf split.** Vixen's leg is split into thigh (`LeftLeg`/`RightLeg`) and shin (`LeftCalf`/`RightCalf`) for finer bend articulation; the rest pose is plantigrade humanoid (vertical, no rest rotation). GAIT's procedural pose math operates in *delta-from-rest* — a wallrun "tilt body 12° toward wall" applies on top of whatever the rest pose happens to be, not as an absolute rotation. This is a forward-compatibility choice: future GAIT-compatible avatars on non-Vixen rigs (digitigrade species, raptor-style, etc.) will have different rest poses, and delta math means GAIT just works on them without species-specific tuning.

**Notes on arm rest pose.** Vixen's arms have a 20° outward rest rotation (around z-axis) — not zero. Procedural pose math must read rest rotations from the avatar at load time and compute deltas accordingly, not assume zero rest.

---

## 5. Recommended bones

Present in vanilla Vixen. GAIT uses them for held-item rendering (covered in detail in the ability spec, summarized here).

| Bone name           | Parent     | GAIT use                                                              |
| ------------------- | ---------- | --------------------------------------------------------------------- |
| `LeftItemPivot`     | `LeftArm`  | Held-item world transform read by GAIT's item-render bridge.          |
| `RightItemPivot`    | `RightArm` | Same, mirrored. Primary held-item anchor.                             |
| `MouthIPivot`       | `Head`     | Mouth-held item anchor (e.g., when sprinting and item is "carried").  |
| `MouthTPivot`       | `Head`     | Mouth-held tool anchor (Vixen distinguishes; we honor the same split).|
| `LeftFoot`          | `LeftCalf` | Foot/paw segment world position, used for slide trail and roll-impact anchors. Vixen does not currently have this bone; fallback uses `LeftCalf` world position with a -0.5y offset. |
| `RightFoot`         | `RightCalf`| Same, mirrored.                                                       |

If `RightItemPivot` is absent, GAIT's held-item bridge falls back to vanilla item-in-hand rendering for that player — no crash, just unstyled item position. Same logic applies per-pivot.

The mouth pivots are read but not driven by GAIT directly; Vixen's `items.lua` already has the logic to swap items between paw and mouth based on its own state, and we don't override that. GAIT's responsibility ends at "make the right bone transform readable from Java."

---

## 6. Optional bones

Not in vanilla Vixen. Candidates for the upstream PR. GAIT must function fully without them.

| Bone name             | Suggested parent | GAIT use                                                            | Fallback when absent                              |
| --------------------- | ---------------- | ------------------------------------------------------------------- | ------------------------------------------------- |
| `GaitDashTrailAnchor` | `Body`           | Origin point for dash-trail particle emitter.                       | Use `Body` world position with -0.3y offset.      |
| `GaitWallContactL`    | `LeftArm`        | Position for wall-contact dust/spark particles when wallrunning.    | Use `LeftItemPivot` if present, else `LeftArm`.   |
| `GaitWallContactR`    | `RightArm`       | Same, mirrored.                                                     | Same fallback chain.                              |
| `GaitPounceWindAnchor`| `Head`           | Origin point for pounce wind-rush particle stream.                  | Use `Head` world position.                        |

All optional bones use the `Gait` prefix to namespace them clearly and avoid collisions with other mods or future Vixen additions. If the upstream PR proposes alternative names, we'll align with whatever's chosen at merge time.

---

## 7. Animation override hooks

The GAIT Lua library checks for these animation names on the avatar before falling back to procedural posing for that ability. Animations must be named exactly. Authors can override any subset; missing entries fall through to procedural fallback per-ability, not all-or-nothing.

| Animation name      | Triggers when                                          | Procedural fallback exists |
| ------------------- | ------------------------------------------------------ | -------------------------- |
| `gait_pounce`       | `pounce` ability fires; plays through full leap arc.   | Yes                        |
| `gait_walljump`     | `wall_jump` ability fires; brief push-off pose.        | Yes                        |
| `gait_wallrun_l`    | Sustained `wallrun` state, wall on player's left.      | Yes                        |
| `gait_wallrun_r`    | Sustained `wallrun` state, wall on player's right.     | Yes                        |
| `gait_wallrun_up`   | Sustained `wallrun_vertical` state.                    | Yes                        |
| `gait_slide`        | Sustained `slide` state.                               | Yes                        |
| `gait_slide_recover`| `slide` state ending without crash; smooth stand.      | Yes                        |
| `gait_mantle`       | `mantle` ability fires; reach-and-pull pose.           | Yes                        |
| `gait_dash`         | `dash` ability fires; ground or air burst.             | Yes                        |
| `gait_roll`         | `roll` ability fires; landing-roll-recover sequence.   | Yes                        |

**Animation precedence.** When a GAIT animation override exists, the Lua library plays it via Figura's `animations.<model>.<name>:play()` and disables procedural posing for the affected bones for the duration. When the animation finishes or the state ends (whichever first), procedural posing resumes. GSAnimBlend handles the blend at both edges.

**Transition pairs.** Some abilities are stateful — wallrun starts, sustains, ends. Animation authors can provide one looping animation for the sustain phase; entry and exit blends are handled by the library via GSAnimBlend with default 0.2s blend. Authors who want custom entry/exit can author dedicated `gait_wallrun_l_enter` and `gait_wallrun_l_exit` animations; the library will detect and use them. Same pattern for slide (`gait_slide_enter`, `gait_slide`, `gait_slide_exit`). This is a "future-tier" override — the basic looping override is enough for v1.

---

## 8. State channel

GAIT's Java side publishes per-tick state via Figura pings. The Lua library subscribes and dispatches. The full ping schema is owned by the network protocol spec, but the rig spec needs to reference what state the library acts on, since posing depends on it.

For each player, the library maintains a current `MovementState` value with associated parameters. States relevant to posing:

- `Grounded` — default; library applies no pose overrides, vanilla animations play.
- `Airborne` — set when `Grounded → Airborne`; library may apply subtle in-air arm position based on velocity, but mostly hands off to vanilla.
- `Pouncing` — playing `gait_pounce` or procedural pounce pose; carries `velocity_xz`, `apex_reached` flag.
- `WallRunning` — carries `wall_normal` (vec3), `wall_side` (`L`, `R`, or `Up`), `time_in_state`.
- `Sliding` — carries `slide_direction` (vec3 in player local space), `time_in_state`, `surface_friction` (for posture math).
- `Mantling` — carries `target_height`, `progress` (0..1).
- `Dashing` — carries `dash_direction`, `is_aerial` (bool), `time_in_state`.
- `Rolling` — carries `roll_axis` (forward/sideways), `progress` (0..1).

Procedural pose math reads these parameters. For example, `WallRunning` with `wall_side = "R"` translates to: tilt `Body` rotation +12° around z-axis (lean toward wall), raise `RightArm` +30° around x-axis (arm reaches toward wall), splay `Tail` rotation -20° around z-axis (counterbalance). Exact numeric values are tuning concerns and live in the Lua library config, not this spec.

---

## 9. Species declaration

Avatars opt into species traits via a one-time ping at avatar load:

```lua
pings.gait_setSpecies("fox", "light", { ... })
```

The Java mod listens for this ping, applies trait modifiers to that player's movement parameters server-side, and persists the choice in the player capability for the session. Default values apply if no ping is sent.

The trait schema, valid species names, weight class effects, and species-balance reasoning are owned by the ability spec. From the rig spec's perspective: avatars declare species, and that's it — bones and animations don't change based on species. A wolf avatar uses the same bone names and animation names as a fox avatar; the difference is in tuning numbers the Java side applies, not in rig structure.

---

## 10. Compatibility notes

**Vanilla Vixen.** All mandatory bones present. All recommended bones present *except* `LeftFoot`/`RightFoot`, which fall back to calf-with-offset for foot-anchored particles — visually acceptable. No optional bones. GAIT works at full functional capability with procedural posing for all abilities. This is the baseline target.

**Vixen with the proposed upstream PR (if merged).** All tiers present. GAIT works at full capability with particle/FX polish enabled.

**Vixen-derivative avatars (re-skins, re-textures, modified Vixen models).** Should retain bone names by default since they inherit from Vixen's .bbmodel. Compatibility expected to hold automatically. Modifications that rename bones break compatibility.

**Non-Vixen Figura avatars.** Compatibility requires the avatar author to match the bone names in tiers 1 and 2. The Phase 4 avatar-author guide covers this in detail. From the rig spec's side: the contract is the bone names, not Vixen membership.

**Avatars without Figura at all.** Out of scope. GAIT's visual layer assumes Figura. A vanilla-skin player with the GAIT mod installed gets functional movement (server-authoritative movement runs regardless of client visuals) but no animation reskinning.

---

## 11. Open questions

Items needing decision before this doc moves out of draft.

- **Pivot orientation convention.** Vixen's `RightItemPivot` is positioned to match the vanilla item-in-hand transform. Do we honor that, or define our own GAIT-canonical orientation? Honoring Vixen's is easier and what existing avatars expect; defining our own gives finer control but creates a migration cost. *Recommendation: honor Vixen's existing convention. Document it in the avatar-author guide later.*

- **Upstream Vixen PR scope.** The PR adds the optional tier bones (particle/FX anchors). Should it also add `LeftFoot`/`RightFoot` from the recommended tier? Pros: GAIT users get foot-anchored effects without fallback math, and foot bones are useful for Vixen's own future animation work. Cons: bigger PR, longer review, more upstream maintenance burden. *Recommendation: include feet in the PR. They're small, broadly useful, and aligned with where Vixen would likely go anyway if they ever added a kick animation or similar.*

- **Optional bone PR timing.** Submit before GAIT v1 ships, or after? *Recommendation: after, once we've validated the bones are actually used and useful in real implementation. Submitting before is premature.*

- **Procedural pose tuning location.** In the Lua library directly, or in a separate config file the library reads? Configurability is nice but adds parsing surface. *Recommendation: config table at top of library file for v1, externalize if it grows past ~50 lines.*

- **GSAnimBlend version dependency.** Vixen bundles a specific GSAnimBlend version. Do we depend on the same, or carry our own? *Recommendation: same — deduplication is cleaner and Vixen's choice is a reasonable default.*

- **Behavior when `MovementState` changes faster than blend duration.** E.g., wallrun → walljump → wallrun in 0.3 seconds, with 0.2s blends. Currently undefined whether blends queue, interrupt, or snap. *Recommendation: interrupt — start the new blend from current pose. Document explicitly.*

---

## 12. Glossary

- **Mandatory / recommended / optional bone.** Tiered requirement; see §3.
- **Procedural posing.** Lua-driven per-tick bone transforms based on state, no animation file involved.
- **Animation override.** Baked animation in the avatar's .bbmodel that the GAIT Lua library plays instead of procedural posing for a given ability.
- **State channel.** The flow of per-tick movement state from Java to Lua via Figura pings; see §8.
- **Companion Lua library.** The `gait_anims.lua` (or final-named) script GAIT ships, that avatar authors `require()` from their `init.lua`. Spec'd in its own document.
- **Compliant avatar.** A Figura avatar that has the bones in tiers 1 and 2 with the names this document specifies.
