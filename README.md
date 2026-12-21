# MarkClean

**MarkClean turns any web page into clean Markdown — built for LLMs, RAG pipelines, and documentation.**

Paste a URL, get structured Markdown back: no ads, no navigation, no boilerplate. Just the content you need, ready to feed into an AI model or store as documentation.

🌐 **Live service:** [markclean.online](https://markclean.online)

---

## What is MarkClean?

MarkClean is a web-to-Markdown conversion service with a full SaaS backend: user accounts, API keys, credits, subscriptions, and payments.

You give it a URL. It gives you back clean Markdown that is:

- **Readable by both humans and machines** — proper headings, lists, code blocks, tables.
- **Free of noise** — ads, cookie banners, navigation menus, footers, and sidebars are removed automatically.
- **Optimized for LLMs** — token counting, language detection, and optional metadata make it ready for RAG and AI agents.

### Who is it for?

| Audience | Use case |
|---|---|
| **AI developers** | Build datasets, feed documentation into RAG pipelines, give AI agents up-to-date docs |
| **Technical writers** | Archive articles, convert docs to Markdown for static site generators (Hugo, Jekyll, Obsidian) |
| **Researchers** | Collect web content in a clean, structured format |
| **Automation scripts** | Batch-convert documentation pages via API or MCP |

---

## How does it work?

```
URL → Fetch page → Remove noise (Readability) → Convert to Markdown → Return result
```

1. **You send a URL** — via the web interface, REST API, or MCP tool.
2. **MarkClean fetches the page** — with browser-like headers and a 30-second timeout.
3. **Noise is removed** — the Readability algorithm extracts only the main content.
4. **HTML becomes Markdown** — headings, lists, tables, and code blocks are preserved.
5. **You get the result** — optionally with a title, YAML frontmatter, and table of contents.

### Smart caching saves your credits

MarkClean caches pages at two levels:

| Level | What is cached | TTL | Benefit |
|---|---|---|---|
| L1 | Raw HTML | 30 min | No network request to the site |
| L2 | Final Markdown | 15 min | Instant response |

**Credits are only spent on a real fetch.** Re-converting the same page within the cache window is free.

---

## Features

### Conversion

- ✅ Convert any public HTML page to clean Markdown
- 🧹 Automatic noise removal (ads, navigation, footers) via Readability
- 🎛️ Output options: title, YAML frontmatter, table of contents, strip images/links, disable filtering
- 📊 Metadata: word count, token count (cl100k), byte size, reading time
- 🌍 Automatic language detection (84 languages) for TOC and frontmatter
- ⚡ Two-tier caching — repeat conversions are free

### API & Integrations

- 🔑 REST API with API key authentication (`X-API-Key` or `Authorization: Bearer`)
- 🤖 **MCP server** at `/api/mcp` — native integration with AI agents (DeepSeek Harness, Claude Desktop, Cursor, OpenCode)
- 📚 Conversion history with search, filtering, and batch deletion
- ⚠️ Structured JSON errors with machine-readable codes

### Accounts & Billing

- 👤 Registration, login, OAuth (Google, Yandex), email verification
- 💳 Credit system: free daily limit + paid credit packs + subscriptions
- 💰 Payments via YooKassa (SBP and bank cards)
- 🛡️ API keys stored as SHA-256 hashes — only shown once

---

## Quick start

### Using the web interface

1. Open [markclean.online](https://markclean.online)
2. Paste a URL
3. Choose your options (title, frontmatter, TOC, etc.)
4. Click **Convert** and copy the Markdown

### Using the REST API

```bash
curl -X POST https://markclean.online/api/convert \
  -H "Content-Type: application/json" \
  -H "X-API-Key: mk_live_YOUR_KEY_HERE" \
  -d '{
    "url": "https://go.dev/doc/effective_go",
    "include_title": true,
    "include_frontmatter": true
  }'
```

### Using MCP (for AI agents)

Connect any MCP-compatible client to:

```
Endpoint:   https://markclean.online/api/mcp
Transport:  Streamable HTTP
Auth:       Authorization: Bearer YOUR_API_KEY
Tool:       convert_url_to_markdown
```

📖 **Setup guides:** [DeepSeek Harness](docs/mcp/deepseek-harness.md) · [Claude Desktop](docs/mcp/claude-desktop.md) · [Cursor](docs/mcp/cursor.md) · [OpenCode](docs/mcp/opencode.md)

---

## Documentation

| Document | Description |
|---|---|
| [API documentation (EN)](https://github.com/gsrlabs/markclean-doc/blob/main/markclean-api-en.md) | Full REST API reference: endpoints, parameters, errors, examples |
| [API documentation (RU)](https://github.com/gsrlabs/markclean-doc/blob/main/markclean-api-ru.md) | Полная документация по API на русском языке |
| [MCP guide (EN)](docs/mcp/README.md) | Connect MarkClean to AI clients via MCP |
| [MCP guide (RU)](docs/mcp/README-ru.md) | Руководство по подключению MCP на русском языке |
| [Changelog](changelog.md) | Version history and release notes |

---

## Tech stack

| Component | Technology |
|---|---|
| Language | Go 1.27 |
| HTTP framework | Gin |
| Database | PostgreSQL + pgx v5 |
| Cache / rate limiting | Redis |
| Migrations | Goose |
| HTML → Markdown | html-to-markdown + Readability |
| Token counting | tiktoken-go (cl100k_base) |
| Language detection | whatlanggo |
| Payments | YooKassa |
| Logging | zerolog (structured JSON) |
| Configuration | Viper |

---

