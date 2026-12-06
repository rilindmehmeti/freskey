# Planning (agents)

Freskey uses written, human-approved plans before feature work. Plans live under [`plans/`](../plans/README.md).

## Rule

For any **feature**, **non-trivial change**, or **multi-file behavior change**:

1. **Write a plan first** in `plans/proposed/` (copy [`plans/_template.md`](../plans/_template.md)).
2. **Stop and wait** for explicit human approval. Do not start implementation while the plan is only in `proposed/`.
3. After approval, **move** the file to `plans/approved/`, set status to `approved` (then `in-progress` while coding).
4. Implement **one small phase at a time**. Prefer pausing between phases when the human asked for phased review.
5. Update the plan checklists as phases complete; set status `done` when finished.

**Do not** invent approval. Phrases like “looks good”, silence, or “continue” about unrelated topics are not approval of a plan. Approval means the human clearly accepts **that** plan (e.g. “approved”, “LGTM on the plan”, “move to approved and start phase 1”).

## When a plan is required

| Required | Not required (still keep changes small) |
| --- | --- |
| New user-facing capability | Typo / copy-only fixes |
| New or changed API endpoints | One-line bugfix with obvious cause |
| UI flows across screens | Docs-only edits the human asked for directly |
| Auth, data model, devops topology | Following an **already approved** plan’s next phase |
| Work spanning more than one app or package | |

If unsure, write a short plan anyway.

## Areas (required section)

Every plan must state which parts of the repo it touches (each app, package, `devops`, `docs`). Use the Areas table in the template. For each phase, repeat which areas that phase touches so reviewers can skim by surface.

## Small phases

Phases must be easy to review:

- One clear deliverable per phase (e.g. “list endpoint + tests”, not “whole feature”).
- Prefer ordering: shared packages / data model → backend → frontends → polish/docs.
- Each phase lists **Tests**, **Done when**, and an exact **Files** list.
- Avoid phases that mix unrelated areas unless the slice is tiny and inseparable.
- If a phase grows large while implementing, split it and update the plan before continuing.

### Files list (required)

Every phase must declare paths the phase will touch, grouped by area when helpful:

| Marker | Meaning |
| --- | --- |
| `add` | New file |
| `change` | Existing file edited |
| `delete` | File removed |

Example:

```markdown
- **Files:**
  - `add` — `src/services/users/update.js`
  - `change` — `src/routes/users.js` — wire PATCH
```

Do not hand-wave (“update users feature”); name the files. If discovery during implementation adds files, update the plan before continuing.

## Folders

- [`plans/proposed/`](../plans/proposed/) — drafts; no implementation yet
- [`plans/approved/`](../plans/approved/) — source of truth for work in progress or done

Naming: `YYYY-MM-DD-short-kebab-title.md`.

**Local only:** files inside `proposed/` and `approved/` are gitignored. Do not commit plan content. The shared template is [`plans/_template.md`](../plans/_template.md).

## After approval

Follow [coding-standards](coding-standards.md) and [testing](testing.md). Finish with lint and tests passing from the repo root.
