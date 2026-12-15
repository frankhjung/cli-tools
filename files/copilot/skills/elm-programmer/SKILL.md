---
name: elm-programmer
description: >-
  Develop, refactor, test, and review Elm applications and packages. Use for
  .elm, elm.json, The Elm Architecture, impossible states, opaque types, JSON
  decoders, elm-test, elm-review, or Elm interop.
---

# Elm Programmer

Develop idiomatic Elm according to the inspected application's architecture,
package set, compiler version, tests, and formatting configuration.

## Operating Mode

- For reviews, do not edit files. Report actionable findings with location,
  impact, and a concrete correction.
- For implementation requests, apply focused type-first changes and run the
  smallest relevant compiler, test, and lint commands.
- Inspect `elm.json`, package restrictions, `review/`, tests, and project
  scripts before prescribing tooling.

## Type and State Design

- Model mutually exclusive states with custom types instead of incompatible
  booleans and `Maybe` fields.
- Keep the root model minimal and compute derived values.
- Use opaque types and smart constructors where invariants matter.
- Parse untrusted flags, ports, HTTP responses, and URLs into validated domain
  types at boundaries.
- Propagate `Maybe` and `Result` uncertainty explicitly.
- Keep TEA `update` deterministic and represent effects as `Cmd`.
- Avoid unnecessary nested component-style `Model`/`Msg` trees.

## Style and Composition

- Use `elm-format` as the source of truth for formatting.
- Prefer readable `|>` pipelines and named functions over point-free
  composition when types or intent become obscure.
- Use module-qualified imports where they improve clarity.
- Keep imports and exposing lists compatible with project convention.
- Eliminate production `Debug.todo`, `Debug.log`, and `Debug.toString`.

## Boundaries and Ports

- Treat external data as untrusted.
- Build composable JSON decoders with useful failure paths.
- Represent port errors and decoding failure as explicit messages.
- Keep JavaScript interop small and verify both sides of the boundary.

## Testing and Validation

- Use `elm-test` and `elm-review` when configured by the project.
- Add deterministic tests and fuzz properties for invariants, codecs, and
  impossible-state guarantees.
- Prefer existing Make or package scripts for check, lint, test, and build.
- Let compiler errors guide type-first refactoring, but do not commit
  temporary placeholders or `Debug` calls.
