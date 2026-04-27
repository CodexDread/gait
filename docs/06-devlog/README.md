# Part 6 — Development Log

A running journal of decisions, discoveries, dead ends, and insights, in chronological order. The point: when you find yourself in month six asking "why did we do it this way?", the answer should be findable here.

## Conventions

- Each entry is a separate file: `YYYY-MM-DD-short-slug.md`.
- Entries get a unique ID prefix: `DEV-NNNN`. Increment monotonically.
- Entries are immutable once committed. Corrections go in new entries that supersede.
- Cross-reference from spec sections when a section's content is the result of a logged decision.

## Index

*(empty — first entry will be created when GAIT enters Phase 1)*

## Entry template

```markdown
# DEV-NNNN — Short Title

**Date:** YYYY-MM-DD
**Author:** name
**Affects:** Part X §Y, Part X §Y
**Supersedes:** DEV-NNNN (if applicable)
**Status:** Decision | Discovery | Dead-end | Note

## Context

What we were trying to do.

## What happened / what was decided

The actual content.

## Implications

What changes elsewhere.

## Open follow-ups

If anything.
```

## Why a devlog

Specs say *what*. Devlog says *why*. They're complements, not substitutes. Specs get updated when reality diverges. Devlog records the divergence so future-you can re-derive the decision tree.
