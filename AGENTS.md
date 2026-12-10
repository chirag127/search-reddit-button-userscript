# search-reddit-button

A single-file userscript. It adds a `+ reddit` / `− reddit` button to search
results pages on Google (`www.google.com` only), DuckDuckGo and Bing. One click
adds or removes `site:reddit.com` from the query and reloads the page.

This repo is registered as a child of the userscripts collection
(`chirag127/userscripts`, path `scripts/search-reddit-button`). The
collection's `AGENTS.md` rules apply here too.

## Layout

- `search-reddit-button.user.js` - the whole script (metadata block and code).
- `okf/` - knowledge bundle. Start at [okf/index.md](okf/index.md).
- `README.md` - user docs: install, use, known limitations.
- `LICENSE` - MIT.

## Commands

There is no `package.json`, build step, test suite, linter config or CI.

Syntax check (the only automated check):

```sh
node --check search-reddit-button.user.js
```

Healthy output: nothing printed, exit code 0.

Manual check: install the raw file in Tampermonkey, Violentmonkey or ScriptCat,
search on Google, and click the button. The page reloads with
`site:reddit.com` added and the label turns to `− reddit`.

## Constraints

- Keep it one plain JavaScript file with no build step. The install, update
  and download URLs point at the raw file on `main`.
- Bump `@version` in the metadata block on every behavior change, so managers
  pick up the update.
- Keep grants minimal: only `GM_registerMenuCommand`. No network access and no
  storage.
- The floating button is the script's purpose. Keep the userscript manager
  menu command `Toggle site:reddit.com` as the keyboard alternative.
- Known limitations are listed in `README.md` and `okf/architecture.md`.
  Update both when behavior changes.
- The catalog in the parent collection is generated. Do not edit it from here.

## Git

- Default branch: `main`. Commit and push here first, then update the
  collection gitlink when publication is requested.
- Commit identity: the GitHub noreply address.
- Public repo: scan for secrets and private paths before each push.

## Knowledge

Durable facts, decisions and checks live in [okf/index.md](okf/index.md)
(OKF v0.3): architecture, commands and decisions notes.
