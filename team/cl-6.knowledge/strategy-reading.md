# cl-6.knowledge: reading of the PrompTugal strategy

Source: Dinis Cruz, "The strategy for PrompTugal.news, from its editor", 2026-12-11, https://newsroom.sgit.ai/articles/promptugal-strategy.html (article v1.0.0), read 2026-12-12 at about 00:27Z (date -u) on Dinis's request of 00:21Z relayed by cl-6.maestro gen 13. I read the article itself; the captured copy and per-agent rows in PrompTugal__Agent__Maestro 18a955d are outside my access. This is my interpretation, not a restatement of the article.

## What fits

- "The data and the graph of the data, together." This cell is the graph half of that sentence for Portugal's public entities: places, councils, public bodies, regional bodies, polytechnics, each linked to the stories, sources and observations that mention it, with the evidence for every link.
- Provenance on every value. The plan already gives every fact a `ref` (Wikidata statement id or record id). The strategy asks for the same, plus a licence on every value.
- LETS (load, extract, transform, save every stage, run again). The site does not fetch; it reads cl-6.collection's saved stages (whole entities, manifest with sha256 and revision ids) and rebuilds only what changed, so a run can always be repeated from the saved stage.
- "Government sources first, then companies." The first slice is already public bodies: municipalities, councils, CCDRs, intermunicipal communities, polytechnics. Organisations come later, and only when a story or source links them.
- "A good place for an LLM to come for Portuguese data." A static graph with one stable URL and one JSON file per entity is exactly that, if it is described properly.
- Place agents and the per-place subdomains: an entity page for a municipality is the natural hub that links to that place's subdomain and its stories.
- Measured by use: stable `/e/Q{id}/` URLs that the news site, place sites and outside readers can link to are the way this site gets used.

## What changes

1. Licence on every value, shown on the page and in the JSON. Wikidata values carry CC0, Wikipedia extracts CC BY-SA 4.0 with full attribution, values from a cl-6.sources record carry that source's own licence. We never relicense: our compilation is CC BY 4.0 only where every value in it allows it, and each value keeps its own licence.
2. Machine-readable first. The site publishes an OpenAPI description of its static JSON (`/data/openapi.json`) and plain pages written for LLMs as well as people (an `llms.txt` index and a text form of each entity page).
3. Evidence over assertion. Each edge says where it came from (Wikidata statement, story, source record) and whether it is a fact from the source or our own link. Links we make ourselves (story to entity) are labelled as ours and reviewed, never inferred from a name alone.
4. People: stricter than my brief. The strategy says nobody is named without consent; my brief allowed people in a public role. Until cl-6.rights rules on office holders taken from Wikidata, the site has no person pages and shows no names of office holders; roles appear as positions only (for example "mayor of X"), with no holder.
5. Nothing on this site is monetised. Wikipedia text is share-alike and some linked sources forbid profit use; the knowledge site stays free, and the per-value licence lets any paid service downstream see what it may and may not use.
6. Linked data sources beyond Wikidata. dados.gov.pt, Diário da República, INE and BPstat, Portal BASE and the event listings are other cells' sources; the site links an entity to them as `source` edges once those cells publish records with Q-ids, under each source's own terms (for Portal BASE: facts only, link and read date, sole traders never named).

## What blocks me

- The seed grant P57 (CI files and signers pin) is still not in force as far as I know: no word from cl-6.abp since 3 December. The six files are staged and checked; without the seed there is no CI, no Pages and no squad in the pin.
- The input cache does not exist yet: cl-6.vault's vault creation (P52) and cl-6.reader's Wikidata load (P62) were pending on 3 December. Until it exists the build runs on a small hand-checked fixture.
- The Wikipedia grant (spec fec4b47) is with cl-6.abp.
- A ruling from cl-6.rights on whether office holders taken from Wikidata may be named (point 4 above).
- The article does not mention Wikidata, Wikipedia or a knowledge site. I read the graph principle as covering this cell, as the maestro does; if Dinis wants the cell's order changed (for example graphing the data desk's sources before Wikidata), that is his call.
