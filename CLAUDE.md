# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Jekyll-based personal blog hosted on GitHub Pages. The site uses the Minima theme and is available at https://www.devbanana.me.

## Common Commands

```bash
# Install dependencies
bundle install

# Run local development server (auto-reloads on changes, except _config.yml)
bundle exec jekyll serve

# Build the site
bundle exec jekyll build
```

## Content Structure

### Posts
- Location: `_posts/`
- Naming: `YYYY-MM-DD-post-title-slug.md`
- Front matter fields:
  - `layout: post` (required)
  - `title` (required)
  - `date` (optional, inferred from filename)
  - `categories` (use array syntax: `[cat1, cat2]`)
  - `tags` (space-separated)
  - `image` (for social media sharing, e.g., `/assets/images/posts/image.png`)

### Categories and Tags
- Categories: `_categories/` with `layout: category`, `title`, `category`, `permalink: /category/slug`
- Tags: `_tags/` with `layout: tag`, `title`, `tag`, `permalink: /tag/slug`
- When adding a new category or tag to a post, create the corresponding file in `_categories/` or `_tags/`

### Pages
- Location: `_pages/`
- Add to navigation via `header_pages` in `_config.yml`

### Layouts
- `_layouts/post.html` - Blog posts with categories, tags, social sharing, Disqus comments
- `_layouts/category.html` - Category archive pages
- `_layouts/tag.html` - Tag archive pages

## Post Features

### Table of Contents
Use Kramdown's built-in TOC:
```markdown
## Table of Contents
{:.no_toc}

* TOC
{:toc}
```

### Social Media Images
Set the `image` field in front matter. The jekyll-seo-tag plugin generates Open Graph and Twitter Card meta tags automatically.

## Plugins
- jekyll-feed (RSS)
- jekyll-redirect-from (URL redirects)
- jemoji (GitHub emoji support)
- jekyll-seo-tag (via github-pages, handles meta tags)
