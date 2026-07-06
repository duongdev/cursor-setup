# External skills (Matt Pocock)

These skills are **not vendored** in this repo. They live in an external
open-source set and you install them on demand. This keeps the repo small and
lets you pull upstream fixes.

Source: [github.com/mattpocock/skills](https://github.com/mattpocock/skills) by
Matt Pocock. Credit to the author.

## Install

Run from the repo (or project) root where you want the skills:

```bash
npx skills@latest add mattpocock/skills
```

Then run the set-up skill once so Cursor wires them up:

```
/setup-matt-pocock-skills
```

The CLI writes each `SKILL.md` under `.cursor/skills/`. Add `-g` to install
globally under `~/.cursor/skills/` instead. Cursor auto-discovers them from
either location.

## Precedence

The vendored skills in this repo (`commit`, `conflicts-resolve`, `polish`,
`docs-revise`, `ship`, `voice`, `caveman`, `bionic-reading`) are
separate and **take precedence** where they overlap. Prefer a vendored skill
over an external one that does the same job.

## Recommended subset (light-coding writer)

You do mostly writing (chat, email, docs) and light coding. You do not need the
whole set. Install and keep these.

### Engineering

- **diagnosing-bugs** — disciplined loop to reproduce, narrow, and fix a bug.
- **code-review** — structured review pass over a diff.
- **research** — gather and synthesize sources before deciding.
- **domain-modeling** — sharpen the nouns/verbs of a problem into a model.
- **codebase-design** — shape modules and boundaries for a codebase.
- **tdd** — test-first red-green-refactor loop.
- **setup-pre-commit** — add pre-commit hooks to a repo.
- **git-guardrails-claude-code** — guardrails against risky git actions.

### Productivity

- **handoff** — compact the current session into a handoff doc for another agent.
- **grill-me** — interview you hard on a plan until every branch is resolved.
- **grill-with-docs** — same grilling, checked against your project docs and terms.
- **to-issues** — break a plan into independently-grabbable tracker issues.
- **to-prd** — turn the current context into a PRD.
- **triage** — move issues through a triage state machine.

### Misc

- **writing-great-skills** — guidance for authoring your own `SKILL.md` files.

## Deliberately excluded

The upstream set is larger (categories: engineering, productivity, misc,
personal). Install only what you need. Skip anything you will not use on a
managed machine — fewer moving parts, less to audit.
