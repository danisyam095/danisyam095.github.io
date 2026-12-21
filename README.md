# Dani — Personal Portfolio

Personal portfolio built with [Astro](https://astro.build/).

## Development

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

## Writing articles

Create a Markdown file inside `src/content/articles/`, for example `my-first-article.md`:

```md
---
title: "My first article"
description: "A short summary of the article."
pubDate: 2026-12-21
category: "Development"
draft: false
---

# Hello

Write your article here using Markdown.
```

Articles with `draft: true` are hidden from the public site. The filename becomes the article URL slug.

## Projects

Add a Markdown file inside `src/content/projects/`. Set its title, description, category, year, optional URL, and featured flag in the frontmatter.

## Deployment

The GitHub Actions workflow builds the Astro site and deploys it to GitHub Pages. In the repository, open **Settings → Pages** and set the build source to **GitHub Actions**.
