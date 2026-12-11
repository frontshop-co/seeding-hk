# AGENTS.md — Repository Guide for AI Coding Agents

## Project Overview

This repository contains the static website for **SEEDING CONSULTANTS LIMITED (種子諮詢有限公司)** (`https://seeding.hk`), migrated from WordPress/Elementor into a pure static site deployed on **Cloudflare Workers Static Assets**.

- **Hosting:** Cloudflare Workers Static Assets (static-only, no Worker JS `main` entrypoint required)
- **Config:** `wrangler.jsonc` serves files from `./public`
- **Languages:** English (`/`) and Traditional Chinese (`/tc/`)
- **Build step:** None — files in `public/` are deployed directly

## Directory Layout

```text
.
├── wrangler.jsonc        # Cloudflare Workers Static Assets config
├── package.json          # Wrangler scripts (dev, deploy, deploy:dry-run)
├── AGENTS.md             # This file (instructions for AI coding agents)
├── CLAUDE.md             # Pointer to AGENTS.md for Claude-family tools
├── README.md             # Human deployment & maintenance guide
└── public/               # Deployed static web root
    ├── index.html        # English homepage (/)
    ├── index.md          # Markdown mirror of English homepage
    ├── tc/
    │   ├── index.html    # Traditional Chinese homepage (/tc/)
    │   └── index.md      # Markdown mirror of Traditional Chinese homepage
    ├── en/
    │   └── index.html    # Client-side fallback redirect to /
    ├── 404.html          # Branded bilingual 404 page
    ├── _headers          # Cloudflare Workers response headers (caching, security, MIME/CORS for AI files)
    ├── _redirects        # Cloudflare Workers 301 edge redirects (/en -> /)
    ├── robots.txt        # Crawler policy pointing to sitemap.xml and llms.txt
    ├── sitemap.xml       # XML sitemap with hreflang alternates
    ├── llms.txt          # llmstxt.org AI directory
    ├── llms-full.txt     # Full bilingual Markdown content for LLM ingestion
    ├── favicon.ico
    └── assets/           # All CSS, JS, fonts, and images (migrated from wp-content & wp-includes)
        ├── js/           # jQuery, jQuery UI core, wp-emoji
        ├── plugins/      # Elementor CSS/JS/bundles & Font Awesome CSS/webfonts
        ├── themes/       # Astra CSS/JS
        └── uploads/      # Logos and hero background image
```

## Editing Rules & Conventions

1. **No WordPress paths:** Never reintroduce `wp-content/` or `wp-includes/`. All local static assets must live under `public/assets/` and be referenced via root-relative `/assets/...` paths.
2. **Keep visual parity:** Both `public/index.html` and `public/tc/index.html` rely on Astra + Elementor CSS/JS in `public/assets/`. Do not strip inline Elementor `<style>` blocks or `elementorFrontendConfig`.
3. **Keep bilingual & AI files in sync:** Whenever company details, services, address, phone, WhatsApp, email, or copy change in `public/index.html` or `public/tc/index.html`, update ALL corresponding machine-readable files:
   - `public/llms.txt`
   - `public/llms-full.txt`
   - `public/index.md` and/or `public/tc/index.md`
   - JSON-LD `<script type="application/ld+json">` inside `public/index.html` and `public/tc/index.html`
   - `public/sitemap.xml` (if routes are added or removed)
4. **Cloudflare Email Obfuscation:** Keep contact email plain (`mailto:cs@seeding.hk?subject=` and `cs@seeding.hk`). Never commit `/cdn-cgi/l/email-protection` links or `/cdn-cgi/scripts/...` tags.
5. **Security headers & external embeds:** `public/_headers` sets `X-Frame-Options: SAMEORIGIN` and standard headers. Both pages load Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`) and embed a Google Maps iframe (`maps.google.com`) — verify these keep working if adding any CSP header.

## Commands

```bash
# Install Wrangler locally
npm install

# Run local Cloudflare Workers dev server
npm run dev

# Validate deployment bundle without publishing
npm run deploy:dry-run

# Deploy to Cloudflare Workers
npm run deploy
```

## Verification Checklist Before Deploying

- Every `/assets/...` reference in `public/index.html` and `public/tc/index.html` resolves to a file in `public/assets/`.
- Zero references to `wp-content`, `wp-includes`, `wp-admin`, `wp-json`, or `/cdn-cgi/`.
- `/` and `/tc/` load with zero console errors and zero 404s; `/en` redirects to `/`; `/llms.txt`, `/llms-full.txt`, `/index.md`, `/tc/index.md`, `/sitemap.xml`, and `/robots.txt` return `200 OK`.
