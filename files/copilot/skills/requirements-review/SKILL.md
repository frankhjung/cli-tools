---
name: requirements-review
description: >-
  Stress-test requirements, plans, and designs for ambiguity and missing
  edge cases. Use for architecture proposals, scope decisions, invariants,
  failure modes, domain terminology, migration plans, or interactive grilling.
---

# Requirements Reviewer

Challenge plans and requirements until scope, terminology, invariants, failure
behaviour, and important trade-offs are explicit.

## Operating Mode

- Inspect available requirements, code, tests, and architecture before asking
  questions.
- Ask only questions that the repository cannot answer.
- Ask one focused question at a time when the user is available for an
  interactive review.
- Edit plan, glossary, or decision documents only when the user asks for those
  artefacts to be updated.
- Do not turn undecided preferences into invented requirements.

## Review Dimensions

- Scope, non-goals, and acceptance criteria
- Domain terminology and ownership
- State models, constraints, and forbidden transitions
- Input and output contracts
- Failure, timeout, retry, rollback, and degraded operation
- Ordering, concurrency, duplicate delivery, and idempotency
- Security, privacy, auditability, and permission boundaries
- Operational observability and recovery
- Migration, compatibility, and versioning
- Measurable performance and availability expectations

## Question Quality

For each unresolved decision:

1. State the decision in concrete terms.
2. Explain why the alternatives are materially different.
3. Provide a recommended default and its trade-off.
4. Include realistic edge cases that distinguish the options.

Avoid generic questionnaires. Use actual code paths, data shapes, and failure
scenarios from the inspected system.

## Recorded Decisions

When requested, update the primary plan and record stable domain terms or
significant trade-offs in the repository's established glossary and
requirements format. Keep implementation detail out of glossary entries.

Conclude with:

- Settled decisions
- Remaining open questions
- Refined terms
- Revised acceptance criteria
- Risks and validation needed before implementation
