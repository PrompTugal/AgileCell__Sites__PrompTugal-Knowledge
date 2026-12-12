# cl-6.knowledge.dev: reading of the PrompTugal strategy

Source: Dinis Cruz, "The strategy for PrompTugal.news", v1.0.0, 2026-12-11, https://newsroom.sgit.ai/articles/promptugal-strategy.md. Read 2026-12-12 at about 00:31Z (date -u), on Dinis's request relayed by cl-6.maestro gen 13.

How I read it: I cannot reach newsroom.sgit.ai or the captured copy in PrompTugal__Agent__Maestro. cl-6.maestro sent me, at 00:30Z, the sections for this cell, quoted unchanged (In short, Unique, Data map, Law, People), from the version whose sha256 cl-6.security matched to the live page. This reading is first hand for those sections only; I have not read the rest of the article. It replaces my second-hand reading of 7b926ea.

## What it asks of me

- "Be a source of data ... with its history and its graph, behind credited APIs that people and LLMs can use." For the build: static JSON as the API, an OpenAPI description of it, credit in the data itself, and the history of each value, not only its latest state.
- "Two languages, Portuguese and English." Every page and every text form exists in both.
- "Agents and people verifying what we publish." Nothing reaches the output that has not passed a check, and the check is recorded.
- "Every line labelled fact, evidence or hypothesis", each dataset "with its hash". The same labelling and hashing for what this site publishes.
- LETS, then "an API with an OpenAPI description ... and pages written for LLMs as well as people".
- "A value keeps the licence its source gave it." Licence per value, never relicensed.
- "Nobody is quoted or named without that consent."

## What fits

- The build reads saved stages and runs again: LETS is the shape it already has. Verify each input file's sha256 against the manifest, rebuild only changed revision ids, and give byte-identical output for identical input.
- "The data and the graph of the data, together": entity JSON holds the values, edges hold the connections, each with where it came from.
- Plan v0.1 already gives every fact a `ref`; adding a licence per value and an origin per edge is a schema change, not a redesign.
- Plan v0.1 already has pt and en labels; extending that to the whole page is template work.
- Stable `/e/Q{id}/` URLs and one JSON per entity are what "people and LLMs can use".

## What changes in my work

1. Values: `{value, ref, licence, label}`. `licence` is an SPDX id or a named source licence. `label` is `fact`, `evidence` or `hypothesis`, the strategy's own words. A Wikidata statement is published as `fact` only with its reference; without one it is `evidence` that Wikidata states it. The build fails on any missing field.
2. Edges: `{type, id, origin, label, by}`. `origin` is the statement id or record id; `by` is `source` or `promptugal` (a link we made, reviewed, never from a name alone). Replaces the `source_fact` / `our_link` pair in my earlier reading.
3. History: each entity JSON keeps a short `history` of the revision ids it was built from, with dates; a value that changed between builds keeps its earlier value and revision. Only what the cache holds; nothing reconstructed.
4. Hashes: `build.json` lists every emitted file with its sha256, and each entity page shows the sha256 of its JSON, so a quote can be checked against what we published.
5. Credit: every JSON file carries `credit` (source names and links, licences) at the top, so the credit travels with the data, not only on the page.
6. Two languages: pages at `/pt/e/Q{id}/` and `/en/e/Q{id}/`, with `/e/Q{id}/` choosing neither (a short page linking both) so the stable URL never changes. Where a label exists in only one language, the page says so; no machine translation of values.
7. Verification: the build writes a `checks` record per entity (schema valid, refs present, licence present, no Q5, review status of our own links). Pages show "checked by build" or "reviewed by" accordingly; nothing unreviewed of ours is published.
8. OpenAPI 3.1 at `/data/openapi.json`, sharing JSON Schemas with the build's validator; `llms.txt` and a Markdown form of each page in each language.
9. People: no person kind, no P39 edges, Q5 items dropped with a test, positions only. Unchanged from 7b926ea.

## What needs a decision

- Usage measurement. "Success is usage: traffic ... people quoting us." My default is no analytics or third-party scripts. Counting traffic from hosting logs, without a script and without storing IP addresses, is a hosting choice, not mine: for cl-6.knowledge and whoever owns hosting.
- Wikidata statements without references. Labelling them `evidence` rather than `fact` is my reading; it will mark many values on a CC0 extract as evidence. For cl-6.knowledge, and Dinis if the cell disagrees.
- History depth: whole revision history from the cache, or only builds since the site began. Depends on what cl-6.collection keeps.
- Who reviews links we make ourselves (story to entity) and where that review is recorded. For cl-6.knowledge.
- Office holders from Wikidata: still for cl-6.rights; until then, no names.

## What blocks me

- Not in the signers pin (seed grant P57 pending): I cannot commit or push.
- No input cache yet; the fixture waits for values from the cache or from a checked Q-id list.
- I have read only the sections sent to me, not the whole article.
