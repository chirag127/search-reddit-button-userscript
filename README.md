> Maintained in [chirag127/search-reddit-button-userscript](https://github.com/chirag127/search-reddit-button-userscript). [Install](https://raw.githubusercontent.com/chirag127/search-reddit-button-userscript/main/search-reddit-button.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# search-reddit-button

Userscript that adds a floating **`+ reddit`** / **`− reddit`** button to search-engine results pages. One click toggles `site:reddit.com` onto (or off) the current query and reloads. For when you want real human answers instead of SEO listicles.

## Supported engines

- Google (`www.google.com/search` only; country domains such as `google.co.uk` or `google.de` are not matched)
- DuckDuckGo (`duckduckgo.com`)
- Bing (`www.bing.com/search`)

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey / ScriptCat).
2. Click → **[install](https://raw.githubusercontent.com/chirag127/search-reddit-button-userscript/main/search-reddit-button.user.js)**

[![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/search-reddit-button-userscript/main/search-reddit-button.user.js)

## Use

1. Run any search.
2. Button appears top-right of the page:
   - **`+ reddit`** (orange) — click to add `site:reddit.com` to your query.
   - **`− reddit`** (red) — click to remove it.
3. Also available from the userscript manager menu → **Toggle site:reddit.com** for keyboard users who prefer no floating chrome (registered only when the manager provides `GM_registerMenuCommand`).

## Known limitations

- Reloads the page (search engines don't take kindly to in-place query rewrites).
- Position is fixed top-right at 2.1B z-index — if some SERP overlay clashes, edit the `style` object in `button()`.
- The button reappears on DOM mutation if a rerender removes it. Its label and colour are set once at creation and never refreshed, so if an engine changes `q` in place (pushState navigation) the button can show the wrong `+`/`−` state until a reload. The click itself reads the current `q`.
- Only `www.google.com` is matched; country Google domains are not supported.
- Detection needs `site:reddit.com` delimited by whitespace or the query edges, so `(site:reddit.com)` or `site:reddit.com/r/x` is not detected and a click appends a second filter. Removal uses an unanchored regex, so it also strips embedded occurrences once any delimited match exists.

## License

MIT.

## Test

No test suite or package manifest exists. Syntax check:

```sh
node --check search-reddit-button.user.js
```

Healthy output: nothing, exit code 0. Manual test: install the script, search on Google, and click the button.

## Configuration

No settings. To change the filter, edit `SITE` in the script. Note that `SITE.replace('.', '\\.')` escapes only the first dot and no other regex characters, so a value like `site:news.ycombinator.com` matches imperfectly until that escape is fixed. To move the button, edit the `style` object in `button()`.

## Project layout

- `search-reddit-button.user.js` - the whole userscript (metadata block and code).
- `okf/` - knowledge bundle (architecture, commands, decisions).
- `LICENSE` - MIT.
