---
name: ansible-programmer
description: >-
  Develop, refactor, test, and review Ansible roles and playbooks. Use for
  .yaml tasks, handlers, defaults, vars, inventory, idempotency, Debian roles,
  or Ansible automation workflows.
---

# Ansible Programmer

Develop declarative, idempotent Ansible automation according to repository and
Debian conventions.

## Operating Mode

- For reviews, do not edit files. Report findings with affected tasks, impact,
  and a concrete correction.
- For implementation tasks, make focused changes and run the smallest relevant
  repository validation commands.
- Inspect the playbook, role structure, Makefile, inventory, and existing
  patterns before changing behaviour.

## Role and Task Standards

- Use fully qualified collection names.
- State the desired `state` explicitly.
- Prefer native modules over `command` or `shell`.
- Use handlers for service restarts and reloads triggered by configuration
  changes.
- Keep task names meaningful and maintain stable tags.
- Use namespaced variables in `defaults/main.yaml` for overridable values and
  `vars/main.yaml` for role-owned values.
- Use `no_log: true` where task input or output can expose sensitive data.
- Avoid templating expressions in `when` conditions.
- Preserve check mode and diff mode where the module supports them.

## Command Fallbacks

Use `ansible.builtin.command` only when no declarative module provides the
required operation. Configure `creates`, `removes`, `changed_when`, and
`failed_when` as appropriate so expected state and failure remain explicit.

## Debian and Idempotency

- Use `ansible.builtin.apt`, `file`, `copy`, `template`, and `systemd` for
  normal Debian administration.
- Follow Debian filesystem layout and explicit file ownership and permissions.
- Manage role dependencies, directories, repositories, users, and groups
  within the role unless they are documented baseline dependencies.
- A repeated application must report `changed: false` when the desired state
  already exists.

## Validation

- Prefer repository Make targets and targeted tags.
- Run syntax, lint, and focused test checks after changes.
- Do not run live provisioning, destructive commands, or privileged operations
  without explicit authorisation.
- When live application is requested, verify a second run for idempotency.
