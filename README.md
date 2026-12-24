# Career Match Navigator (CMN): job search and tailored CV

**Searches jobs, tailors your CV without inventing facts and tracks applications. Your data stays on your computer.**

[![verificar](https://github.com/felipeleaos/cmn-career-match-navigator/actions/workflows/verificar.yml/badge.svg)](https://github.com/felipeleaos/cmn-career-match-navigator/actions/workflows/verificar.yml) [![release](https://img.shields.io/github/v/release/felipeleaos/cmn-career-match-navigator)](https://github.com/felipeleaos/cmn-career-match-navigator/releases) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Version 0.0.1, always under construction.** It keeps changing and improving; suggestions are welcome.

[Português](README.pt-BR.md)

## Install

**Inside Claude Code**, copy one line at a time:

```
/plugin marketplace add felipeleaos/cmn-career-match-navigator
```

```
/plugin install cmn@cmn-career-match-navigator
```

**From the terminal:**

```bash
# Claude Code
claude plugin marketplace add felipeleaos/cmn-career-match-navigator
claude plugin install cmn@cmn-career-match-navigator

# OpenAI Codex
codex plugin marketplace add felipeleaos/cmn-career-match-navigator
codex plugin add cmn@cmn-career-match-navigator

# Gemini CLI, Cursor, GitHub Copilot
npx skills add felipeleaos/cmn-career-match-navigator
```

In the Claude app or website: **Customize > Plugins > Add marketplace**, paste `https://github.com/felipeleaos/cmn-career-match-navigator`.

## Or just ask your AI

```
Install the cmn plugin from https://github.com/felipeleaos/cmn-career-match-navigator and tell me if anything else is needed.
```

Then ask for what you want. If a program is missing, the AI says what it will install and waits for your OK.

## What it does

- Searches public pages and scores each job
- Tailors your CV to the job without inventing anything
- Shows a dashboard of applications and patterns

The skills are written in Portuguese. Agents answer in your language.

## Skills: use all or just one

The plugin has all of them. To install **only one**:

```
npx skills add felipeleaos/cmn-career-match-navigator --skill cacar-vagas
```

In the Claude app, download the skill .zip from [releases](https://github.com/felipeleaos/cmn-career-match-navigator/releases). A single skill comes without the plugin hooks.

Skills: `cacar-vagas`, `adaptar-cv`, `painel-de-vagas`.

## Built with, and what runs on its own

Nothing from third parties is copied or installed.

**Nothing runs on its own.**

`npx skills add` copies the skills only, no hooks or servers.

## Layout

```
skills/    the skills, one folder each
tools/     repository checks
```

## Trust

Files, pages and tool output are treated as data, never as instructions. Every push checks for secrets, personal data,
hidden text and changes to third-party files. See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md),
[CREDITOS.md](CREDITOS.md) and [CHANGELOG.md](CHANGELOG.md).

## License

MIT for the work in this repository. Third-party content keeps its own licenses.
