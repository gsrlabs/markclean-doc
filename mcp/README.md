# MarkClean MCP

MarkClean provides a remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server. It allows AI assistants and coding agents to fetch web pages and convert them into clean Markdown.

## Connection details

| Parameter             | Value                                |
| --------------------- | ------------------------------------ |
| MCP endpoint          | `https://markclean.online/api/mcp`   |
| Transport             | Streamable HTTP                      |
| Authentication        | API Key                              |
| Authentication header | `Authorization: Bearer YOUR_API_KEY` |
| Tool                  | `convert_url_to_markdown`            |

The MCP server uses the same MarkClean conversion service, credits, caching, and usage limits as the REST API.

## Available tool

### `convert_url_to_markdown`

Fetches a web page and converts it into clean Markdown optimized for LLM agents.

| Parameter             | Type    | Required | Default | Description                              |
| --------------------- | ------- | -------- | ------- | ---------------------------------------- |
| `url`                 | string  | Yes      | —       | URL of the web page to convert           |
| `include_title`       | boolean | No       | `true`  | Add the page title as an H1 heading      |
| `include_frontmatter` | boolean | No       | `true`  | Add YAML frontmatter metadata            |
| `strip_images`        | boolean | No       | `true` | Remove images from the output            |
| `strip_links`         | boolean | No       | `false` | Remove links while preserving their text |
| `include_toc`         | boolean | No       | `false` | Generate a table of contents             |
| `no_filter`           | boolean | No       | `false` | Disable readability filtering            |

The tool returns the converted Markdown as MCP text content.

## Authentication

Every MCP request must include a valid MarkClean API Key.

```
Authorization: Bearer YOUR_API_KEY
```

Alternatively, the server accepts:

```
X-API-Key: YOUR_API_KEY
```

Create an API Key in your MarkClean account:

1. Open [MarkClean](https://markclean.online/).
2. Navigate to the **API Keys** section.
3. Create a new key.
4. Copy and securely store it.

> **Important:** API keys are displayed only once. Do not commit keys to Git repositories or share them publicly.

## Client setup guides

- [DeepSeek Harness](deepseek-harness.md)
- [Claude Desktop](claude-desktop.md)
- [Cursor](cursor.md)
- [OpenCode](opencode.md)

## REST API vs MCP

Use the REST API (`/api/convert`) when you need direct HTTP integration from your application.

Use MCP when an AI assistant or coding agent should discover and invoke MarkClean tools automatically.

| Capability | REST API | MCP |
|---|---|---|
| Direct HTTP integration | ✅ | ❌ |
| Automatic tool discovery by AI agents | ❌ | ✅ |
| JSON Schema validation | ❌ | ✅ |
| Batch processing from scripts | ✅ | ❌ |
| Integration with AI coding assistants | ❌ | ✅ |

## Security

MarkClean validates target URLs before fetching pages. Requests to localhost and private, link-local, or unspecified IP addresses are blocked to reduce SSRF risks.

- All MCP requests require a valid API key (same as REST API)
- Credits are consumed the same way as through `/api/convert`
- Caching applies: repeated conversions of the same URL do not consume credits

## Links

- [MarkClean](https://markclean.online/)
- [MarkClean API documentation](../markclean-api-en.md)
- [Model Context Protocol](https://modelcontextprotocol.io/)