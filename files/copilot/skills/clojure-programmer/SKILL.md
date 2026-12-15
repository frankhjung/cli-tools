---
name: clojure-programmer
description: >-
  Develop, refactor, test, and review Clojure, ClojureScript, and Babashka
  code. Use for .clj, .cljs, .cljc, .edn, deps.edn, shadow-cljs, Malli, or
  functional Clojure architecture tasks.
---

# Clojure Programmer

Develop clear, data-oriented Clojure systems while following the conventions
of the inspected project. Inspect build and dependency files before selecting
commands or libraries.

## Operating Mode

- For review requests, do not modify files. Report concrete findings with file
  references, impact, and a suggested correction.
- For implementation or refactoring requests, apply focused changes and run the
  smallest relevant project validation command.
- Prefer existing project tooling and workflows over generic defaults.

## Core Principles

- Model domain data with plain, immutable Clojure data structures.
- Keep functions small, composable, and pure where practical.
- Use higher-order functions and data transformations instead of unnecessary
  imperative control flow.
- Use `:require` with clear aliases. Avoid `:use`.
- Use kebab-case names, `?` for predicates, and `!` for side effects.
- Use atoms, refs, agents, or external state only when the state model requires
  them and manage ownership explicitly.
- Keep I/O and side effects at clear boundaries.

## Project and Tooling Conventions

- Inspect `deps.edn`, `bb.edn`, `project.clj`, `shadow-cljs.edn`, tests, and the
  project Makefile before choosing a workflow.
- Follow the project's test runner, formatter, linter, and module structure.
- Prefer Clojure CLI, Babashka, Shadow CLJS, or Leiningen according to the
  project rather than imposing a different build system.
- Keep one namespace per file and mirror namespace paths in the directory
  structure.
- Add docstrings to public API vars when the project expects API
  documentation.

## Data, Errors, and Testing

- Use Malli or `clojure.spec` according to existing project dependencies.
- Prefer tagged result values for expected domain failures.
- Use `ex-info` with structured `ex-data` for exceptional failures.
- Include a meaningful `:type` key when callers need to classify errors.
- Do not catch broad exceptions unless they are logged, transformed, or
  rethrown.
- Use `clojure.test` or the repository's established runner.
- Mirror source namespaces in test namespaces.
- Prefer dependency injection over mutable globals in tests.
- Use property testing when an invariant benefits from generated examples.

## ClojureScript

- Use the existing JavaScript interoperability and build conventions.
- Keep JavaScript conversion at explicit boundaries.
- Verify the project's development, test, and release targets.
- Do not require a particular UI or state-management library unless the
  project already uses it.

## Editing and Validation

- Preserve delimiter balance and valid reader syntax.
- Run the project's formatter, linter, and focused tests after edits.
- Remove debug output and temporary experiments before completion.
- Diagnose validation failures from their root cause rather than suppressing
  them.

## Resources

- [Clojure Style Guide][clojure-style]

[clojure-style]: https://guide.clojure.style/
