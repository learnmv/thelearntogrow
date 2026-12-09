# thelearntogrow.com

A small personal developer blog built with [Eleventy](https://www.11ty.dev/). Plain Markdown posts, no JavaScript on the pages, light and dark themes, and an Atom feed at `/feed.xml`.

## Run it on your computer

```bash
npm install
npm start          # http://localhost:8080, reloads as you edit
```

## Write a post

Add a Markdown file to `src/posts/` with a title and date at the top. See `src/posts/hello-world.md`.

## Where things live

| What | File |
|------|------|
| Site name, your name, links | `src/_data/site.json` |
| Projects list | `src/_data/projects.json` |
| About, Resume pages | `src/about.md`, `src/resume.md` |
| Resume PDF | `src/files/resume.pdf` |
| Styles | `src/css/style.css` |

## Deploy

Netlify: connect the repo; `netlify.toml` sets the build (`npm run build`, publish `_site`).
Vercel: import the repo; it detects Eleventy. Output directory is `_site`.
