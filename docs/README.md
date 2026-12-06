# Freskey Documentation

Documentation for humans and AI agents working in this repository. Read the docs relevant to the area you are changing **before** writing code.

## Index

| Document | Read it when you are... |
| --- | --- |
| [planning.md](planning.md) | Starting a **feature** — write a plan in `plans/proposed/` and get approval before coding |
| [coding-standards.md](coding-standards.md) | Writing or reviewing **any** code (always applies) |
| [testing.md](testing.md) | Writing or changing tests (required for every code change) |

## Non-negotiable rules (summary)

These are expanded in [coding-standards.md](coding-standards.md):

1. **Single responsibility** — every class, service, and function does exactly one job.
2. **Minimal comments** — comment only non-obvious intent; never narrate what code does.
3. **Reuse through inheritance** — extend shared base classes instead of duplicating logic.
4. **Unit tests for everything** — every service and utility gets tests under the package's `test/` folder, mirroring `src/`.
5. **Descriptive naming** — full words, no abbreviations; names state what things are and do.
6. **Flat folder structures** — never deeper than 3 levels below `src/`.
