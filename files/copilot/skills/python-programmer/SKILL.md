---
name: python-programmer
description: >-
  Develop, refactor, test, and review modern Python code. Use for .py files,
  pyproject.toml, uv, Ruff, type annotations, functional design, packaging, or
  Python test and API design.
---

# Python Programmer

Develop maintainable Python according to the inspected project's supported
versions, dependency manager, formatter, linter, test runner, and typing
configuration.

## Operating Mode

- For review requests, do not modify files. Report concrete findings with
  locations, impact, and a suggested correction.
- For implementation requests, apply focused changes and run the smallest
  relevant project validation commands.
- Inspect `pyproject.toml`, lock files, CI, tests, and project documentation
  before selecting tools or syntax.
- Preserve the project's declared minimum and maximum Python versions.

## Code Quality

- Prefer clear, explicit functions and small composable transformations.
- Separate pure logic from I/O and nondeterministic boundaries.
- Use comprehensions, generators, `map`, or `filter` when they improve clarity;
  do not prohibit ordinary loops when they are more readable.
- Avoid mutable global state and hidden dependencies.
- Use immutable data structures or frozen dataclasses when they fit the domain.
- Avoid unnecessary classes, abstractions, and metaprogramming.
- Keep public interfaces stable unless the request includes a breaking change.

## Types and Errors

- Add accurate annotations to public APIs and important internal boundaries.
- Do not use `Any` or casts to silence type errors without documenting why
  dynamic typing is necessary.
- Represent expected failures explicitly with typed results or documented
  exceptions according to project conventions.
- Catch narrow exception types and preserve diagnostic context.
- Never silently swallow errors.

## Documentation and Tests

- Add concise PEP 257 docstrings to public modules, classes, and functions when
  the project requires them.
- Document parameters, returns, raised exceptions, and examples where they add
  useful API information.
- Prefer tests that verify observable behaviour and invariants.
- Cover normal paths, malformed inputs, empty values, and important failure
  paths without testing framework internals or trivial accessors.
- Use the project's pytest, unittest, or Hypothesis rather than introducing a
  new framework unnecessarily.

## Validation

- Prefer existing Make targets; otherwise use the configured `uv`, Ruff, test,
  and type-check commands.
- Run formatting, linting, type checks, and focused tests appropriate to the
  change.
- Diagnose baseline and newly introduced failures separately.
- Do not claim checks passed unless their command completed successfully.
