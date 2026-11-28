---
name: clean-code
description: A framework of clean code guidelines and practices.
---

# Clean Code Skill

## Code Style

- **Functions:** 4-20 lines. Split if longer.
- **Files:** under 500 lines. Split by responsibility.
- **SRP**: One thing per function, one responsibility per module.
- **Names:** specific and unique. Avoid `data`, `handler`, `Manager`.
  Prefer names that return < 5 grep hits in the codebase.
- **Types:** explicit. No `any`, no `Dict`, no untyped functions.
- **DRY:** Extract shared logic into a function/module.
- **Guard clauses:** Early returns over nested ifs. Max 2 levels of indentation.
- **Explicit errors:** Exception messages must include the offending value and expected shape.

## Comments

- Keep your comments. Do not strip them during a refactor—they must carry
  intent and provenance.
- Write WHY, not WHAT. Skip `// increment counter` above `i++`. Do not comment on the obvious.
- Docstrings on public functions: intent + one usage example.
- Reference issue numbers or commit SHAs when a line exists because
  of a specific bug or upstream constraint.

## Tests

- Tests must run with a single command: `<project-specific>`.
- Every new function gets a test. Bug fixes get a regression test.
- Mock external I/O (API, DB, filesystem) with named fake classes,
  not inline stubs.
- Tests must be F.I.R.S.T: fast, independent, repeatable,
  self-validating, timely.

## Dependencies

- Inject dependencies through constructors or parameters, not globals or imports. Import or reference the concrete type only where wiring happens.
- Wrap third-party libs behind a thin interface owned by this project.

## Structure

- Prefer small focused modules over god files.
- Predictable paths: controller/model/view, src/lib/test, etc.

## Logging

- Structured JSON when logging for debugging / observability.
- Plain text only for user-facing CLI output.
