# MarkClean MCP — Cursor

This guide explains how to connect MarkClean to [Cursor](https://cursor.com/) using its remote MCP server configuration.

## 1. Requirements

- Cursor with MCP support.
- A MarkClean account.
- A MarkClean API Key.

MCP endpoint:

```
https://markclean.online/api/mcp
```

## 2. Choose the configuration scope

Cursor supports two configuration locations:

| File                 | Scope                      |
| -------------------- | -------------------------- |
| `.cursor/mcp.json`   | Current project            |
| `~/.cursor/mcp.json` | All projects for your user |

Use the global configuration if you want MarkClean available in every project.

## 3. Configure MarkClean

Open your Cursor MCP configuration file and add:

```json
{
  "mcpServers": {
    "markclean": {
      "url": "https://markclean.online/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MARKCLEAN_API_KEY"
      }
    }
  }
}
```

Replace `YOUR_MARKCLEAN_API_KEY` with your actual API Key.

If the file already contains other MCP servers, add the `markclean` entry inside the existing `mcpServers` object. Do not overwrite your other integrations.

> **Security:** this example places the API Key directly in the local configuration file. Do not commit a configuration containing a real key to Git. Prefer a user-level configuration file (`~/.cursor/mcp.json`) rather than a shared project configuration.

## 4. Restart or reload Cursor

After saving the configuration:

1. Restart Cursor or reload the MCP configuration.
2. Open the MCP settings.
3. Find MarkClean in the configured servers.
4. Check that the server is connected.
5. Verify that its tools are available.

The tool should be listed as:

```
convert_url_to_markdown
```

## 5. Test the integration

Open Cursor Agent and send:

```
Use the MarkClean MCP server to retrieve:

https://go.dev/doc/effective_go

Call convert_url_to_markdown with:
- include_title: true
- include_frontmatter: true
- include_toc: false
- strip_images: true

Use the returned Markdown to explain the main topics.
Do not rely only on your existing knowledge.
```

## 6. Troubleshooting

| Problem               | What to check                                |
| --------------------- | -------------------------------------------- |
| Server is not listed  | Check the JSON syntax and configuration path |
| Authentication failed | Check the API Key and Authorization header   |
| Connection failed     | Check the endpoint URL and network access    |
| Tool is unavailable   | Reload Cursor and inspect MCP server status  |

## 7. Official documentation

- [Cursor MCP guide](https://cursor.com/docs/mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)