# Ahmed Azeez | Portfolio & Blog

Source of <https://ahmed-azeez.github.io/>, built with [Hugo](https://gohugo.io/) 0.128.0 (extended) and a customised copy of Amber Thomas's *Blogfolio Bricks* theme.

## How the site works

1. You edit files in `content/`, `static/` or `themes/data-science/`.
2. A push to `main` starts `.github/workflows/hugo.yml`.
3. GitHub Actions runs `hugo --minify`, which writes the finished site to `public/`.
4. GitHub Pages publishes that folder.

`public/` is build output. It is ignored by Git and must not be committed: old files left in it would be published again.

## Structure

| Path | Purpose |
|---|---|
| `config.toml` | Site title, URL, description, social links, code highlighting |
| `content/post/<folder>/` | One folder per post: `index.html` plus its images |
| `content/about`, `publications`, `certs`, `apps`, `contact` | The fixed pages |
| `content/authors/ahmed-azeez/` | Name, photo and link shown in the post byline |
| `static/apps/` | Stand-alone HTML tools. Every `.html` file here gets a card on the Apps page automatically |
| `static/cv/` | CV linked from the About and Publications pages |
| `static/images/` | Logo and home page illustrations (light and dark) |
| `static/js/` | Certificates page: `certs.js` (logic) and `supabase-config.js` (public client key) |
| `themes/data-science/layouts/` | Page templates |
| `themes/data-science/static/` | CSS, JavaScript and SVG icons |

## Add a post

1. Create `content/post/YYYY-MM-DD-short-name/index.html` and put the images in the same folder.
2. Start the file with this front matter:

```yaml
---
title: "Post title"
authors:
  - Ahmed Azeez
date: '2026-01-31'
slug: short-name
categories:
  - post          # or: project
tags:
  - epidemiology  # a post without tags does not appear on the home page
description: 'One sentence shown on the home page card.'
thumbnail: 'thumbnail.png'
image: '1.png'
imageAlt: 'Description of the image'
---
```

The address comes from `date` and `slug` (`/2026/01/31/short-name/`), not from the folder name. Add `draft: true` to keep a post off the site.

## Preview locally

```bash
hugo server      # add -D to include drafts
```

Then open <http://localhost:1313/>.

## Services

- **Certificates:** Supabase. The key in the repository is the public client key, so access must be controlled by Row Level Security policies in Supabase.
- **Contact form:** Formspree.
- **Analytics:** Microsoft Clarity (`layouts/partials/header.html`).
- **Comments:** off. To turn them on, set `[services.disqus] shortname` in `config.toml`; posts with `disqus: 'true'` will then show the comments button.
