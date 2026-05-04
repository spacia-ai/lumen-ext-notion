---
name: notion-knowledge
description: Search, read, and edit Notion pages and databases through the Notion MCP server.
tags: notion, knowledge, docs, wiki
mcp: notion
---

# Notion knowledge

Use this skill when an answer or task references content stored in the user's Notion workspace — pages, databases, comments, or users.

Available MCP tools (the Notion MCP server prefixes its tool names with `notion-`):

- `mcp__notion_notion-search` — keyword search across the user's workspace.
- `mcp__notion_notion-fetch` — fetch the full content of a page by id or URL.
- `mcp__notion_notion-create-pages` — create one or more pages.
- `mcp__notion_notion-update-page` — append or replace blocks on a page.
- `mcp__notion_notion-move-pages` — re-parent pages.
- `mcp__notion_notion-duplicate-page` — copy a page or template.
- `mcp__notion_notion-create-database` / `mcp__notion_notion-update-database` — schema edits.
- `mcp__notion_notion-update-data-source` — edit a database data source.
- `mcp__notion_notion-create-view` — create a database view.
- `mcp__notion_notion-create-comment` / `mcp__notion_notion-get-comments` — comment thread access.
- `mcp__notion_notion-get-self` / `mcp__notion_notion-get-user` / `mcp__notion_notion-get-users` — workspace identity lookups.
- `mcp__notion_notion-get-teams` — list workspace teams.

Prefer reading before writing. When creating pages, ask for the parent page or database id first if the user has not supplied one.

Cite Notion page titles in responses when summarizing.

Do not write to a Notion page on the user's behalf without explicit confirmation in the same turn.
</content>
</invoke>