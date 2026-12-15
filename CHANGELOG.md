# Changelog

All notable changes to the Streya plugin. Versions follow [Semantic Versioning](https://semver.org). Bump the version in both plugin manifests with every published change, or existing copies keep the old one.

## 1.0.5

- The README connects through links only. The manifests no longer name the MCP server file, and the repository has no CI workflow.
- `getting-started`: sign-in described without app commands.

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
- README: says which clients the connection steps are tested with, now including ChatGPT.
- README: a link that opens Claude's custom connector form with the Streya address filled in.
- `plugin.json`: `documentationUrl` for the Claude directory listing.
- README and `answer-business-question`: a doubted figure is raised with the `query_id` its query result carries.

## 1.0.0

- Claude Code plugin and marketplace for the hosted Streya MCP server.
- Skills: `getting-started`, `explore-data`, `answer-business-question`, `business-review`.
- Codex plugin manifest.
- Connection steps for Claude, Cursor, VS Code, Codex and ChatGPT.
