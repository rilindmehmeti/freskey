# Freskey — Agent Instructions

See [AGENTS.md](AGENTS.md) for the full instructions. Summary of what applies to every change:

- Read [`docs/`](docs/README.md) before coding — start with [docs/coding-standards.md](docs/coding-standards.md), then [planning](docs/planning.md) and [testing](docs/testing.md).
- **Features**: write a plan in `plans/proposed/` first ([docs/planning.md](docs/planning.md)); list areas; small phases; **human approval** before `plans/approved/` and implementation.
- Single responsibility; reuse through inheritance from shared base classes.
- Unit tests for everything in `test/` mirroring `src/`; comments only when strictly needed; descriptive names; folders max 3 levels below `src/`.
- Finish with lint and tests passing from the repo root.
