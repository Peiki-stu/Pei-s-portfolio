# Pei-s-portfolio PageSpeed, Accessibility & SEO Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Drop mobile LCP from 28.2s to under 2.5s, achieve 100 Accessibility score, and complete canonical/sitemap/isolated-header SEO configuration across all 6 pages of `Pei-s-portfolio`.

**Architecture:** Standardize `Capstone Project` into hyphenated lowercase `capstone-project/`, batch-compress heavy raster assets into appropriately sized WebP files (keeping `og-cover.png` as optimized PNG for LINE/social scrapers), inject exact intrinsic `width`/`height` on all `<img>` elements with RWD aspect-ratio safety, switch Google Fonts to non-blocking `400;700` loading with aligned CSS `font-weight` rules, and fix semantic landmarks, heading levels, and WCAG AA contrast tokens.

**Tech Stack:** Static HTML5, CSS3 Custom Properties, Vanilla JS, Python 3 + Pillow (`PIL`) for deterministic image compression and HTML/CSS verification, Netlify `_headers`.

## Global Constraints
- Modify actual `.html` files (`index.html`, `web-design.html`, `animal-teeth.html`, `graphic-design.html`, `stranger.html`, `video.html`).
- `_headers` `Cache-Control: public, max-age=604800` ONLY on `/assets/*` and `/capstone-project/*` (never `immutable`, never on `/*` or `.html`).
- `og:image` and `twitter:image` MUST remain PNG (`https://pei-portfolio.netlify.app/assets/og-cover.png`), compressed lossless/quantized PNG, never WebP.
- Google Fonts restricted to weights `400;700`; all CSS `font-weight: 300|500|600` normalized to `400` or `700`.
- Every page wraps main content between `<header>` and `<footer>` in `<main>`, enforces `h1 -> h2 -> h3` without level skips, keeps above-the-fold first content image eager (no `loading="lazy"`), and sets `width`, `height`, and `height: auto` / `object-fit: cover` safety on all `<img>`.

---

### Task 1: Directory Standardization & Image Asset Compression

**Files:**
- Rename: `Capstone Project/` -> `capstone-project/` (including `web-assets/` and `book-pages/`)
- Create/Optimize: WebP replacements for heavy images across `capstone-project/` and `assets/`, plus quantized PNG for `assets/og-cover.png`.

- [ ] **Step 1: Rename `Capstone Project` directories cleanly via `git mv`**
- [ ] **Step 2: Compress heavy PNG/JPG/WebP assets to WebP (max 1200–1400px, quality 82) and optimize `assets/og-cover.png` as PNG**
- [ ] **Step 3: Record exact intrinsic `width` and `height` map for every image referenced across all 6 HTML files**

---

### Task 2: Upgrade All 6 HTML Pages (Fonts, Image Dimensions, RWD, Landmarks, Headings, Contrast, Canonical & OG)

**Files:**
- Modify: `index.html`, `web-design.html`, `animal-teeth.html`, `graphic-design.html`, `stranger.html`, `video.html`

- [ ] **Step 1: Update `<head>` across all 6 pages** (Canonical URL, `https://pei-portfolio.netlify.app/assets/og-cover.png`, non-blocking `400;700` Google Fonts + `<noscript>` fallback)
- [ ] **Step 2: Normalize CSS tokens & font weights across all 6 pages** (`--accent: #825f45`, `--text-muted: #5f5752`, remove sub-4.5 contrast `opacity`, normalize `font-weight: 300/500/600` to `400/700`, ensure `height: auto` or `object-fit: cover` on responsive images)
- [ ] **Step 3: Fix `<main>` wrapper, `h1 -> h2 -> h3` hierarchy, updated `capstone-project/` & `.webp` paths, intrinsic `width`/`height`, and eager first-screen vs lazy below-the-fold `<img>` attributes**

---

### Task 3: Configure Isolated `_headers`, `sitemap.xml`, and `robots.txt`

**Files:**
- Modify: `_headers`, `robots.txt`
- Create: `sitemap.xml`

- [ ] **Step 1: Add `Cross-Origin-Opener-Policy: same-origin` to `/*` and add isolated `Cache-Control: public, max-age=604800` rules to `/assets/*` and `/capstone-project/*` in `_headers`**
- [ ] **Step 2: Generate `sitemap.xml` for all 6 canonical URLs and append `Sitemap:` directive to `robots.txt`**

---

### Task 4: Automated Full-Site Verification & Project Tracker Sync

**Files:**
- Verify: All files in `/Users/peggy/開發工具檔案/Pei-s-portfolio`
- Modify: `/Users/peggy/Desktop/agy-project-tracker.html`

- [ ] **Step 1: Run automated Python audit script** checking zero broken image paths, zero `Capstone Project` / `Capstone%20Project` / `web_assets` / `book_pages` references, 100% `width`/`height` presence on static `<img>`, RWD CSS aspect-ratio safety, zero `font-weight: 300|500|600`, valid `<main>` and `h1->h2->h3` order, WCAG AA >= 4.5:1 contrast, PNG `og:image` absolute URL, and `_headers` cache isolation.
- [ ] **Step 2: Sync progress to `/Users/peggy/Desktop/agy-project-tracker.html`**
