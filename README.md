# Personal site

Astro static site with a markdown blog. Minimal, light and dark themes that follow the visitor's system setting, RSS feed, sitemap, and no client-side JavaScript.

## Run it

Requires Node 22.23.4 or newer (`nvm use` reads `.nvmrc`).

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
npm run preview  # serves the production build
```

## First edits

Open `src/config.ts` and set your real GitHub URL, email address, and final domain (`url`). The RSS feed and sitemap use `url`, so set it before you deploy.

## Write a post

Create `src/content/blog/my-post.md`. The file name becomes the URL (`/blog/my-post/`).

```md
---
title: Post title
date: 2026-12-08
summary: One sentence shown in the feed and the page description.
draft: false
---

Your markdown here.
```

- `draft: true` shows the post in `npm run dev` and hides it from the production build and the RSS feed.
- A missing field or a malformed date fails the build, which catches mistakes before they go live.
- Put images in `public/images/` and reference them as `/images/name.png`.

## Colours and fonts

Both palettes are CSS variables at the top of `src/styles/global.css`. The accent is `--accent` (light `#b3261e`, dark `#ff8a80`). The font is Schibsted Grotesk, self-hosted through `@fontsource-variable/schibsted-grotesk`.

## Deploy

**Cloudflare Pages (recommended):** connect the GitHub repo, set the build command to `npm run build` and the output directory to `dist`, and set the environment variable `NODE_VERSION` to `22`. Each branch gets a preview URL.

**GitHub Pages:** use the official `withastro/action` workflow, and set `site` and, if you serve from a sub-path, `base` in `astro.config.mjs`.

## Structure

```
src/config.ts              site name, statement, links
src/content.config.ts      post schema (title, date, summary, draft)
src/content/blog/*.md      posts
src/layouts/Base.astro     head, nav, footer
src/pages/index.astro      homepage: statement and post list
src/pages/blog/[...id].astro  post page
src/pages/rss.xml.js       RSS feed
src/styles/global.css      palettes and typography
```
