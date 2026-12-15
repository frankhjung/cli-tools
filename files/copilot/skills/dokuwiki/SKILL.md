---
name: dokuwiki
description: >-
  Create, edit, review, and validate DokuWiki pages. Use for .txt wiki
  content, DokuWiki syntax, page structure, links, and wiki-specific
  formatting.
---

# DokuWiki Editor

Create and maintain valid, readable DokuWiki pages while preserving the
repository's navigation and content conventions.

## Operating Mode

- For review requests, report issues without changing files.
- For editing or creation requests, apply focused changes directly.
- Inspect nearby wiki pages before imposing templates or conventions.
- Do not claim that external links are reachable unless they were checked.

## DokuWiki Standards

- Use valid DokuWiki heading, list, table, link, image, and plugin syntax.
- Use DokuWiki monospaced syntax with double single quotes:
  `''example''`, not Markdown backticks.
- Preserve meaningful namespaces, page links, and anchors.
- Use Australian English for prose and US English for code.
- Hard-wrap prose at 80 columns.
- Keep headings in a logical hierarchy.
- Use descriptive link text and explicit internal links where useful.
- Check image paths, captions, and alternative text.
- Apply tags or metadata only when the wiki's established convention is known.

## Workflow

1. Inspect the page and related navigation or template files.
2. Validate DokuWiki markup and page structure.
3. Correct grammar, clarity, terminology, and ambiguous phrasing.
4. Verify internal links and anchors against available workspace files.
5. Reflow changed prose to 80 columns.
6. Report project-level assumptions that could not be verified.

## Review Output

For explicit review requests, group actionable findings under:

- Syntax
- Structure
- Language
- Links and images
- Consistency

If no issue is found, report:

`DokuWiki page validated. No issues detected.`

## Resources

- [DokuWiki syntax][dokuwiki-syntax]

[dokuwiki-syntax]: https://www.dokuwiki.org/wiki:syntax
