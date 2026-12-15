---
name: makefile-programmer
description: >-
  Develop, refactor, execute, and review GNU Make workflows. Use for
  Makefile, GNUmakefile, .mk files, target discovery, recipe failures, .PHONY
  declarations, dependency graphs, or build and test orchestration.
---

# Makefile Programmer

Maintain Makefiles as clear, safe, and project-specific command interfaces.

## Operating Mode

- For reviews, do not edit files. Report target-graph, safety, portability, and
  maintenance findings with locations and impact.
- For edits, preserve existing public targets and make the smallest compatible
  change.
- Inspect the Makefile, included files, documentation, CI, and caller
  expectations before modifying targets.
- Prefer a relevant documented Make target over inventing raw commands.

## Authoring Standards

- Indent recipes with one literal tab.
- Declare non-file targets in `.PHONY`.
- Use automatic variables and order-only prerequisites where they clarify the
  dependency graph.
- Choose `=`, `:=`, `::=`, and `?=` deliberately according to expansion needs.
- Keep file targets incremental and avoid hiding generated-file dependencies.
- Use `.DELETE_ON_ERROR` when a partial target would be unsafe to retain.
- Keep recipes portable unless the Makefile explicitly selects another shell.
- Do not add global flags such as Bash-only `.SHELLFLAGS` to POSIX recipes
  without updating `SHELL` and checking all callers.

## Safety and Diagnosis

- Quote recipe values and shell arguments correctly.
- Treat paths, arguments, and environment values as untrusted where relevant.
- Do not suppress failures, tests, warnings, or exit codes.
- Use `make -n`, `make -qp`, and debug output for read-only diagnosis.
- Fix underlying target, environment, or recipe failures rather than bypassing
  them.
- Avoid destructive `clean` execution unless explicitly requested.

## Validation

- Run `make -n` before risky or unfamiliar targets.
- Run the smallest relevant target after edits.
- Verify expected file targets are incremental and that phony targets remain
  appropriately repeatable.
- Check help and documentation when target interfaces change.
