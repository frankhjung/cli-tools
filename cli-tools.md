---
title: CLI Tools (Gemini CLI and GitHub Copilot CLI)
description: Ready-to-copy assets for Gemini CLI and GitHub Copilot CLI.
---

This repo is a set of ready-to-copy assets for working with Gemini CLI:

- Project instructions (`GEMINI.md`)
- Gemini CLI settings (`.gemini/settings.json`)
- Skills (`.gemini/skills/**/SKILL.md`)

See also:

- [gemini-readme.md](gemini-readme.md) for extra Gemini CLI notes
  (extensions, Conductor, etc.).
- [SKILLS.md](SKILLS.md) for a quick-start guide to installing and managing
  Agent Skills.

A smaller section at the end covers GitHub Copilot CLI.

## Install

For installation see the following:

- Gemini CLI: [Gemini CLI Website](https://geminicli.com/)
- GitHub Copilot CLI (via GitHub CLI):
  [GitHub CLI Documentation](https://docs.github.com/)

## Quick Start (Gemini CLI)

### Start a context-aware session

Run Gemini CLI from the root of the project you want it to work on:

```bash
cd /path/to/your/project
gemini
```

### Common tasks - Gemini

Use natural language prompts (or your own `/commands` if configured).

- Understand a repo:
  - "Summarise this repository: main components and entry points."
- Explain code:
  - "Explain what `src/foo/bar.ts` does and how it's used."
- Plan work before coding:
  - "/plan Add caching to the API client and tests"
- Review a doc:
  - "Review this markdown for clarity and broken links: ..."

Tip: if your Gemini CLI setup supports shell passthrough, you can run commands
from inside a session (commonly via `!<command>`). If unsure, use `help` or
`/help` in the CLI.

## Use These Assets With Gemini CLI

The templates in this repo live under `files/gemini/` and are meant to be copied
into either:

- a specific project (recommended), or
- your user config (if you want them everywhere).

### Option A (recommended): project-local setup

From your target project directory:

```bash
export CLI_TOOLS_DIR=/path/to/this/repo

mkdir -p .gemini/skills

# Project instructions (loaded when you run `gemini` in this folder)
cp "$CLI_TOOLS_DIR/files/gemini/GEMINI.md" ./GEMINI.md

# Gemini CLI settings for this project
cp "$CLI_TOOLS_DIR/files/gemini/settings.json" ./.gemini/settings.json

# Skills (discovered by Gemini CLI)
cp -r "$CLI_TOOLS_DIR/files/gemini/skills/"* ./.gemini/skills/
```

What you get:

- Instructions: `GEMINI.md`
- Settings: `.gemini/settings.json`
- Skills: `.gemini/skills/**/SKILL.md`

### Option B: user-wide skills

Gemini CLI can also discover skills from a user directory.

```bash
export CLI_TOOLS_DIR=/path/to/this/repo

mkdir -p ~/.gemini/skills
cp -r "$CLI_TOOLS_DIR/files/gemini/skills/"* ~/.gemini/skills/
```

Gemini skill precedence is typically:

1. Project skills: `.gemini/skills/`
2. User skills: `~/.gemini/skills/`
3. Extension skills

If multiple skills share the same name, project-local skills win.

### Included Gemini Skills

These ship as templates in `files/gemini/skills/`:

- `ansible-programmer`
- `architecture-review`
- `blog-banner-creator`
- `blog-editor`
- `clojure-programmer`
- `dokuwiki-editor`
- `elm-programmer`
- `gnur-programmer`
- `haskell-programmer`
- `lean-programmer`
- `makefile-programmer`
- `markdown-editor`
- `python-programmer`
- `requirements-review`
- `shell-programmer`
- `typescript-programmer`

See also: `files/gemini/gems/` for reusable prompt “gems”.

## Quick Start (GitHub Copilot CLI)

Copilot CLI is typically exposed via GitHub CLI as `gh copilot`.

### Common Tasks - Copilot

```bash
# Ask for a command suggestion
gh copilot suggest "find large files in this repo"

# Explain a command you don’t understand
gh copilot explain "tar -xzf archive.tgz -C /usr/local"

# Discover what else is available
gh copilot --help
gh copilot suggest --help
gh copilot explain --help
```

### About agents and skills for Copilot

The Copilot CLI itself does not typically consume agent persona files. If you
are using Copilot Agents, for example in VS Code, this repository includes
dedicated agents in `files/copilot/agents/` and skills in
`files/copilot/skills/`.

Install them to your personal Copilot folders via Make:

```bash
make install-copilot
# installs to ~/.copilot/agents/ and ~/.copilot/skills/
```

Alternatively, copy them into `.agents/skills/` in your project or globally
to `~/.agents/skills/` to follow the open cross-agent standard.

The repository copies are synchronised from the VS Code Ansible role with
`./sync-copilot.sh`. Gemini assets use the separate `./sync-gemini.sh` script.

### Included Copilot Skills

These ship in `files/copilot/skills/`:

- `ansible-programmer`
- `blog-banner-creator`
- `blog-writer`
- `clojure-programmer`
- `dokuwiki`
- `elm-programmer`
- `gnur-programmer`
- `haskell-programmer`
- `lean-programmer`
- `makefile-programmer`
- `markdown-editor`
- `python-programmer`
- `requirements-review`
- `shell-programmer`
- `typescript-programmer`
