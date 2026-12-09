---
title: "Multilingual Copy Localization"
type: skill
summary: "Transcreate web content between Polish, English, and Ukrainian so each version reads as native, with facts, terminology, and placeholders consistent."
tags:
  - skills
  - content
  - copywriting
  - localization
status: draft
version: 0.1.0
last_reviewed: 2026-12-09
capabilities:
  - read-files
  - edit-files
inputs:
  - source text and language
  - target language and market
outputs:
  - localized text
  - term decisions
  - adaptation notes
---

# Multilingual Copy Localization

## Summary

Move content between Polish, English, and Ukrainian by meaning, not by word. Each version reads as if it had been written for its market, while the facts, terms, and placeholders stay identical across all three.

## Use When

- A page or article needs a version in another of the three languages.
- An existing translation reads as translated and needs to read as native.
- The source changed, and the other language versions must catch up.

## Do Not Use When

- The text stays in one language: use [copy-editing-and-proofreading.md](./copy-editing-and-proofreading.md) or [web-copy-rewriting.md](./web-copy-rewriting.md).
- The text needs a certified or sworn translation (contracts, official documents): flag it for a certified translator.
- The target language is not Polish, English, or Ukrainian: say it is out of scope.

## Inputs

- Required:
  - the source text and its language
  - the target language and its market (for example Ukrainian for readers in Poland, or English for international readers)
- Optional:
  - a glossary or termbase; the style sheet for each language; existing translations; interface length limits

## Method

1. **Confirm the direction and the market.** A language is not a market. Ukrainian readers in Poland need Polish addresses, Polish prices, and Polish procedures, explained in Ukrainian.
2. **Fix the terms.** Load or build the termbase. Brand and product names stay untranslated unless the style sheet says otherwise. Interface labels match the product's interface in that language. Each source term gets one target term. Record new decisions in `term_decisions`.
3. **Lock the facts.** Build the claim ledger from [web-copy-rewriting.md](./web-copy-rewriting.md) step 2. Convert formats (decimal separator, date order, currency position) to the target conventions. Never convert an amount between currencies: prices differ by market, so flag it.
4. **Translate meaning.**
   - For each paragraph, restate the message in the target language.
   - Adapt idioms, examples, cultural references, and humor.
   - Flag references that do not travel instead of keeping them literally.
5. **Map the register.** Keep the brand's relational distance, not its literal grammar. Use the form of address each target style sheet sets: Polish „Pan/Pani/Państwo” or „ty”, Ukrainian „Ви” or „ти”, and English "you" with the matching tone.
6. **Handle the grammar.**
   - Polish and Ukrainian gender past tenses and adjectives. Rephrase for unknown readers, per polish-copy-conventions rule 11 and ukrainian-copy-conventions rule 14.
   - Polish and Ukrainian have three plural forms ("1 plik, 2 pliki, 5 plików"; "1 файл, 2 файли, 5 файлів"). Use ICU plural placeholders, never "plik(i)".
7. **Respect length.** Polish and Ukrainian usually run a fifth to a third longer than English. Check every interface string against its limit, and propose a shorter variant when one is exceeded.
8. **Spell names correctly.**
   - Keep Polish diacritics in every language ("Łódź", "Kraków").
   - Spell Ukrainian place names per ukrainian-copy-conventions rules 22 and 23.
   - Never route Ukrainian through Russian, and never use Russian forms of names.
9. **Research search phrasing per language.** Follow [seo-content-optimization.md](./seo-content-optimization.md) step 11; never translate a search phrase literally.
10. **Edit in the target language.** Run [copy-editing-and-proofreading.md](./copy-editing-and-proofreading.md) with the target language's conventions document. For Ukrainian, check ukrainian-copy-conventions rules 1, 20, and 21 explicitly.
11. **Back-check.** Compare the result with the source paragraph by paragraph. Nothing dropped, nothing added, facts identical. List each deliberate adaptation.

## Quality Bar

- Every claim in the ledger appears in the target with the same meaning, and with formats converted to the target conventions.
- Every source term maps to one target term, consistent with the termbase.
- Placeholders, ICU blocks, and markup are intact, and plural forms use ICU, not parentheses.
- The form of address follows the target style sheet and is consistent on the page.
- Ukrainian output contains none of the letters ы, э, ъ, ё, and none of the forms in ukrainian-copy-conventions rule 20.
- Every adaptation that departs from the source's wording is listed with its reason.

## Reference

### Format conversions

| Item | Polish | English (US) | English (UK) | Ukrainian |
| --- | --- | --- | --- | --- |
| Decimal | 3,5 | 3.5 | 3.5 | 3,5 |
| Thousands | 10 000 | 10,000 | 10,000 | 10 000 |
| Date | 9 grudnia 2026 r. | December 9, 2026 | 9 December 2026 | 9 грудня 2026 р. |
| Time | 14:30 | 2:30 p.m. | 14:30 | 14:30 |
| Price | 1 299,99 zł | PLN 1,299.99 | PLN 1,299.99 | 1 299,99 PLN |
| Quotation marks | „…” | "…" | ‘…’ | «…» |
| Default address, business | Państwo | you | you | Ви |

### Term decision shape

`source term | source language | target term | target language | reason | approved by`

## Failure Modes

- A literal translation that is grammatical and still reads as foreign.
- A brand name or product feature translated when the interface shows it untranslated.
- Formal address in the source turning informal in the target, or mixing on one page.
- Surzhyk or Russian forms in Ukrainian text, produced by a Russian intermediate step.
- "plik(i)"-style plurals instead of proper plural handling.
- Prices converted at an exchange rate, which publishes a price nobody approved.
- English with missing articles, per english-copy-conventions rule 21.

## Related

- [knowledge/polish-copy-conventions.md](../knowledge/polish-copy-conventions.md), [knowledge/english-copy-conventions.md](../knowledge/english-copy-conventions.md), [knowledge/ukrainian-copy-conventions.md](../knowledge/ukrainian-copy-conventions.md): the rules for each target.
- [web-copy-rewriting.md](./web-copy-rewriting.md): the claim ledger this skill reuses.
- [seo-content-optimization.md](./seo-content-optimization.md): search phrasing per language.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- Legal, medical, and financial content is localized as a draft. State that a qualified reviewer must approve it before publication.
