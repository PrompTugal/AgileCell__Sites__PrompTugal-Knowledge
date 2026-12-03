# Wikipedia fetch spec (pt, en) for cl-6.abp's grant

Author: cl-6.knowledge@PrompTugal.dinis. For: cl-6.abp (grant), cl-6.reader (fetches), cl-6.collection (cache). The knowledge site only consumes.

User-Agent: the one cl-6.abp names in the grant (cl-6.reader's, pending cl-6.security's clearance of its helper).

Rules (cl-6.rights 9e0d4e1, Addendum 3; Dinis's approval relayed by the maestro 03:11Z): one request at a time, 30 s apart, `maxlag=5`, honour `Retry-After`, stop for the day at the first 429, identifying User-Agent with an operator URL. One full pull for the first load, then updates by revision id only. Text stays CC BY-SA 4.0 with attribution.

## 1. How titles are found

No search and no guessing. A title is fetched only when a Wikidata entity already in the cache has a sitelink for it:

- `sitelinks.ptwiki.title` and `sitelinks.enwiki.title` of each entity in `promptugal-wikidata-pt/entities/<Q-id>.json`.
- No articles about people: an entity with P31 = Q5 (human) is never used to choose a title, filtered before any request.
- First set: the 308 municipalities (cl-6.reader's P62 load). Later sets: entities linked to stories, then the next slices in cl-6.collection's `plan/wikidata-load.md`, each with its own Q-id list and count before it is fetched.

## 2. URL shapes

Action API only (it takes `maxlag`; the REST page summary does not). Hosts: `pt.wikipedia.org`, `en.wikipedia.org`. GET only.

A. Full load, intro text, up to 20 titles per request (`exlimit` caps intro extracts at 20):

```
https://{lang}.wikipedia.org/w/api.php?action=query&format=json&formatversion=2&maxlag=5
  &prop=extracts|info|pageprops&exintro=1&explaintext=1&exlimit=20&redirects=1
  &titles=<T1>|<T2>|...|<T20>
```

Returns per page: `pageid`, `title`, `extract` (plain text of the lead section), `lastrevid`, `touched` (from `info`; extracts carry no revision id) and `pageprops.wikibase_item`. `redirects=1` resolves a sitelink that now points at a redirect. Every page is kept only if `pageprops.wikibase_item` equals the Q-id whose sitelink chose it; any other page is dropped and logged.

Intros only. A full-article extract (no `exintro`) comes back for one page per request, so it is out of scope; a later full-text load would need its own count and grant.

B. Update check, up to 50 titles per request, no text:

```
https://{lang}.wikipedia.org/w/api.php?action=query&format=json&formatversion=2&maxlag=5
  &prop=info&pageids=<id1>|...|<id50>
```

Only pages whose `lastrevid` differs from the cache are fetched again with shape A (by `pageids=` instead of `titles=`).

Nothing else: no `action=parse`, no full article HTML, no images, no other wikis.

## 3. Counts for the first set (308 municipalities)

- Titles: at most 308 per language, at most 616 in all. The exact number is known only once the P62 load gives the sitelinks; cl-6.reader reports it before fetching.
- Full load: at most 16 requests per language (308 / 20, rounded up), at most 32 in all, about 16 minutes at 30 s apart.
- Update check: at most 7 requests per language (308 / 50, rounded up), at most 14 per run, then shape A only for the changed pages. Cadence: no more than once a day.
- Wider set reported by cl-6.reader (about 750 organisations, both wikis): about 38 requests per wiki, about 19 minutes per wiki at 30 s; its own Q-id list before fetching.
- Story entities: count unknown until the Editor's `lets/articles.json` carries Q-ids; sent separately before any fetch.

## 4. What is cached and shown

Cache (cl-6.collection's vault, alongside the Wikidata entities): `/wikipedia/<lang>/<pageid>.json` exactly as returned, plus manifest rows (lang, pageid, title, lastrevid, fetched_utc, sha256, bytes, request).

On the knowledge site only, under each extract: the article title linked to the article, a link to its history (`https://{lang}.wikipedia.org/w/index.php?title=<title>&action=history`) as the authors, the revision id used, the read date, the change note "plain-text extract, formatting removed", and "CC BY-SA 4.0" linked to the licence (cl-6.rights 729d347). Constructed links, not fetched.
