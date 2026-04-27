# Part 4 §1 — Public Mod API

**Status:** 🟥 Skeleton

## Purpose

The Java-side surface other Forge mods can call into. Distinct from the Lua API (Part 3 §2) and the suspend API (Part 2 §10), which it includes references to.

## Key questions to answer

- What's stable enough to lock in v1?
- What's exposed but explicitly marked unstable?
- Forge events vs direct method calls — which for which use cases?

## Content outline

1. **Capability access.** `MovementCapability` accessors — read-only state queries. Available to anyone.
2. **Suspend control.** `suspend(reason)` / `resume()` — see Part 2 §10.
3. **Forge events.** `MovementStateChangeEvent`, `AbilityPreFireEvent`, `AbilityFiredEvent`, `MovementSuspendedEvent`, `MovementResumedEvent`.
4. **Ability registry.** Add new abilities post-v1. Stable from v1 with caveats.
5. **Species registry.** Register a new species name with default traits. Stable from v1.

## Open questions

- API stability commitment: SemVer-major bump for breaking changes? Or "best-effort stable, breaking changes documented in changelog"?
- Should we publish a Maven artifact (api-only) for downstream mods to compile against without depending on the full mod jar?
