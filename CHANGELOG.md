# Changelog

All notable changes to the Streya plugin. Versions follow [Semantic Versioning](https://semver.org). Bump `version` in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` with every published change, or installed copies keep the old one.

## 1.0.4

- The plugin carries no image files. The Claude directory listing keeps the icon it imported when the plugin was submitted.

## 1.0.3

- The plugin carries one image, its icon, where the Claude directory expects it. Codex and the README use the same icon.

## 1.0.2

- Skills: the assistant shares the SQL, views and fields behind an answer whenever the user asks, and no longer avoids technical terms.
- README: a troubleshooting section.

## 1.0.1

- README: access needs a grant by name on the workspace, not only an organisation role.
- README: limits match the server (50-second query time, two queries at a time, 2,000 rows, 60 calls a minute).
- README: says which clients the install steps are tested with, now including ChatGPT, with the steps for its custom MCP server form.
- README: a link that opens Claude's custom connector form with the Streya address filled in.
- `plugin.json`: `documentationUrl` for the Claude directory listing.
- README and `answer-business-question`: a doubted figure is raised with the `query_id` its query result carries.

## 1.0.0

- Claude Code plugin and marketplace for the hosted Streya MCP server.
- Skills: `getting-started`, `explore-data`, `answer-business-question`, `business-review`.
- Codex plugin manifest.
- Install steps for Claude Code, Claude, Cursor, VS Code, Codex and ChatGPT.
