---
layout: distill
title: Welcome to my blog
description: A distill-style sample post. Delete it or edit it, it is only here to show the layout.
date: 2026-12-12
tags: formatting
featured: false

authors:
  - name: Venktesh Viswanathan
    url: "https://VenkteshV.github.io"

# Optional table of contents. Names must match the section headings below.
toc:
  - name: Writing posts
  - name: Math and code

giscus_comments: false
---

This is a sample post in the distill style. Write in plain Markdown, and the layout adds the distill title block, byline and appendix.

## Writing posts

Create a new post with `bin/new-post "My post title"`. It writes a file to `_posts/` with the front matter already filled in. Edit the body, commit, and push. GitHub Pages rebuilds the site automatically.

## Math and code

Inline math works, for example $E = mc^2$, and so does display math:

$$
\mathrm{softmax}(z)_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

```python
def hello(name: str) -> str:
    return f"Hello, {name}!"
```

<d-footnote>Footnotes use the distill footnote tag, and they appear in the margin on wide screens.</d-footnote>
