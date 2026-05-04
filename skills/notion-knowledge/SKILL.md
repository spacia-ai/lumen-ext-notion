---
name: notion-knowledge
description: Search, read, and edit Notion pages and databases through the Notion MCP server.
tags: notion, knowledge, docs, wiki
mcp: notion
---

# Notion knowledge

Use this skill when an answer or task references content stored in the user's Notion workspace — pages, databases, comments, or users.

Available MCP tools:

- `mcp__notion_search` — keyword search across the user's workspace.
- `mcp__notion_fetch` — fetch the full content of a page by id or URL.
- `mcp__notion_create_pages` — create one or more pages.
- `mcp__notion_update_page` — append or replace blocks on a page.
- `mcp__notion_move_pages` — re-parent pages.
- `mcp__notion_duplicate_page` — copy a page or template.
- `mcp__notion_create_database` / `mcp__notion_update_database` — schema edits.
- `mcp__notion_create_comment` / `mcp__notion_get_comments` — comment thread access.
- `mcp__notion_get_self` / `mcp__notion_get_user` / `mcp__notion_get_users` — workspace identity lookups.

Prefer reading before writing. When creating pages, ask for the parent page or database id first if the user has not supplied one.

Cite Notion page titles in responses when summarizing.

Do not write to a Notion page on the user's behalf without explicit confirmation in the same turn.
