# Part 5 §3 — Performance Budget

**Status:** 🟥 Skeleton

## Purpose

Performance targets and how we measure against them. Mod has several per-tick costs that can compound on busy servers.

## Targets

- **Client tick overhead:** under 0.5ms average, under 2ms p99.
- **Server tick overhead per player:** under 0.2ms average.
- **Packet rate per player:** under 10 packets/second average, bursts under 30/second.
- **Render-pass overhead from Figura bridge:** under 0.5ms per remote player.

These are starting targets — adjust as we learn what's realistic.

## Hot-spot watchlist

- Wall-detection raycasts (per-tick, per-player).
- Sustained-state position reconciliation (Part 1 §5).
- Figura bone-transform reads in held-item bridge (per render frame).
- Ping dispatch for state changes.

## Measurement

- Spark profiler for tick analysis.
- Custom timings code in dev builds.
- Network-traffic measurement during typical play.

## Open questions

- All targets are guesses until measured. Phase 1 first measurement run will tell us what's actually realistic.
- Do we ship dev builds with `Spark` integration helpers or just docs?
