# Dong-ki Kim (Jayden) Tech Blog

Personal technical blog built with Jekyll and published on GitHub Pages. Posts are written in Korean and cover backend, infrastructure and AI work.

Live site: https://kdkrkwhr.github.io

[![Homepage with the latest note and the article archive](./docs/images/readme-preview.png)](https://kdkrkwhr.github.io/)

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

A new file in [_posts](./_posts) supplies the article and its archive entry. The [homepage template](./index.html) renders the list and [archive.js](./assets/js/archive.js) filters it in the browser.

## What the site does

- **Home page:** hero, the latest note, a search box, category chips and 12 posts at a time with a "load more" button. Search and category state stay in the URL (`?q=`, `?category=`) so filtered lists can be linked.
- **Article page:** reading layout, an outline built from `h2` and `h3`, wide tables wrapped for horizontal scrolling, optional comments and Mermaid diagrams. [article.js](./assets/js/article.js) adds the outline and wrappers without changing post sources; [mermaid-init.js](./assets/js/mermaid-init.js) renders fenced `mermaid` blocks and follows the site theme.
- **Theme:** dark and light toggle in the header, remembered per browser ([theme.js](./assets/js/theme.js)).
- **Projects:** cards on the home page come from [`_data/projects.yml`](./_data/projects.yml).

The archive works without JavaScript: every post is linked in the list and search and filters only narrow it.

## Writing posts

Create `YYYY-MM-DD-title.md` under `_posts/`. This is the front matter recent posts use:

```yaml
---
layout: post
author: Kim, DongKi
title: "글 제목"
date: 2026-12-16 10:24:30 +0900
permalink: /ai/2026/12/16/specforge-jira-readiness.html
categories: AI
tags: [SpecForge, Jira]
comments: true
description: "검색 결과와 메타 설명에 쓰는 한두 문장"
excerpt: "홈 목록에 보이는 요약"
---
```

`author` is printed in the article header as written; `_data/authors.yml` keeps the author name, GitHub username and email for reference. Write dates and permalinks in KST (`Asia/Seoul`). `_config.yml` sets `timezone: Asia/Seoul` and `future: true`.

Set `published: false` in front matter to keep a draft out of the build. The site builds with kramdown and rouge on GitHub Pages.

Push to the `master` branch. GitHub Pages builds the site in a minute or two.

## Automated posting

New topics can be written by a Hermes cron job (`blog-auto-post`, every two days). The queue and rules live in the repository:

- `.hermes/blog-topics.json`: topic queue with `pending` and `published` entries, plus the excluded topics list (company names, internal systems, customer names, real colleagues, internal URLs, confidential projects).
- `.hermes/blog-style-guide.md`, `.hermes/blog-style-technical.md`: tone and structure rules.
- `.hermes/cron-prompt.txt`, `.hermes/cron-prompt-en.txt`: the prompt the cron job runs.
- `.hermes/blog-prompt-<topic-id>.txt`, `.hermes/*-source-brief.md`: per-topic instructions and source notes used when present.
- `AGENTS.md`: the same workflow from an agent's point of view.

To add a topic, append an item with `"status": "pending"` to `blog-topics.json`.

## Local preview

```bash
gem install jekyll bundler
bundle install
bundle exec jekyll serve
```

Generated static files land in `_site/`.

## Checks

[`tests/ui-regression.cjs`](./tests/ui-regression.cjs) runs the archive and article scripts against a jsdom document. It covers paging, category and text filters, URL state and the article outline and table wrappers. `docs` and `tests` are excluded from the Jekyll build in `_config.yml`.

```bash
node tests/ui-regression.cjs     # needs jsdom on NODE_PATH
bundle exec jekyll build
```

After a template or style change, check the home page and an article at desktop and phone widths in both themes.

## Repository layout

```text
_posts/                  published posts
_data/authors.yml        author name, GitHub username and email
_data/projects.yml       projects shown on the home page
_layouts/, _includes/    page, post and home layouts
index.html               home page template
assets/js/archive.js     search, category filter, load more
assets/js/article.js     article outline and table wrapper
assets/js/theme.js       theme toggle and mobile menu
assets/js/mermaid-init.js  Mermaid diagram rendering
stylesheets/, assets/    styles and images
.hermes/                 topic queue, style guides and cron prompts for automated posts
scripts/publish_blog.py  cron helper that waits for a published page to answer
tests/ui-regression.cjs  jsdom checks for archive and article scripts
docs/images/             README preview image
```
