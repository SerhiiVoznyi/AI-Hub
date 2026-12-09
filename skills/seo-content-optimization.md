---
title: "SEO Content Optimization"
type: skill
summary: "Match a page to its search intent and make it legible to search engines without hurting readability: title, meta, headings, phrase placement, and links."
tags:
  - skills
  - content
  - copywriting
  - seo
status: draft
version: 0.1.0
last_reviewed: 2026-12-09
capabilities:
  - read-files
  - edit-files
inputs:
  - page text
  - language
  - target search phrase, when one is supplied
outputs:
  - SEO metadata proposal
  - on-page changes
  - engineering hints
---

# SEO Content Optimization

## Summary

Make the page answer the intent behind its search phrase, and place that phrase where search engines and readers look first. Readability wins every conflict, and no search metric is ever stated without a source.

## Use When

- An article or page is meant to be found through search, and it is being written, rewritten, or audited.
- The title tag, meta description, or heading outline is missing, duplicated, or weak.
- A language version needs its own search phrasing.

## Do Not Use When

- The work is technical SEO (sitemaps, robots rules, canonical tags, rendering, Core Web Vitals): hand it to engineering as a follow-up.
- The text is interface copy, where search does not apply.
- The task is paid advertising copy.

## Inputs

- Required:
  - the page text, its language, and its URL or slug
- Optional:
  - the target search phrase and secondary phrases, supplied by the user or exported from an SEO tool
  - a list of existing pages for internal links

## Method

1. **Identify the intent.** Classify it as informational, navigational, commercial, or transactional. The page type must match: a guide for informational intent, a product or offer page for transactional intent. A mismatch is a finding, not something to fix with keywords.
2. **Fix the phrase.**
   - Use the supplied target phrase.
   - When none is supplied, propose candidates from the text and label them `unvalidated: no search data`.
   - Never state search volume, difficulty, or ranking without a supplied source.
3. **Place the phrase naturally.** It goes in the title tag, the H1, the first 100 words, one H2 where it fits, the slug, and the meta description. Polish and Ukrainian are inflected, so use the grammatical case the sentence needs. Never force the nominative ("buty damskie Warszawa"). If a sentence reads worse with the phrase, take the phrase out.
4. **Write the title tag.** Aim for 50 to 60 characters, put the phrase near the start and the brand at the end, and keep it unique per page.
5. **Write the meta description.** Aim for 120 to 155 characters. State the page's value, include the phrase, end with an action, and keep it unique per page.
6. **Fix the heading outline.** Use one H1, with H2 and H3 levels that never skip a level. Headings describe their sections, which also serves screen-reader navigation.
7. **Answer first.** Answer the main question in the first paragraph. Add an FAQ section only for questions real users ask, taken from support data or supplied research.
8. **Add internal links.** Add two to five links to related pages that exist, confirmed in the project or in the supplied list. Anchor text describes the destination.
9. **Write image text.** Alt text describes the image's content or function, and decorative images get an empty alt. Never use a keyword list as alt text. Propose descriptive file names.
10. **Hint at structured data.** Suggest a schema.org type (Article, FAQPage, Product, LocalBusiness, BreadcrumbList) as an engineering follow-up, using only fields the content supports.
11. **Handle each language separately.** Search phrasing is researched for each language and market, never translated literally. Note hreflang pairing as an engineering follow-up.
12. **Return `seo_meta`.**

## Quality Bar

- The page type matches the intent, or the mismatch is reported.
- The title and meta description are within the limits, unique, and contain the phrase.
- There is exactly one H1, and no heading level is skipped.
- No sentence was made worse to fit a phrase, and no phrase appears so often that the text reads as stuffed.
- Every search metric cited has a supplied source; every unsourced phrase is labeled `unvalidated`.
- Every internal link points to a page confirmed to exist.

## Reference

### Limits

| Element | Target |
| --- | --- |
| Title tag | 50–60 characters; search engines truncate by pixel width, about 580 px |
| Meta description | 120–155 characters |
| H1 | One per page; may differ from the title tag |
| Slug | Short, lowercase, hyphenated, without diacritics or stop words |
| Internal links | 2–5 relevant links per article |

### `seo_meta` shape

`title | meta description | H1 | slug (kept or proposed) | primary phrase (supplied or unvalidated) | secondary phrases | internal links | schema hint`

## Failure Modes

- Keyword stuffing that makes the page read like a machine wrote it, and that search engines demote.
- Stated search volumes or "this will rank" promises with no data behind them.
- The same title tag on every page of a section.
- A slug changed on a published page with no redirect, which breaks inbound links and loses ranking.
- A phrase translated literally into Polish or Ukrainian, when nobody searches for it that way.

## Related

- [web-copy-rewriting.md](./web-copy-rewriting.md): readability comes first; this skill adjusts the result.
- [multilingual-copy-localization.md](./multilingual-copy-localization.md): language versions and their phrasing.
- [ux-heuristic-review.md](./ux-heuristic-review.md): heading structure and link text also serve accessibility.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- Changing a published slug or removing a page breaks inbound links. Propose it with a redirect owner; never perform it.
