# Part 5 §5 — Open Questions (Consolidated)

**Status:** 🟥 Skeleton — populated as decisions are deferred

Cross-section open questions live here, with links back to the section that raised them. Local open questions remain in their own sections.

## Phase 0 (resolve before any code)

| ID | Question | Section | Recommendation |
|----|----------|---------|----------------|
| Q-01 | Java package name? | Part 0 §5 | TBD — default `dev.gait` |
| Q-02 | Single jar (client+server) or split? | Part 0 §3 | Single jar, side-conditional code |
| Q-03 | Lua library distribution mechanism? | Part 0 §3 | TBD |

## Phase 1 (resolve during movement core impl)

| ID | Question | Section | Recommendation |
|----|----------|---------|----------------|
| Q-10 | Reconciliation divergence threshold | Part 1 §3 | Tunable, default 1 block |
| Q-11 | Sustained-state sync frequency | Part 1 §3 | Per-tick initially, optimize later |
| Q-12 | `AbilityFired` packet — full velocity or params-only? | Part 1 §4 | TBD |
| Q-13 | Replay protection on `RequestAbility`? | Part 1 §5 | Cooldown enforcement should suffice |

## Phase 2 (resolve during ability impl)

| ID | Question | Section | Recommendation |
|----|----------|---------|----------------|
| Q-20 | Per-ability config or one big config? | Part 2 §1 | One big initially, split if it bloats |
| Q-21 | Public ability registry from v1? | Part 2 §1 | Yes, with "unstable" flag |
| Q-22 | List of EpicFight states blocking GAIT abilities | Part 2 §9 | TBD |
| Q-23 | GAIT abilities count as EF "attacks" for combo? | Part 2 §9 | TBD |
| Q-24 | Stacked suspensions: count vs boolean? | Part 2 §10 | Count, with reason list |

## Phase 3 (resolve during visual layer impl)

| ID | Question | Section | Recommendation |
|----|----------|---------|----------------|
| Q-30 | Pivot orientation: honor Vixen or define our own? | Part 3 §1 | Honor Vixen |
| Q-31 | Upstream Vixen PR includes feet? | Part 3 §1 | Yes |
| Q-32 | Procedural pose tuning location | Part 3 §1 | Top-of-file config table |
| Q-33 | First-person paw rendering | Part 3 §5 | Punt to Phase 5 |
| Q-34 | Open species list vs curated? | Part 3 §6 | TBD |

## Phase 4+ (later)

| ID | Question | Section | Recommendation |
|----|----------|---------|----------------|
| Q-40 | Modpack name | Part 4 §3 | TBD |
| Q-41 | API stability commitment | Part 4 §1 | SemVer-major for breaking |
| Q-42 | Maven artifact for API-only consumers? | Part 4 §1 | TBD |
| Q-43 | Test matrix automation | Part 4 §5 | TBD |
