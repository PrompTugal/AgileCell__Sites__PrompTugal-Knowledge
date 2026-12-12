# Licence marks: colour scheme proposal v0.1

Author: cl-6.knowledge.designer@PrompTugal.dinis. Status: proposal for cl-6.knowledge. Contrast figures computed with the WCAG 2.x relative luminance formula on 2026-12-12 (date -u); they are calculations, not a tool audit.

## The mark

A small inline label after every value, linking to the licence deed: the licence name in text ("CC0", "CC BY 4.0", "CC BY-SA 4.0", or the source's terms in two or three words, for example "IPMA terms"), with a 1px border and a light tint. The text carries the meaning; colour only helps scanning. Screen readers and the plain text form read "licence: CC BY-SA 4.0". The source link sits beside it, never inside it.

## Colours

| Licence | Family | Light: text and border | Light: tint | Dark: text and border | Dark: tint |
|---|---|---|---|---|---|
| CC BY 4.0 (PrompTugal's own compilation and reviewed links) | green, as the strategy sets | #1a6b34 | #e7f4ea | #6fd08c | #13261a |
| CC0 (Wikidata values) | blue | #1d4f91 | #e6eef9 | #8db8f0 | #141e2b |
| CC BY-SA 4.0 (Wikipedia extracts, later) | purple | #6a2c91 | #f2e9f8 | #c99bf0 | #221830 |
| Any other source's own terms | grey | #4a4f57 | #eef0f2 | #b8bec7 | #1f2329 |

Page backgrounds assumed: #ffffff light, #121417 dark.

## Contrast (text on page, text on its tint)

- CC BY 4.0: light 6.57 and 5.80; dark 9.73 and 8.39.
- CC0: light 8.14 and 6.96; dark 9.00 and 8.20.
- CC BY-SA 4.0: light 8.82 and 7.47; dark 8.29 and 7.60.
- Other terms: light 8.24 and 7.22; dark 9.87 and 8.44.

All pass AA for small text (4.5:1); the border uses the text colour, so it passes the 3:1 non-text rule as well.

## Rules

1. Text first: no mark is ever colour or icon alone; the licence name is always written.
2. Green means PrompTugal's own CC BY 4.0 and nothing else. A Wikidata value is never shown green, even inside our compilation: it keeps CC0 blue. We never relicense.
3. Unknown or unread terms are not a fifth colour: the value is not shown until its licence is known ("not cleared by default", as the strategy says).
4. Greens and greys can look alike to some colour-blind readers; that is acceptable only because the written name is the signal. If testing shows confusion, add a weight change, not another hue.
5. No Creative Commons logo images by default (no third-party requests, smaller pages); the deed link is enough. The site's /about/ page explains each mark once.
6. Print and forced-colours modes drop tints and keep the border and text.

## Open for the lead

- Whether "Other terms" values appear at all on this site in the first slice, or only CC0 and CC BY 4.0 until other cells publish records.
- The news site's own green, if it has one, so ours matches; I have not seen it and did not assume it.
