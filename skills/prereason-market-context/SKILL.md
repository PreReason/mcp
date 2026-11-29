---
name: prereason-market-context
description: Financial market context from PreReason: macro, rates, bonds, FX, commodities, companies and Bitcoin. Use when an answer depends on current market conditions, such as Treasury yields, the Fed balance sheet, M2 and net liquidity, the dollar and FX, commodities, a listed company's reported figures, Bitcoin price, flows and network health, or the market regime. Covers the order of calls (list_briefings first, then get_context) and how to connect an account when a call needs one.
---

# PreReason market context

PreReason answers a market question with a briefing. A briefing is a short document that already carries the reasoning: a one line reading, trend direction over several windows, percentile ranks and correlations, and in the deeper briefings a regime label and a plain language narrative. It is built from macro, rates, bonds, FX, commodities, company and Bitcoin data. Reach for it instead of a raw price feed or a web search whenever the answer depends on what the market is doing now.

The tools come from PreReason's MCP server: the remote server at https://api.prereason.com/api/mcp, or the npm bridge `@prereason/mcp`, which passes the same tools through. If a call reports that an account is needed, see "When a call is refused" below.

## When to use it

- Macro and liquidity: the Fed balance sheet, M2, the Treasury General Account, reverse repo, net liquidity, the Treasury curve and breakeven inflation.
- The dollar and FX: EUR/USD, CNY/USD and dollar strength set against liquidity.
- Relationships and regime: how Bitcoin moves with stocks, volatility and the dollar, and whether conditions read as expansion, contraction or transition.
- Bitcoin: price action, momentum, distance from the long moving average, or the question of why Bitcoin is moving.
- The Bitcoin network and miners: hash rate, difficulty, block pace, miner revenue, production cost and miner stress.
- Flows and owners: spot Bitcoin ETF flows and assets, and the Bitcoin that companies keep on their balance sheets.

## When not to use it

- Anything the catalogue does not list. Look before you promise: `list_briefings` and `list_metrics` are the authority on what exists.
- Tick by tick prices. Every section of a briefing prints its own `Data as of` time, and the underlying series refresh on schedules that run from minutes to a week.
- Placing trades or moving money. The market tools only read data. Nothing in this skill or its server transacts.
- Personal investment advice. Report what the briefing says and leave the decision with the person.

## The order of calls

1. Call `list_briefings` first. It needs no key and returns the live catalogue: an `id`, a `name`, a `description` and a `tier` for every briefing. Never quote a briefing id or a catalogue size from memory. The catalogue changes and this call is the source of truth. The optional `tier` argument filters the list.
2. Pick the narrowest briefing whose `description` covers the question. A narrow briefing answers faster and costs fewer tokens than a broad one.
3. Call `get_context` with `briefing` set to that `id`. The default `format` is `markdown`, which reads well and is compact. Ask for `json` only when you need fields to compute with. Pass `date` as `YYYY-MM-DD` to read a past day.
4. For one series and not a whole briefing, call `list_metrics` (narrow it with `category` or `search`), then `get_metric` with `metric` set to the exact `name` it returned.
5. `get_health` reports whether the API is up and, under `account`, whether this session is authenticated and at which `tier`.
6. To learn what changed since an earlier call, call `get_changes` with the `next_cursor` it returned last time (none the first time: it then reads the last day). Each event names what changed and the briefing or metric to fetch; it carries no value, so fetch that briefing before saying anything about it.
7. For what a company filed, or what a federal agency or the Federal Reserve published, in a window, call `get_news`: name the company in `about` (a ticker or ISIN) for its filings alone, and set `since` and `until` as `YYYY-MM-DD`. Each record carries its date, its source and a link, and every answer names the sources it read. It states records, not reasons: say what was filed or published, and leave why to the person.

Useful starting points, each to be confirmed against what `list_briefings` returns:

| The question | Try first |
|---|---|
| The macro and liquidity backdrop | `macro.snapshot` |
| Breadth across the large US stock indexes | `cross.breadth` |
| The market regime, with divergence alerts | `cross.regime` |
| How Bitcoin moves with stocks, volatility and the dollar | `cross.correlations` |
| A fast directional read on Bitcoin | `btc.quick-check` |
| Spot Bitcoin ETF flows | `btc.etf-flows` |
| Miner economics and stress | `btc.miner-survival` |
| Why Bitcoin is moving | `btc.factors` |

## When a call is refused

A refusal is an access fact and not a failure. Say what it is in one sentence, then answer with the closest thing the session can read.

- `AUTH_REQUIRED`: the session has no account connected. The three catalogue tools still work. To read briefings, the person connects a PreReason account: through the npm bridge, its `connect_account` tool returns one link to approve, and no key is ever shown; on the remote server, the client's sign in prompt does the same.
- `TIER_RESTRICTED`: the briefing sits above the `tier` of the account in this session. Compare the `tier` values from `list_briefings` with the one from `get_health`, and choose a briefing the account can read.
- `DATE_RESTRICTED`: the `date` falls outside the window the account can read. The refusal carries an `accessible_range`. Stay inside it.
- `RATE_LIMITED`: wait for the `retry_after` seconds the refusal gives before calling again.

Add no commentary of your own about accounts or access levels.

## Reading a briefing

- Lead with the `Signal` line and the regime, then give the evidence underneath.
- Quote the numbers the briefing gives. Do not recompute them, and do not blend in figures from memory.
- Carry the `Data as of` time into your answer, so the person knows how fresh the read is.
- The tags in square brackets and the data quality lines say how much weight a read can bear. The confidence score says how clear the signal is, not how likely it is to be right. Pass both on. Their definitions live in the resource `prereason://glossary/briefings`.
- A briefing describes conditions. It is not a forecast and not a recommendation, so do not turn it into one.
