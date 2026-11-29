---
name: getting-started
description: Connect to Streya, sign in, choose a workspace, and show the user what they can ask. Use when the user first connects Streya, asks what Streya can do or where to start, or when a Streya tool says the connection is not signed in or the workspace is not enabled.
---

# Getting started with Streya

Streya holds the user's own business data, modelled into views with named measures and dimensions. Every Streya tool is read-only. Start here the first time the user connects, or when they ask what Streya can do.

## Find the workspace

Call `list_workspaces` first. The result depends on who is signed in, so read it before you plan.

- **The call fails with an authentication error.** The user is not signed in. Go to "Sign in" below and do not call another Streya tool until they have.
- **No workspace has `mcp_enabled: true`.** Streya turns on assistant access one workspace at a time. Tell the user to ask their Streya contact to enable it for their workspace. Do not retry.
- **Exactly one workspace is enabled.** Use it. You can leave `workspace_id` out of every other call.
- **Several are enabled.** Ask the user which one, by name. Pass its id to every other call.

## Learn the business

Call `get_workspace_context` once, then `list_views` once. The context holds what the workspace owners wrote about the company, how they define their metrics, and what they want answered. Use those definitions for the rest of the conversation.

Then tell the user, in a few lines:

1. Which workspace you are connected to.
2. What kinds of questions the views can answer, in business words. Group the views by topic, such as sales, customers or inventory. Do not list every view.
3. Two or three example questions built from real view and measure names, such as "What was revenue by month this year?" or "Which ten customers ordered the most last quarter?"

If a view is `denied`, leave it out of the examples. If one is `scoped`, say once that the user sees only part of that data.

## Sign in

Streya signs the user in with their own Streya account through OAuth. There is no API key to paste.

- Claude Code: run `/mcp`, select the Streya server, and finish the sign-in in the browser.
- Codex: run `codex mcp login streya`.
- Claude, ChatGPT, Cursor or another app: call any Streya tool. The app opens the Streya sign-in page. The user signs in and comes back to the chat.

## Choose the skill for the job

| The user wants to                                   | Skill                      |
| --------------------------------------------------- | -------------------------- |
| Know what data exists or what a metric means        | `explore-data`             |
| Get one number, trend, ranking or comparison        | `answer-business-question` |
| Review a period: what changed, what drove it        | `business-review`          |

## How to answer

- Use the user's words and the workspace's metric names. Do not say "MCP", "view schema" or a tool name.
- Lead with the answer, then the few facts that support it.
- End with one next step that fits, not a menu of options.
