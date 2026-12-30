# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal site for Sam Finard, served by GitHub Pages at samfinard.github.io. It is a Jekyll site built on a trimmed-down fork of the Academic Pages theme (itself a fork of Minimal Mistakes). The site has four things: an About page, a set of Data Structures & Algorithms notes, a page of finance notes, and a Resources page. A push to `master` deploys only if CI passes (Pages deploys from GitHub Actions, not from the branch).

## Commands

```bash
bundle install                              # Ruby deps (github-pages gem pins Jekyll + plugins)
bundle exec jekyll serve -l -H localhost    # local server with livereload; restart after _config.yml edits

npm install && npm run build:js             # rebuild assets/js/main.min.js (only needed after editing assets/js/)
npm run watch:js                            # rebuild on JS changes

uv run pytest                               # source checks (pytest in a uv env, no Jekyll needed)
uv run pytest -k test_nav_target_exists     # a single test (links/nav targets are parametrized per item)
```

CI (`.github/workflows/test.yml`) runs on every push and PR, daily on a schedule, and on manual dispatch: the `tests/` source checks (`uv run --locked pytest`, so commit `uv.lock` with any dependency change), then `jekyll build`, then `htmlproofer _site --disable-external` to catch broken internal links and images. Its `deploy` job publishes `_site` for any non-PR run on `master` that passes.

Local Jekyll needs Homebrew `ruby@3.3` on `PATH` (`/opt/homebrew/opt/ruby@3.3/bin` and `/opt/homebrew/lib/ruby/gems/3.3.0/bin`), matching CI. System Ruby 2.6 is too old, and Ruby 3.4+ fails because `github-pages` needs the no-longer-bundled `csv` gem.

Markdown lint config is in `.markdownlint.yaml`. It turns off line length (MD013), duplicate headings (MD024), ordered-list numbering (MD029), and first-line-heading (MD041).

## How content is wired

- **Top-level pages** are in `pages/` and get their URL from a `permalink` in front matter: `about.md` → `/`, `dsa.md` → `/dsa/`, `resources.md` → `/resources/`.
- **The Resources page** (`pages/resources.md`) renders the Zotero library from `_data/zotero.json` through `_includes/zotero-library.html` (with `zotero-collection.html`, which recurses into subcollections, and `zotero-item.html`; styles in `_sass/_library.scss`). `scripts/fetch_zotero.py` writes that JSON from the Zotero web API (user 12929164). In CI the "Refresh Zotero data" step runs it with the `ZOTERO_API_KEY` repo secret (a read-only key) before the build, and the workflow also runs daily on a schedule so the page stays current; without the secret, or if Zotero is down, the committed snapshot is used. To refresh the snapshot locally: `ZOTERO_API_KEY=... uv run python scripts/fetch_zotero.py`. Top-level collections are collapsed `<details>`; the inline script opens them for the filter and for links to a collection. Anything in the top-level Zotero collection `Archive` is left off the site by `drop_archive`. Reading-log data comes from Zotero itself: the tag `read`, plus `Finished: YYYY-MM-DD` and `Summary: ...` lines in an item's Extra field. Unfinished items tagged `reading` appear under "Currently reading", which is hidden when there are none.
- **The header nav** comes from `_data/navigation.yml`: Home, Resume (`/files/resume.pdf`), DSA, Finance, Resources. To update the resume, replace `files/resume.pdf`.
- **DSA articles** (`dsa/*.md`) have **no front matter**. The **finance notes** (`finance/terminology.md`) have just enough to be titled "Finance" at `/finance/`. Pages link to them with relative `.md` paths, for example `[Stack](../dsa/stack.md)`. This works because GitHub Pages turns on `jekyll-optional-front-matter`, `jekyll-relative-links`, and `jekyll-default-layout` by default, and the `github-pages` gem does the same locally. Keep using relative `.md` links, not hand-written `.html` URLs.
- **New DSA articles** start from `dsa/template.md` (excluded from the build): problem, intuitive pseudocode, Python (plus C/C++ if it helps), runtime/space analysis, and a memory aid. A published `dsa/*.md` must be linked from `pages/dsa.md` or the tests fail, so keep work-in-progress stubs (like `dsa/B_tree.md`) in `exclude:` until they're linked.
- **Math** is written as `$...$` inline LaTeX and rendered by MathJax v3, loaded once in `_includes/head/custom.html`; the `window.MathJax` config there enables the `$...$` delimiters.
- **Author sidebar** shows only on the homepage (`author_profile: true` in `pages/about.md`; the default in `_config.yml` is off). Pages without it get `class="no-sidebar"` on `#main`, one centered column. Its content (bio, employer, email, GitHub, LinkedIn, avatar `images/headshot.jpeg`) comes from the `author:` block in `_config.yml`. `_includes/author-profile.html` renders only those fields, so adding a new kind of link (e.g. Twitter) means editing the include too.
- **Color theme:** `_includes/head/theme.html` resolves the saved choice (light, dark, or system by default) to `data-theme` on `<html>` before the CSS loads; `_includes/theme-toggle.html` is the masthead control; `_sass/_theme.scss` holds the dark-mode overrides, so a new component with its own colors needs a dark rule there.
- **Layouts:** `default` (wraps everything, via `compress`), `single` (articles) and `archive` (index pages). The theme's collections, comments, analytics, social sharing, breadcrumbs, read time, academicons and `_data/ui-text.yml` were removed on purpose; UI labels are plain English in the includes. Don't add them back.

## Gotchas

- Every `.md` file outside the `exclude:` list in `_config.yml` is published, even with no front matter. Add non-site docs and drafts to `exclude:`. Tests fail if a published page is empty.
- `.gitignore` excludes private job-search files (`job_tracker.*` and `private/`). They must never be committed, because everything in this repo is published.
- `README.md` holds only a short to-do list (homepage bio and photo; a tag-sorted, date-ordered DSA article list).
