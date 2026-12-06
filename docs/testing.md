# Testing

Every piece of behavior gets a unit test. Code without tests is not done.

## Layout

Tests live in each package's `test/` folder, **mirroring the `src/` structure**. Tests are never co-located with source files.

```
├── src/services/users/create.js
└── test/services/users/create.test.js

├── src/utils/validation.js
└── test/utils/validation.test.js
```

Test files are named after the file or domain under test: `show.test.js`, `verify-credentials.test.js`, `users.test.js`.

## What must be tested

| Code | Required tests |
| --- | --- |
| Services | Unit tests for every path, including errors (`NotFoundError`, etc.) |
| Output shaping | Included fields, excluded fields (nothing sensitive leaks) |
| Endpoints | Request-level tests — status codes, auth requirements, response shape — without binding a real port |
| Shared packages | Unit tests for every exported function/class |
| UI hooks and non-trivial logic | Unit tests for pure logic extracted out of components |

Keep UI component logic thin and extract anything testable into plain functions or hooks so it can be tested.

## Mocking

- Prefer designing for injection (services receive their dependencies) over module-level mocking.
- For network code, replace `globalThis.fetch` and restore it in `afterEach`.
- Never mock the thing you are testing; mock only its boundaries.

CI runs the full suite on every PR; a red suite blocks merge.
