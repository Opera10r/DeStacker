# DeStacker

**Clean up email subscriptions without giving anyone your inbox access.**

Paste your email text. Find senders. Kill subscriptions. No sign-in, no OAuth, no data leaves your browser.

## The Problem

Every email unsubscribe tool requires full access to your inbox. Unroll.me sold user data. Clean.email needs permanent IMAP access. DeStacker proves you don't need inbox access to clean your subscriptions — you just need the text.

## How It Works

1. Open Gmail (Promotions tab works best)
2. Select all visible emails (Cmd+A)
3. Copy the text (Cmd+C)
4. Paste into DeStacker and click **Analyze**
5. Click **Kill Switch** on any sender to open their unsubscribe page

## What It Finds

| Data | How |
|------|-----|
| Sender addresses | Email regex extraction, grouped by domain |
| Unsubscribe links | URL pattern matching (unsubscribe, opt-out, manage-preferences, etc.) |
| Tracking indicators | Pixel, UTM, beacon, analytics pattern counting |

## Features

- **Domain grouping** — multiple emails from same domain merged into one card
- **Smart naming** — "newsletter@company.com" displays as "Company"
- **Kill Switch** — one click opens the actual unsubscribe page
- **Sort** — by frequency, alphabetical, or has-link
- **Bulk actions** — copy all URLs, export CSV, open all unsubscribe pages
- **Zero persistence** — nothing stored anywhere, tab close = data gone

## Privacy Model

- No OAuth tokens
- No network calls (not even analytics)
- No localStorage, sessionStorage, cookies, or IndexedDB
- Processing happens entirely in browser RAM
- Your data never leaves the tab

## Live

[https://opera10r.github.io/DeStacker/](https://opera10r.github.io/DeStacker/)

## License

MIT

---

Built by Raven's Gate Publishers LLC
