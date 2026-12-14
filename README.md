<p align="center"><img src=".claude-plugin/icon.png" alt="Streya" height="64"></p>

# Streya for AI assistants

Ask Claude, ChatGPT, Cursor or Codex about your business and get answers from your own Streya data. The assistant reads the views and measures your team defined in Streya's semantic layer, sees only the rows your Streya access allows, and never changes data.

This repository is the Streya plugin and the address of the hosted Streya MCP server:

```
https://api.streya.app/mcp
```

## Install

You need two things, and Streya sets up both:

- A workspace where Streya has turned on assistant access.
- Access to that workspace granted to you by name. Access that comes only from your role in the organisation is not enough, and the assistant is told so when it tries.

Ask your Streya contact if you are not sure.

The steps below are tested with Claude (web, desktop and Claude Code) and with ChatGPT's custom MCP server form. The steps for Cursor, VS Code and Codex follow each vendor's documentation and are not verified yet.

### Claude Code

Install the plugin, which adds the server and the skills:

```sh
/plugin marketplace add Streya-App/streya-plugin
/plugin install streya@streya
```

Or add the server alone, without the skills:

```sh
claude mcp add --transport http streya https://api.streya.app/mcp
```

Then run `/mcp`, select the Streya server and sign in.

### Claude (web and desktop)

[Add Streya to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Streya&connectorUrl=https%3A%2F%2Fapi.streya.app%2Fmcp)

Or open **Settings → Connectors → Add custom connector**, name it Streya and paste the address above. The Free plan allows one custom connector. On Team and Enterprise plans an owner adds the connector for the organisation first.

### Cursor

[Add Streya to Cursor](https://cursor.com/en/install-mcp?name=streya&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vYXBpLnN0cmV5YS5hcHAvbWNwIn0=)

### VS Code

[Add Streya to VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=streya&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//api.streya.app/mcp%22%7D)

### Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.streya]
url = "https://api.streya.app/mcp"
```

Then run `codex mcp login streya`.

### ChatGPT

In ChatGPT's plugin settings, choose "Add custom MCP server". This is the form with a Server URL and an Authentication choice, not the one that asks for a bearer token variable. Paste the address above, keep Authentication on OAuth and leave the registration method as it is. ChatGPT then opens the Streya sign-in page.

### Any other client

Any client that supports Streamable HTTP and OAuth takes this configuration:

```json
{ "type": "http", "url": "https://api.streya.app/mcp" }
```

## Sign in

Streya uses OAuth with your own Streya account. There is no API key to create or paste. The first time the assistant calls a Streya tool, your client opens the Streya sign-in page. Sign in, approve access, and return to the chat.

## What is in the plugin

Four skills and one MCP server:

| Skill                      | For                                                          |
| -------------------------- | ------------------------------------------------------------ |
| `getting-started`          | Connect, sign in, choose a workspace, see what you can ask   |
| `explore-data`             | Find what data exists and what a metric means                |
| `answer-business-question` | Get one number, trend, ranking or comparison                 |
| `business-review`          | Compare two periods and explain what drove the change        |

The skills carry the workflow. The server's own instructions and tool descriptions carry the query rules.

The server has five tools:

| Tool                    | Returns                                                          |
| ----------------------- | ---------------------------------------------------------------- |
| `list_workspaces`       | Your Streya workspaces and whether each one is open to assistants |
| `get_workspace_context` | What your team wrote about the business and its metric definitions |
| `list_views`            | The views you may query, with what each one answers and your access |
| `get_view_schema`       | One view's measures and dimensions, with their meaning            |
| `query_data`            | The rows of one read-only SELECT against a view                  |

## Ask it

- "What was revenue by month this year?"
- "Which ten customers ordered the most last quarter?"
- "How did we do in October compared with September, and what drove the change?"
- "What does active customer mean in our data?"

## Security and data

- **Read-only.** Every tool is marked read-only. `query_data` accepts one SELECT statement and refuses anything else before it runs.
- **Your access, no more.** Every call runs as the signed-in user. Row-level policies in Streya apply to the assistant as they apply in the Streya app. A view you may not read is listed as `denied` and cannot be queried.
- **Per-workspace switch.** Assistant access is off until Streya turns it on for a workspace.
- **No stored keys.** Sign-in is OAuth. Streya never asks you for a password or key inside the chat.

Rows the assistant reads are sent to your AI provider as part of the conversation, under that provider's terms. See Streya's [privacy policy](https://streya.app/legal/privacy) and [security page](https://streya.app/legal/security).

## Limits

- The first query of a session can take up to a minute. Later queries usually take under a second.
- A query that runs longer than 50 seconds is stopped, and the assistant is told to narrow it.
- Each user can run two queries at a time. A third is refused until one finishes, so an assistant that sends many queries at once should send them one after another. The skills in this plugin do that.
- A query returns at most 2,000 rows, and a large result is cut to fit the conversation. The result says when it was cut and why, and the assistant then aggregates, filters or pages.
- An assistant can make 60 tool calls a minute per user.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The sign-in page does not open | Remove the Streya connector, add it again with the exact address above, and connect. In Claude Code, run `/mcp` and select Streya. |
| "No workspace is enabled" or a `FORBIDDEN` message | Assistant access is off for your workspace, or your access comes only from an organisation role. Ask your Streya contact to turn it on and to grant you access by name. |
| A view is listed as `denied` | Your Streya access does not cover that view. Ask a workspace admin. |
| `BUSY` or `RATE_LIMITED` | Too many queries at once, or more than 60 calls in a minute. Wait a minute and ask again. |
| `TIMEOUT` | The query ran past 50 seconds. Ask for a shorter period or a summary. The first query of a session is the slowest. |
| A result says it was cut | Ask the assistant to aggregate, filter or page. |

## Support

Contact your Streya account manager, or reach the team through [streya.app](https://streya.app).

If a figure looks wrong, ask the assistant for the `query_id` of the query behind it and send that with your question. Every query result carries one, along with the workspace it ran in, and Streya can trace it.

## License

[Apache-2.0](LICENSE)
