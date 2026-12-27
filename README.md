# Translation Samples — Sam Jin (kinsin818)

Bilingual samples prepared for translator-pool applications. Each file contains the Chinese source text, the target-language translation, and a terminology table showing the terms applied consistently throughout the sample. All source texts were written for this portfolio; no client material is included.

## Language pairs and domains

| File | Pair | Domain | Contents |
| --- | --- | --- | --- |
| [01-game-localization-zh-en.md](01-game-localization-zh-en.md) | Chinese → English | Game localization | UI strings with variables and plural handling, quest text, story dialogue |
| [02-ict-technical-zh-en.md](02-ict-technical-zh-en.md) | Chinese → English | ICT / software | API reference: authentication, rate limits, error codes, idempotency |
| [03-game-acquisition-contract-zh-en.md](03-game-acquisition-contract-zh-en.md) | Chinese → English | Legal / finance | Excerpt from a cross-border game-studio acquisition agreement: consideration, closing, intellectual property, confidentiality |
| [04-game-ui-zh-ja.md](04-game-ui-zh-ja.md) | Chinese → Japanese | Game localization | UI strings, system messages, tutorial prompts |

## Working notes

- **Placeholders are never translated.** Variables such as `{player}`, `{count}` and `{item_name}`, markup tags, and line-break codes are carried over exactly as written in the source.
- **Terminology is fixed before translation starts** and applied uniformly; the glossary in each file is the one used for that sample.
- **UI text is written to fit.** Button and label translations favour short, conventional wording over literal renderings, and character limits noted in the source are respected.
- **Register follows the text type:** conversational for dialogue, imperative and unambiguous for API documentation, and formal defined-term style for contract clauses.
- Numbers, dates, currencies, and units are converted to target-locale conventions only where the source does not fix a format.

## Background

HTML5 game developer with four titles published on Playgama (see the games portfolio in this account), which is where the localization conventions in samples 01 and 04 come from: string keys, variable substitution, and on-screen length limits are handled the way they are in production builds.
