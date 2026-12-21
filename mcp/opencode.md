# MarkClean MCP — OpenCode

This guide explains how to connect MarkClean to [OpenCode](https://opencode.ai/) using a remote MCP server.

OpenCode supports the Streamable HTTP transport used by MarkClean.

## 1. Requirements

- Installed OpenCode.
- A MarkClean account.
- A MarkClean API Key.

MCP endpoint:

```
https://markclean.online/api/mcp
```

## 2. Configure the API Key

OpenCode supports environment variable substitution in its configuration.

### Bash / Zsh

```bash
export MK_TOKEN='YOUR_MARKCLEAN_API_KEY'
```

### Fish

```sh
set -gx MK_TOKEN 'YOUR_MARKCLEAN_API_KEY'
```

> **Note:** `export` and `set -gx` set the variable for the current terminal session only. If you open a new terminal, you need to set it again unless you add it to your shell configuration file (e.g., `~/.bashrc`, `~/.zshrc`, or `~/.config/fish/config.fish`).

Make sure the variable is available to the OpenCode process.

## 3. Configure the MCP server

Open your OpenCode configuration file:

```
opencode.json
```

Depending on your setup, it may be located in the project or in your user configuration directory.

Add the following configuration:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "markclean": {
        "type": "remote",
        "url": "https://markclean.online/api/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {env:MK_TOKEN}"
        }
      }
    }
  }
}
```

If your configuration already contains other MCP servers, add `markclean` inside the existing `mcp.servers` object.

Important details:

- `type: remote` selects a remote MCP server.
- `url` points to the MarkClean endpoint.
- `oauth: false` disables OAuth because MarkClean uses API Key authentication.
- `{env:MK_TOKEN}` is OpenCode's environment variable syntax.

> **Note:** Do not replace `{env:MK_TOKEN}` with `$MK_TOKEN`. OpenCode does not expand shell expressions inside JSON configuration strings.

## 4. Verify the connection

Run:

```bash
opencode mcp list
```

MarkClean should appear in the list with a connected status.

You can also open OpenCode and run:

```
/mcps
```

Select MarkClean to inspect its connection status.

## 5. Test the integration

Ask your OpenCode agent:

```
Use the MarkClean MCP server to retrieve:

https://go.dev/doc/effective_go

Call convert_url_to_markdown with:
- include_title: true
- include_frontmatter: true
- include_toc: false
- strip_images: true

Use the retrieved Markdown to explain the main topics.
Do not rely only on your existing knowledge.
```

The agent should call MarkClean and use the converted page content.

## 6. Troubleshooting

| Problem                | What to check                                   |
| ---------------------- | ----------------------------------------------- |
| Server is not listed   | Check the `mcp.servers` configuration structure |
| `401 Unauthorized`     | Check `MK_TOKEN` and the Authorization header   |
| `needs authentication` | Check that `oauth: false` is configured         |
| Connection failed      | Check the endpoint URL and network access       |
| Tools are missing      | Check the OpenCode logs and MCP server status   |

## 7. Official documentation

- [OpenCode MCP Servers](https://opencode.ai/docs/mcp-servers/)
- [OpenCode Configuration](https://opencode.ai/docs/config/)
- [Model Context Protocol](https://modelcontextprotocol.io/)