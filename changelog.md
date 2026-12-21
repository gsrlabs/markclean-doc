# Changelog

All notable changes to **MarkClean** are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Version labels:
- `alpha` — early internal preview, anything may change.
- `beta` — public testing: features are complete but may still change.
- `rc` — release candidate: feature freeze, final testing before the stable release.
- no label — stable public release.

Dates are in `YYYY-MM-DD` format. The newest version is always at the top.

## [1.1.0] - 2026-12-20

### Added
- MCP (Model Context Protocol) server at `/api/mcp` — a standardized interface for AI agents and LLM-powered tools to convert web pages into Markdown.
- MCP tool `convert_url_to_markdown` with the same parameters as the REST API (`url`, `include_title`, `include_frontmatter`, `strip_images`, `strip_links`, `include_toc`, `no_filter`).
- Stateless Streamable HTTP transport for MCP, integrated into the existing Gin server via `gin.WrapH`.
- API key authentication for MCP requests (same `APIKeyService` as the REST API).
- SSRF protection in the MCP tool: localhost, private IP addresses, and link-local addresses are blocked.
- Context cancellation support in `fetchHTML` — MCP request cancellation now properly aborts page fetching.
- Configurable MCP server version via `APP_VERSION` environment variable.
- Separate MCP client setup guides in `docs/mcp/`: DeepSeek Harness, Claude Desktop, Cursor, and OpenCode.

### Changed
- API documentation restructured: "Getting an API Key" and "API Keys" merged into a single "API Keys & MCP" section with full MCP documentation.
- Removed the "Is there an SDK?" FAQ block (replaced by MCP integration guide).
- Main API docs now contain a compact MCP overview with links to detailed client setup guides in `docs/mcp/`.

## [1.0.1] - 2026-12-16

### Added
- New `no_filter` option for URL conversion: disables Readability main-content extraction so the entire page structure (navigation, sidebars, footer) is converted to Markdown. The title is still extracted from metadata, and "without images" / "without links" keep working on top of it. Off by default — the result may be significantly larger and contain site boilerplate.
- A "No filter" toggle in the converter options with a tooltip explaining what it does.

### Changed
- API documentation updated for both languages: the request body table, option descriptions and code examples (Python, Node.js, Go, cURL) now include `no_filter`.

## [Unreleased]

## [1.0.0-rc.1] - 2026-11-12

### Added
- Tooltips for the profile button and for every cleanup option, readable in both light and dark themes.
- A reminder banner on account pages for users whose email is not confirmed yet, with a button to send a confirmation code.
- A "Set password" action in account settings for accounts created through Yandex or Google.
- A two-step email change wizard: enter the new address, receive a code, then confirm with your current password and the code.

### Changed
- Subscriptions are cheaper: the base price is now 399 ₽ per month (was 499 ₽). All longer plans were recalculated, so the displayed discount and savings always match the real price.
- Free daily conversions are always spent first; paid credits are used only after the daily allowance runs out.
- The profile button now matches the other header buttons: one icon, same size and shape, no extra frame or arrow.
- Clearer messages for wrong, expired or too frequently requested codes, and for reached limits.

### Fixed
- Header tooltips (including the history button) switch language immediately when you change the interface language.
- Two conversions started at the same moment can no longer spend the same credit or the same free request twice, even under heavy load.

### Security
- Technical logs no longer contain details about your balance or daily usage.

## [0.18.0-beta] - 2026-11-05

### Added
- Email confirmation: receive a 6-digit code and prove that the address belongs to you.
- Password setup for accounts created through Yandex or Google — afterwards you can sign in either with a password or with a social account.

### Changed
- Changing your email is now confirmed by a code sent to the **new** address. The change is applied only after you enter the code and your current password.
- Integrations that change an account email automatically must now send the confirmation code as well.

### Security
- Setting a password signs you out on all other devices.
- Confirmation codes expire; after too many wrong attempts a new code is required, and repeated requests are throttled.

## [0.17.0-beta] - 2026-10-24

### Added
- Sign in with Yandex or Google — one click, no password to remember.
- If an account with the same email already exists, the social sign-in is attached to it instead of creating a duplicate.
- Compact provider buttons on the sign-in page.

## [0.16.0-beta] - 2026-10-22

### Added
- Choice of payment method: SBP (fast and free — recommended) or a bank card. The choice appears in a small window right after you click "Buy".
- The window shows a clear message if an order could not be created and locks the buttons while the order is being prepared.

### Changed
- If no method is selected, the default one is used, so older links and integrations keep working.

## [0.15.0-beta] - 2026-10-19

### Added
- Search in the conversion history by page title or source link.
- Period filter: last 7 days, last 30 days or all time.
- "Manage history" mode: select single entries or everything on the screen and delete them at once (up to 100 at a time), with a confirmation step.

### Security
- You can only view and delete your own history.

## [0.14.0-beta] - 2026-10-17

### Added
- Payment history page: every order with its status, product, amount and date.
- Order details page — check the current payment status after returning from the bank.

### Changed
- "Buy" now creates a real order and opens the payment page in a new tab.

## [0.13.0-beta] - 2026-10-16

### Added
- Real payments by SBP and bank card through YooKassa.
- Credits and subscriptions are activated automatically once the payment is confirmed.

### Security
- Credits are added only after the payment provider confirms the payment — a forged notification cannot top up an account.
- Repeated clicks on "Buy" no longer create duplicate orders.
- Payment notifications are accepted only from the provider's addresses.

### Removed
- Free test top-ups are no longer available on the public site.

### Fixed
- Switching between card and SBP, or between the test and the live shop, no longer fails with "Payment method is not available".

