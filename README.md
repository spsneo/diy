# diy.spsneo.com

Static site for my home automation & DIY hardware notes, hosted on **Cloudflare Workers** (static files, Worker name `diy-spsneo`).

## Structure

```text
.
├── index.html                    # Homepage listing all projects
├── 404.html                      # Not found page
├── icon.svg                      # Favicon
├── robots.txt
├── sitemap.xml
├── echo-show-5-echolocal/
│   ├── index.html
│   └── cover.png
├── home-as-a-picture/           # post, pictures and the live demo
└── tpa10-home-assistant/
    ├── index.html
    └── cover.png
```

## Adding a new post

1. Create a new folder (for example `my-next-project/`) with an `index.html` (and optional `cover.png`).
2. Add a new `<article class="post">` entry to `index.html` and add its URL to `sitemap.xml`.
3. Commit and push to `main`.
4. Run `npx wrangler deploy` in this folder. A push alone does not update `https://diy.spsneo.com`.
