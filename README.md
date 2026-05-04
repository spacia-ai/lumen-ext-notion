# lumen-ext-notion

A community Lumen extension that contributes a **Notion** MCP server and a `notion-knowledge` skill, so an Agent can search and edit pages in the user's Notion workspace through the official Notion MCP service at `https://mcp.notion.com/mcp`.

## Install in Lumen

1. Open `http://127.0.0.1:7878/setup/plugins` in your Lumen instance.
2. Paste the source URL into the **From a source** field:
   ```
   github.com/spacia-ai/lumen-ext-notion
   ```
3. Lumen fetches `lumen.extension.toml` from this repo, parses the manifest, and shows a preview card with the contributed adapter (`notion.knowledge_base`).
4. Accept the preview to register the extension. Lumen will then offer to connect Notion via OAuth on the agent assignment screen, the same way Linear and Exa do today.

## Manifest layout

| File | Role |
|---|---|
| `lumen.extension.toml` | Extension manifest (read by `lumen-extension-source-github`) |
| `lumen.worker.toml` | Worker pack manifest (skills, MCP server contributions, auth scheme) |
| `mcp/notion.toml` | MCP server descriptor — declares the remote SSE endpoint and the `{secret:notion/NOTION_OAUTH_TOKEN}` placeholder used by the unified secret store |
| `skills/notion-knowledge/SKILL.md` | Agent-facing skill instructions |

## Credential

The Notion MCP server uses Bearer token auth. Once OAuth completes, Lumen stores the token under namespace `mcp:notion`, key `NOTION_OAUTH_TOKEN`. The `{secret:notion/NOTION_OAUTH_TOKEN}` placeholder in `mcp/notion.toml` resolves it at request time via Lumen's `SecretStorePlaceholderResolver`.

## License

MIT
