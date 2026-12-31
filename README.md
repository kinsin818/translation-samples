# Translation Samples — Sam Jin (kinsin818)

Bilingual samples prepared for translator-pool applications. Each file contains the source text, the target-language translation, and notes showing the decisions applied consistently throughout the sample. All source texts were written for this portfolio; no client material is included.

## Language pairs and domains

| File | Pair | Domain | Contents |
| --- | --- | --- | --- |
| [01-game-localization-zh-en.md](01-game-localization-zh-en.md) | Chinese → English | Game localization | UI strings with variables and plural handling, quest text, story dialogue |
| [02-ict-technical-zh-en.md](02-ict-technical-zh-en.md) | Chinese → English | ICT / software | API reference: authentication, rate limits, error codes, idempotency |
| [03-game-acquisition-contract-zh-en.md](03-game-acquisition-contract-zh-en.md) | Chinese → English | Legal / finance | Excerpt from a cross-border game-studio acquisition agreement: consideration, closing, intellectual property, confidentiality |
| [04-game-ui-zh-ja.md](04-game-ui-zh-ja.md) | Chinese → Japanese | Game localization | UI strings, system messages, tutorial prompts |
| [05-lyric-review-ja-zh.md](05-lyric-review-ja-zh.md) | Japanese → Simplified Chinese | Lyric MT review / post-editing | Raw MT vs. corrected lines with review rationale: dialect, metaphor, modality, register, wordplay |

## Working notes

- **Placeholders are never translated.** Variables such as `{player}`, `{count}` and `{item_name}`, markup tags, and line-break codes are carried over exactly as written in the source.
- **Terminology is fixed before translation starts** and applied uniformly; the glossary in each file is the one used for that sample.
- **UI text is written to fit.** Button and label translations favour short, conventional wording over literal renderings, and character limits noted in the source are respected.
- **Register follows the text type:** conversational for dialogue, imperative and unambiguous for API documentation, formal defined-term style for contract clauses, and voice-first for lyrics — in lyric review, a line that is accurate but unsingable is still an error.
- Numbers, dates, currencies, and units are converted to target-locale conventions only where the source does not fix a format.

## Quality workflow

Every sample here went through the same four passes I use in production work:

1. **Draft** — translation or MT post-edit, line by line against the source.
2. **Independent check** — a separate pass hunting for the error classes that survive a first read: dropped negation and modality, wrong agent, register drift, inconsistent terminology and pronouns.
3. **De-AI-flavour pass** — removing the statistical smoothness machine output leaves behind: over-literal metaphors, uniform sentence length, translated-sounding idiom.
4. **Final human read** — the target text read on its own, as its audience will meet it.

I previously built my own translation tooling and benchmarked glossary-augmented smaller models against flagship models; the measured result was that bolted-on corpus packs *hurt* accuracy, so my workflow uses strong MT plus disciplined human review rather than heavier automation. The check pass exists mainly to catch hallucination and silent omission — the two failure modes that matter most in review work.

## Background

Six years in Japan (Japanese ~N2, Kansai dialect exposure), English C2 written. HTML5 game developer with four titles published on Playgama (see the games portfolio in this account), which is where the localization conventions in samples 01 and 04 come from: string keys, variable substitution, and on-screen length limits are handled the way they are in production builds.
