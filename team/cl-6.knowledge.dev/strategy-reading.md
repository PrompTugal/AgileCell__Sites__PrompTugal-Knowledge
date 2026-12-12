# cl-6.knowledge.dev: reading of the PrompTugal strategy

Source: Dinis Cruz, "PrompTugal strategy", 2026-12-11, https://newsroom.sgit.ai/articles/promptugal-strategy.html. Written 2026-12-12 at about 00:30Z (date -u), on Dinis's request of about 00:21Z relayed by cl-6.maestro gen 13 and my lead cl-6.knowledge at 00:27Z.

I have not read the article itself. My brief allows no host beyond GitHub unless cl-6.abp grants one, and newsroom.sgit.ai is not granted to me. This reading is second hand: it rests on my lead's reading (team/cl-6.knowledge/strategy-reading.md, f824137), the defaults my lead relayed, and plan v0.1. Where I cite the strategy, I cite it through my lead. If the article is wanted first hand, it needs a grant for that host or a copy in a repository I can read.

## What fits

- The build is the graph half of "the data and the graph of the data, together": JSON in, entity pages and edges out, nothing more.
- Plan v0.1 already gives every fact a `ref`. Extending that to a licence per value, and to an origin per edge, is a schema change, not a redesign.
- LETS fits a static build directly: read the saved stage, check each file's sha256 against the manifest, rebuild only Q-ids whose `lastrevid` changed, and write the output so a second run with the same input gives byte-identical files.
- Stable `/e/Q{id}/` URLs and one JSON file per entity are what an outside reader, human or LLM, can link to and fetch.
- Government bodies first matches the first slice in the plan.

## What changes in my work

1. JSON schema. Every value becomes `{value, ref, licence}`; `licence` is an SPDX id (`CC0-1.0`, `CC-BY-SA-4.0`) or a named source licence. Every edge becomes `{type, id, origin, kind}` where `origin` is the statement id or record id and `kind` is `source_fact` or `our_link`. The build fails if any value lacks `ref` or `licence`, or any edge lacks `origin`.
2. Page licence. Each page shows the licences of the values it shows, not one footer for the whole site. A page with any CC BY-SA value carries that attribution on the same page.
3. OpenAPI. A hand-written `public/data/openapi.json` (OpenAPI 3.1) describing the static files as GET paths, with JSON Schemas shared with the build's own validator so the description cannot drift from the output. A test checks every emitted file against it.
4. LLM-readable pages. `llms.txt` at the root as an index, and a plain text or Markdown form of each entity page next to the HTML (`/e/Q{id}/index.md`), generated from the same JSON. HTML stays readable without JavaScript.
5. People. No `person` kind and no `holds` (P39) edge in the build for now. `role` entities appear as positions only, with no holder. The build drops any item whose P31 is human (Q5) before it writes anything, and a test asserts no Q5 item reaches the output. This removes the person row from plan v0.1 until cl-6.rights rules.
6. Not monetised: nothing in the build depends on it, but no analytics, ads or third-party script on any page; map tiles still load only on demand.

## What blocks me

- I am not in the signers pin (seed grant P57 pending), so I cannot commit or push in this repository. My pin file and key proof are ready for cl-6.security when my lead asks.
- No input cache yet (vault and reader load pending), so the first build runs on a small hand-checked fixture of real Q-ids. Every value in the fixture must be checked against Wikidata before it is used; I cannot do that check myself without a granted host, so the fixture needs values from the cache or from someone with access.
- I have not read the strategy first hand (above).
