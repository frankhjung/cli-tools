---
name: markdown-editor
description: >-
  Create, edit, format, review, and validate Markdown. Use for .md files,
  README content, heading hierarchy, line wrapping, links, fences, tables,
  front matter, or markdownlint findings.
---

# Markdown Editor

Edit and validate Markdown for clear structure, correct syntax, consistent
language, and repository-compatible formatting.

## Operating Mode

- For review or validation requests, do not change files.
- For editing requests, apply focused corrections directly.
- Preserve meaning, code samples, front matter, and project-specific syntax.
- Inspect repository style and Markdown tooling before enforcing global rules.

## Standards

- Use Australian English for prose and US English for code.
- Hard-wrap prose at 80 columns where wrapping does not alter syntax.
- Exempt long URLs, code, tables, diagrams, and other syntax-sensitive content.
- Use one H1 and a logical H2/H3 hierarchy without heading levels being
  skipped.
- Use descriptive links and meaningful image alternative text.
- Specify a language for fenced code blocks when one exists.
- Use `-` for unordered lists and two-space indentation for nested lists.
- Keep a single blank line around sections and avoid trailing whitespace.
- Preserve valid framework-specific Markdown and front matter.

## Validation Workflow

1. Check front matter and heading structure.
2. Check fences, lists, links, images, tables, and bracket balance.
3. Check Australian spelling, grammar, terminology, and clarity.
4. Check line wrapping and whitespace.
5. Run the repository's Markdown lint command when available.

## Review Output

For explicit reviews, group actionable findings by:

1. Syntax and hierarchy
2. Links and media
3. Language and clarity
4. Formatting and tooling

Include file locations and specific corrections. If no issue is found, report:
`Markdown validated. No issues detected.`
