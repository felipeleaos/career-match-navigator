# Career Match Navigator (CMN): busca de vagas e currículo

**Busca de vagas, currículo sob medida e painel das candidaturas.**

[![verificar](https://github.com/felipeleaos/cmn-career-match-navigator/actions/workflows/verificar.yml/badge.svg)](https://github.com/felipeleaos/cmn-career-match-navigator/actions/workflows/verificar.yml) [![release](https://img.shields.io/github/v/release/felipeleaos/cmn-career-match-navigator)](https://github.com/felipeleaos/cmn-career-match-navigator/releases) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Versão 0.0.1, sempre em construção.** Segue mudando e melhorando; sugestões são bem-vindas.

[English](README.md)

**Para quem:** Quem está procurando emprego.

## Instalar

**Dentro do Claude Code**, copie uma linha de cada vez:

```
/plugin marketplace add felipeleaos/cmn-career-match-navigator
```

```
/plugin install cmn@cmn-career-match-navigator
```

Outros sistemas: [INSTALAR.md](INSTALAR.md).

## Só peça para a sua IA

```
Instale o plugin cmn de https://github.com/felipeleaos/cmn-career-match-navigator e me diga se precisa de mais alguma coisa.
```

Depois é só pedir o que você quer. Se faltar algum programa, a IA diz o que vai instalar e espera o seu ok.

## O que faz

- Procura vagas em páginas públicas e dá nota a cada uma
- Adapta o currículo à vaga sem inventar nada
- Mostra o painel das candidaturas e os padrões das vagas

## Como pedir

- "Busque vagas para o meu perfil"
- "Adapte meu currículo para esta vaga"
- "Como estão minhas candidaturas?"

## Precisa de

Um agente com busca na web. O seu currículo e um arquivo de perfil, no seu computador.

## Limites

Não se candidata sozinho e não entra em contas. Nota é apoio, não verdade.

## Skills: use todas ou só uma

O plugin traz todas. Para instalar **só uma** (no Claude Code, Codex, Cursor e outros):

```
npx skills add felipeleaos/cmn-career-match-navigator --skill cacar-vagas
```

No app do Claude, baixe o .zip da skill em [releases](https://github.com/felipeleaos/cmn-career-match-navigator/releases). Uma skill avulsa vem sem os hooks do plugin.

| Skill | O que faz | Funciona sozinha |
|---|---|---|
| `cacar-vagas` | Procura vagas e dá nota | sim |
| `adaptar-cv` | Adapta o currículo à vaga | sim |
| `painel-de-vagas` | Painel das candidaturas | sim |

## O que vem de terceiros e o que roda sozinho

Nada de terceiros é copiado nem instalado.

**Nada roda sozinho.**

`npx skills add` copia só as skills, sem hooks nem servidores.

## Estrutura

```
skills/    as skills, uma pasta cada
tools/     verificações do repositório
```

Se ajudou, uma estrela ajuda outras pessoas a encontrar.
