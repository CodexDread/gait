# Contributing to GAIT

Thanks for your interest. GAIT is in Phase 0 (specification) — most contribution opportunities right now are in the developer handbook rather than code.

## Before contributing

1. Read [`docs/README.md`](docs/README.md) — the master index.
2. Read [`docs/00-meta/`](docs/00-meta/) in full — purpose, architecture, phases, naming.
3. Skim [`docs/05-operational/04-glossary.md`](docs/05-operational/04-glossary.md) — terminology in this project is precise.
4. Skim [`docs/06-devlog/`](docs/06-devlog/) — recent entries show what's been happening.

## What we need right now (Phase 0)

- Review of draft sections (currently: [Part 3 §1 Rig Specification](docs/03-visual-layer/01-rig-specification.md))
- Filling skeleton sections — see [Part 5 §5 Open Questions](docs/05-operational/05-open-questions.md) for the consolidated list
- Devlog entries when non-obvious decisions are made

## What we don't need yet

Code. There's no Java code in the repo because Phase 0 is specification. Phase 1 (movement core) starts after the handbook's foundational sections reach 🟨 Review status.

## How to contribute documentation

1. Fork the repo, create a branch.
2. Edit the relevant `docs/**/*.md` files.
3. If your change is a non-trivial decision (architecture, contract, naming), add a devlog entry in `docs/06-devlog/` with a fresh `DEV-NNNN` ID.
4. Update affected section status tags if you've moved something forward (skeleton → draft, etc.).
5. Open a PR using the template.

## How to contribute code (Phase 1+)

*Section to be filled when Phase 1 begins. See [`docs/05-operational/01-build-and-run.md`](docs/05-operational/01-build-and-run.md).*

## Style

- **Markdown:** use the existing section structure (Status, Purpose, Key questions, Content outline, Open questions). Don't invent new ones without discussion.
- **Tone:** technical and direct. This is internal-development documentation, not marketing.
- **Cross-references:** use relative links between docs.
- **Section numbering:** "Part X §Y" format (e.g., "Part 3 §1").

## Code of conduct

See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## Licensing

By contributing, you agree your contributions are licensed under the project's MIT license (see [`LICENSE`](LICENSE)).
