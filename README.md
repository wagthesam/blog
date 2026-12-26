# blog

My blog, built with [Hugo](https://gohugo.io) and a small custom theme in `themes/samsonhu`, modelled on the Alto theme from my old Ghost blog.
Every push to `main` rebuilds the site and publishes it to https://writing.samsonhu.com/.

## Write a post

Add a Markdown file to `content/posts/`, either on GitHub or locally:

```markdown
---
title: My post
date: 2026-12-24
---

Post text goes here.
```

Commit it to `main` and it goes live in a minute or two. Posts with `draft: true` or a future date are not published.
A future-dated post appears on the first build after its date, which needs a new push or a manual run from the Actions tab.

To show a line of intro text under the title, add `subtitle: "..."` to the front matter.

On the homepage, posts with `grouped: true` appear together in the grey box, under the text from `content/_index.md`.
All other posts are listed above the box.

## Preview locally

```sh
git clone https://github.com/wagthesam/blog
cd blog
hugo new content posts/my-post.md   # starts as a draft
hugo server -D                      # http://localhost:1313, drafts included
```

## Change things

- Title, description, header links, contact email: `hugo.yaml`
- Colors (light and dark), fonts, spacing: `themes/samsonhu/assets/css/main.css`
- Hugo version: `HUGO_VERSION` in `.github/workflows/hugo.yaml`
- Page layouts: `themes/samsonhu/layouts/`

The email address is stored scrambled so bots can't read it. To change it, run this and paste the result into `emailCode` in `hugo.yaml`:

```sh
python3 -c "import base64; print(base64.b64encode(input('Email: ')[::-1].encode()).decode())"
```
