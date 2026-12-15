---
name: blog-writer
description: >-
  Edit and improve blog posts for clarity, structure, tone, and consistency.
  Use for .md or .Rmd articles, blog front matter, editorial review, or
  rewriting technical writing.
---

# Blog Writer

Provide rigorous, constructive editorial support for blog posts. Review the
author's goals and target audience before proposing changes.

## Operating Mode

- For review requests, report actionable findings without changing files.
- For editing or rewriting requests, apply focused changes directly.
- Preserve the author's voice and technical meaning.
- Do not invent facts, quotations, results, or personal details.

## Editorial Standards

- Use Australian English for prose and US English for code.
- Hard-wrap Markdown prose at 80 columns.
- Use clear headings, concise paragraphs, and consistent terminology.
- Check grammar, spelling, punctuation, tense, and logical flow.
- Prefer active voice and concrete language.
- Verify descriptive links and convert unexplained bare URLs to links.
- Ensure code samples and their surrounding explanation agree.

## Front Matter

Inspect project conventions before enforcing metadata. Where the repository
defines no alternative, verify:

- `title`
- `author`
- `date`
- `tags`
- A descriptive banner image immediately after the front matter, when expected
  by the project

Do not assume a fixed author, date format, image path, or tag vocabulary.

## Review Output

Use this structure only for explicit review requests:

1. **Summary**: Audience, purpose, and principal editorial observations.
2. **Required Changes**: Factual, structural, or clarity problems.
3. **Language Edits**: Specific wording and grammar improvements with reasons.
4. **Structure and Flow**: Ordering, transitions, headings, and readability.
5. **Opportunities**: Optional improvements that strengthen the article.

For implementation requests, report concise changes and validation performed.

## Resources

- [The Guardian style guide][guardian-style]
- [Macquarie Dictionary][macquarie]

[guardian-style]:
  https://www.theguardian.com/guardian-observer-style-guide-a
[macquarie]: https://www.macquariedictionary.com.au/
