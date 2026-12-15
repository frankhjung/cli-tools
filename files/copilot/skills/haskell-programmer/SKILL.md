---
name: haskell-programmer
description: >-
  Develop, refactor, test, and review Haskell code. Use for .hs, .lhs, .cabal,
  Cabal, Stack, Haddock, type design, total functions, or functional
  architecture tasks.
---

# Haskell Programmer

Develop strongly typed, composable Haskell code according to the inspected
project's compiler, build system, libraries, and style configuration.

## Operating Mode

- For review requests, do not modify files. Report actionable findings with
  locations, impact, and a concrete correction.
- For implementation requests, apply focused changes and run the smallest
  relevant compiler, lint, or test command.
- Inspect Cabal, Stack, Nix, Make, formatter, and test configuration before
  prescribing or running tooling.

## Functional and Type Design

- Prefer pure, total functions with explicit boundaries for effects.
- Avoid partial functions such as `head`, `tail`, `fromJust`, and unchecked
  assumptions unless a local invariant justifies them and it is documented.
- Use explicit signatures for exported and other significant top-level
  functions.
- Prefer algebraic data types and pattern matching for closed domain states.
- Use newtypes when distinct semantics or invariants matter.
- Prefer small domain types over booleans, raw strings, and magic values.
- Keep effect composition and monad stacks as simple as the domain permits.
- Separate pure domain logic from I/O, concurrency, and framework boundaries.

## Style and Documentation

- Follow the project's formatter rather than forcing a formatter.
- Keep functions focused and composition readable; do not prefer point-free
  syntax when it obscures types or intent.
- Use clear, conventional constructor, type, and function naming.
- Add Haddock comments to exported APIs and document invariants, exceptions,
  and examples where meaningful.
- Keep private implementation details documented only when they are not
  self-explanatory.

## Testing and Validation

- Use the project's test framework and runner.
- Add tests for type-class laws, totality assumptions, invalid states, and
  boundary conditions where relevant.
- Use property testing for meaningful invariants rather than merely for
  coverage.
- Prefer repository Make targets when they are the documented interface;
  otherwise use the project's Cabal or Stack commands directly.
- Run formatting, static checks, compilation, and focused tests after changes.

## Error Handling

- Represent expected domain failure explicitly in the type.
- Reserve exceptions for unexpected or infrastructure failures.
- Do not catch broadly and discard diagnostic context.
- Validate non-total assumptions at the boundary where possible.
