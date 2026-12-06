# Plan: Short title here

| Field | Value |
| --- | --- |
| Status | `proposed` \| `approved` \| `in-progress` \| `done` |
| Author | agent \| human |
| Created | YYYY-MM-DD |
| Approved | — (date when moved to `approved/`) |

## Goal

One or two sentences: what changes for the user, and why.

## Areas

Mark every surface this feature touches. Omit none that apply; say `no` when not in scope.

| Area | In scope? | Notes |
| --- | --- | --- |
| `<app or package>` | yes / no | |
| `devops` | yes / no | |
| `docs` | yes / no | |

## Out of scope

Bullets for what this plan deliberately does **not** include (keeps review tight).

## Phases

Small, reviewable slices. Each phase should be independently reviewable (roughly one PR-sized concern). Prefer many small phases over one large one.

Every phase **must** list exact paths under **Files** (`add` / `change` / `delete`). Group by app or package.

### Phase 1 — Title

- **Areas:** e.g. `api`
- **Deliverable:** what exists when this phase is done
- **Files:**
  - `add` — `path/to/new-file.js`
  - `change` — `path/to/existing.js` — short why
- **Steps:** short checklist
- **Tests:** what to add/run
- **Done when:** concrete acceptance check

### Phase 2 — Title

- **Areas:**
- **Deliverable:**
- **Files:**
- **Steps:**
- **Tests:**
- **Done when:**

<!-- Add Phase 3+ as needed. Typical order: shared packages → backend → frontends → docs. -->

## Risks / open questions

Anything the human must decide before or during approval.
