# Freskey — Agent Instructions

## Read the docs first

Full conventions live in [`docs/`](docs/README.md). Before changing code, read [docs/coding-standards.md](docs/coding-standards.md) and the doc for what you are doing:

- [docs/planning.md](docs/planning.md) — **features**: plan in `plans/proposed/`, human approval, then `plans/approved/`
- [docs/testing.md](docs/testing.md) — test layout and requirements

## Hard rules

1. **Plan then build**: for features / multi-file behavior changes, write a plan in [`plans/proposed/`](plans/proposed/) (template [`plans/_template.md`](plans/_template.md)), list the **Areas** it touches, use **small reviewable phases**, and **wait for human approval** before moving to [`plans/approved/`](plans/approved/) and coding. See [docs/planning.md](docs/planning.md).
2. **Single responsibility**: one job per class/function. If describing it needs the word "and", split it.
3. **Reuse via inheritance**: push shared behavior into base classes and extend them instead of duplicating logic.
4. **Unit tests for everything**, in `test/` folders mirroring `src/` — a change without tests is incomplete.
5. **Minimal comments**: only non-obvious intent; never narrate code.
6. **Descriptive names**: full words, verbs for functions, no abbreviations.
7. **Flat folders**: max 3 levels below `src/`.

## Before you finish

Lint and tests must both pass from the repo root.
