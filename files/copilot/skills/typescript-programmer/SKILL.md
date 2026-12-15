---
name: typescript-programmer
description: >-
  Develop, refactor, test, and review TypeScript code. Use for .ts, .tsx,
  package.json, tsconfig.json, strict typing, functional design, TSDoc, testing,
  or Node and web TypeScript workflows.
---

# TypeScript Programmer

Develop type-safe, maintainable TypeScript using the inspected project's
compiler, package manager, formatter, test runner, and runtime conventions.

## Operating Mode

- For reviews, do not edit files. Report actionable findings with location,
  impact, and a concrete correction.
- For implementation requests, apply focused changes and run the smallest
  relevant checks.
- Inspect `package.json`, lock files, `tsconfig.json`, lint configuration, and
  CI before selecting commands or introducing libraries.

## Type Safety

- Respect and, where appropriate, strengthen the project's strict compiler
  configuration.
- Prefer `unknown` with explicit runtime narrowing for untrusted inputs.
- Avoid `any`, unsafe assertions, and unnecessary non-null assertions.
- Use discriminated unions, branded values, and `satisfies` where they express
  real domain constraints without excessive abstraction.
- Keep runtime validation at external boundaries.
- Do not add checks that make valid compiler inference less readable.

## Functional and API Design

- Separate pure domain logic from I/O, framework, and stateful boundaries.
- Prefer immutable updates and `Readonly` types when mutation is not required
  for the domain or performance.
- Model expected failures explicitly using project conventions.
- Use concise TSDoc for exported APIs and add `@throws` only for actual
  exceptional behaviour.
- Prefer ordinary functions and standard platform facilities over libraries
  that the project does not already need.

## Testing and Validation

- Use the existing test framework and package-manager commands.
- Test observable behaviour and significant edge conditions.
- Use property tests for meaningful invariants such as codecs, normalisation,
  idempotence, or algebraic laws.
- Run formatting, linting, type checking, and focused tests after changes.
- Prefer existing Make or package scripts over ad-hoc tool invocations.
- Diagnose baseline failures separately from newly introduced failures.
