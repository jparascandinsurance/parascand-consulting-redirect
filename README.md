# parascandconsulting.business — redirect-only deploy

The Parascand Consulting marketing site is now hosted on **GoHighLevel (LeadConnector)**. This Railway deploy is a thin redirect that sends every request to the GHL-hosted site.

**Live site (canonical):**
<https://sites.leadconnectorhq.com/preview/7gS9Srw9Spe0jowgcicP?notrack=true>

**Apex domain:** parascandconsulting.business
**Stack:** Caddy (containerized) — catch-all 301 redirect.

---

## How the redirect works

Two redundant layers, in order of preference:

1. **Server-side 301 (Caddyfile).** Every request to any path on `parascandconsulting.business` returns `301 Moved Permanently` to the LeadConnector URL. This is the primary path.
2. **HTML meta-refresh + JS fallback.** Every `.html` file in this folder is also a 12-line redirect stub. If the deploy ever serves static files directly (e.g. GitHub Pages, S3, an SPA edge cache), the page still bounces the visitor to the GHL site.

`robots.txt` disallows indexing of the redirect stubs so search engines follow to the GHL site instead of crowding the index.

---

## How to change the destination URL

Update the same URL in three places:

```bash
# 1. Caddyfile — line with `redir https://sites.leadconnectorhq.com/...`
# 2. sitemap.xml — the single <loc> entry
# 3. Every *.html file — the meta refresh, canonical link, and JS replace() call
```

Quick way to rewrite the URL across every HTML stub:

```bash
NEW_URL="https://your-new-site-url"
OLD_URL="https://sites.leadconnectorhq.com/preview/7gS9Srw9Spe0jowgcicP?notrack=true"

# macOS sed
find . -name "*.html" -exec sed -i '' "s|$OLD_URL|$NEW_URL|g" {} +
# Linux sed
find . -name "*.html" -exec sed -i    "s|$OLD_URL|$NEW_URL|g" {} +

# Then update Caddyfile and sitemap.xml by hand.
```

---

## Deploy to Railway

1. Push this folder to a GitHub repo.
2. Railway → New Project → Deploy from GitHub repo → pick this repo.
3. Railway auto-detects the `Dockerfile` and builds with Caddy.
4. In Railway → Settings → Domains, add `parascandconsulting.business`. Railway will issue a TLS cert via Let's Encrypt.
5. Point the apex DNS at Railway:
   - `A` records for `@` to the IPs Railway gives you, OR
   - `CNAME` for `www` to the Railway domain + apex `ALIAS/ANAME` if your registrar supports it.

That's it. Hit `parascandconsulting.business` and you should land on the GHL site within ~150 ms.

---

## Local preview

```bash
# Native Caddy
PORT=8080 caddy run --config Caddyfile --adapter caddyfile
# Open http://localhost:8080 — should redirect to the GHL URL.

# Or via Docker
docker build -t parascand-redirect .
docker run --rm -p 8080:8080 -e PORT=8080 parascand-redirect
```

---

## Why we kept the dead-weight files

The repo still contains `styles.css`, `images/`, and the original twelve HTML page names. Reasons we did not delete them:

- The HTML files are now redirect stubs (same name, same path) — useful so any old inbound link to `/voice-ai`, `/restaurants`, etc. resolves to a working redirect instead of a 404 if Caddy is bypassed.
- `styles.css` and `images/parascand-consulting-logo.jpg` are no longer referenced by anything live; safe to leave or remove. The redirect stubs do not load them.
- `sitemap.xml` was rewritten to point only at the GHL canonical URL.

If you want a truly clean repo, you can remove everything except `Caddyfile`, `Dockerfile`, `railway.toml`, `index.html`, `robots.txt`, `sitemap.xml`, and this `README.md`.

---

## What's no longer relevant

The previous multi-page site, the Web3Forms wiring, the demo phone number embedded in old pages, and any references to vertical pricing tiers from the old `pricing.html` are all superseded by whatever the GHL-hosted site shows. Make all marketing-copy and pricing edits inside GoHighLevel from here on.

The supporting documents at the project root (`brand-book.docx`, `business-plan.docx`, `outreach-package.docx`, `positioning-and-pricing.xlsx`) are still useful as the strategic source-of-truth and have not been changed by this redirect work.
