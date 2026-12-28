# AI & DevTools Weekly — Digest & Directory (Lane #4)

Zero-dependency Python 3 generator that pulls high-signal **Show HN** launches (Hacker News Algolia API) and breakout open-source **GitHub** repositories (`gh api` with `urllib` fallback) and builds:

1. `output/newsletter_latest.md` — Ready-to-publish Markdown issue for Substack, Beehiiv, or Buttondown.
2. `output/index.html` — Searchable, filterable static web directory with a built-in sponsor CTA slot.
3. `output/latest_data.json` — Raw structured data for downstream automations.

## Quick Start

```bash
cd /Users/granthetrick/.gemini/antigravity/scratch/niche-digest
python3 build_digest.py
open output/index.html
```

## Deploy & Monetize

- **Directory (`output/index.html`):** Deploy the `output/` folder to Cloudflare Pages, Vercel, or GitHub Pages (free tier).
- **Newsletter (`output/newsletter_latest.md`):** Update `subscribe_url` and `sponsor_cta` in `config.json`, do a 2-minute editorial pass, and publish weekly on Substack or Beehiiv.
- **Monetization:** Featured directory listings, newsletter sponsorships, and affiliate links to dev tools you genuinely recommend.

## Weekly AFK Schedule

Schedule every Monday at 8:00 AM with a prompt like:
> Run `python3 /Users/granthetrick/.gemini/antigravity/scratch/niche-digest/build_digest.py`, read `output/newsletter_latest.md`, and share a concise summary with the ready-to-publish links.
