# cursor-setup

A markdown-only Cursor setup for a **managed / corporate machine** used for
**light coding** — mostly writing (chat, email, docs) with occasional code.
Windows.

Every file here is markdown. There are no scripts, no installers, and no config
files that run on their own. Configuration lives as fenced code blocks **inside**
the markdown, and Cursor applies it for you — interactively — by reading one
meta-prompt.

## Design goals

- **Secret-free by design.** No employer, project, coworker, path, token, or
  personal data anywhere. Nothing to leak.
- **Governance-safe.** MCP ships empty; only `context7` (docs lookup) is offered
  as an opt-in, with its key read from an env var. No browser MCP.
- **Markdown only.** You read the repo; the agent proposes; you approve each step.
  Nothing is copied to your machine without you saying yes.

## How to use

1. Clone the repo (or open it directly in Cursor).

   ```bash
   git clone https://github.com/duongdev/cursor-setup.git
   ```

2. Open the folder in Cursor.
3. Open a new Agent chat and paste the full contents of **`SETUP-PROMPT.md`**.
4. Answer the agent's questions. It reads this repo, proposes a plan, then grills
   you one step at a time and applies only what you confirm.

That's the whole flow. The agent never auto-commits, never auto-pushes, and asks
before every change.

## File map

```
README.md              this file
SETUP-PROMPT.md        paste this into Cursor Agent to apply the setup

rules/
  core.mdc             non-negotiable working rules (always-apply)
  communication.mdc    tone / language rules
  markdown-notes.mdc   how to write notes and docs

global-user-rules.md   paste-target for Settings > Rules (User Rules)

skills/                vendored Agent Skills (SKILL.md each)
  commit/              generate semantic commit messages
  conflicts-resolve/   resolve git merge conflicts
  polish/              iteratively review + simplify changes
  docs-revise/         freshen docs / memory files
  ship/               polish -> docs-revise -> commit, one pass
  voice/        writing-voice profiles for drafted comms
    profiles/          per-channel voice samples
  bionic-reading/      bionic-style prose output
  caveman/             ultra-terse output mode

external-skills.md     Matt Pocock skills — reference + install (not vendored)

mcp.md                 MCP posture: empty default, context7 opt-in only
settings.md            editor settings to merge (fenced block)
extensions.md          curated extension list
security.md            running Cursor safely on a managed machine
```

## What is deliberately excluded

- **MCP servers:** azure, linear, notion, figma, github, vercel, shadcn — not
  offered. Browser MCPs (playwright, chrome-devtools) — never, on governance
  grounds. See `mcp.md` and `security.md`.
- **Scripts / installers:** none. Application is interactive, through the agent.
- **Multi-machine content:** Windows only, on purpose.
