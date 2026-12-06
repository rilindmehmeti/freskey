# Coding Standards

These rules apply to **all** code in the repository. They are requirements, not suggestions.

## Single responsibility

Every class, service, and function does exactly one job.

- Each use-case is its own **service class** in its own file (`services/users/create.js` → `CreateUserService`). If a service needs the word "and" to describe what it does, split it.
- **One exported service class per file** under `services/` — never two `…Service` classes in the same module.
- **Utils vs services:** pure/shared domain helpers go in `utils/<domain>.js`, not under `services/`. Cross-cutting non-domain helpers go in `lib/`.
- Service entry points stay thin: happy path only. Input/state guards live in same-file private `assert…` / `require…` helpers, or in `utils/<domain>.js` when reused.
- Code that handles transport (HTTP, CLI, UI events) translates input into use-case calls and back — no business logic there.
- Code that shapes output does no data fetching or business decisions.
- A function that needs the word "and" to describe what it does should be two functions.

## Grouping

Do not put mixed domains inside a single god-file. Only genuinely cross-cutting code goes in `lib/` (per app) or a shared package (cross-app).

## Reuse through inheritance

Do not duplicate logic across domains — push shared behavior into a base class and extend it.

- Keep base classes in `lib/`.
- Shared **non-domain** helpers also live in `lib/` (e.g. `pagination.js`). If the same helper is needed in two places, extract it there — never duplicate local copies. Prefer named modules by concern over a catch-all `utils.js`.
- Before writing a helper, check whether a base class or `lib/` already provides it, or should provide it.
- Expected failures throw dedicated error classes (`NotFoundError`, `ValidationError`, ...) from a shared base error — never a plain `Error`.

## Comments

Write comments only when strictly needed.

- Comment non-obvious intent, trade-offs, or constraints the code cannot express.
- Never narrate what the code does (`// increment counter`, `// return the user`).
- Never leave commented-out code.
- JSDoc on public functions of shared packages is welcome, but keep it to signatures — no essays.

## Naming

Names must be clear and descriptive. Optimize for the reader, not the writer.

- Functions and use-case entry points are verbs: `execute`, `parsePagination`, `verifyCredentials`.
- Variables and classes are descriptive nouns: `paginatedUsers`, `CreateUserService`.
- Booleans read as predicates: `isValidEmail`, `hasMembers`.

## Folder structure

Keep folder trees flat. Maximum 3 levels below `src/`.

```
Good:  src/services/users/create.js
Good:  src/utils/billing-periods.js
Bad:   src/services/users/internal/helpers/...
Bad:   src/services/subscriptions/billing-helpers.js  (utils-only under services/)
Bad:   two `export class …Service` in one services file
```

## Formatting and linting

- Formatting basics are set in [`.editorconfig`](../.editorconfig): UTF-8, LF, 2-space indent, final newline.
- Lint must pass with zero warnings introduced by your change.
- Module system: ESM (`import`/`export`) everywhere, except config files that tooling requires as CommonJS.

## Testing

Unit tests are mandatory for every code change. See [testing.md](testing.md).
