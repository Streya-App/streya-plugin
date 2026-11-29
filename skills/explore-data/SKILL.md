---
name: explore-data
description: Show what data a Streya workspace holds, which view answers a question, and what a measure or dimension means. Use when the user asks "what data do we have", "where can I find X", "what does this metric mean", "how is revenue defined", or before a question whose view is not obvious.
---

# Explore the data in Streya

Use this skill to answer questions about the data itself, not about the numbers in it. To get a number, use `answer-business-question`.

## Find the right view

1. If you have not yet called `get_workspace_context` and `list_views` in this conversation, call them now, once each.
2. Match the user's question to view descriptions, not to view names alone. Two views can share a word and answer different questions.
3. Call `get_view_schema` on each view that might fit. Keep the result and do not call it again for the same view.
4. Name the view that answers the question and say why in one sentence. When two views could answer it, say how they differ and which one the workspace context prefers.

Never guess a view or column name. If nothing fits, say so and name the closest views.

## Explain a measure or dimension

- Quote the workspace's own definition when the workspace context has one. It wins over a generic meaning.
- Otherwise use the description from the schema. Say which view it comes from.
- Say what time dimension a measure is usually read against, such as order date or invoice date, when the schema shows more than one.
- If the description is empty, say that the workspace has not documented it. Do not invent a definition.

## Access

`list_views` marks each view `full`, `scoped` or `denied`.

- `scoped`: a row-level policy narrows what this user sees. Say so when you describe the view.
- `denied`: the user may not read it. Name it only to say they would need access. Do not query it.

## Personal data

Schemas can include names, emails and addresses. Describe that such columns exist when the user asks. Prefer id columns when you plan rankings of people.

## How to answer

- Answer in business words, with view and measure names in plain text only when the user will need them again.
- Do not dump a full schema. List the five to ten fields that matter for the user's question.
- End with a question the data can answer, phrased so the user can ask it next.
