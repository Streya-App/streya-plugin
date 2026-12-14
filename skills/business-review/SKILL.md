---
name: business-review
description: Build a period review from Streya data, such as a weekly or monthly summary, a quarter against the previous quarter or the same quarter last year, or an explanation of what drove a change. Use when the user asks "how did we do this month", "give me a weekly review", "why did sales drop", "what changed since last quarter", or wants several metrics compared side by side.
---

# Build a business review with Streya

A review is several queries read together. Plan them before you run any, and keep every figure tied to the query that returned it.

## Plan

1. Make sure you know the workspace, its context and its views. If not, follow `getting-started` first.
2. Fix the two periods to compare. Default to the last full period against the one before it, and say which you chose. Use the same length and the same time dimension for both.
3. Pick three to six headline measures. Prefer the metrics the workspace context says matter. If it names none, pick the measures that describe volume, value and customers.
4. Write the list of queries before you run them. A typical review needs:
   - one query for the headline measures in both periods,
   - one breakdown per headline change worth explaining, by the dimension most likely to explain it, such as product, region or channel,
   - one top-movers query when the user asks what drove a change.

## Run

- Call `get_view_schema` once for each view you will use.
- Run the queries one at a time with `query_data`. Follow the server's query rules and its error codes.
- Check `truncated` on every result. A breakdown cut by its limit cannot explain a total.
- Stop after about eight queries and present what you have. Offer to dig further rather than running more.

## Present

Lead with the two or three findings that matter most, each in one sentence with its number. Then:

1. A table of the headline measures: this period, last period, change and change in percent.
2. For each big change, the breakdown rows that explain it. Name the segment that moved the most.
3. A chart only where a trend reads better than a table, built from the returned rows.

Rules for the numbers:

- Compute changes and shares from the returned rows and say that you computed them.
- Say when a period is partial. Do not compare a partial period with a full one without saying so.
- Use the same definition for a measure in both periods.
- If a view is `scoped`, say once that the review covers only the data this user can see.
- Do not explain a change with a cause the data does not show. Write "the data shows the drop came from the West region", not why the West region dropped.

## How to answer

- Write for a manager who reads the first three lines. Put the findings there.
- Write in business words. Share the SQL, the views and the field names whenever the user asks.
- End with one next question the data can answer.
