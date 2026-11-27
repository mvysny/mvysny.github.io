# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Personal Jekyll blog for Martin Vysny, published via **GitHub Pages** at https://mvysny.github.io/. Based on the Jekyll Now template. Posts focus on Vaadin, Kotlin, Java, Linux, and first-principles engineering topics.

## GitHub Pages compatibility (important)

This site is built by GitHub Pages, not a custom CI. Every change must stay within the GitHub Pages supported set — see https://pages.github.com/versions/ for the authoritative list. In particular:

- **Jekyll is pinned to 3.x** (currently 3.10.0). Do not use Jekyll 4-only features.
- **kramdown 2.4.x**, **rouge 3.30.x**, **Sass via jekyll-sass-converter 1.x**.
- **Plugins must be on the GitHub Pages allowlist.** In practice this repo uses only `jekyll-sitemap` and `jekyll-feed`. Adding an off-allowlist plugin would force a move to a GitHub Actions build pipeline.
- Prefer built-in theme gems (`minima`, `jekyll-theme-*`) over arbitrary themes if swapping themes.

## Local development

GitHub Pages builds the site automatically on push to `master`. For local preview:

```
gem install github-pages   # one-time, mirrors GitHub Pages plugins
jekyll serve               # serves on http://127.0.0.1:4000/
```

`Gemfile`/`Gemfile.lock` are gitignored — install gems globally or generate a Gemfile locally.

## Adding a post

Create a file in `_posts/` named `YYYY-MM-DD-slug-or-Title.md` (the existing corpus mixes `lower-case-dashed` and `Title-Case-Dashed`; either works). Required front-matter:

```
---
layout: post
title: Post Title
date: 2026-07-21 11:48:28 +0300
---
```

Always bake in a `date:` set to **now** — the actual current date *and time* the post is written, with an explicit timezone offset (e.g. `+0300`). Get it with `date '+%Y-%m-%d %H:%M:%S %z'`. This is required: without a `date:` (or with a future one), GitHub Pages treats the post as future-dated and **silently drops it from the build** — it builds in UTC, without `--future`, and no `timezone:` is set in `_config.yml`, so a naive time is read as UTC. A past, offset-qualified timestamp avoids the trap and also disambiguates when two posts share a day.

The URL path comes from the **filename slug** (the portion after the date) via `permalink: /:title/` in `_config.yml`. Jekyll's `:title` permalink variable is the filename-derived slug, *not* the front-matter `title` — changing the front-matter `title` alone does not change the URL. When linking between posts, use the filename slug (e.g., `../fedex-sucks/` from `2026-2-7-fedex-sucks.md`).

**A slug must not be the name of one of mvysny's repos that publishes GitHub Pages.** GitHub serves such a repo's project site at `mvysny.github.io/<repo>/`, ahead of this site, so the post is shadowed: `/puri/` 301-redirects to `puri-ai.de`, the `puri` repo's custom domain. `gh api users/mvysny/repos --paginate -q '.[] | select(.has_pages) | .name'` lists the taken names; `curl -sI https://mvysny.github.io/<slug>/` before pushing should answer 404, not 301.

## Architecture

Standard Jekyll Now layout — nothing custom beyond a Google Analytics snippet injected in `_layouts/default.html`:

- `_config.yml` — site name, description, footer social links, kramdown/rouge settings. `url: "https://mvysny.github.io"` and `baseurl: ""` (user site, no project path, no custom domain).
- `_layouts/` — `default.html` (masthead + footer wrapper, loads `style.css`, embeds GA tag `G-F8ZSX2CWKG`), `post.html`, `page.html`.
- `_includes/` — `meta.html`, `svg-icons.html` (footer social icons driven by `footer-links` in `_config.yml`), `analytics.html`, `disqus.html`.
- `_sass/` — `_reset.scss`, `_variables.scss`, `_highlights.scss` (rouge/pygments theme), `_svg-icons.scss`. Imported by top-level `style.scss`.
- `index.html` — home page, lists all posts with excerpts in reverse chronological order.
- `images/` — post images and site assets.
- `files/<post-slug>/` — downloadable files referenced from a post (config files, scripts), linked as `/files/<post-slug>/<file>`.

## Conventions observed in existing posts

- Markdown with GFM, fenced code blocks, rouge highlighting (`css_class: 'highlight'`).
- Cross-post links use the permalink slug (the title-derived one), commonly as a relative link from another post: `[text](../other-post-title/)`.
- Images referenced from `/images/<subdir>/<file>`.
