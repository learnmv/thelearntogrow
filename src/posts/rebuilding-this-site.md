---
title: How I got this site back online
date: 2026-12-09
description: My old site ran on a server at home. When that went down, I rebuilt it as a static blog and put it on Cloudflare in an afternoon.
---

For a while, thelearntogrow.com ran on a server in my home. A Cloudflare Tunnel connected the domain to it, so I never had to open ports on my router. It worked well until the server went down, and the site went down with it.

Instead of bringing the old setup back, I decided to start fresh with a simple personal blog: a place for posts, my projects and my resume.

## The site itself

The site is built with [Eleventy](https://www.11ty.dev/), a static site generator. Every post is a Markdown file, and the build turns them into plain HTML pages. There's no database and no server code, so there's nothing to keep running at home anymore.

The code lives in a GitHub repo. Running `npm run build` writes the finished site into a folder called `_site`.

## Hosting it on Cloudflare

My domain's DNS was already on Cloudflare, so hosting there was the simplest choice. Here's what I did.

1. **Connected the repo.** In the Cloudflare dashboard I went to Workers & Pages, chose Create, and connected my GitHub repo.
2. **Set the build.** The build command is `npm run build`. Because the site is only static files, I changed the deploy command to upload the `_site` folder:

   ```
   npx wrangler deploy --assets=./_site --name=thelearntogrow --compatibility-date=2026-12-01
   ```

3. **Deployed.** Cloudflare built the site and published it in a minute or two.

## Pointing the domain at it

When I tried to add thelearntogrow.com as a custom domain, Cloudflare said the name already had DNS records. Those were the old records pointing at the tunnel to my home server.

So I opened the domain's DNS records, deleted the old records for the root domain and for www, and then added both as custom domains on the new site. Cloudflare created the new records and the HTTPS certificate on its own.

## What I like about it

- **Nothing to maintain.** No server at home, no tunnel to keep alive.
- **Publishing is a push.** Every time I push to the main branch, Cloudflare rebuilds the site.
- **It costs nothing.** A small static site fits easily in Cloudflare's free plan.

Next up is filling in my projects and resume, and writing more posts here.
