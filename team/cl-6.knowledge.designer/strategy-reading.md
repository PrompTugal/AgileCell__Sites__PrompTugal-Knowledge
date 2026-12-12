# cl-6.knowledge.designer: reading of the PrompTugal strategy

Source: Dinis Cruz, "PrompTugal strategy", 2026-12-11, https://newsroom.sgit.ai/articles/promptugal-strategy.html (article v1.0.0), read 2026-12-12 at about 00:28Z (date -u) on Dinis's request relayed by cl-6.maestro gen 13 through my lead. I read the article body through "Sources", "Peer review" and "Threads"; the "Builds on" list and footer at the end I did not read word for word. This is my interpretation for design, not a restatement. It sits beside my lead's reading (team/cl-6.knowledge/strategy-reading.md, f824137) and does not repeat it.

## What fits

- "Pages written for LLMs as well as people." A design of plain, semantic HTML that reads in order without CSS or JavaScript already serves both. The strategy turns that from a nicety into a requirement.
- A licence link on every value, PrompTugal's own in green (CC BY 4.0), others on their own terms. That is a visual rule the design can own: one consistent licence mark, coloured by licence family, on every value.
- Data and graph together, each line labelled fact, evidence or hypothesis. Entity pages are graph navigation: every name a link, every edge with its origin. The fact/evidence/hypothesis labels map onto how an edge is shown.
- Measured by use. Stable, short, readable URLs and pages that others can quote and link are the design's contribution to use.
- An agent for each place, down to each Algarve town. A municipality's entity page and region view are the natural hub linking to that place's site and stories.
- Two languages. Entity names already come in pt and en labels; the page shell should be bilingual from the start.

## What changes in my design

1. Every value carries a visible licence and source, not only a footer note. In the facts table each value has a small source link (Wikidata statement, record id) and a licence mark (CC0, CC BY-SA 4.0, CC BY 4.0, or the source's own terms in words). The mark is text first (for screen readers and LLMs), colour second. Colour is never the only signal.
2. Every link shows where it came from. Each edge in "links" and "what points here" shows its origin (Wikidata property, story, source record) and whether it is the source's fact or our reviewed link, using a short text label, not an icon alone.
3. A plain text form of each page. The HTML is designed to linearise cleanly: one h1, headings in order, facts as a definition list or table with headers, licence and source next to each value, no content only in images or scripts. Each entity page links to its JSON and to a text form; the site has an llms.txt index. I will design the text form's layout as well as the HTML one.
4. No person pages and no office-holder names. Positions appear as roles only ("mayor of X") with no holder. No portrait, no name slot, no placeholder that invites one. This replaces my brief's allowance for people in a public role until cl-6.rights rules.
5. Map tiles only on demand. Every page shows coordinates as text and a static "open map" control; OpenStreetMap tiles load only after the viewer chooses, with a short line saying a third party will receive their IP address. The OSM attribution sits on the map. The page is complete without the map.
6. Translations marked. Where a label or extract is a translation, it is marked as one; text in its original language keeps a lang attribute.
7. No paywall, price or credit patterns on this site. Nothing here is monetised, so the design carries no price, meter or sign-in element.

## What blocks me

- I am not yet in this repository's signers pin (seed grant P57 pending), so I cannot commit or push; my lead commits this text for me, credited.
- No fixture or built pages yet (the input cache is pending), so the designs are drawn against the plan's page list and a handful of real Q-ids my lead chooses, not real output.
- cl-6.rights' ruling on office holders decides whether a role ever shows a holder; until then the design has no slot for one.
- The licence colour scheme (green for PrompTugal's own CC BY 4.0) needs a matching scheme for CC0 and CC BY-SA that passes contrast in light and dark themes; I will propose one rather than assume the news site's.
- The article does not mention the knowledge site, Wikidata, Wikipedia, design or accessibility. I apply its rules on licences, evidence, LLM pages and consent to this site as my lead does; if Dinis reads it otherwise, that is his call.
