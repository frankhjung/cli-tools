# Article: Gemini and VS Code CLI Tools

This repository contains the source and build tooling for the article.

Read the article online:
[Frankly Speaking - CLI Tools](https://frankhjung.github.io/cli-tools/)

## Repository Structure

This repository contains the following main components:

- [cli-tools.md]: The primary markdown source file for the article.
- [gemini-readme.md]: Additional documentation on Gemini CLI extensions.
- [SKILLS.md]: Quick-start guide for installing and managing Agent Skills.
- [files/gemini/]: Ready-to-use assets for Gemini CLI, including template
  instructions ([GEMINI.md]), settings, [rules/], [gems/], and [skills/].
- [files/copilot/]: Dedicated GitHub Copilot agents
  ([files/copilot/agents/]) and skills ([files/copilot/skills/]). See
  [Copilot File Locations](files/copilot/README.md).
- [sync-gemini.sh]: Synchronises Gemini assets from the Antigravity Ansible
  role.
- [sync-copilot.sh]: Synchronises Copilot agents and skills from the VS Code
  Ansible role.
- [article.css] and [header-include.tex]: Styling and LaTeX header template for
  Pandoc HTML and PDF build output.
- [images/]: Image assets included in the article.

## Build (Make)

Requirements:

- Bash
- GNU Make
- [pandoc](https://pandoc.org/)
- `rsync`
- A TeX engine for PDF output, e.g.,
  [xelatex](https://www.overleaf.com/learn/latex/XeLaTeX)

Targets:

- `make` → builds HTML and PDF into the `public/` directory
- `make clean` → removes the `public/` directory
- `make help` → displays available Makefile targets
- `make sync-gemini` → synchronises Gemini assets from the Antigravity role
- `make sync-copilot` → synchronises Copilot agents and skills from the VS
  Code role
- `make install-gemini` → installs Gemini configuration, rules, and skills to
  `~/.gemini/`
- `make install-copilot` → installs Copilot skills to `~/.copilot/skills/` and
  agents to `~/.copilot/agents/`

## Output

- HTML: `public/index.html`
- PDF: `public/cli-tools.pdf`

## Pages

This article is published in these locations:

- [HTML Version](https://frankhjung.github.io/cli-tools/)
- [PDF Version](https://frankhjung.github.io/cli-tools/cli-tools.pdf)

See also my blog:

- [Frankly Speaking](https://frankhjung.blogspot.com/)

## Synchronise Gemini Files (`sync-gemini.sh`)

The [sync-gemini.sh] script is used to synchronise local Gemini assets in
`files/gemini/` with files from an Ansible AI role directory (defaulting to
`~/dev/ansible/debian/roles/antigravity/files`).

It creates a physical copy of each file and directory, preserving the directory
structure without creating symlinks or hardlinks.

### Usage

Run the script from the repository root (optionally specifying an alternative
source directory via `SYNC_SRC_BASE`):

```bash
./sync-gemini.sh
# or specify an alternative source directory:
SYNC_SRC_BASE=/path/to/role/files ./sync-gemini.sh
```

## Synchronise Copilot Files (`sync-copilot.sh`)

The [sync-copilot.sh] script synchronises `files/copilot/agents/` and
`files/copilot/skills/` from the VS Code role's `files/` directory (defaulting
to `~/dev/ansible/debian/roles/vscode/files`).

It uses the same physical-copy approach as the Gemini sync script.

```bash
./sync-copilot.sh
# or specify an alternative source directory:
SYNC_SRC_BASE=/path/to/role/files ./sync-copilot.sh
```

> [!IMPORTANT] The destination is an independent copy, so edits are local to
> this project and do not modify the original Ansible source files.

[cli-tools.md]: cli-tools.md
[gemini-readme.md]: gemini-readme.md
[SKILLS.md]: SKILLS.md
[files/gemini/]: files/gemini/
[files/copilot/]: files/copilot/
[files/copilot/agents/]: files/copilot/agents/
[files/copilot/skills/]: files/copilot/skills/
[GEMINI.md]: files/gemini/GEMINI.md
[rules/]: files/gemini/rules/
[gems/]: files/gemini/gems/
[skills/]: files/gemini/skills/
[sync-gemini.sh]: sync-gemini.sh
[sync-copilot.sh]: sync-copilot.sh
[article.css]: article.css
[header-include.tex]: header-include.tex
[images/]: images/
