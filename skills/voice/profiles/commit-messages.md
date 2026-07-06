# Voice profile — git commit messages & PR descriptions

For: commit subjects, commit bodies, PR titles, PR descriptions.

## TL;DR

Conventional commits with scope. Lowercase subject. Imperative mood. No trailing
period. Body usually empty; when present, a terse bullet list, no prose paragraphs.

## Illustrative subjects

```
feat(auth): add refresh token rotation
feat(player): split video into a collapsible panel
fix: standardize score rounding
refactor(api): extract rate-limit guard
chore(release): cut version
```

## Signals

- **Format**: `<type>(<scope>): <subject>` — conventional commits.
- **Type**: `feat` / `fix` / `chore` / `refactor` / `docs` / `test`.
- **Scope**: lowercase kebab-case, often a feature or package name; optional.
- **Subject**: lowercase, imperative (`add`, `fix`, `improve`, `split`), no trailing period, 50–72 chars.
- **Body**: empty by default; when needed, `-` bullets, one line each, terse fragments.
- **No emoji**, no co-author trailers, no AI attribution.
- **No internal ticket IDs in the subject.**

## Generation recipe

1. Pick type from the change (feature → `feat`, bug → `fix`, infra/deps → `chore`, no-behavior → `refactor`).
2. Pick scope from the paths touched (top-level feature dir / package); omit if repo-wide.
3. Write subject: lowercase, imperative, <=72 chars, no period.
4. Body: leave empty unless asked; if needed, `-` bullets.
5. PR description: same energy — a bullet list of what changed + screenshot links for UI; no praise, no AI-summary intro.

## Anti-patterns

- ❌ `feat: Add new feature.` (capital + period)
- ❌ `Implemented X` / `Implementing X` (past/gerund — use imperative)
- ❌ `feat: WIP - ...`
- ❌ multi-line subject
- ❌ long prose body (that goes in the PR description)
- ❌ internal ticket IDs in the subject

Shares the AI-tell blocklist in `../../../rules/communication.mdc`.
