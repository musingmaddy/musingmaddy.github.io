# AGENTS.md

Personal website for Musing Maddy: Hugo (extended) + Dream v3, deployed to GitHub Pages.

`CLAUDE.md` and `GEMINI.md` are symlinks to this file — edit only `AGENTS.md`.
Keep the pinned versions and the override list below current whenever they change.

## Rules

1. **Themes are READ-ONLY.** `themes/dream/` is a Git submodule pinned at `71ed611` (`v3.20.0`). Never create, edit, or delete files there, and never run `pnpm` inside it. To customize, copy the file to the **same relative path** under `layouts/` and edit the copy.
2. **Never commit `public/` or `resources/`.** Both are gitignored build artifacts. `public/` may exist locally; leave it alone.
3. **Read before writing.** Read `hugo.yaml` before changing config. Read `themes/dream/hugo.example.toml` and the [theme docs](#theme-documentation) before adding a param. Never invent a param or a front matter key. Read an existing post in `content/posts/` before creating content.
4. **Create content with `hugo new`** — it applies Dream's YAML archetype. Then replace the archetype placeholders (`Author Name`, `cover: /img/cover.jpg`, `category1`, `tag1`) and remove `draft: true` only when the post is ready.
5. **Internal links use `ref`:** `[text]({{< ref "posts/slug" >}})`. Never hardcode paths to site pages.
6. **Ask before** bumping the submodule, changing the Hugo version, or editing `.github/workflows/` or Pages settings.

## Quick facts

| Item | Value |
| :--- | :--- |
| Site | https://musingmaddy.github.io/ |
| Generator | Hugo Extended (local `0.171.0`; CI pins `0.163.3`) |
| Theme | Dream v3 (Tailwind + daisyUI; no Sass/SCSS) |
| Theme pin | `themes/dream` @ `71ed611` (`v3.20.0`) — upstream `g1eny0ung/hugo-theme-dream` |
| Config | `hugo.yaml` (the only config file) |
| Deploy | `.github/workflows/hugo.yml`, on push to `main` |
| Custom CSS | `static/css/custom.css`, `static/css/daisyui-themes.css` via `params.advanced.customCSS` |
| Socials | `data/socials.toml` (not created yet) |
| Search | `content/search/_index.md` |
| About | `content/about/` with `headless: true` |

## Theme documentation

Docs: https://hugo-theme-dream.g1en.site/

The docs track the theme's `master`, while this site pins `71ed611` — when docs and `themes/dream/` disagree, the submodule wins.

| Topic | Page |
| :--- | :--- |
| Quick start / install | https://hugo-theme-dream.g1en.site/ |
| All `params` | https://hugo-theme-dream.g1en.site/params-configurations |
| Base config | https://hugo-theme-dream.g1en.site/base-configurations |
| Post front matter | https://hugo-theme-dream.g1en.site/post-page |
| Cover images | https://hugo-theme-dream.g1en.site/summary-images |
| About page | https://hugo-theme-dream.g1en.site/about-page |
| Archives page | https://hugo-theme-dream.g1en.site/archives-page |
| Custom CSS/JS | https://hugo-theme-dream.g1en.site/custom |
| Nav items | https://hugo-theme-dream.g1en.site/custom-nav-items |
| Social links | https://hugo-theme-dream.g1en.site/social-links |
| Search | https://hugo-theme-dream.g1en.site/search |
| Changelog | https://hugo-theme-dream.g1en.site/CHANGELOG |

## Architecture

- **Home** (`themes/dream/layouts/index.html`): a paginated masonry grid of **posts only** — it paginates `where site.RegularPages "Type" "posts"`. Other content sections never appear as cards. Column widths are hardcoded in that template; there are no masonry params. `params.zenMode` switches to the single-column list.
- **Single post** (`themes/dream/layouts/_default/single.html`): TOC is controlled site-wide by `params.showTableOfContents`; math is enabled per page with `math: true`.
- **About**: `content/about/index.md` is `headless: true`, so there is no `/about/` page — the nav "About" item and the avatar flip the home page. `content/about/*.md` are page resources rendered as flip sections in ascending `date` order. A socials card appears only if `data/socials.toml` exists.
- **Archives**: `/posts/` renders the timeline (`themes/dream/layouts/section/posts.html`), grouped by year by default. The heading and browser tab use `.Params.title | default (T "archives")`, so with no index file the page reads "Archives" (matching the nav label). A `content/posts/_index.md` can override that plus a body description and `groupLayout`.
- **Search**: `/search/` is built from `content/search/_index.md` (keep it; the page is `noindex`).
- **Taxonomies**: `tags` and `categories` come from Hugo defaults; each nav item renders only when that taxonomy has terms.
- **New top-level section** (e.g. `projects/`): not automatic. Add a `params.navItems` entry and, only if it should show cards, override `layouts/index.html`. Do not assume a folder in `content/` becomes a masonry card.

## Front matter

Dream posts on this site use YAML front matter, one page bundle per post:

```yaml
---
title: "Post title"
slug: "261206-my-post"         # optional URL override; defaults to folder name
date: 2026-12-06T10:00:00+05:30
lastmod: 2026-12-06T10:00:00+05:30
description: "One line shown on the card back and in meta/SEO."
author: "Maddy Meraki"
authorlink: "https://x.com/musingmaddy"
avatar: "/img/musingmaddy.webp"
cover: "cover.webp"            # bundle resource preferred; a /posts/... path also works
covercaption: ""               # optional, shown on the single page
images:                        # og:image, absolute site paths
  - "/posts/261206-my-post/cover.webp"
tags: [writing]
categories: [Notes]
math: false                    # true enables MathJax for the whole post
nolastmod: true                # hide "last modified"
draft: false
---
```

| Field | Required | Notes |
| :--- | :--- | :--- |
| `title`, `date` | Yes | Filled by `hugo new` |
| `lastmod` | No | Auto-filled; suppress with `nolastmod: true` |
| `description` | Recommended | Shown on the card back and used for meta/SEO |
| `cover` | Recommended | Card image; a page-bundle resource gets converted to WebP |
| `covercaption` | No | Caption on the single page |
| `images` | No | `og:image` for social sharing |
| `author`, `authorlink`, `avatar` | No | Fall back to `params.author` |
| `tags`, `categories` | No | Drive taxonomies and nav items |
| `math` | No | Enables MathJax (`math` code fences also work) |
| `slug` | No | Overrides the URL derived from the folder name |
| `draft` | No | `hugo server -D` previews drafts |

**Not Dream v3 fields — do not add:** `summary` (the card back and meta use `description`, falling back to Hugo's auto summary), `toc` (TOC is site-wide), `header` (a v2 leftover, no effect), `weight` (not used by Dream; setting it can reorder the home grid).

**Notes**

- Prefer page bundles with the image inside the folder (`cover.webp`) so Hugo processes it. Folder names become URLs unless `slug` is set; avoid renaming folders of published posts.
- Existing posts include asset filenames with spaces, which get URL-encoded. Prefer dashes in new filenames.
- `description` is the only summary field Dream reads; if an older post carries `summary`, it is ignored — switch it to `description`.

## Commands

```sh
hugo version                       # must report "extended"
hugo new posts/my-post/index.md    # page bundle from Dream's archetype (YAML)
hugo new about/me.md               # About flip section
hugo server -D                     # preview with drafts; blocks — run in background/timeout
hugo --gc --minify                 # production build gate (writes public/)
hugo --renderToMemory              # verify without writing public/
```

## Template overrides

Only these files override the theme:

| File | Why it exists |
| :--- | :--- |
| `layouts/_default/baseof.html` | Forces light mode on the first visit (custom `localStorage` init), and pins ionicons `7.4.0` while the current theme ships `8.1.0` — check icon availability when syncing. It also carries upstream's `dir="{{ . }}"` (RTL) attribute on `<html>`; keep that line when re-syncing. |
| `layouts/partials/share.html` | Adds LinkedIn, Reddit, Telegram, Pinterest, Mastodon, and Email. It builds query strings by hand; encode titles/URLs (or use theme's `querify` approach) when editing. Labels go through `T "shareOn"` for `title` and `aria-label`. |

Keep Dream's legacy layout paths: `layouts/partials/`, `layouts/_default/`, `layouts/_default/_markup/`. The theme still uses these paths (its templates call `fileExists "layouts/partials/..."`), so do not migrate overrides to the newer `layouts/_partials/` naming.

Before/after any submodule bump, review every override:

```sh
diff -u themes/dream/layouts/_default/baseof.html layouts/_default/baseof.html
diff -u themes/dream/layouts/partials/share.html layouts/partials/share.html
```

## Customization lookup

| I need to... | Do this |
| :--- | :--- |
| Change colors/options/params | Edit `hugo.yaml` `params`; compare with `themes/dream/hugo.example.toml` |
| Add custom CSS | Edit `static/css/custom.css`; register files in `params.advanced.customCSS` (paths relative to `static/`, loaded in order) |
| Add custom JS | Add under `static/js/`; register in `params.advanced.customJS` |
| Override a template | Copy the file from `themes/dream/` to the same relative path under `layouts/` |
| Change card columns | Override `layouts/index.html` (copy from theme); no config param controls the widths |
| Add a nav item | `params.navItems` plus `params.reorderNavItems` / `params.collapseNavItems` — there is no Hugo `menus` config |
| Add social icons | Create `data/socials.toml` with a `socials` array (`href`, `icon`, optional `target`/`title`); icons are Ionicons names |
| Change comments | `params.utterancesRepo` |
| Change analytics | `services.googleAnalytics.ID` |
| Add an About section | Add `content/about/<name>.md`; sections render in ascending `date` order |
| Custom archive header | Add `content/posts/_index.md` with `title`, body text, and optional `groupLayout` |
| Add a content section | `content/<section>/` + `params.navItems`; home still lists posts only |

## Theme updates

Only with user approval:

1. `git submodule update --remote themes/dream` (or check out a specific tag).
2. Diff both override files (commands above) and port upstream changes while keeping the intentional customizations.
3. Update the pinned commit/version in this file.
4. Run `hugo --gc --minify`, then check nav icons, first-visit dark mode, the share menu, image processing, and the About flip.
5. Commit the submodule pointer and this file together.

`v3.20.0` formats post and card dates with Hugo's `:date_full` token ("Sunday, December 6, 2026"), a localized layout available since Hugo `0.87` — both local `0.171.0` and CI `0.163.3` satisfy it, but a pre-0.87 Hugo would render the raw token.

## Deployment

- `.github/workflows/hugo.yml` builds with Hugo Extended `0.163.3` (installed from the official `.deb`), checks out submodules recursively, and deploys via GitHub Pages actions on push to `main`.
- CI runs `hugo --minify --baseURL "<Pages URL>/"` — the `baseURL` in `hugo.yaml` is for local builds.
- The site URL is `https://musingmaddy.github.io/`. If a build fails only in CI, reproduce with the pinned `0.163.3` rather than the newer local Hugo.

## Before completing

1. **Build:** `hugo --gc --minify` (or `hugo --renderToMemory`) succeeds with no warnings or errors.
2. **Theme untouched:** `git submodule status` shows `71ed611` with no `+`, and `git -C themes/dream status --porcelain` is empty.
3. **No artifacts staged:** `git status --short` shows no `public/` or `resources/` entries.
4. **Overrides reviewed:** if you touched `layouts/`, diff against the theme and confirm only intended lines differ.
5. **Visual check:** only when presentation changed — run `hugo server -D` in the background, confirm covers/flip/TOC, then stop it; a dev server left running is not a verification result.
6. **Links:** the build resolves every `ref`; check output for new warnings.

## Troubleshooting

- **CSS looks stale or broken:** delete `resources/` (cache), rebuild with `hugo --gc --minify`.
- **Icons missing:** confirm `layouts/_default/baseof.html` loads the ionicons version the theme templates expect.
- **First visit not dark:** the custom init in `layouts/_default/baseof.html` was dropped during a sync.
- **Cover not converted/processed:** the image must be a resource in the post's page bundle, not a path outside it.
- **Wrong author/cover/category:** archetype placeholders (`Author Name`, `cover: /img/cover.jpg`, `category1`, `tag1`) were not replaced.
- **A param seems ignored:** verify the key in `hugo.example.toml` / docs; params under `params.advanced` are read case-insensitively but must be nested correctly.

## Known gaps

- `data/socials.toml` does not exist, so no social icons render.
- `content/posts/_index.md` does not exist, so `/posts/` is headed "Archives" (the `T "archives"` fallback) and grouped by year.
- There are no `content/projects/` or `content/archives/` sections; older docs referencing them are aspirational.
- Some legacy post folders contain spaces and URL-encoded cover paths; leave them working rather than renaming.
