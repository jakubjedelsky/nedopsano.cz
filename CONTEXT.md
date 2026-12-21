# CONTEXT: nedopsano.cz

Created 2026-09-15, built out 2026-09-15 to 2026-09-17. This file is for
future agent sessions and for the site owner. Update it as things change.

## What this repo is

A site for Jakub's own poems, at `nedopsano.cz` (moved from `basne.stderr.cz` on 2026-09-23). Built with
[Pelican](https://getpelican.com), the same generator as the blog at
`stderr.cz`, and deliberately kept in that family: the colours are copied
from the blog's theme and the local tooling is the same.

The index page is the contents: the titles, newest first, with the month in
the margin. Each poem has its own page at `/slug/`, alone in the middle of
the screen, with a link to the newer and the older poem in the bottom
corners. There is no JavaScript anywhere.

```
pelicanconf.py              local config, SITEURL = localhost
publishconf.py              production override, SITEURL = https://nedopsano.cz
build.sh                    html | clean | regenerate | serve  (copied from stderr.cz)
content/*.md                one poem per file, Pelican colon metadata
content/extra/CNAME         nedopsano.cz, copied to the output root
theme/templates/base.html   the shell: head, the two top corner links, the bottom corners
theme/templates/index.html  the contents
theme/templates/article.html    one poem, plus the newer/older links
theme/templates/nedopsano.html  the "about" page at /nedopsano/, linked from the top-right corner
theme/static/css/style.css  the only stylesheet
.github/workflows/publish.yml   push to main → build → deploy to gh-pages
```

## Writing a poem

```
Title: Název básně
Slug: nazev-basne
Date: 2026-09-15

první řádek
druhý řádek

druhá strofa
```

One newline is a line break, a blank line starts a new stanza. Spaces at the
start of a line are kept, for stepped lines. Poems are ordered newest first
and each one is at `nedopsano.cz/slug/`. A slug must not be `nedopsano` or
`theme`: those paths are taken.

## Decisions and the reasons behind them

- **A page per poem, the index is the contents.** `ARTICLE_URL = '{slug}/'`,
  `DIRECT_TEMPLATES = ['index', 'nedopsano']`, `DEFAULT_PAGINATION = False`.
  No archive, no tags. Until 2026-12 the site was one page with `/#slug`
  anchors. Each `<li>` in the contents has `id="slug"`, so an old link still
  lands on the title, and `:target` colours it.
- **The newer/older links are made in `article.html`**, from
  `loop.previtem`/`loop.nextitem` over `articles`. Pelican has no neighbour
  links of its own (`next_article`/`prev_article` come from a plugin).
  `rel="next"` is the older poem, because the contents read newest first.
- **The month shows once per group in the contents**, with
  `loop.changed()`. The filter is `month_year`, see below.
- **`MARKDOWN` is overridden** to add `markdown.extensions.nl2br`, which is
  what keeps verse line breaks. Overriding `MARKDOWN` discards Pelican's
  defaults, so `markdown.extensions.meta` has to be listed again or
  metadata parsing breaks. Codehilite and `pygment.css` are both dropped —
  no code in poems, which also avoids the dark-mode gap the blog's
  `--code-bg`/`--code-fg` vars have.
- **Each verse line is a `<span class="line">`**, made from nl2br's `<br>`
  by the `verse_lines` Jinja filter in `pelicanconf.py`, so CSS can give
  lines the screen wraps a hanging indent. Each span keeps its `<br>`
  (hidden by CSS) and a newline follows it, so reader mode, copy-paste and
  scrapers do not merge the lines ("tyten zlej"). Spaces that start a line
  stay inside the span, and `.line` has `white-space: pre-wrap`. The feed
  keeps plain `<br>`.
- **Empty `*_SAVE_AS` rather than `rm -rf` in CI.** The blog's workflow
  deletes `author`/`category`/`tag`/`tags.html` after building; doing it in
  config is cheaper and the workflow here has no cleanup step.
- **Dates show as "říjen, 2026"**, via the `month_year` Jinja filter in
  `pelicanconf.py` with its own list of month names. `strftime('%OB')`
  gives the same nominative form, but only where a `cs_CZ` locale is
  installed, and the GitHub runner has none, so it would silently fall
  back to English in production.
- **Colours are the blog's, verbatim** — `--bg`, `--fg`, `--muted`,
  `--accent` in both the light and `prefers-color-scheme: dark` blocks.
  The font is not the blog's: a system serif stack, no webfont.

## The design

- **`<main>` has `width: fit-content`** and sits in the middle of the
  screen in both directions. The block is as wide as the longest line, so a
  poem of short lines does not hang on the left of a wide column.
- **`.corners` is the header and the footer.** The footer is always
  rendered, also when it is empty, with the same `min-height` as the
  header. Without it the vertical centre moves on pages with no pager.
- **`@view-transition { navigation: auto; }`** gives a cross-fade between
  pages in Chrome and Safari. Firefox ignores it. It is inside a
  `prefers-reduced-motion: no-preference` guard.
- **`.poem p:last-of-type`, not `:last-child`** — the date footer is the
  last child, and the closing stanza still needs its bottom margin dropped.

Abandoned approaches, so they are not retried:

- **One page with blur and fade on scroll** (`animation-timeline: view()`,
  with bobbing arrows). This was the design until 2026-12. The owner's
  verdict: the blur does not work. Git history has the CSS.
- **Scroll snapping.** `scroll-snap-type: y proximity` pulled the page back
  to the previous poem whenever the reader scrolled a little and stopped.
- **Showing a slice of the next poem** on the one-page design. The owner
  did not like the look.

Knobs worth knowing: `max-width: min(34rem, 100%)` on `main`, the
`7.5rem` month column and the `30rem` breakpoint on `.toc`, the `1.5em`
hanging indent on `.line`, and the italic `1.5em` title.

## Deploy

Push to `main` → `.github/workflows/publish.yml` builds with
`publishconf.py` and deploys `output/` to `gh-pages` via
`peaceiris/actions-gh-pages@v4`, same shape as the blog's workflow but
without its cleanup step. `content/extra/CNAME` lands at the output root.

Repo: `github.com/jakubjedelsky/nedopsano.cz`, public (the free plan
does not serve Pages from a private repo). Pages serves `gh-pages` with
the custom domain `nedopsano.cz`. DNS is at Wedos: four `A`
records on the apex to GitHub Pages IPs, `www` CNAME to
`jakubjedelsky.github.io`. Enforce HTTPS after GitHub issues the
certificate. Commits in this repo use `jakub.jedelsky@gmail.com`.

Cloudflare sits in front of Pages since 2026-09-30, mainly for email
forwarding (`ahoj@nedopsano.cz`), on default settings. It caches
`style.css` (`cf-cache-status: HIT`, `max-age=14400`) but not the HTML, so
a CSS change once went live as new HTML on the old stylesheet. The fix is
`?v={{ CSS_VERSION }}` on the stylesheet link, where `CSS_VERSION` in
`pelicanconf.py` is a hash of the file: new CSS, new URL, no purge needed.
Anything else static that changes (favicons) would need the same trick
or a manual purge.

## Local dev

```
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
./build.sh html
./build.sh serve        # http://localhost:8000
./build.sh regenerate
```

`requirements.txt` is the blog's pinned set, Pelican 4.12.0 on Python 3.14.
`build.sh` calls `.venv/bin/pelican` directly, so no activation is needed.

## Notes for future agent sessions

- The blog repo at `/Users/j.jedelsky/Develop/personal/stderr.cz` is where
  the colours, tooling and workflow came from, and its own `CONTEXT.md`
  explains why the palette looks the way it does.
- `pelican -l`'s pretty-URL handling only overrides `do_GET`, so a
  `curl -I` HEAD request can 404 on a URL a browser loads fine. Use a plain
  `GET` to sanity-check.
- To look at the design without a browser extension, use headless Chrome:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
  --headless=new --window-size=1280,800 --screenshot=out.png URL`.
  The window cannot be narrower than about 500px, so for a phone width put
  the page in an `<iframe width="375">` in a local HTML file and take a
  screenshot of that file.
- If `./build.sh` says `bad interpreter`, Homebrew removed the Python the
  venv points to. Make the venv again: `python3 -m venv --clear .venv`,
  then `pip install -r requirements.txt`.
