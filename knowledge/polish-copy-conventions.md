---
title: "Polish Copy Conventions"
type: knowledge
summary: "Numbered rules for publishable Polish web copy: typography, punctuation, capitalization, forms of address, number formats, and the common errors to correct."
tags:
  - knowledge
  - content
  - copywriting
  - polish
status: draft
version: 0.1.0
last_reviewed: 2026-12-09
capabilities: []
inputs:
  - Polish text to write, edit, or localize
outputs:
  - citable Polish language rules
---

# Polish Copy Conventions

## Summary

The default rules for Polish text published on a website. Every skill that writes, edits, or localizes Polish copy cites these rules by number. A project style sheet may choose between the options a rule offers. It may not overrule a rule that corrects an error.

## Scope

Governs Polish orthography, punctuation, typography, capitalization, forms of address, and number and date formats in web copy. Writing method lives in [../skills/web-copy-rewriting.md](../skills/web-copy-rewriting.md), edit procedure in [../skills/copy-editing-and-proofreading.md](../skills/copy-editing-and-proofreading.md), and translation between languages in [../skills/multilingual-copy-localization.md](../skills/multilingual-copy-localization.md).

## Rules

### Typography

1. Quotation marks are „…” (U+201E, U+201D). Nested quotation marks are «…»: „Napisał «tak» i wyszedł”. Never use straight quotes (") in published copy.
2. The sentence dash is the en dash (półpauza, –), with a space on each side: „Wynik – jak się okazało – był lepszy”. A hyphen (-) without spaces joins compounds: „biało-czerwony”, „polsko-ukraiński”.
3. Ranges use the en dash without spaces: „10–20 osób”, „lata 1990–2000”, „pon.–pt.”.
4. Put a non-breaking space (U+00A0, `&nbsp;` in HTML) after the single-letter words a, i, o, u, w, z and their capitals, so they never end a line. Also use one between a number and its unit („10 kg”, „5 min”), and inside abbreviated names („J. Kowalski”).
5. The ellipsis is one character (…, U+2026), written directly after the word.
6. The percent sign is written without a space („25%”) unless the style sheet chooses otherwise. Apply one choice everywhere.

### Capitalization

7. Headings, titles, buttons, and menu items use sentence case: only the first word and proper nouns are capitalized. „Jak wybrać ubezpieczenie”, never „Jak Wybrać Ubezpieczenie”.
8. Months, days of the week, language names, and adjectives of nationality are lowercase: „grudzień”, „środa”, „język angielski”, „polski rynek”. Nouns for inhabitants are capitalized: „Polak”, „Ukrainka”, „Warszawiak”.
9. In correspondence addressed to one reader (emails, newsletters, messages), courtesy pronouns are capitalized: „Ty”, „Twój”, „Pan”, „Państwa”. On general web pages, the style sheet decides. The default is lowercase „ty”, „twój”.

### Forms of address

10. Choose one register per page and keep it:
    - Formal: „Pan”, „Pani”, „Państwo”, with third-person verbs.
    - Informal: „ty”, with second-person verbs.
    Formal is the default for B2B, finance, legal, health, and public institutions. Informal is common in consumer brands. Never mix them on one page.
11. Do not assume the reader's gender. Polish past-tense verbs and many adjectives are gendered („zrobiłeś”, „zrobiłaś”). Rephrase with the imperative („Zaloguj się”), a passive or impersonal form („Konto zostało utworzone”), or a noun. Avoid „Drogi Użytkowniku” as a default greeting; prefer „Dzień dobry” or a neutral heading.

### Numbers, dates, and currency

12. The decimal separator is a comma („3,5”). Thousands are separated by a non-breaking space from five digits upward („10 000”, „1 250 000”); four-digit numbers may be written solid („2500”).
13. Prices put the currency after the amount, with a non-breaking space: „1 299,99 zł” or „1 299,99 PLN”. Choose one form per site.
14. Dates are written as day, month name in the genitive, and year: „9 grudnia 2026 r.”, or numerically „09.12.2026”. Never write the month first.
15. Times use a colon in digital copy („14:30”) and the 24-hour clock.
16. Ordinal numbers in Arabic figures take a period („2. miejsce”); Roman numerals never do („XX wiek”). Omit the period in dates, where the month follows as a word („9 grudnia”).

### Punctuation and grammar

17. A comma goes before subordinating conjunctions and relative pronouns: że, który, ponieważ, bo, aby, żeby, gdy, kiedy, jeśli, chociaż. No comma goes before a single i, oraz, lub, albo, ani. They take a comma only when repeated („i… , i…”) or when they close an inserted clause.
18. A participle phrase ending in -ąc must share the subject of the main clause. „Wchodząc do sklepu, zauważyłem promocję” is correct. „Wchodząc do sklepu, promocja rzuca się w oczy” is an error and must be rephrased.
19. Use „tę” for the accusative of feminine „ta” („Wybierz tę opcję”) and „tą” for the instrumental („z tą opcją”).
20. Abbreviations that end with the word's last letter take no period: „dr”, „mgr”, „nr”. Those that do not, take one: „np.”, „m.in.”, „ul.”, „tzn.”, „godz.”. „Itd.” and „itp.” end with a period, and no second period is added at the end of a sentence.

### Common errors to correct

21. Replace these errors and calques; each one is an error, not a style choice:

| Incorrect | Correct |
| --- | --- |
| włanczać, wyłanczać | włączać, wyłączać |
| poszłem | poszedłem |
| wziąść | wziąć |
| przekonywujący | przekonujący |
| w każdym bądź razie | w każdym razie |
| na dzień dzisiejszy | dziś, obecnie |
| w temacie (in the sense of "regarding") | w sprawie, na temat |
| aplikować na stanowisko | ubiegać się o stanowisko |
| dedykowany (in the sense of "dedicated") | przeznaczony dla, specjalny, osobny |
| adresować problem | zająć się problemem, rozwiązać problem |
| bazując na (with a mismatched subject) | na podstawie |
| w oparciu o | na podstawie |
| ilość osób | liczba osób |

22. Use „ilość” for uncountable quantities („ilość wody”) and „liczba” for countable ones („liczba klientów”).
23. Keep Polish diacritics (ą, ć, ę, ł, ń, ó, ś, ź, ż) everywhere in visible text. Text without diacritics is a defect. Only URL slugs may drop them.

### Web copy

24. Polish runs longer than English, typically by a fifth to a third. Check every interface string against its length limit after writing.
25. Inflect brand and foreign names where Polish grammar requires it, following the brand's own practice when it has one: „w Google”, „dzięki Allegro”, „na Facebooku”.

## Rationale

- Rule 4 exists because a single-letter word hanging at the end of a line („sierotka”) is the most visible typographic defect in Polish web text, and browsers do not prevent it.
- Rule 11 exists because the masculine default excludes about half of the readers, and the imperative and impersonal forms fix it at no cost in clarity.
- Rule 21 covers the errors that most often reach publication from fast or translated writing. The style sheet cannot permit them.

## Exceptions

- Quoted material, legal names, and trademarks keep their original form, even when it breaks a rule above.
- A project style sheet may choose between the options rules 6, 9, 10, and 13 offer. Only the content owner may approve a deviation from any other rule.

## Related

- [english-copy-conventions.md](./english-copy-conventions.md): the English rules, including false friends for Polish writers.
- [ukrainian-copy-conventions.md](./ukrainian-copy-conventions.md): the Ukrainian rules.
- [../skills/copy-editing-and-proofreading.md](../skills/copy-editing-and-proofreading.md): how these rules are applied and logged.

## Notes

- Load this document by path at runtime; do not paste its body into another artifact.
- Cite a rule by number in change logs: "polish-copy-conventions rule 4".
- Navigation belongs in [README.md](./README.md), not in frontmatter.
