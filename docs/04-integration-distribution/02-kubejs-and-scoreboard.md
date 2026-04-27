# Part 4 §2 — KubeJS and Scoreboard Integration

**Status:** 🟥 Skeleton

## Purpose

Script-mod-friendly integration paths. KubeJS and similar runtime-scripting mods can't compile against our Java API; they need string/scoreboard/event interfaces.

## Content outline

1. **Scoreboard tags.** `gait.suspended` for suspend (see Part 2 §10). Other read-state tags TBD.
2. **Scoreboard objectives.** Read-only objectives exposing player state, ability cooldowns. Polled by scripts.
3. **KubeJS event bindings.** If KubeJS can listen to Forge events, our public events are accessible. Document the binding patterns.
4. **Commands.** `/gait suspend <player> <reason>`, `/gait setspecies <player> <species>`, etc. Full command list TBD.

## Open questions

- Polling frequency vs event-push for KubeJS — KubeJS has both patterns; which do we prefer?
- Command permissions — op-only by default? Configurable?
- Tag namespace: `gait.*` clean enough, or do we want `gait_suspended` to match other-mod conventions?
