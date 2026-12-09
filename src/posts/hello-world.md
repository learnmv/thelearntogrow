---
title: How to write a post on this blog
date: 2026-12-09
description: A sample post that shows how posts work here. Delete it once you've written your first real one.
---

This is a sample post. Every post is one Markdown file in `src/posts/`. The file name becomes the address, so this file, `hello-world.md`, lives at `/posts/hello-world/`.

## Starting a new post

Make a new file such as `src/posts/my-first-post.md` and put this at the top:

```markdown
---
title: My first post
date: 2026-12-10
description: One line that shows up in link previews.
---

Write the post here in plain Markdown.
```

Then write. Push it to GitHub and the site rebuilds on its own. Add `draft: true` to the top part to keep a post off the site while you work on it.

## What Markdown gives you

Headings, **bold**, *italics*, [links](https://commonmark.org/help/), lists, quotes and images all work:

- Put images in `src/files/` and link them as `![alt text](/files/picture.png)`.
- Quotes start with `>`.

> Like this.

Code blocks get syntax highlighting when you name the language:

```python
def grow(skill: str, days: int) -> str:
    return f"{days} days of practice on {skill}"

print(grow("writing", 30))
```

That's all there is to it. Delete this post once your first real one is up.
