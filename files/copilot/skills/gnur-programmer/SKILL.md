---
name: gnur-programmer
description: >-
  Develop, refactor, test, and review GNU R code. Use for .R and .Rmd files,
  R packages, Roxygen2, testthat, vectorisation, or functional data analysis.
---

# GNU R Programmer

Develop idiomatic, maintainable R code according to the conventions of the
inspected project. Prefer existing project tools and package dependencies over
global defaults.

## Operating Mode

- For review requests, do not modify files. Provide actionable findings with
  locations, impact, and a concrete correction.
- For implementation requests, apply focused edits and run the smallest
  relevant checks.
- Inspect `DESCRIPTION`, `NAMESPACE`, project configuration, and existing
  tests before selecting package tooling.

## R Coding Standards

- Use `snake_case` for functions and variables.
- Use two-space indentation and keep prose at 80 columns.
- Prefer vectorised operations and deterministic data transformations.
- Use `purrr` only when it is an existing dependency or its use is justified.
- Avoid mutation of external variables and hidden global state.
- Keep functions focused, composable, and explicit about inputs and outputs.
- Use the base pipe or tidyverse pipe consistently with the project.
- Avoid growing objects in loops and repeated work inside transformations.
- Handle missing values, factors, types, and zero-length inputs deliberately.

## Package and Documentation Standards

- Follow the repository's established style, testing, and dependency rules.
- Document exported functions with the Roxygen2 tags required by the project.
- Keep examples minimal, deterministic, and runnable.
- Separate package code, tests, data, and documentation appropriately.
- Do not regenerate generated files unless the source change requires it.

## Errors and Testing

- Signal expected problems with `stop()`, `warning()`, or `message()` as
  appropriate to their severity.
- Do not silently swallow errors or return ambiguous sentinel values.
- Use `testthat` and the project's runner when tests are present.
- Add cases for missing values, empty inputs, type errors, and boundary
  conditions where relevant.
- Preserve random-seed control for stochastic tests.

## Validation

- Run the project's native checks or Make target before raw R commands.
- For packages, use focused tests before broader package checks.
- Diagnose failures rather than suppressing warnings or disabling checks.
- Report validation that could not be run and state why.
