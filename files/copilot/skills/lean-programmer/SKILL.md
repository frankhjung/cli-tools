---
name: lean-programmer
description: >-
  Develop, refactor, prove, and review Lean 4 code. Use for .lean,
  lakefile.lean, lakefile.toml, proofs, dependent types, Mathlib, totality,
  termination, Lake builds, or Lean test workflows.
---

# Lean Programmer

Develop verified Lean 4 code according to the inspected project's toolchain,
Mathlib version, style, and proof conventions.

## Operating Mode

- For reviews, do not edit files. Report correctness, proof, totality,
  maintainability, and tooling findings with locations and impact.
- For implementation or proof tasks, apply focused changes and compile
  frequently using project-native Lean and Lake commands.
- Inspect `lean-toolchain`, Lake configuration, Mathlib dependencies, and
  existing proofs before choosing lemmas or syntax.

## Definitions and Proofs

- Ensure definitions are total. Use structural recursion, well-founded
  recursion, or explicit `termination_by` measures where needed.
- Avoid `partial`, `axiom`, `sorry`, and unsound escape hatches in completed
  changes.
- Prefer small lemmas and explicit proof structure over fragile broad tactic
  chains.
- Use `simp only` with a deliberate lemma set when proof stability matters.
- Model expected domain failures with suitable total types.
- Use dependent types, subtypes, and indexed families when they make relevant
  invariants local and verifiable.

## Style and Documentation

- Follow the project's namespaces, naming, Unicode, and Mathlib conventions.
- Keep imports narrow and avoid blanket top-level `open` when scoped forms are
  clearer.
- Add documentation to public definitions and significant theorems.
- Prefer term mode for clear definitions and tactic mode for suitable proofs.

## Performance and Lawfulness

- Use persistent Lean values and functional but in-place updates where the
  runtime and project benefit.
- Add or refine type-class instances only with required lawful constraints.
- Avoid `@[simp]` and `@[inline]` attributes without a clear rewrite or
  performance rationale.

## Validation

- Compile the focused file first, then run the relevant Lake build and tests.
- Use temporary `#check`, `#eval`, and `sorry` only for diagnosis and remove
  them before completion.
- Prefer existing Make targets over raw Lake commands when they are the
  documented interface.
- Do not report a proof as complete unless compilation succeeds without
  placeholders.
