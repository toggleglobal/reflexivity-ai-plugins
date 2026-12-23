---
name: watchlist-brief
description: Brief a watchlist, basket or list of companies from Reflexivity - what the names do, the themes they share and where the list is concentrated, the competitors they share, and what was published on them recently. Use when the user asks about their watchlist or portfolio as a whole, what their holdings have in common, their thematic exposure, what happened across their names this week, or for a portfolio briefing.
---

# Brief a Watchlist or Portfolio

Use the `reflexivity-research` tools as the source of truth:
`list_saved_universes`, `get_company_relationships`, `get_company_competitors`,
`find_theme_companies`, `search_insights`, `get_insights`. All are read-only.

## Pick the list

- "My watchlist" or a named list: call `list_saved_universes` and pick the one the user named; if several could fit, show them (name, type, count) and ask. Pass `saved_universe_type` and `saved_universe_id` in every later call. Never list the constituents yourself.
- An index basket ("the DAX", "the Nasdaq 100"): it is a `basket` in the same list.
- A list the user typed: `securities: [{ "query": "..." }, ...]`. Read `interpretations`; on `ambiguous`, show the candidates and ask.

Very large lists (over 1,600 companies) are refused by the relationship tools
with `RESPONSE_BUDGET_EXCEEDED`; say so and offer a smaller list.

## What the names do and share

Call `get_company_relationships` on the list with no `relationship_types`. It
returns business themes, strongest first across the whole list, and
`type_counts`. Page with `cursor` until you have the rank 1 to 3 themes of
every name, or `has_more` is false.

- **Concentration:** count the companies per theme. A theme carried by many names is where the list is concentrated; name the top five with their company counts.
- **Outliers:** names whose top themes no other name shares.
- For country or macro exposure, call again naming `relationship_types: ["country"]` or `["macro_theme"]` only when the user asks; `type_counts` says whether there is any.

To check one theme across the list ("how exposed am I to AI?"), call
`find_theme_companies` with that theme and the list as the filter: it reads
the whole theme first, so every exposed name is found. State how many of the
list's names came back, and the theme that was used: read the theme
interpretation's `selected.label`, since a query can resolve to a narrower
theme than the user meant.

## Shared competitors (when asked)

`get_company_competitors` on the list: competitors that several names share
rank first, with `competitor_of` naming them.

## What happened this week

`search_insights` with the list, `types: ["company_catalyst", "earnings_recap", "earnings_preview"]`, window the last 7 days unless the user said otherwise. Group the results by company, newest first, and hydrate only the few worth quoting with `get_insights` (at most 5 per call).

Names with nothing published are not news-free: say how many names had no insight in the window. For non-US names, earnings insights may be missing even when the company reported.

## Report

1. The list: name, type and number of companies.
2. Where it is concentrated: the top themes with company counts, then the outliers.
3. What happened: insights grouped by company.
4. Close with the window, `data_as_of`, and anything `coverage` or `source_status` reports as missing.

## Conventions

- These tools have no prices, weights or holdings sizes: concentration here means how many names share a theme, not how much money is in it. Say so if the user asks about portfolio weight or risk.
- Refs are canonical and opaque. Pass them back verbatim; never construct or edit one.
- Leave `partial_ok` unset unless the user accepts a partial answer. When set, report every source that is not `ok` and the `coverage` counts.
- Do not invent exposures or news when results are sparse.
