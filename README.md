# SEEDING CONSULTANTS LIMITED (`seeding.hk`)

Static bilingual website (English & Traditional Chinese) for **SEEDING CONSULTANTS LIMITED (種子諮詢有限公司)**, ready to deploy to **Cloudflare Workers Static Assets**.

## Quick Start

### Prerequisites
- [Node.js](https://nodejs.org/) 18+
- A [Cloudflare](https://dash.cloudflare.com/) account (`npx wrangler login`)

### Local Development
```bash
npm install
npm run dev
```

### Deploy to Cloudflare Workers
```bash
npm run deploy
```

### Bind Custom Domain (`seeding.hk`)
Uncomment the `routes` block in `wrangler.jsonc` (or attach the custom domain in the Cloudflare Dashboard under **Workers & Pages → seeding-hk → Settings → Domains & Routes**):

```jsonc
"routes": [
  { "pattern": "seeding.hk", "custom_domain": true },
  { "pattern": "www.seeding.hk", "custom_domain": true }
]
```

## Project Structure

- `wrangler.jsonc` — Cloudflare Workers Static Assets configuration (`./public`, auto trailing slash, custom 404 page)
- `public/` — Static site root deployed to Cloudflare
  - `index.html`, `tc/index.html` — English and Traditional Chinese pages (with Schema.org JSON-LD & `hreflang`)
  - `assets/` — All CSS, JS, fonts, and images (migrated from WordPress `wp-content` & `wp-includes`)
  - `_headers` & `_redirects` — Cloudflare Workers edge headers and `/en` → `/` 301 redirects
  - `404.html` — Branded bilingual 404 page
  - `llms.txt`, `llms-full.txt`, `index.md`, `tc/index.md` — AI/LLM-readable documentation (`llmstxt.org` standard)
  - `sitemap.xml`, `robots.txt` — Search & AI crawler metadata
- `AGENTS.md` / `CLAUDE.md` — Instructions for AI coding agents working on this repo
