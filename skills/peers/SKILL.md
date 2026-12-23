---
name: peers
description: Compare a company with its competitors from Reflexivity's Knowledge Graph - who they are, ranked, optionally within one theme or line of business, what they share and the evidence behind each pairing. Use when the user asks who competes with a company, for its peers or peer group, for competitors in a specific business ("NVIDIA's competitors in AI chips"), for a comps list, or how two companies compare.
---

# Compare a Company with its Peers

Use the `reflexivity-research` tools as the source of truth:
`get_company_competitors`, `get_company_relationships`,
`get_relationship_evidence`, `search_insights`. All are read-only.

## Resolve the company

Pass the user's wording: `securities: [{ "query": "NVIDIA" }]`, or the ref a
previous response gave (`{ "ref": "entity:<tag>" }`). Read `interpretations`
first: `ambiguous` returns `candidates` to show the user; never guess.
`not_found`: say so.

## Find the peers

Call `get_company_competitors`.

- **A line of business named** ("in AI chips", "in cloud", "in GLP-1"): pass it as `theme: { "query": "AI chips" }`. Only competitors that are themselves in that business come back. Read the theme's interpretation before the results: if it resolved to a different theme than the user meant, say which one was used.
- **No business named:** omit `theme`. The list is every ranked competitor.
- **Several companies** ("peers of Shell and BP"): pass both; `competitor_of` says which requested company each competitor belongs to, and shared competitors rank first.
- Competitors arrive strongest first (`rank` 1 = strongest). Keep that order.

## Show what they share

For the top peers (three to five), call `get_company_relationships` once with
the requested company and those peers in `securities`, and no
`relationship_types`: it returns each company's business themes. A theme that
appears for the company and a peer is common ground; a theme only one has is
a difference. Name both. Do not compare more than the edges returned.

When the user asks why two companies compete, hydrate the competitor edge:
pass the `refs` of that competitor to `get_relationship_evidence` (at most 10
per call) and quote `description` and `source_evidence`.

## Recent news on the peer set (when asked)

`search_insights` with the company and the peers as `subjects`, `types`
`["company_catalyst", "earnings_recap"]`, default window the last 30 days.

## Report

1. The company, then its peers in rank order: label, ticker, exchange, rank, and the theme used, if any.
2. Shared and distinct business themes for the top peers.
3. The evidence quoted for any pairing the user asked about.
4. Close with `data_as_of` and anything `coverage`, `source_status` or `omitted_refs` reports as missing.

## Conventions

- These are the Knowledge Graph's competitors, ranked by closeness of competition. There are no prices, valuations or financial metrics here: for a comps table with multiples, say those numbers are not available from these tools rather than estimating them.
- A competitor missing from a theme-scoped list is not "not a competitor": it is not in that line of business in the graph.
- Refs are canonical and opaque. Pass them back verbatim; never construct or edit one.
- Leave `partial_ok` unset unless the user accepts a partial answer. When set, report every `omitted_refs` entry, every `source_status` that is not `ok`, and the `coverage` counts.
- Do not invent competitors or shared themes when results are sparse.
