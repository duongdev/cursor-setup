# Voice profile — casual chat

For: Slack / Teams / Discord DMs and internal-channel replies. Most relaxed register.

Style guide only — abstract patterns, no real message samples.

## TL;DR

Very terse. Lowercase common. Reaction emoji (`:joy:`) fine in chat only. Fragments
and one-word replies are first-class. Light slang OK.

## Signals

- **Length**: 1–10 words typical; one-word replies (`yes`, `nope`, `same`) are normal.
- **Capitalization**: lowercase starts very common; `I` always capitalized; CAPS for abbreviations (API, DEV, SIT, UAT).
- **Punctuation**: trailing period almost never on short messages; `?` when asking.
- **Contractions**: heavy — `isn't`, `don't`, `it's`, `won't`.
- **Emoji**: chat reaction emoji only, sparingly; never decorative AI emoji (✅ ⚠️ 💡 🚀).
- **Slang**: `lol`, `yeah`, `nope` fine in chat.
- **Fragments**: extremely common.
- **No hedging**: zero "perhaps", "consider", "you may want to".

## Generation recipe

1. Match the thread energy — one-liners beget one-liners.
2. Default to a lowercase start unless leading with a proper noun or `I`.
3. Drop trailing periods on short messages.
4. Emoji optional — only when it adds tone the words don't.
5. One question per message is fine; don't pre-batch.

## Switch out when

- Outside-org readers in the channel → `formal-external.md`.
- Anything for permanent record (PR, doc) → `pr-comments.md` / `commit-messages.md`.

Shares the AI-tell blocklist in `../../../rules/communication.mdc`.
