# Voice profile — PR / code review comments

For: GitHub PR reviews, Azure DevOps / Bitbucket / GitLab threads.

Style guide only — abstract patterns, no real review samples.

## TL;DR

Terse. Lowercase-friendly. Short sentence or fragment. No trailing period on
one-liners. Question form when intent is unclear. Backticks for code / identifiers.
Never AI-hedging vocabulary.

If a comment feels long, polished, or balanced — it's wrong.

## Signals

- **Length**: median ~6 words; floor `yes` or one fragment; ceiling ~3 sentences when explaining.
- **Capitalization**: sentence-start cap optional; lowercase OK on a fragment; `I` always capitalized; CAPS for env names / abbreviations.
- **Punctuation**: trailing period on short comments optional and often dropped; periods between sentences in multi-sentence explanations; `?` always when applicable.
- **Contractions**: heavy — `isn't`, `don't`, `it's`, `can't`.
- **Code refs**: backticks for package/env/file names and identifiers.
- **No emoji** in PR comments (chat-only).
- **Typos**: small ones OK — signals a real human; don't over-correct.
- **Fragments**: very common.
- **No hedging**: zero "perhaps", "consider", "you may want to", "I noticed".
- **Multi-line questions** split with `\n\n`, not bullets.

## Generation recipe

1. **Default form**:
   - Question if intent unclear: `intentional?`, `why not useMemo here?`
   - Statement if the fix is obvious: `same logic as utils/foo.ts:42, dedupe?`
   - Action ack: ``moved to `utils/format.ts` ``
2. **Length budget**: nit ≤ 12 words; blocker up to 3 short sentences; hard cap ~50 words.
3. Use ` ```suggestion ` blocks for concrete short fixes; skip for stylistic preferences.
4. **Punctuation**: drop the trailing period on a single-sentence comment.
5. **Tone knob**: close team → direct, lowercase OK; cross-org → capital starts, slightly more formal, still no hedging.

Shares the AI-tell blocklist in `rules/communication.mdc`.
