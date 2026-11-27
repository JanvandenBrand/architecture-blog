# Architecture blog (public)

Source of https://blog.van-den-brand.nl, built by GitHub Pages from the `main` branch with the
default Minima theme.

## The one rule

**Nothing is committed here unless it passed the publishing checklist in the private
`architecture-notebook` repository.**

This repository is public. Every file in it, and every commit in its history, can be read by
anyone. In practice the rule means:

- Only finished posts in `_posts/` and their images in `assets/images/<slug>/`. No drafts folder,
  no notes, no unpublished content.
- The private notebook marks drafts with a `traffic_light` field (green, amber or red). That field
  is removed before a post is copied here, so `traffic_light`, `amber` and `red` should appear in
  no file except this README.
- If something was committed by mistake, deleting it in a new commit is not enough: it stays in the
  history. Rewrite the history and ask GitHub support to clear cached views.

## Layout of this repository

| Path | Purpose |
|---|---|
| `_config.yml` | Site settings, plugins (jekyll-feed, jekyll-seo-tag, jekyll-sitemap), LinkedIn profile for the footer and the default post layout |
| `CNAME` | Custom domain for GitHub Pages |
| `index.md` | Home page: posts grouped by theme |
| `about.md` | About page and disclaimer |
| `_data/themes.yml` | Readable theme names and their order on the home page |
| `_layouts/post.html` | Minima 2.5.1 post layout plus the funding footer, LinkedIn share button and Mermaid diagrams |
| `_includes/funding.html` | European Union funding acknowledgment, shown when a post has `indicate: true` |
| `_includes/linkedin-share.html` | LinkedIn's official share button at the end of each post |
| `_includes/mermaid.html` | Draws fenced `mermaid` code blocks as diagrams |
| `_posts/` | Published posts, named `YYYY-MM-DD-slug.md` |

## Post front matter

```yaml
title: "Post title"
date: 2026-01-01
theme: federated-health-data   # or governance-as-architecture, architects-craft, translating-between-worlds
format: explainer              # or decision-diary, correction, short-note
indicate: false                # true shows the funding acknowledgment
```

## Building locally (optional)

With Ruby and Bundler installed:

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Without Ruby, using Docker:

```sh
docker run --rm -it -p 4000:4000 -v "$PWD":/srv/site -w /srv/site ruby:3.3 \
  sh -c "bundle config set --local path vendor/bundle && bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000.
