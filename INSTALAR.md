# Como instalar o Career Match Navigator (CMN)

Antes, veja [o que vem de terceiros e o que roda sozinho](README.pt-BR.md).

## Claude Code

```
/plugin marketplace add felipeleaos/cmn-career-match-navigator
```

```
/plugin install cmn@cmn-career-match-navigator
```

Pelo terminal: `claude plugin marketplace add felipeleaos/cmn-career-match-navigator` e `claude plugin install cmn@cmn-career-match-navigator`.
Atualizar: `claude plugin marketplace update cmn-career-match-navigator` e `claude plugin update cmn@cmn-career-match-navigator`.

## Claude no site, app e Cowork

**Customize > Plugins > Add marketplace**, cole `https://github.com/felipeleaos/cmn-career-match-navigator` e instale.
Uma skill só: baixe o .zip na página de [releases](https://github.com/felipeleaos/cmn-career-match-navigator/releases) e envie em
**Plugins > Add > Upload plugin** ou **Customize > Skills > Upload a skill**. Precisa de execução de código ligada.
Skills que usam programas do seu computador pedem Claude Code ou Cowork.

## OpenAI Codex

```
codex plugin marketplace add felipeleaos/cmn-career-match-navigator
codex plugin add cmn@cmn-career-match-navigator
```

## Gemini CLI, Cursor, GitHub Copilot e outros

```
npx skills add felipeleaos/cmn-career-match-navigator -a gemini-cli -a cursor -a github-copilot
```

Sem Node: copie a pasta de cada skill para `~/.agents/skills/` (Gemini CLI e Codex), `~/.claude/skills/` (Claude)
ou `~/.copilot/skills/` (Copilot).

Skills: adaptar-cv, cacar-vagas, painel-de-vagas.

## O que foi testado

Claude Code e Codex CLI, a partir de pasta local. Site e app do Claude, Gemini CLI, Cursor e Copilot seguem a
documentação e não foram executados.
