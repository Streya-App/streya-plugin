---
name: answer-business-question
description: Answer one business question from Streya data, such as a total, a trend over time, a ranking or a comparison between segments. Use when the user asks "how many", "how much", "what was revenue last month", "top 10 customers", "sales by region", "compare this year to last year", or any question that needs a number from their business data.
---

# Answer a business question with Streya

Every figure you give must come from a Streya query result. Never fill a gap with an estimate, an outside source or a number from memory.

## Plan the query

1. Make sure you know the workspace, its context and its views. If not, follow `getting-started` first.
2. Pick the measure, the dimensions, the time range and the filters the question needs. Use the workspace's metric definitions from its context.
3. Call `get_view_schema` on the view, unless you already have it in this conversation.
4. If one missing detail would change the answer, ask one short question. The common one is the time range. Otherwise choose a sensible default, such as the last 12 full months for a trend, and state it in the answer.

## Run it

- Call `query_data` once with one SELECT. The server's instructions carry the query rules. Follow them.
- Run queries one at a time.
- The first query of a session can take up to a minute. Wait for it. Do not rewrite a query only because it was slow.
- If the result is `truncated`, read `truncated_by`. For `limit`, raise the limit or aggregate further. For `size` or `fetch_cap`, aggregate or filter. Never present a truncated total as complete.
- If the call fails, read the code at the start of the error and do what the server's instructions say for it. Fix a `QUERY_VALIDATION` or `REFUSED` error once. For a data service error, tell the user and stop.

## Present the answer

- Lead with the answer in one sentence: the number, the period and the unit. "Revenue was $1.24M in October 2026, up 8% on September."
- Then give the supporting rows. Use a short table for a ranking or a breakdown. Use a chart for a trend over time when the client can draw one, built only from the returned rows.
- Name the definition you used when the workspace has more than one way to count, such as gross or net revenue.
- Arithmetic on the returned rows, such as a growth rate or a share of total, is fine. Say that you computed it.
- If the current period is not over, say that it is partial before you compare it with a full one.
- If a view is `scoped`, say once that the figure covers only the data this user can see.
- An empty result after a valid query is a real answer. Report it, and do not guess why.
- If the user doubts a figure or wants to raise it with Streya, give them the `query_id` from the result behind it.

## How to answer

- Use the user's words. Share the SQL, the view and the field names whenever the user asks for them.
- If the user asks how you got the number, give the view, the measure, the filters and the period, then the SQL if they want it.
- End with one follow-up the data can answer, such as a breakdown of the biggest change.