## [0.12.1-beta] - 2026-10-12

### Added
- Deleted accounts are erased completely 14 days after deletion.

### Changed
- Conversion history is kept for 90 days and holds up to 500 recent entries per account; older items are removed automatically.

### Fixed
- Automatic maintenance runs reliably: tasks no longer skip each other, a failing task does not block the others, and all tasks finish before the service restarts.

### Security
- Sign-in and sign-up limits keep working even when the caching layer is unavailable.

## [0.12.0-beta] - 2026-10-10

### Added
- A new home page that explains the product: how it works, typical use cases (LLM datasets, documentation, content collection), technical advantages and a link to the API guide.
- "Recent conversions" block — repeat a previous conversion in one click.
- A visual comparison of the free allowance, credit packs and subscriptions.
- Subscription status and days remaining are visible in the header.

### Changed
- The home page follows a logical order: form → options → preview → recent conversions → explanations → call to action.
- Content no longer jumps while the preview appears, and all new blocks work well on phones.

## [0.11.0-beta] - 2026-10-05

### Added
- One pricing page with three tabs: Free, credit packs and subscriptions.
- New credit packs: Micro — 300 conversions for 49 ₽, Ultra — 20 000 conversions for 799 ₽.
- An honest "price per 100 conversions" on every pack, plus savings and a "Popular" badge.
- Subscriptions for 1, 3, 6 or 12 months with unlimited conversions while active.
- A single balance view that shows both credits and subscription status.

### Changed
- The base subscription price is 499 ₽ per month (was 699 ₽); the 12-month plan gives a 20% discount.

### Fixed
- The document language is detected the same way regardless of the selected options.
- Balance and subscription checks keep working during a cache outage.

## [0.10.0-beta] - 2026-10-04

### Added
- Subscriptions: unlimited conversions for the paid period, with the number of days left shown in your account.
- Buying a subscription again extends the current one instead of replacing it.

### Changed
- Subscribers do not spend credits or the free daily allowance.

### Security
- A double click on the payment button can no longer create two overlapping subscriptions.

## [0.9.0-beta] - 2026-10-03

### Added
- Automatic language detection for 84 languages.
- "Table of contents" option: a clickable outline built from the page headings, with its title translated into the document language. Links work in Obsidian, GitHub and regular Markdown editors.
- Document statistics: word count, token count, size and reading time — shown under the preview and saved in the file metadata.

## [0.8.0-beta] - 2026-09-27

### Added
- Personal API keys for using MarkClean from your own scripts and applications.
- "API keys" page: create a key, see when it was last used, rotate or delete it, copy a ready-to-use example.
- A step-by-step API guide with examples for Python, Node.js, Go and cURL.

### Changed
- Conversion and history are available both to signed-in website users and to requests made with an API key.

### Security
- A key is shown only once, at creation. Only an irreversible fingerprint is stored, so a database leak cannot reveal your keys.
- One active key per account; deleting a key takes effect immediately.

## [0.7.1-beta] - 2026-09-26

### Security
- Deleting an account now erases personal data: the email is replaced with an irreversible fingerprint, the registration IP and the password are removed.
- The same email cannot be registered again after an account was deleted. This prevents repeated abuse of free allowances and welcome bonuses; a clear explanation is shown on the sign-up page.

## [0.7.0-beta] - 2026-09-25

### Added
- Output options: add the page title, add file metadata, remove images, remove links (the link text is kept).
- Your selected options are remembered during the session.

### Changed
- Re-converting a page you opened recently is free and instant: the page is reused for 30 minutes, and credits are spent only when the site is actually fetched.
- Changing options for the same page no longer costs extra credits.

## [0.6.1-beta] - 2026-09-24

### Changed
- History keeps one entry per page instead of many duplicates.
- Each entry shows how many times you converted the page and when you used it last.
- The most recently used pages are always at the top.

## [0.6.0-beta] - 2026-09-23

### Added
- Pay-as-you-go credits: purchased credits never expire.
- 5 free conversions every day; the allowance renews automatically.
- Credit packs: Starter — 1 000 for 99 ₽, Optimal — 3 000 for 199 ₽, Pro — 8 000 for 399 ₽.
- Balance in the header: remaining credits, or the daily allowance with a reset timer, and a "Buy credits" button.

### Changed
- The "limit reached" message now explains exactly what ran out: credits, the daily allowance or both.

### Removed
- Monthly tariff plans (Free / Basic / Pro) with monthly quotas, together with the old plan-switching test buttons.

## [0.5.0-beta] - 2026-09-12

### Added
- Conversion history with page-by-page browsing.
- Usage limits: a daily limit for guests and a monthly allowance for signed-in users.
- A friendly notification when a limit is reached, with a link to sign up or upgrade.

### Deprecated
- Monthly tariff plans: they will be replaced by never-expiring credits in an upcoming release.

## [0.4.0-beta] - 2026-09-05

### Added
- Accounts: sign up, sign in and sign out.
- Password reset using a one-time code sent to your email.

### Security
- Protection against password guessing: repeated failed attempts are temporarily blocked.
- Sessions are kept in a protected cookie that page scripts cannot read.

## [0.3.0-beta] - 2026-08-10

### Changed
- The service moved to more reliable storage and caching: conversions are faster, and your data survives restarts and updates.
- Updates are delivered automatically, with less downtime.

## [0.2.0-alpha] - 2026-06-15

### Added
- The first web interface: paste a link, get clean Markdown.
- A public conversion API for early integrations.
- Link validation and readable error messages.

## [0.1.0-alpha] - 2026-05-01

### Added
- First working version of MarkClean: the engine that turns a web page into clean Markdown text.