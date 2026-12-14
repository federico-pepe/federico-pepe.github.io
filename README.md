# federico-pepe.github.io

Personal website of Federico Pepe, published at <https://www.federicopepe.com>.
Built with Jekyll 4.3 and deployed to GitHub Pages with GitHub Actions
(`.github/workflows/jekyll.yml`). Content is mostly in Italian, with some posts
in English.

## Run locally

```bash
bundle install                          # first time, or after Gemfile changes
bundle exec jekyll serve --livereload   # http://localhost:4000
bundle exec jekyll serve --drafts       # also show posts in _drafts/
bundle exec jekyll build                # build to _site/
```

## Structure

| Path | Content |
| --- | --- |
| `_posts/` | Blog posts, named `YYYY-MM-DD-slug.md` |
| `_drafts/` | Unfinished posts. Not published unless you use `--drafts` |
| `_teaching/` | Teaching events and workshops (collection, no own pages) |
| `_projects/` | Projects, sorted by the `order` field |
| `_layouts/` | `default`, `post`, `page`, `teaching` |
| `_sass/main.scss` | All styles. `assets/css/style.scss` is the entry point |
| `index.html` | Home page: post list with filters |
| `teaching.html`, `projects.md`, `about.md` | Static pages |

## Writing a post

```yaml
---
layout: post
title: "Post title"
date: 2026-11-12
categories: ["Ableton Push"]
description: "Optional. Shown under the title on the home page."
lang: en
---
```

- `categories`: the **first** category is the main one. The home page shows it
  as the tag and uses it for the category filter.
- `description`: used as the excerpt on the home page. Without it, the first
  28 words of the post are used.
- `lang`: optional. Posts without it count as Italian (`it`). Set `lang: en`
  for English posts.
- Move an unfinished post to `_drafts/` (without the date in the file name).
  To publish it, move it back to `_posts/` and add the date.

Video embeds: `{% youtube VIDEO_ID %}` and `{% vimeo VIDEO_ID %}`.

## Teaching events

Add a file to `_teaching/`:

```yaml
---
title: "Workshop: Ableton Live 12.3"
location: "Accademia del Suono, Milan"
date: 2025-11-20
collaborators: "Optional"
---
```

## Home page

The home page lists all posts as rows: year, date, title, excerpt and category
tag. A single row of pills filters the list by language (ITA / EN) and by
category, with the number of posts for each. The two filters combine. The
filter state is kept in the URL, for example `/#lang=en&cat=Ableton`. The
filter runs in the browser, so no build step is needed.

## Design

Custom CSS, no theme gem. White background, system font stack, 850px column.
All colors and sizes are CSS custom properties in `:root` in `_sass/main.scss`.
