# GAIT — Developer Handbook

**Project:** GAIT — a Forge 1.20.1 movement-tech mod for furry/anthro Minecraft modpacks
**Status:** Phase 0 (planning & specification)
**Visual reference avatar:** [Vixen](https://github.com/Gilgames32/vixen) by Gilgames32
**License:** MIT (this handbook and the Java mod) — see Part 0, §5

---

## What this is

This is the comprehensive development reference for GAIT. It covers every part of the project: the Java mod, the companion server, the Figura Lua library, the Vixen interop layer, modpack integration, and the operational concerns of building and shipping all of it.

It is a **living document**. Sections evolve as the project does. The development log (Part 6) captures decisions, dead ends, and discoveries chronologically. New contributors should read Part 0 in full, then skim the part overviews and dive into whatever they're working on.

This handbook is the *internal* reference. A separate avatar-author guide will be extracted from Part 3 in Phase 4 of the project.

---

## How to navigate

The handbook is organized into seven parts. Each part has its own `README.md` summarizing its sections and their status.

| Part | Topic | When to read |
|------|-------|--------------|
| [Part 0 — Meta](00-meta/README.md) | Purpose, architecture, components, phases, naming, licensing | First. Read in full. |
| [Part 1 — Movement Core](01-movement-core/README.md) | Capability, mixins, network protocol, authority, prediction | Working on Java movement code |
| [Part 2 — Abilities](02-abilities/README.md) | Ability framework + per-ability specs + EpicFight + suspend API | Implementing or tuning abilities |
| [Part 3 — Visual Layer](03-visual-layer/README.md) | Rig spec, companion Lua library, animations, item bridge, species | Working on anything Figura-side or rendering |
| [Part 4 — Integration & Distribution](04-integration-distribution/README.md) | Public API, KubeJS, modpack, Vixen interop, compatibility | Integrating with other mods or shipping |
| [Part 5 — Operational](05-operational/README.md) | Build/run, testing, performance, glossary, open questions | Daily reference, also new-contributor onboarding |
| [Part 6 — Devlog](06-devlog/README.md) | Dated entries: decisions made, things tried, things learned | Whenever you make a non-obvious decision |

---

## Document status legend

Each leaf section header carries a status tag:

- 🟥 **Skeleton** — exists as an outline only. Headings, key questions, no real content.
- 🟧 **Draft** — actively being written. Content present but not reviewed.
- 🟨 **Review** — content complete, awaiting review or implementation feedback.
- 🟩 **Stable** — reviewed and used as a contract. Changes go through the devlog.
- ⬜ **Frozen** — locked for a release. Future changes require explicit version bump.

Statuses are guidance, not gates. A skeleton section can still inform decisions; a stable section can still have errors.

---

## Conventions

**Cross-references** between sections use relative links: `[see §3.5](../03-visual-layer/05-held-item-bridge.md)`. The numbering is part-section so "§3.5" means Part 3, Section 5.

**Decisions** that span multiple sections are documented in the devlog with a unique ID (e.g., `DEV-0007`), and referenced from each affected section.

**Open questions** are tracked in two places: locally within each section under an "Open questions" heading, and globally in [Part 5 §5 — Open Questions](05-operational/05-open-questions.md). Local entries get summarized into the global list when they affect multiple parts.

**Code examples** in spec sections are illustrative pseudocode unless the section is explicitly documenting a final implementation. Real Java/Lua code lives in the actual repo, not in the docs.

---

## Quick start for new contributors

1. Read [Part 0 §1 — Purpose and Scope](00-meta/01-purpose-and-scope.md) and [Part 0 §2 — Architecture Overview](00-meta/02-architecture-overview.md).
2. Read [Part 5 §1 — Build and Run](05-operational/01-build-and-run.md) and get a working dev environment.
3. Read [Part 5 §4 — Glossary](05-operational/04-glossary.md) — terminology in this project is precise and worth knowing.
4. Skim [Part 6 — Devlog](06-devlog/README.md) recent entries to see what's been happening.
5. Find the part relevant to what you want to work on; read its `README.md`; pick a section.

---

## Project links

- Repository: *(TBD — pending repo creation)*
- Issue tracker: *(TBD)*
- Vixen upstream: https://github.com/Gilgames32/vixen
- Discord (development): *(private, friend group)*
