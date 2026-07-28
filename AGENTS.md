# AGENTS.md

## Project

Hexo 8.1.1 static site for LightLine IGDC (光线独游社), a Chinese game development club. Deployed to GitHub Pages.

## Commands

```bash
npm run server   # hexo server (dev)
npm run build     # hexo generate (prod output → public/)
npm run clean     # hexo clean (delete public/ + db.json)
npm run deploy    # hexo deploy
```

Always use `npm`. The repo has a `yarn.lock` from a past install, but CI (`.github/workflows/pages.yml`) uses npm.

## Architecture

| Path | Purpose |
|------|---------|
| `source/_posts/` | Blog posts (markdown with hexo front matter) |
| `source/_data/` | YAML data files driving custom pages |
| `source/bookmarks/` | "常用链接" page (`template: bookmarks`, data from `_data/bookmarks.yml`) |
| `source/masonry/` | "相册" gallery page (`template: masonry`, data from `_data/masonry.yml`) |
| `source/images/` | Static images (favicons, banners, gallery, etc.) |
| `languages/` | Empty — unused |
| `themes/` | Only `.gitkeep` — themes installed via npm to `node_modules/` |
| `public/` | Build output (gitignored) |
| `db.json` | Hexo internal database (gitignored, auto-generated/cleaned) |

## Configuration

- **`_config.yml`** — Hexo core config (site metadata, URL, syntax highlighting, etc.)
- **`_config.redefine.yml`** — Theme-specific config for `hexo-theme-redefine`. Theme is `redefine`, configured here, not in `_config.yml`. The empty `_config.landscape.yml` file is unused.
- **Theme docs**: https://redefine-docs.ohevan.com

## Post / Page Front Matter

Hexo scaffolds live in `scaffolds/`. Key fields:

```yaml
---
title: My Post
date: YYYY-MM-DD HH:mm:ss
tags: [tag1, tag2]
categories: [category]
sticky: 999       # pin post to top (higher = stickier)
---
```

Custom template pages (bookmarks, masonry) require `template: <name>` in front matter. The template reads from the matching `source/_data/<name>.yml`.

## CI/CD

Push to `main` triggers `.github/workflows/pages.yml`: installs npm deps, runs `npm run build`, deploys `public/` to GitHub Pages. Node version: **24.11.1**.

## Gotchas

- `_config.redefine.yml` controls the theme; don't look for theme options in `_config.yml`.
- `themes/` is empty — to inspect theme source, look in `node_modules/hexo-theme-redefine/`.
- `hexo-all-minifier` is enabled (`all_minifier: true` in `_config.yml`), so production builds are minified.
- `db.json` is gitignored but regenerated on every `hexo generate`. Run `npm run clean` if the build seems stale.
- The site uses `zh-CN` locale throughout (Hexo config and Waline comment config).
