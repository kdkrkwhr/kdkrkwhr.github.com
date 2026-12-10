# Dong-ki Kim (Jayden) — Tech Blog

> Personal technical blog built with **Jekyll** and published via **GitHub Pages**.

[![Homepage with the latest engineering note and the article archive](./docs/images/readme-preview.png)](https://kdkrkwhr.github.io/)

## How a post reaches the archive

```mermaid
flowchart LR
    Post["Markdown post + front matter"] --> Build["Jekyll and Kramdown"]
    Author["Author metadata"] --> Build
    Layout["Post and site layouts"] --> Build
    Build --> Article["Static article page"]
    Build --> Index["Homepage archive"]
    Index --> Filter["Search and category filters"]
```

A new file in [_posts](./_posts) supplies the article and its archive entry. The [homepage template](./index.html) builds the list, while [archive.js](./assets/js/archive.js) filters the published entries in the browser.

## 🌐 Live site

🔗 https://kdkrkwhr.github.io

## 🧰 Stack

- **Jekyll** (static site generator, built into GitHub Pages)
- **Kramdown** markdown processor (GitHub Pages default)
- Custom `architect` theme layout (`_layouts`, `_includes`, `stylesheets`)

## 📝 Writing posts

1. Add yourself to `_data/authors.yml` (GitHub username enables the profile avatar + link):

```yaml
kdkrkwhr:
    name: Kim, DongKi
    username: kdkrkwhr
    email: kdkdongki1997@gmail.com
```

2. Create `YYYY-MM-DD-title.md` under `_posts/` with front matter:

```yaml
---
layout: post
date: 2026-08-18
title: Your Post Title
author: kdkrkwhr
tags: java spring ai
excerpt: Short summary shown in the post list.
---
```

3. Push to the `master` branch → GitHub Pages publishes automatically.

## 💻 Local preview

```bash
gem install jekyll bundler
bundle install
bundle exec jekyll serve
```

Generated static files land in `_site/`.

## 📌 Notes

- GitHub Pages supports **kramdown** only.
- Set `published: false` in front matter to exclude a draft from the build.

## UI regression checks

The archive is progressively enhanced: every article remains linked without JavaScript.
`assets/js/archive.js` handles search, category filters and incremental display.
`assets/js/article.js` adds an outline and scrollable table wrappers without changing post sources.

After installing `jsdom` in your development environment, run:

```bash
node tests/ui-regression.cjs
bundle exec jekyll build
```

Check the homepage and an article at desktop and phone widths in both themes.
