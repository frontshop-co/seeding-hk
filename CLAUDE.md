# CLAUDE.md

See [AGENTS.md](./AGENTS.md) for full repository architecture, editing conventions, AI-file synchronization rules, and verification steps.

## Quick Reference

- **Static web root:** `./public` (configured in `wrangler.jsonc` for Cloudflare Workers Static Assets)
- **Assets folder:** `./public/assets/` (never use `wp-content/` or `wp-includes/`)
- **AI-readable web files:** `public/llms.txt`, `public/llms-full.txt`, `public/index.md`, `public/tc/index.md`, `public/sitemap.xml`, `public/robots.txt`, plus Schema.org JSON-LD in `public/index.html` and `public/tc/index.html`
- **Local preview:** `npm run dev`
- **Deploy:** `npm run deploy`
