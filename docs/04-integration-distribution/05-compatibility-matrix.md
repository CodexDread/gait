# Part 4 §5 — Compatibility Matrix

**Status:** 🟥 Skeleton

## Purpose

Track GAIT's tested compatibility with other mods. Living document — updates as we test.

## Format

Three categories:

1. **Tested compatible** — works in our test environment.
2. **Known conflicts** — confirmed problems, with severity (broken / degraded / cosmetic).
3. **Untested but suspected** — by-design analysis says it should/shouldn't work, but not verified.

## Categories

### Tested compatible

*(empty until Phase 1 testing begins)*

### Known conflicts

*(empty until problems are found)*

### Untested but suspected

| Mod | Suspected interaction | Reasoning |
|-----|----------------------|-----------|
| Origins | Co-existing capability and `aiStep` mixin | Both use Forge capabilities; needs verification of mixin priority. |
| Pehkui | Wall raycasts may misbehave on scaled players | Our wall-detection assumes 1.0 entity scale. |
| EpicFight | Designed integration | See Part 2 §9. |
| MineLittlePony | Likely full conflict | Replaces player renderer; would conflict with Figura, not GAIT specifically. |
| Better Combat | Item-in-hand mixin overlap | Both touch held-item rendering. Needs Phase 3 testing. |
| FastMove | Direct overlap | Both add parkour movement. Likely uninstall-one-of-them situation. |
| ParCool! | Direct overlap | Same as FastMove. |
| Iris/Oculus | Shader compat | Probably fine but worth verifying with Figura's render pass. |

## Open questions

- Test matrix automation: too much, or worth it given the friend-pack might pull dozens of mods?
- Do we publish a "tested-with-this-modpack-only" disclaimer, or commit to a broader compat target?
