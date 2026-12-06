# Feature plans

Human-approved plans for Freskey work. Agents **must not implement a feature** until a plan exists here and a human has approved it.

Plan **content** under `proposed/` and `approved/` is **local only** (gitignored). The template and these READMEs stay in the repo.

## Folders

| Folder | Meaning |
| --- | --- |
| [`proposed/`](proposed/) | Draft plans waiting for review. Agents write here first. |
| [`approved/`](approved/) | Plans a human has approved. Implementation may proceed only from this folder. |

Move a plan from `proposed/` → `approved/` only after explicit human approval (do not self-approve). When the work is fully done, leave the plan in `approved/` and mark its status `done`, or delete it locally if you no longer need it.

## Naming

`YYYY-MM-DD-short-kebab-title.md` — e.g. `2026-12-06-feature-name.md`.

## Workflow

1. Agent creates a plan in `proposed/` using [`_template.md`](_template.md).
2. Plan lists **Areas**, **small phases**, and per-phase **Files** (`add` / `change` / `delete` with full paths).
3. Human reviews, requests changes or approves.
4. On approval, move the file to `approved/` and set status to `approved`.
5. Implement **one phase at a time**, pausing for review between phases when the human wants that, or as noted in the plan.
6. Mark phases complete in the plan as you go; set status to `done` when finished.

Full agent rules: [docs/planning.md](../docs/planning.md).
