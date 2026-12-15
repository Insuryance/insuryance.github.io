# insuryance.github.io

Personal site of Suryansham Tiwari: https://insuryance.github.io

Built with Jekyll on GitHub Pages, in an academic, single-page style.

## Publishing a blog post

**Easiest:** open the private writing page from your bookmark, write the post, press **Publish on GitHub**, then **Commit changes**. It's live in about a minute. The page has the full step-by-step guide.

**Or by hand:** add a file to `_posts/` named `YYYY-MM-DD-your-slug.md`:

```markdown
---
title: "Your title"
description: "One-line summary (optional)"
tags: [insurance, ai]
cover: /images/cover.jpg   # optional
---

Intro paragraph.

<!--more-->

Rest of the post in Markdown.
```

Images go in `/images`. To unpublish, delete the file (or add `published: false` to the front matter).

## Editing the home page

- Intro text and links: `index.html`
- Intro (shared with the terminal's `about`): `_data/profile.yml`
- Work, mentoring, patents, awards, education, press: `_data/*.yml` (one entry per item; `logo: /images/logos/x.webp` adds a logo)
- Profile photo: `images/surya.jpg` (square)
- Styles: `stylesheet.css`

A macOS-style terminal version of the site lives at `/terminal/` (type `help`). It reads the same `_data` files and posts, so it stays in sync.
