# GildedLode

**Mine the gold. Magnetize the market.**
AI-first growth engine for B2B — *motor de crescimento AI-first para B2B*.

Live site → https://mnattanglobal-hash.github.io/gilded-lode/

This repo holds the GildedLode landing page: a single, build-free `index.html` (no dependencies, EN/PT toggle, gold-on-dark "luxe-mineral" system). Deployed via GitHub Pages.

## Structure
- `index.html` — the full landing page (HTML + CSS + JS inline).
- `assets/` — logo files (see below). The page renders a CSS emblem fallback if these are missing.
- `sitemap.xml`, `robots.txt`, `.nojekyll` — SEO + Pages config.

## Logo assets (drop-in)
Generate the symbol with the prompt in the project's logo brief and place these PNGs in `assets/`:
- `gildedlode-emblem-dark.png` — symbol on graphite background
- `gildedlode-emblem-transparent.png` — symbol, transparent (used in header + hero)
- `gildedlode-emblem-gold-mono.png` — solid gold silhouette
- `gildedlode-favicon.png` — favicon (referenced in `<head>`)
- `gildedlode-og.png` — 1200×630 social share image (optional; referenced for OG/Twitter)

No code change needed — the page picks them up automatically. Until then, a CSS gem-with-gold-seam stands in.

## Edit copy
All text lives in the `DICT` object (EN + PT) inside the `<script>` in `index.html`. Edit there; both languages stay in sync via `data-i18n` keys.

---

## Activation checklist (internal)
- [ ] Confirm domain `gildedlode.com` at the registrar (exact `.com` was free at research time — verify live).
- [ ] Reserve handles: `@gildedlode` on X, Instagram, LinkedIn, GitHub.
- [ ] Set `hello@gildedlode.com` (the landing CTA points there).
- [ ] **Trademark:** this brand passed indicative pre-screening only. Run a formal search (Nice classes **35** marketing + **42** software) with an attorney before any spend.
- [ ] Optional: point `gildedlode.com` at Pages (add a `CNAME` file + DNS) once the domain is confirmed.
