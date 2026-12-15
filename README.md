# insuryance.github.io

Personal site of Suryansham Tiwari — https://insuryance.github.io

Built with Jekyll on GitHub Pages, in an academic, single-page style.

## Publishing a blog post

**Easiest:** go to https://insuryance.github.io/write/, write the post, press **Publish on GitHub**, then **Commit changes**. It's live in about a minute.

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
- Work, patents, awards, press: `_data/*.yml` (one entry per item; add `image: /images/x.jpg` to a work item for a thumbnail)
- Profile photo: upload a square photo as `images/surya.jpg` (a monogram shows until then)
- Styles: `stylesheet.css`

A macOS-style terminal version of the site lives at `/terminal/` (type `help`). It reads the same `_data` files and posts, so it stays in sync.
