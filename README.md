# piercavaletto.com

Source for my personal site: notes and projects on market microstructure,
market making and execution quality.

**Live at [pierandreacavaletto.github.io](https://pierandreacavaletto.github.io)**

Built with [Hugo](https://gohugo.io) and a custom theme — no external
dependencies, no remote fonts, no analytics, no third-party requests of any
kind. The only JavaScript on the site is a ~20-line inline colour-scheme
toggle.

## Running locally

```
hugo server -D
```

Then open <http://localhost:1313>. The `-D` flag includes drafts.

Hugo Extended is required:

```
winget install Hugo.Hugo.Extended     # Windows
brew install hugo                     # macOS
```

## Layout

```
content/
  _index.md                    homepage
  about.md
  projects/                    ordered by "weight" in front matter
  notes/                       ordered by date
layouts/                       templates
assets/css/main.css            the entire stylesheet, one file
static/                        images and static assets
hugo.toml                      configuration, menu, social links
```

## Writing a note

```
hugo new notes/some-title.md
```

Front matter:

```
---
title: "Some title"
date: 2026-01-01
summary: "One line, shown in listings and as the standfirst."
tags: ["market making"]
---
```

Set `draft: true` while it is unfinished. The `summary` is rendered above the
body, so the text should not repeat it.

## Deployment

Every push to `main` triggers `.github/workflows/deploy.yml`, which builds the
site and publishes it to GitHub Pages. Nothing else is required.

## Design notes

- Sans display type for headings, serif for prose, monospace for data.
- Light and dark schemes, following the system setting, with a manual toggle.
- Reading measure of roughly 40rem — the width of a paper, not of a blog.
- Wide content scrolls inside its own container; the page body never does.

## Licence

Site content © Pier Andrea Cavaletto. The theme and templates may be reused
freely.
