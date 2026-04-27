# Part 1 §5 — Prediction and Rollback

**Status:** 🟥 Skeleton

## Purpose

Document client-side prediction, server reconciliation, and the rollback behavior when the server denies an ability request or corrects a divergent position.

## Key questions to answer

- What does the client speculatively apply, and what does it wait for the server to confirm?
- How is rollback presented visually? Hard snap, smooth lerp, or invisible (if divergence is small)?
- What's the threshold for "this divergence requires correction"?

## Content outline

1. **Speculation policy.** Client applies ability velocity immediately on keypress (after local validation). Cooldowns and hunger are deducted optimistically. Visual state changes immediately.

2. **Confirmation.** Server `AbilityFired` echo within ~50ms means the prediction matched; nothing user-visible. `AbilityDenied` means rollback.

3. **Rollback presentation.** For one-shot abilities: revert velocity, restore cooldown, restore hunger. If position has already diverged from "no ability" baseline, hard-snap to where the player would have been. This will be visible as a rubber-band but only on actual rejection (not normal play).

4. **Sustained-state divergence.** Server `PositionCorrection` lerps the client toward the server position over ~5 ticks if divergence is small (< 1 block). Hard-snaps if larger. Larger divergence is treated as desync and may include a brief "Movement desync — corrected" client log message during dev (removed for release).

5. **Latency considerations.** GAIT targets sub-100ms LAN/regional latency. Behavior under high latency (>200ms) is not optimized but should not break — predictions resolve eventually.

## Open questions

- Should we expose a config option "disable client prediction" for debugging? Yes, probably.
- Replay protection: can a malicious client send the same `RequestAbility` repeatedly to exploit timing? Server cooldown enforcement should prevent it but worth specifying.
