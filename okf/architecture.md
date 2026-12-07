---
type: Architecture
description: Structure and runtime flow of search-reddit-button.user.js.
tags: [userscript, architecture, serp]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file: `search-reddit-button.user.js`. It runs as an IIFE at `document-end`.

## Matches

- `https://www.google.com/search*` (country Google domains are not matched)
- `https://duckduckgo.com/*`
- `https://www.bing.com/search*`

## Flow

1. `getQuery()` reads the `q` URL parameter. All three engines use `q`.
2. `hasSiteFilter(q)` tests `(^|\s)site:reddit\.com(\s|$)`, case-insensitive: the filter must be delimited by whitespace or a string edge (not `\b`). `(site:reddit.com)` and `site:reddit.com/r/x` are not detected, so a toggle appends a second filter.
3. `toggle()` adds or removes the filter, sets `q`, and navigates to the new URL (full reload). It does nothing on an empty query. Removal uses the looser `\s*site:reddit\.com\s*` with flags `ig` (no boundary anchors), so once a delimited match exists it also strips embedded occurrences such as in `site:reddit.com/r/foo`. `SITE.replace('.', '\\.')` escapes only the first dot.
4. `button()` builds a fixed top-right button with id `usr-reddit-toggle`. Label `+ reddit` (orange `#ff4500`) or `− reddit` (red `#c62828`). Label and colour are set once at creation and never refreshed; `inject()` returns early when the button exists, so an in-place `q` change (pushState) leaves a stale state until reload.
5. `inject()` appends the button if absent and the query is non-empty.
6. A `MutationObserver` on `document.body` calls `inject()` again when the page rerenders.
7. If `GM_registerMenuCommand` exists, it registers the menu item `Toggle site:reddit.com`.

## Grants

Only `GM_registerMenuCommand`. No network access and no storage.
