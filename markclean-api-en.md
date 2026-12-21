# MarkClean API documentation

> **API Version:** `v1`  
> **Base URL:** `https://markclean.online/api`  
> **Data Format:** JSON  
> **Authentication:** API key (`X-API-Key` / `Authorization: Bearer`) for `/convert` and `/converter/history`; HTTP session (cookie `session_id`) for account, API-key and billing endpoints

---

## Table of Contents

1. [Overview](#overview)
2. [API Keys & MCP](#api-keys--mcp)
3. [Authentication](#authentication)
4. [Converting URL to Markdown](#converting-url-to-markdown)
5. [Conversion History](#conversion-history)
6. [Conversion Options](#conversion-options)
7. [Billing: Credit Packs & Subscriptions](#billing-credit-packs--subscriptions)
8. [Balance Check](#balance-check)
9. [Error Handling](#error-handling)
10. [Quotas, Limits & Caching](#quotas-limits--caching)
11. [Code Examples](#code-examples)
12. [FAQ](#faq)

---

## Overview

The MarkClean API allows you to programmatically convert web pages into clean Markdown, optimized for LLMs, RAG systems, and documentation.

**Key Features:**
- 🌐 Convert any HTML page to Markdown
- 🧹 Automatic junk removal (ads, navigation, footers) via Readability
- ⚡ Two-tier caching — repeated requests do not consume credits
- 🎛️ Flexible output options (title, frontmatter, table of contents, image/link stripping)
- 📊 Full history of all conversions with de-duplication
- 💳 Credit system + daily limit + subscriptions
- 🗝️ API key management (create, read, delete)
- 📦 Credit packs and subscriptions

---

## API Keys & MCP

### Getting an API Key

API keys are managed **exclusively through the web interface** at [/api-keys](https://markclean.online/api-keys) (session authentication required). They cannot be created, named, or managed programmatically via the REST API.

**Key facts:**

- **1 active key per account** — you can only have one key at a time.
- **Raw secret shown once** — the `mk_live_...` value is displayed only at creation and never again.
- **Rotation** — to rotate, delete the existing key in the UI and generate a new one.
- **Lost key?** — it cannot be recovered; only a new key can be created.

#### Steps:

1. Log in to your account on [markclean.online](https://markclean.online)
2. Navigate to the **API Keys** page ([/api-keys](https://markclean.online/api-keys))
3. Click **"Generate Key"**
4. **⚠️ IMPORTANT:** Save the key immediately — it will be shown **only once!**

#### Key Format

```
mk_live_Xk9mP2vQ7rT4wL8nZ3sY6tB1cD5fG0hJ
│       └── 32 base64url characters (cryptographically random, 24 bytes)
└── prefix (8 characters)
```

**Total length:** 40 characters

> 🔒 **Security:** Only the SHA-256 hash of the key is stored in the database. If you lose the key — it cannot be recovered, only a new one can be created.

<details>
<summary>Internal session-only API reference (click to expand)</summary>

These endpoints require **session authentication** (cookie `session_id`) and are used exclusively by the web UI. They are not intended for programmatic access.

**POST** `https://markclean.online/api/keys` — create a key

Request body is optional. If omitted or empty, the name defaults to `"Default Key"`.

Response (201 Created):
```json
{
  "id": "27c1e865-a77e-4d99-87d0-1179aef2a3e6",
  "name": "Default Key",
  "api_key": "mk_live_Xk9mP2vQ7rT4wL8nZ3sY6tB1cD5fG0hJ",
  "warning": "Save this key now. It will not be shown again."
}
```

Errors:
- `409 Conflict` + `key_already_exists` — `"You already have an API key. Delete it first to create a new one."`
- `500 Internal Server Error` + `internal_error`

---

**GET** `https://markclean.online/api/keys` — get key metadata

Response (200 OK):
```json
{
  "id": "27c1e865-a77e-4d99-87d0-1179aef2a3e6",
  "name": "Default Key",
  "key_prefix": "mk_live_a1b2c3d4",
  "last_used_at": "2026-09-27T10:30:00Z",
  "is_active": true,
  "created_at": "2026-09-27T09:00:00Z"
}
```

Errors:
- `404 Not Found` + `key_not_found` — the user has no key

---

**DELETE** `https://markclean.online/api/keys/:key_id` — delete a key

Response (200 OK):
```json
{
  "message": "API key deleted successfully"
}
```

Errors:
- `400 Bad Request` + `invalid_key_id` — invalid UUID
- `404 Not Found` + `key_not_found` — key not found
- `500 Internal Server Error` + `internal_error`

</details>

### MCP (Model Context Protocol)

MarkClean exposes an **MCP server** at `/api/mcp`, allowing AI agents and LLM-powered tools to convert web pages into Markdown using the [Model Context Protocol](https://modelcontextprotocol.io/) standard.

The MCP endpoint uses the same API key authentication as the REST API and shares the same credit system, caching, and quota limits.

#### Connection details

| Parameter | Value |
|-----------|-------|
| Endpoint | `https://markclean.online/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | `Authorization: Bearer YOUR_API_KEY` or `X-API-Key: YOUR_API_KEY` |

#### Available tool

**`convert_url_to_markdown`** — fetches a web page and converts it into clean Markdown optimized for LLM agents.

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|:-------:|-------------|
| `url` | string | ✅ | — | URL of the web page to convert (http/https) |
| `include_title` | bool | ❌ | `true` | Add page title as H1 heading |
| `include_frontmatter` | bool | ❌ | `true` | Add YAML frontmatter metadata |
| `strip_images` | bool | ❌ | `true` | Remove images from output |
| `strip_links` | bool | ❌ | `false` | Remove links, preserving their text |
| `include_toc` | bool | ❌ | `false` | Generate table of contents |
| `no_filter` | bool | ❌ | `false` | Disable readability filtering |

#### MCP client setup guides

For detailed step-by-step instructions on connecting MarkClean to specific AI clients, see the [MCP Client Setup Guide](mcp/README.md):

- [DeepSeek Harness](mcp/deepseek-harness.md)
- [Claude Desktop](mcp/claude-desktop.md)
- [Cursor](mcp/cursor.md)
- [OpenCode](mcp/opencode.md)

---

## Authentication

The API supports two independent authentication methods:

### 1. API Key (for API clients)

All requests to protected endpoints must include an API key in one of the following headers:

#### Method 1: `X-API-Key` (recommended)

```http
X-API-Key: mk_live_Xk9mP2vQ7rT4wL8nZ3sY6tB1cD5fG0hJ
```

#### Method 2: `Authorization: Bearer`

```http
Authorization: Bearer mk_live_Xk9mP2vQ7rT4wL8nZ3sY6tB1cD5fG0hJ
```

Both methods are equivalent. If the key is missing or invalid, the server returns `401 Unauthorized` with error `invalid_api_key`.

### 2. Session (for the web interface and protected endpoints)

For the web interface and protected endpoints (API keys, billing, history, profile), an HTTP session is used:

- Cookie: `session_id` (UUID)
- Set on registration/login
- Expires after 30 days
- Sent automatically by the browser

---

## Converting URL to Markdown

The main API endpoint. Available to **anonymous users** and **users with an API key**.

### Request

```http
POST /api/convert
Content-Type: application/json
X-API-Key: mk_live_YOUR_KEY_HERE
```

> **Note:** Anonymous users do not need an API key, but in that case the IP limit applies (3 requests / 24 hours).

### Request Body

```json
{
  "url": "https://example.com/article",
  "include_title": true,
  "include_frontmatter": false,
  "include_toc": false,
  "strip_images": false,
  "strip_links": false,
  "no_filter": false
}
```

| Field | Type | Required | Default | Description |
|-------|------|:---------:|:-------:|-------------|
| `url` | string | ✅ | — | URL of the web page to convert (http/https) |
| `include_title` | bool | ❌ | `false` | Add the page title as an H1 (`# Title`) |
| `include_frontmatter` | bool | ❌ | `false` | Add a YAML frontmatter with metadata |
| `include_toc` | bool | ❌ | `false` | Add a table of contents (TOC) |
| `strip_images` | bool | ❌ | `false` | Remove all `<img>` tags |
| `strip_links` | bool | ❌ | `false` | Remove `<a>` tags (text is preserved) |
| `no_filter` | bool | ❌ | `false` | Disable Readability main-content extraction (the entire page HTML structure is converted) |

### Successful Response (200 OK)

```json
{
  "title": "Example Article",
  "content": "# Example Article\n\nThis is the converted content...",
  "metadata": {
    "words": 4521,
    "tokens": 1234,
    "bytes": 4521
  },
  "quota_incremented": true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Page title (may be absent) |
| `content` | string | Markdown conversion result |
| `metadata.words` | int | Number of words in the content |
| `metadata.tokens` | int | Number of tokens (for LLM, cl100k) |
| `metadata.bytes` | int | Size in bytes |
| `quota_incremented` | bool | `true` — a credit was consumed; `false` — cache hit or limit reached |

### cURL Example

```bash
curl -X POST https://markclean.online/api/convert \
  -H "Content-Type: application/json" \
  -H "X-API-Key: mk_live_YOUR_KEY_HERE" \
  -d '{
    "url": "https://metanit.com/web/html5/2.6.php",
    "include_title": true,
    "include_frontmatter": true,
    "strip_images": true,
    "strip_links": false
  }'
```

---

## Conversion History

Retrieve the list of all conversions for the current user with pagination.

**Authentication required** (API key or session).

### Request

```http
GET /api/converter/history?page=1&page_size=20
X-API-Key: mk_live_YOUR_KEY_HERE
```

| Parameter | Type | Default | Description |
|-----------|------|:--------:|-------------|
| `page` | int | `1` | Page number (≥ 1) |
| `page_size` | int | `20` | Number of records (1–100) |

### Successful Response (200 OK)

```json
{
  "items": [
    {
      "id": "27c1e865-a77e-4d99-87d0-1179aef2a3e6",
      "title": "Example Article",
      "target_url": "https://example.com/article",
      "updated_at": "2026-09-27T14:30:00Z"
    }
  ],
  "total_count": 42,
  "page": 1,
  "page_size": 20,
  "has_more": true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | List of conversions (sorted by `updated_at` DESC) |
| `items[].id` | string | Record UUID |
| `items[].title` | string | Page title (or empty string) |
| `items[].target_url` | string | Source URL |
| `items[].updated_at` | string | Last conversion (ISO 8601) |
| `total_count` | int | Total number of records (successful only, status_code = 200) |
| `page` | int | Current page |
| `page_size` | int | Page size |
| `has_more` | bool | Whether there are more pages |

> 💡 **Deduplication:** One URL = one record. Repeated conversions update `updated_at` and move the record to the top.

---

## Conversion Options

### `include_title: true`

Adds the page title as an H1 at the beginning of the document:

```markdown
# Example Article

This is the content...
```

### `include_frontmatter: true`

Adds a YAML frontmatter with metadata (convenient for static site generators such as Hugo/Jekyll):

```markdown
---
title: "Example Article"
source: "https://example.com/article"
language: "English"
words: 4521
tokens: 1234
bytes: 4521
reading_time: "23 min"
extracted_at: "2026-09-27"
---

# Example Article

This is the content...
```

The `language` field is detected automatically via `whatlanggo` (only when `include_toc` or `include_frontmatter` is enabled).

### `include_toc: true`

Adds a table of contents (TOC) from H1–H3 headings:

```markdown
## Table of Contents

- [Main Section](<#Main Section>)
- [Subsection](<#Subsection>)

# Main Section

Content...
```

> ⚠️ The TOC is added only if there are **at least 2** H1–H3 headings. Otherwise, the TOC is not included.

### `strip_images: true`

Completely removes all `<img>` tags. Useful for:
- 🤖 Preparing text for LLMs (token savings)
- 📄 Creating text-only versions of articles
- 💾 Reducing the result size

### `strip_links: true`

Removes `<a>` tags, but **preserves the link text**:

**Before:**
```html
Visit <a href="https://example.com">our site</a> for more info.
```

**After:**
```markdown
Visit our site for more info.
```

### `no_filter: true`

Disables Readability main-content extraction. By default (`false`) the page is cleaned: only the main article content is extracted, while navigation, sidebars, footers and other noise are removed.

When `no_filter: true`:
- The raw page HTML **does not go through** the main-content filter — the entire page structure (menus, navigation, blocks, footer) is converted to Markdown.
- The title is still extracted from the page metadata, if possible.
- The `strip_images` and `strip_links` flags keep working on top of the resulting content.

> ⚠️ The result may be **significantly larger** and contain site boilerplate (menus, banners, footer). Use it when you need the full page markup in Markdown — for example, for archiving or analyzing a site's structure.

### 🎯 Recommended Combinations

| Scenario | Options |
|----------|---------|
| **For LLM / RAG** | `strip_images: true`, `strip_links: true` |
| **For documentation** | `include_title: true`, `include_frontmatter: true` |
| **For archiving** | `include_title: true`, `include_frontmatter: true`, `strip_images: false` |
| **Minimal size** | `strip_images: true`, `strip_links: true`, `include_title: false` |

---

## Billing: Credit Packs & Subscriptions

### Getting Available Packages

**GET** `/api/billing/packages` — **public** endpoint (no authentication required).

**Response (200 OK):**
```json
{
  "free": {
    "name": "Free",
    "daily_limit": 10
  },
  "credits": [
    {
      "code": "micro",
      "name": "Micro",
      "credits": 300,
      "price": 49,
      "price_per_100_requests": 17,
      "discount": 0,
      "savings_rub": 0,
      "is_popular": false
    },
    {
      "code": "start",
      "name": "Start",
      "credits": 1000,
      "price": 99,
      "price_per_100_requests": 10,
      "discount": 39,
      "savings_rub": 64,
      "is_popular": false
    },
    {
      "code": "optimal",
      "name": "Optimal",
      "credits": 3000,
      "price": 199,
      "price_per_100_requests": 7,
      "discount": 59,
      "savings_rub": 291,
      "is_popular": true
    },
    {
      "code": "pro",
      "name": "Pro",
      "credits": 8000,
      "price": 399,
      "price_per_100_requests": 5,
      "discount": 69,
      "savings_rub": 907,
      "is_popular": false
    },
    {
      "code": "ultra",
      "name": "Ultra",
      "credits": 20000,
      "price": 799,
      "price_per_100_requests": 4,
      "discount": 75,
      "savings_rub": 2467,
      "is_popular": false
    }
  ],
  "subscriptions": [
    {
      "months": 1,
      "discount_percent": 0,
      "total_price": 499,
      "monthly_price": 499,
      "savings_rub": 0
    },
    {
      "months": 3,
      "discount_percent": 5,
      "total_price": 1419,
      "monthly_price": 473,
      "savings_rub": 78
    },
    {
      "months": 6,
      "discount_percent": 10,
      "total_price": 2690,
      "monthly_price": 448,
      "savings_rub": 304
    },
    {
      "months": 12,
      "discount_percent": 20,
      "total_price": 4790,
      "monthly_price": 399,
      "savings_rub": 1198
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `free` | Free plan: daily limit |
| `credits[]` | Credit packs (from cheapest to most expensive) |
| `credits[].code` | Package code (`micro`, `start`, `optimal`, `pro`, `ultra`) |
| `credits[].credits` | Number of credits in the pack |
| `credits[].price` | Price in rubles |
| `credits[].price_per_100_requests` | Cost of 100 requests |
| `credits[].discount` | Discount percentage (compared to the base Micro rate) |
| `credits[].savings_rub` | Savings in rubles |
| `credits[].is_popular` | "Hit" flag |
| `subscriptions[]` | Subscription packs (from shortest to longest) |

### Purchasing a Pack

**POST** `/api/billing/purchase` — **authentication required** (API key or session).

> ⚠️ **Temporary endpoint!** In production it will be replaced with a real payment system integration.

**Request:**
```json
{
  "package_code": "optimal"
}
```

**Response (200 OK):**
```json
{
  "message": "Credits added successfully",
  "package": "optimal",
  "credits_added": 3000,
  "new_balance": 3000
}
```

**Errors:**
- `400 Bad Request` + `invalid_package` — invalid package code
- `401 Unauthorized` + `unauthorized` — no authentication
- `500 Internal Server Error` + `purchase_failed` — error while crediting

---

## Balance Check

### Getting Credits & Subscription Balance

**GET** `/api/billing/usage` — **authentication required** (API key or session).

**Response (200 OK):**
```json
{
  "credits": {
    "credits": 2500,
    "daily_used": 3,
    "daily_limit": 10,
    "daily_remaining": 7,
    "has_credits": true,
    "daily_reset_at": "2026-09-27T14:00:00Z"
  },
  "subscription": {
    "is_active": true,
    "ends_at": "2026-10-01T10:00:00Z",
    "days_remaining": 4,
    "is_unlimited": true
  },
  "is_subscriber": true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `credits` | object | Credit balance |
| `credits.credits` | int | Paid credits (do not expire) |
| `credits.daily_used` | int | Requests used today |
| `credits.daily_limit` | int | Daily limit (10) |
| `credits.daily_remaining` | int | Requests remaining today |
| `credits.has_credits` | bool | Whether paid credits are available |
| `credits.daily_reset_at` | time | Next daily limit reset time |
| `subscription` | object/null | Active subscription info |
| `subscription.is_active` | bool | Subscription is active |
| `subscription.ends_at` | time | Subscription end date |
| `subscription.days_remaining` | int | Days remaining |
| `subscription.is_unlimited` | bool | Unlimited (always true) |
| `is_subscriber` | bool | Whether there is an active subscription |

---

## Error Handling

All errors are returned in a unified format:

```json
{
  "error": "machine_readable_code",
  "message": "Human-readable description"
}
```

### HTTP Statuses

| Status | Error Code | Description | Action |
|:------:|------------|-------------|--------|
| `400` | `invalid_payload` | Invalid JSON or missing `url` | Check the request body |
| `400` | `invalid_url` | Invalid URL format | Must start with `http://` or `https://` |
| `400` | `invalid_request` | Invalid request (billing) | Check the parameters |
| `400` | `invalid_package` | Invalid package code | Use a valid code |
| `401` | `invalid_api_key` | Key missing, invalid, or deleted | Check the `X-API-Key` header |
| `401` | `unauthorized` | No authentication | Pass an API key or cookie |
| `402` | `quota_exceeded` | Credits exhausted + daily limit reached | Purchase credits in the web interface |
| `404` | `key_not_found` | Key not found | Create a new key |
| `404` | `key_not_found` | User's key not found (GET /api/keys) | Create a key |
| `404` | `user_not_found` | User not found | Check your credentials |
| `409` | `key_already_exists` | User already has an API key | Delete the existing key |
| `409` | `user_exists` | A user with this email is already registered | Use a different email |
| `409` | `account_already_deleted` | Account already deleted | — |
| `410` | `email_previously_deleted` | Email was used for a deleted account | Use a different email |
| `415` | `unsupported_content` | URL does not return HTML | The API works only with web pages |
| `422` | `conversion_failed` | Could not recognize the content | Try another URL |
| `429` | `rate_limit_exceeded` | Request limit exceeded | Wait or log in to your account |
| `429` | `registration_ip_limit` | Registration limit from the IP exceeded | Wait |
| `429` | `resend_cooldown` | OTP requested too frequently | Wait |
| `429` | `otp_blocked` | Too many failed OTP attempts | Request a new code |
| `429` | `registration_ip_limit` | Registration limit from the IP exceeded | Wait |
| `429` | `registration_ip_limit` | Registration limit from the IP exceeded | Wait |
| `500` | `internal_server_error` | Server internal error | Retry later |
| `502` | `fetch_failed` | Could not load the page | Site unavailable or blocked the request |

### Error Handling Example

```bash
$ curl -X POST https://markclean.online/api/convert \
    -H "X-API-Key: mk_live_INVALID" \
    -H "Content-Type: application/json" \
    -d '{"url": "https://example.com"}'

HTTP/1.1 401 Unauthorized
{
  "error": "invalid_api_key",
  "message": "Invalid or expired API key"
}
```

---

## Quotas, Limits & Caching

### Credit System

- 💳 **Paid credits** — do not expire, no expiration date
- 📅 **Daily limit** (10 requests / day) — resets every 24 hours
- ⚡ **Debit priority:** the daily limit first, then paid credits
- 📊 **Maximum balance:** 500,000 credits

### Caching & Savings

The API uses **two-tier caching**:

| Level | What is cached | TTL | Savings |
|-------|----------------|-----|---------|
| **L1** | Raw HTML | 30 min | No HTTP request to the external site |
| **L2** | Final Markdown | 15 min | Instant response |

**Important:** Credits are debited **only** when an actual HTTP request is made to the external site. Repeated conversions of the same URL (even with different options) are **free** if the HTML is still in the cache.

### Scenario Table

| Scenario | Fetch | Credits | Speed |
|----------|:-----:|:-------:|-------|
| First request for a URL | ✅ | −1 | ~2-5 sec |
| Repeat with the same options | ❌ | 0 | ~50 ms |
| Repeat with different options | ❌ | 0 | ~200 ms |
| After 30+ minutes | ✅ | −1 | ~2-5 sec |

### IP Limits (for anonymous users)

- **Conversion:** 3 requests / 24 hours per IP
- **Registration:** 3 registrations / 1 hour per IP (globally), 3 registrations / 2 minutes per IP
- **Login:** 10 attempts / 30 minutes per IP, 5 attempts / 15 minutes per email
- **Recovery OTP:** 10 attempts / 1 hour per IP
- **OTP Verify:** 20 attempts / 5 minutes per IP
- **Password change:** 5 attempts / 1 hour per IP, 3 attempts / 1 hour per user

### Balance Check

To check your credit balance, use:
- Web interface (page **Billing**)
- API: **GET** `/api/billing/usage` (authentication required)

---

## Code Examples

### Python (requests)

```python
import requests

API_KEY = "mk_live_YOUR_KEY_HERE"
API_BASE = "https://markclean.online/api"

headers = {
    "Content-Type": "application/json",
    "X-API-Key": API_KEY,
}

# Conversion
response = requests.post(
    f"{API_BASE}/convert",
    headers=headers,
    json={
        "url": "https://example.com/article",
        "include_title": True,
        "include_frontmatter": True,
        "strip_images": True,
        "strip_links": False,
        "no_filter": False,
    },
)

if response.ok:
    data = response.json()
    print(f"Title: {data.get('title')}")
    print(f"Words: {data['metadata']['words']}")
    print(f"Tokens: {data['metadata']['tokens']}")
    print(f"Credits used: {data['quota_incremented']}")
    print(data["content"][:500])
else:
    error = response.json()
    print(f"Error {response.status_code}: {error['error']} - {error['message']}")
```

### Python (batch conversion)

```python
import requests
import time

API_KEY = "mk_live_YOUR_KEY_HERE"
urls = [
    "https://example.com/page1",
    "https://example.com/page2",
    "https://example.com/page3",
]

headers = {
    "Content-Type": "application/json",
    "X-API-Key": API_KEY,
}

results = []
for url in urls:
    resp = requests.post(
        "https://markclean.online/api/convert",
        headers=headers,
        json={"url": url, "include_title": True},
    )
    if resp.ok:
        results.append(resp.json())
        print(f"✅ {url}")
    else:
        print(f"❌ {url}: {resp.json()['error']}")
    time.sleep(0.5)  # Polite delay

# Save to a single file
with open("output.md", "w", encoding="utf-8") as f:
    for r in results:
        f.write(r["content"] + "\n\n---\n\n")
```

### JavaScript / Node.js (fetch)

```javascript
const API_KEY = 'mk_live_YOUR_KEY_HERE';
const API_BASE = 'https://markclean.online/api';

async function convertUrl(url, options = {}) {
  const response = await fetch(`${API_BASE}/convert`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-API-Key': API_KEY,
    },
    body: JSON.stringify({
      url,
      include_title: options.title ?? false,
      include_frontmatter: options.frontmatter ?? false,
      include_toc: options.toc ?? false,
      strip_images: options.stripImages ?? false,
      strip_links: options.stripLinks ?? false,
      no_filter: options.noFilter ?? false,
    }),
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(`${error.error}: ${error.message}`);
  }

  return response.json();
}

// Usage
try {
  const result = await convertUrl('https://example.com/article', {
    title: true,
    frontmatter: true,
    stripImages: true,
  });
  console.log(result.content);
} catch (err) {
  console.error('Conversion failed:', err.message);
}
```

### Go

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
)

const (
    apiKey  = "mk_live_YOUR_KEY_HERE"
    apiBase = "https://markclean.online/api"
)

type ConvertRequest struct {
    URL                string `json:"url"`
    IncludeTitle       bool   `json:"include_title"`
    IncludeFrontmatter bool   `json:"include_frontmatter"`
    IncludeTOC         bool   `json:"include_toc"`
    StripImages        bool   `json:"strip_images"`
    StripLinks         bool   `json:"strip_links"`
    NoFilter           bool   `json:"no_filter"`
}

type Metadata struct {
    Words  int `json:"words"`
    Tokens int `json:"tokens"`
    Bytes  int `json:"bytes"`
}

type ConvertResponse struct {
    Title            string `json:"title"`
    Content          string `json:"content"`
    Metadata         Metadata `json:"metadata"`
    QuotaIncremented bool   `json:"quota_incremented"`
}

func main() {
    reqBody, _ := json.Marshal(ConvertRequest{
        URL:                "https://example.com/article",
        IncludeTitle:       true,
        IncludeFrontmatter: true,
        StripImages:        true,
        StripLinks:         false,
        NoFilter:           false,
    })

    req, _ := http.NewRequest("POST", apiBase+"/convert", bytes.NewReader(reqBody))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("X-API-Key", apiKey)

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)

    if resp.StatusCode != http.StatusOK {
        fmt.Printf("Error %d: %s\n", resp.StatusCode, body)
        return
    }

    var result ConvertResponse
    json.Unmarshal(body, &result)
    fmt.Println(result.Content)
}
```

### cURL (all scenarios)

```bash
# Basic conversion
curl -X POST https://markclean.online/api/convert \
  -H "X-API-Key: mk_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'

# For LLM (plain text)
curl -X POST https://markclean.online/api/convert \
  -H "X-API-Key: mk_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "strip_images": true,
    "strip_links": true
  }'

# For documentation (with metadata)
curl -X POST https://markclean.online/api/convert \
  -H "X-API-Key: mk_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "include_title": true,
    "include_frontmatter": true
  }'

# For documentation (with TOC)
curl -X POST https://markclean.online/api/convert \
  -H "X-API-Key: mk_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "include_title": true,
    "include_frontmatter": true,
    "include_toc": true
  }'

# Full page without filtering (entire HTML as Markdown)
curl -X POST https://markclean.online/api/convert \
  -H "X-API-Key: mk_live_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "strip_images": true,
    "no_filter": true
  }'

# Conversion history
curl -X GET "https://markclean.online/api/converter/history?page=1&page_size=10" \
  -H "X-API-Key: mk_live_YOUR_KEY"

# Balance check
curl -X GET "https://markclean.online/api/billing/usage" \
  -H "X-API-Key: mk_live_YOUR_KEY"

# Get available packages
curl -X GET "https://markclean.online/api/billing/packages"
```

---

## FAQ

### 🔐 Is it safe to pass an API key?

**Yes**, as long as you follow these rules:
- ✅ Use HTTPS (always)
- ✅ Store the key in environment variables, not in code
- ✅ Do not log the key
- ❌ Do not commit the key to Git
- ❌ Do not pass the key in URL parameters

### 🔄 What to do if the key is compromised?

1. Open `/api-keys` in the web interface
2. Click **"Regenerate"** (the old key is deleted and a new one is created)
3. Update the key in all of your applications

> ⚠️ The old key stops working immediately after regeneration.

### 💳 Can I use the API without credits?

Yes, every user has a **free daily limit** (10 requests / day) that resets every 24 hours. After both the daily limit and credits are exhausted, the API will return `402 quota_exceeded`.

### ⚡ Why is `quota_incremented: false`?

This is normal in three cases:
1. **Cache hit** — this URL was recently converted (free)
2. **Anonymous request** — without an API key (IP limit)
3. **Subscription** — the user has an active subscription, no credits are consumed

### 🌍 Does the API work with any site?

The API works with any **publicly accessible HTML page**. Limitations:
- ❌ Sites requiring authentication
- ❌ Sites with strict anti-bot protection (Cloudflare challenges, etc.)
- ❌ PDF, images, and other non-HTML formats
- ❌ Sites that block by User-Agent

### 📦 Is there a page size limit?

- Maximum: **5 MB** of content after conversion
- Typical articles: 10-100 KB
- Long technical documents: 200-500 KB

Pages larger than 5 MB are not cached but are still converted.

### 🔗 How to use an API key with other tools?

**Postman:**
- **Authorization** tab → Type: **API Key**
- Key: `X-API-Key`, Value: your key, Add to: **Header**

**Insomnia:**
- Request → **Auth** → **API Key**
- Header name: `X-API-Key`

**VS Code (REST Client):**
```http
@apiKey = mk_live_YOUR_KEY

POST https://markclean.online/api/convert
Content-Type: application/json
X-API-Key: {{apiKey}}

{
  "url": "https://example.com"
}
```

### 🗑️ What happens to the API key after account deletion?

**The key continues to work** until the credits run out. After account deletion:
- ✅ The API key remains active
- ✅ Existing credits can still be used
- ❌ You cannot top up credits (no UI access)
- ❌ You cannot create a new key

This is for fairness: you paid for the credits — you use them.

---

## Support

- 📧 **Email:** [support@markclean.online]()
- 📧 **Email:** gnutenko.s.r@gmail.com
- 💬 **Telegram:** [@Slayder12](https://t.me/Slayder12)
- 📝 **Changelog:** [markclean-doc/changelog.md](https://github.com/gsrlabs/markclean-doc/blob/main/changelog.md)
