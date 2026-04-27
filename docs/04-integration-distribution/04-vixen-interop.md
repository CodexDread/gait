# Part 4 §4 — Vixen Interop

**Status:** 🟥 Skeleton (strategy seeded from planning conversation)

## Purpose

Document GAIT's relationship with the Vixen avatar project. Path 1 architecture, the development fork, the upstream PR plan, and licensing boundaries.

## Strategy summary

**Path 1 architecture.** GAIT works against vanilla Vixen at full functional capability. Optional bones (per [Part 3 §1](../03-visual-layer/01-rig-specification.md)) provide visual polish but are not required.

**Development fork.** A GAIT-maintained fork of Vixen carries the optional and recommended bones we'd like upstream. Used for development testing only. Not redistributed; users install vanilla Vixen.

**Upstream PR.** When GAIT is stable enough to demonstrate the use case, we open a PR on Vixen adding the optional and recommended bones with a clear description and link to the rig spec. Outcomes:

- *Merged:* fork obsolete; every Vixen user gets full GAIT compatibility. Best case.
- *Declined / delayed:* fork remains the GAIT-enriched reference. Users who want bonus polish use it; vanilla-Vixen users still work.

## Licensing

- Vixen visual assets: CC BY-SA 4.0 (Gilgames32).
- Vixen Lua scripts: MIT (GrandpaScout).
- GAIT does not bundle Vixen content. The fork is a public CC-BY-SA-compliant fork on GitHub for development testing; it preserves attribution and propagates share-alike.
- Lua patterns may be studied and inspired-by; substantive code copied (with attribution and MIT notice retention) only when license-compatible.

## Open questions

- Fork branch name: `gait-compat`. Keep stable? Track upstream Vixen `master` and rebase? Or merge upstream changes in?
- Do we open the fork issue first asking for upstream interest before formal PR? Recommended yes.
- Vixen author has stated interest in resurrecting the movement side; does GAIT count as that, and do we coordinate explicitly with Gilgames32?
