---
name: why-did-it-move
description: Explain what drove a company's or a market's recent move, or what an event means for a company, from Reflexivity's published catalyst and earnings insights. Use when the user asks why a stock moved, rallied or fell, what happened to a company this week, what drove a sector or the market, or what an event (earnings, a deal, a regulation, a macro print) means for a company.
---

# Explain a Move or an Event

Use the `reflexivity-research` tools as the source of truth: `search_insights`,
`get_insights`, `get_company_relationships`. All are read-only.

**These tools carry published research, not prices.** They can say what
happened and what Reflexivity's analysis made of it. They cannot say by how
much a stock moved, or confirm that it moved at all. Say so once, plainly,
when the user's question assumes a price move, and never state a price,
return or percentage that a returned insight does not state itself.

## Set the window

Use the user's words: "today" and "this week" are the last 1 and 7 days, "this
month" 30, "since earnings" starts on the last earnings recap's date. Default
to the last 7 days for "why did it move". Pass `from` and `to` as `YYYY-MM-DD`
and echo the returned `window` in the answer.

## Find what happened

Call `search_insights`:

- **A company:** `subjects: [{ "query": "Tesla" }]`, `types: ["company_catalyst", "earnings_recap", "earnings_preview"]`. Read `interpretations` first; on `ambiguous`, show the candidates and ask.
- **A sector, theme or the market:** a theme subject (`{ "query": "semiconductors", "kind": "theme" }`) with `types: ["company_catalyst", "market_catalyst"]`, or no subject and `types: ["market_catalyst"]` for the market as a whole.
- **Check the theme you got.** A theme query resolves to the theme service's best match, which can be narrower than meant ("semiconductors" can resolve to Automotive Semiconductors). Read the theme interpretation's `selected.label` before searching on: if it is not what the user meant, say which theme was used, and search the companies the user cares about instead, or ask for the exact theme name.
- **An event's impact on a company** ("what does the tariff news mean for Apple"): the company as the subject with `company_catalyst` and `market_catalyst`; the matching catalyst is the one whose title names the event.

Then call `get_insights` on the two or three most relevant refs (at most 5 per
call, `include: ["summary", "sections"]`). Quote the takeaway and keep the
numbers as returned.

## When nothing is found

An empty result means no published insight in the window, not that nothing
happened. Widen the window once (to 30 days) and say that you did. If still
empty, say that Reflexivity has no published catalyst for it in that period;
do not explain the move from general knowledge as if it came from these tools.

For a company outside the US, earnings insights may be missing even when the
company reported. Say so rather than implying no results.

## Add context (optional)

When the catalyst concerns one of the company's businesses, a call to
`get_company_relationships` (no `relationship_types`) shows how central that
business is: a catalyst on its rank-1 theme matters more than one on its
fifteenth.

## Report

1. The answer in one or two sentences: the main driver, with its insight's title and date.
2. Each relevant insight, newest first: type, title, `published_at`, sentiment, and its takeaway, with the ref.
3. Other things published in the window that may also have mattered.
4. Close with the `window`, `data_as_of`, and anything `coverage` or `source_status` reports as missing.

## Conventions

- Separate what an insight says from your reading of it.
- Refs are canonical and opaque. Pass them back verbatim; never construct or edit one.
- Leave `partial_ok` unset unless the user accepts a partial answer.
- Do not invent catalysts, dates or figures when results are sparse.
