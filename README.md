# Stacks project reader

The [Stacks project](https://stacks.math.columbia.edu/) at revision `c304430` (17 December 2026) and its AI translations
into French, Chinese (simplified), Japanese and Korean, as one web page per section, addressed by the Stacks tag.

**Read it: https://kokunoyumeto.github.io/stacks-reader/**

Not an official publication of the Stacks project, and not affiliated with it. The English is the upstream text; the
four translations are AI-translated.

**New on 23 December 2026.** Between 8 and 17 December the Stacks project corrected 74 chapters, nearly always the
mathematics. The English and all four translations here have these corrections: 854 passages changed, 202 new, 89 taken
out, with 43 new tags. In the Chinese, Japanese and Korean the same term now has the same word in the whole text, and
the four books have a glossary with sources, a page on notation and an index beside the English words (in their PDFs).

**Two different things.** This reader is the Stacks project itself: its text as the Stacks project wrote it, in English, and
AI translations of that same text into four languages. Nothing AI-written is mixed into it. The
[AI-integrated Stacks edition](https://github.com/KokunoYumeto/unofficial-stacks-project-ai-drafts) is a separate work, in English only: the Stacks text with about 2,300
AI-suggested corrections and AI-written additions (from the classical sources, and results of this project's research
beside the chapters they extend). This reader shows the edition's corrections and additions only in its own section,
Suggestions (AI), whose pages are in English in every language. The edition as a whole has its own website:
https://kokunoyumeto.github.io/unofficial-stacks-project-ai-drafts/

## What a page gives

- The section in the chosen language, with every statement under its number and tag (`Lemma 10.53.6 (00JB)`), a link
  to the official page of each tag, and a "cite" control with the tag's address in this language and in any language.
- The chapter's contents and the list of chapters, previous and next section, and a language menu that keeps the place.
- Search over the whole text in each language ([Pagefind](https://pagefind.app/) 1.6.0 since 30 Nov 2026: titles weigh
  most, accents may be left out (`etale` finds `étale`), and Chinese and Japanese queries need no spaces; the version
  before it lost results for some words). The results are set in the site's colours, so they read in the dark theme.
- Addresses: `/{lang}/tag/{TAG}/` for a chapter or section; any tag through `/{lang}/tag/?{TAG}`, or `/tag/?{TAG}` in
  the reader's own language. `lang` is `en`, `fr`, `zh-hans`, `ja` or `ko`.
- Citations of EGA, SGA, FGA and related works (Tôhoku, FAC, Verdier's thesis) link into
  [the French school of algebraic geometry](https://kokunoyumeto.github.io/ega-fga-sga/), the site of their
  transcriptions and translations, in every language: 135 at the cited statement, 24 at its exposé or section, 9 at the
  work (2 Dec 2026, when more of the Stacks project's ways of writing a citation were read: 117, 23 and 28 on 1 Dec;
  94 at the statement and 40 at the exposé before 30 Nov 2026, when that site's SGA 4 gained its statements' anchors).

## Suggestions (AI)

A separate section, [Suggestions (AI)](https://kokunoyumeto.github.io/stacks-reader/en/suggestions/), shows what the
[AI-integrated Stacks edition](https://github.com/KokunoYumeto/unofficial-stacks-project-ai-drafts) (commit `80b6208b`)
proposes for the Stacks text:

- 2,301 suggested corrections, each attached to the tag whose text it would change, with the passage as it stands,
  the suggested text, the reason, the review and the patch. The Stacks project has since made 31 of them itself and has
  rewritten the passage of 15 others; these 46 stand in a part of their own;
- 461 suggested additions (statements and proofs written from FGA, GAGA, FAC, Illusie's *Complexe cotangent et
  déformations*, EGA and SGA), each placed after the tag it would follow, and 210 expanded statements.

Since 1 December 2026 every addition has a permanent tag of that edition's own, such as
[Tag AS 0001](https://kokunoyumeto.github.io/stacks-reader/en/suggestions/as/0001/)
([all 6807](https://kokunoyumeto.github.io/stacks-reader/en/suggestions/as/)). They are not tags of the Stacks project.
Since 4 December 2026 they include 5440 results of this project placed beside the Stacks chapters they extend (the
edition's [additions chapters](https://github.com/KokunoYumeto/unofficial-stacks-project-ai-drafts/blob/main/extensions/ADDITIONS.md),
assembled from the [results library](https://kokunoyumeto.github.io/results-library/)) and the chapters and sections of those
chapters: each result's tag page leads to its typeset statement and proof in the library and names the models that produced
and cleaned it. The library's cleanup has read every chapter, so every result there has its tag.

Since 30 November 2026 the section also has [New results beside the chapters](https://kokunoyumeto.github.io/stacks-reader/en/suggestions/results/):
295 statements of 21 works of this project, listed under the chapter of the Stacks project beside which they would
stand, each opening with its proof and its record of checks on the [web edition of the workbenches](https://kokunoyumeto.github.io/mathematics-workbenches/)
(AI-written and AI-checked, as recorded with each statement; the places by GPT-6 Astra, ChatGPT Pro mode, for the papers of two series, and by Claude Opus 5.5 at
effort max, on reading the statements, for the others).

Every page of that section carries the banner "AI-written suggestion. This is not part of the Stacks project and has
not been reviewed by its maintainers." The pages of the Stacks text show nothing of it beyond one entry in the header.
The corrections were found by OpenAI Codex, GPT-5.6 Sol at effort Ultra, while translating the Stacks project, and
integrated by GPT-6 Astra at effort Ultra; the additions were written mostly by GPT-6 Astra at effort Ultra, some by
GPT-5.6 Sol at effort Ultra and checked by GPT-6 Astra, as that repository states.

## Sources

| Language | Repository | Version |
|---|---|---|
| English | [stacks/stacks-project](https://github.com/stacks/stacks-project) | [`c304430`](https://github.com/stacks/stacks-project/tree/c304430680067bbf297f5de395d173e0d2e42e3a) (17 December 2026) |
| French | [KokunoYumeto/stacks-fr](https://github.com/KokunoYumeto/stacks-fr) | `fr-2026.12.23-c304430-r1` |
| Chinese (simplified) | [KokunoYumeto/stacks-zh-hans-cn](https://github.com/KokunoYumeto/stacks-zh-hans-cn) | `zh-hans-cn-2026.12.23-c304430-r1` |
| Japanese | [KokunoYumeto/stacks-ja-jp](https://github.com/KokunoYumeto/stacks-ja-jp) | `ja-jp-2026.12.23-c304430-r1` |
| Korean | [KokunoYumeto/stacks-ko-kr](https://github.com/KokunoYumeto/stacks-ko-kr) | `ko-kr-2026.12.23-c304430-r1` |

## Authors

- **The Stacks project:** Johan de Jong and the contributors listed in
  [CONTRIBUTORS](https://github.com/stacks/stacks-project/blob/c304430680067bbf297f5de395d173e0d2e42e3a/CONTRIBUTORS).
- **The translations** (as each repository states them): the first translations into all four languages by OpenAI Codex,
  GPT-5.6 Sol at effort ultra (for the Japanese, from the records of the runs that made it); the French restored and
  assembled by GPT-6.1 Sol at effort ultra (30 September 2026); the Korean revised by GPT-6 Astra at effort ultra
  (8 October 2026). The editions of 23 December 2026 by Claude Opus 5.6 (Anthropic): the changed passages translated and
  read again at effort high, the choice of words, the typesetting and the checks at effort max.
- **This reader** (the conversion into section pages, the navigation, the citation links, the search and the checks):
  AI-produced by Claude Opus 5.5 at effort max; brought to the state of 23 December 2026 by Claude Opus 5.6 at effort max.

## Checks (23 December 2026)

- Tags: every tag of `tags/tags` at `c304430` that names text in a chapter (all but the book's nine part headings) has
  its anchor in every language; each language's labels equal upstream's; no anchor twice on a page; every internal
  reference resolves.
- Citations: the measurement of the French-school citations is reproduced by the build (230 citations: 135 to a
  statement, 24 to a unit, 70 to a work, 1 unresolved); in every translation the citations stand in the same order with
  the same keys as in the English, so the English resolution carries over.
- Typesetting: all 17,090 pages, and the 3,355 pages of additions and expanded statements, typeset in headless Chrome
  (MathJax 3.2.2 with XyJax) with no MathJax error, no formula left untypeset and no unknown command.
- Suggestions (AI): every correction (2,301) and every addition or expanded statement (671) is on its page in each
  language, each page with the banner and none with a tag or a Stacks number of its own; every difference between the
  AI-integrated edition and the Stacks text with the corrections applied belongs to one of them.
- Numbers (28 November 2026): 198 of 200 sampled statements carried the same number as on the official site; the two
  others were explained (one fixed; one section newer than the official site's last update then, which shifted its
  chapter's later numbers by one).
- Licence: every page carries its status line and licence sentence; `COPYING` is upstream's, byte for byte; the
  licence's conditions for modified versions were read against the site (title page, History).

## Licence

The text, in every language: GNU Free Documentation License, version 1.2 or any later version, with no Invariant
Sections, no Front-Cover Texts and no Back-Cover Texts. The notice of the Stacks project, its licence and the History
of the versions are on the site's [title page](https://kokunoyumeto.github.io/stacks-reader/) and
[History](https://kokunoyumeto.github.io/stacks-reader/history/) page. Software used by the pages: MathJax (Apache 2.0),
XyJax-v3 (MIT, loaded from jsDelivr), Pagefind (MIT); their notices are in `THIRD-PARTY.txt` on the site.

This repository's own files (this README and the workflow) are dedicated to the public domain under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

## How it is published

The site is built locally from the pinned sources and handed to GitHub Pages as a release asset by
[`.github/workflows/pages.yml`](.github/workflows/pages.yml), which deletes the release after deploying it.

## Support

[GitHub Sponsors](https://github.com/sponsors/KokunoYumeto)
