---
type: Reference
description: Checks for search-reddit-button and their healthy output.
tags: [commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, build, or test suite.

## Syntax check

```sh
node --check search-reddit-button.user.js
```

Healthy output: none, exit code 0. Verified 2026-12-07.

## Manual check

Install the raw file in Tampermonkey, Violentmonkey, or ScriptCat. Search on Google. Expect a `+ reddit` button top-right. Clicking reloads with `site:reddit.com` added and the label becomes `− reddit`.
