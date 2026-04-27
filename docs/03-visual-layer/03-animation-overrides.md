# Part 3 §3 — Animation Overrides

**Status:** 🟥 Skeleton

## Purpose

The mechanism for avatars to provide baked animations that replace GAIT's procedural posing per-ability.

## Key questions to answer

- How does the library detect that an avatar has a `gait_pounce` animation?
- What's the precedence order when multiple animations could apply?
- How are entry/exit blends handled when an override exists vs. when procedural posing is used?

## Content outline

1. **Animation detection.** Check `animations.<model_name>.gait_<ability>` at avatar load.
2. **Trigger logic.** When an ability fires and the override exists, play the animation; disable procedural posing for affected bones.
3. **Bone scope.** Procedural posing knows which bones it would write; the override blocks just those bones, allowing tail/head/etc. to continue procedural where the animation doesn't touch them.
4. **Blend.** GSAnimBlend default 0.2s on entry/exit. Custom enter/exit anims (`gait_<ability>_enter`, `gait_<ability>_exit`) override the blend.
5. **State-changes-faster-than-blend.** See [Part 3 §1 §11](01-rig-specification.md#11-open-questions) — interrupt is the recommended behavior.

## Open questions

- Bone-scope blocking: how does the library know which bones an animation actually writes? Read keyframes at load time, or trust the author to tell us?
- Looping animations vs one-shot: do we autodetect by length, or require author to declare?
