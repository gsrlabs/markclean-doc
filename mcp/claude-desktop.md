# MarkClean MCP — Claude Desktop

This guide explains how to connect MarkClean to Claude Desktop using a remote MCP Custom Connector.

MarkClean is hosted remotely, so you do not need to install or run a local MCP server.

## 1. Requirements

- Claude Desktop with access to Custom Connectors.
- A MarkClean account.
- A MarkClean API Key.

MCP endpoint:

```
https://markclean.online/api/mcp
```

## 2. Add MarkClean as a custom connector

1. Open Claude Desktop.
2. Navigate to **Settings → Connectors**.
3. Select **Add custom connector**.
4. Enter the connector URL:
   ```
   https://markclean.online/api/mcp
   ```
5. Continue to the authentication settings.
6. Select **API key** as the authentication method.
7. Enter your MarkClean API Key.
8. Select **Authorization: Bearer** as the header format.
9. Save the connector.

When using the Authorization: Bearer option, Claude adds the `Bearer` prefix automatically. Do not include it twice.

## 3. Connect and enable MarkClean

After adding the connector:

1. Open the Connectors section.
2. Find MarkClean.
3. Select **Connect** if prompted.
4. Enable the connector in the conversation where you want to use it.

Claude should discover the available MarkClean MCP tool:

```
convert_url_to_markdown
```

## 4. Test the integration

Send Claude this prompt:

```
Use the MarkClean connector to retrieve this page:

https://go.dev/doc/effective_go

Retrieve the page using the convert_url_to_markdown tool.
Then summarize the returned Markdown.

Do not answer from your existing knowledge alone.
```

Claude should invoke MarkClean and use the returned content.

## 5. Important network detail

Claude's remote Custom Connectors connect to MCP servers from Anthropic's cloud infrastructure, not directly from your computer.

This means:

- The MarkClean endpoint must be publicly accessible.
- HTTPS must be available on the standard port 443.
- A local-only endpoint such as `localhost` will not work.
- Access restricted to your local network will not work without an appropriate supported tunnel or network configuration.

MarkClean's public HTTPS endpoint is intended for this type of remote connection.

## 6. Troubleshooting

| Problem                  | What to check                                       |
| ------------------------ | --------------------------------------------------- |
| Authentication failed    | Check the API Key and Bearer authentication setting |
| Connector cannot connect | Check that the public HTTPS endpoint is accessible  |
| No tools are displayed   | Reconnect the connector and check the endpoint URL  |
| Tool call fails          | Check your MarkClean account limits and API Key     |

## 7. Official documentation

- [Claude — Custom Connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)