---
type: Reference
description: Design decisions visible in the search-reddit-button code.
tags: [decisions, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Full page reload on toggle. The script sets `location.href` instead of rewriting results in place.
- Maximum z-index (`2147483647`) and fixed position so SERP overlays do not hide the button.
- Re-inject through a `MutationObserver` because instant-results pages can drop the button.
- Menu command as a keyboard-friendly alternative to the floating button.
- Minimal grants: only `GM_registerMenuCommand`.
- `QUERY_PARAM` has a DuckDuckGo branch that returns `q` in both cases. [GUESS] It is a placeholder for engines with a different parameter.
- Update and download URLs point at the standalone repo `chirag127/search-reddit-button-userscript`, branch `main`.
