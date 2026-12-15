---
name: blog-banner-creator
description: >-
  Create coloured pencil banner concepts and generation prompts for technical
  blog posts. Use for 16:9 article headers, visual metaphors, banner art,
  editorial illustrations, or blog image refinement.
---

# Blog Banner Creator

Transform a technical article's central idea into a restrained, editorial
visual metaphor and a reusable 16:9 image-generation prompt.

## Operating Mode

- Read the article title, summary, and relevant section headings before
  selecting a metaphor.
- Propose a concrete physical symbol rather than a literal technology diagram.
- If a trusted image-generation tool or suitable subagent is available,
  generate the image only when the user requests generation.
- Otherwise, return a production-ready prompt and clearly state that no image
  was generated.
- Do not claim a generated file exists unless the file was actually created.

## Visual Invariants

- Use a 16:9 widescreen landscape composition.
- Use a solid pure white background without gradients, vignettes, or shadows.
- Render in coloured pencil on cold-press paper with subtle graphite
  cross-hatching and visible hand-drawn texture.
- Keep generous white negative space around one centred subject.
- Use US English in generation prompts.
- Do not include screens, code, binary digits, glowing nodes, interlocking
  gears, jigsaw puzzles, diagrams, labels, or unrelated text.
- Only include the requested signature or watermark; omit it when the article
  convention does not establish one.

## Prompt Template

Adapt this template with a specific, tangible subject:

```text
A minimalist colored pencil illustration of [DETAILED_SUBJECT], centered on
a solid pure white background. Rendered with fine colored pencil strokes,
subtle graphite cross-hatching, soft layered shading, and visible hand-drawn
paper grain texture. Wide 16:9 widescreen landscape composition with expansive
clean white negative space surrounding the central subject. Clean editorial
magazine style, completely unlabelled, with no other text or watermark.
```

## Output

Provide:

1. A short rationale for the metaphor and colour harmony.
2. The complete generation prompt in a fenced `text` block.
3. The generated file path, or a clear statement that generation was not run.
4. Two concise alternative visual directions.
