# diy.spsneo.com

Static site for my home automation & DIY hardware notes, hosted on **Cloudflare Pages**.

## Structure

```text
.
├── index.html                    # Homepage listing all projects
├── 404.html                      # Not found page
├── icon.svg                      # Favicon
├── robots.txt
├── sitemap.xml
└── tuya-tpa10-home-assistant/    # (currently /tpa10-home-assistant/)
    ├── index.html
    └── cover.png
```

## Adding a new post

1. Create a new folder (for example `my-next-project/`) with an `index.html` (and optional `cover.png`).
2. Add a new `<article class="post">` entry to `index.html` and add its URL to `sitemap.xml`.
3. Commit and push to `main` — Cloudflare Pages deploys automatically to `https://diy.spsneo.com`.
