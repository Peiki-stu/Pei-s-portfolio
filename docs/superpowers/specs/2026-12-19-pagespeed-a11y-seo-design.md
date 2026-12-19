# Pei-s-portfolio 全站效能（LCP）、無障礙（A11y）與 SEO 升級規格書

**日期**：2026-12-19  
**專案路徑**：`/Users/peggy/開發工具檔案/Pei-s-portfolio`  
**線上網域**：`https://pei-portfolio.netlify.app/`

---

## 1. 核心診斷與目標
- **P0 效能目標**：解決行動版首屏 `LCP 28.2s` 與 `7.3 MB` 流量塞車問題，將首屏渲染降至 `2.5s` 內。
  - 根因 1：全站 `<img>` 缺少 `width` 與 `height`，未下載前卡片高度為 `0px`，導致手機初始 viewport 誤判下方所有 `loading="lazy"` 圖片皆在可視範圍內，瞬間搶載 `teeth.png` (3.33 MB) 等全部大圖。
  - 根因 2：Google Fonts 同步載入 `Noto Sans TC` + `Noto Serif TC` 多字重 CSS，阻斷首屏文字算繪。
- **P1 無障礙目標**：將 Lighthouse Accessibility 從 91 分提升至 100 分（補齊 `<main>`、統一 `h1 -> h2 -> h3` 階層、消除淺色模式文字對比度低於 4.5:1 之樣式）。
- **P2 SEO 與安全標頭目標**：各頁獨立 `canonical`、保留 PNG 格式壓縮版絕對網址 `og:image`、建立 `sitemap.xml`、更新 `robots.txt` 與路徑隔離之 `_headers`。

---

## 2. 嚴格執行規範（5 大細節紅線）
1. **確認實際檔名**：統一修改實際的 6 個 `.html` 檔案（`index.html`、`web-design.html`、`animal-teeth.html`、`graphic-design.html`、`stranger.html`、`video.html`），以及檢查 `projects/` 子頁面無殘留失效路徑。
2. **快取路徑隔離**：`_headers` 的 `Cache-Control: public, max-age=604800` **僅套用**於 `/assets/*`、`/capstone-project/*` 等靜態資源路徑（不設 `immutable`），**嚴禁**套用於 `/*` 或 `.html`。
3. **社群分享圖格式**：`og:image` 與 `twitter:image` 保留壓縮最佳化後的 PNG（`assets/og-cover.png`，1200×630，不使用 WebP 以確保 LINE 100% 抓取預覽成功），並統一使用 `https://pei-portfolio.netlify.app/assets/og-cover.png` 完整絕對網址。
4. **CSS 字重與全站語意**：
   - Google Fonts 精簡為 `400;700`（`Noto Sans TC:wght@400;700`、`Noto Serif TC:wght@400;700`、`Space Mono:ital,wght@0,400;0,700;1,400`），改用 `media="print" onload="this.media='all'"` 非同步載入 + `<noscript>` 備援。
   - 同步清查全站 6 個 `.html` 內所有 CSS `font-weight: 300 / 500 / 600`，統一收斂對應為 `400` 或 `700`，避免瀏覽器合成假粗體或字重回退閃爍。
   - 全站 6 個 `.html` 皆確保 `<header>` 與 `<footer>` 之間由唯一 `<main>` 包裹，且標題嚴格遵守 `h1 -> h2 -> h3` 不跳級。
5. **圖片比例與目錄清理**：
   - `Capstone Project/` 更名為 `capstone-project/`，其下 `web_assets/` 更名為 `web-assets/`，`book_pages/` 更名為 `book-pages/`，`專題製作紀錄1~5` 轉為 `record-01.webp` ～ `record-05.webp`。全站搜尋確認 `0` 殘留舊路徑。
   - 重型圖片轉存高畫質 WebP（寬度上限 1200px～1400px，品質 82），包含 `teeth.webp`、`web-mockup.webp`、`guava-cover.webp`、`warm-world-cover.webp`、`ning-jing-cover.webp`、`course-activity.webp`、`course-listing.webp`、`tool-mockup.webp`、`poster-0501~0618.webp`、`photo-01.webp`、`pkg-02.webp`、`poster-surreal-collage.webp`、`intro.webp` 等。
   - 全站 `<img>` 補齊真實像素 `width` 與 `height` 及 `decoding="async"`，並核對所有對應 CSS 確保具備 `height: auto`（或明確固定容器比例搭配 `object-fit: cover`），杜絕 RWD 拉伸變形。
   - 首頁作品區位於 Hero 下方維持 `loading="lazy"`；**各內頁首屏第一張主視覺圖片維持不加 `loading="lazy"`**（例如 `stranger.html` 首張 `web-mockup.webp`、`graphic-design.html` 首區字卡／簡報首張、`animal-teeth.html` 預載書頁、`web-design.html` 首張代表圖、`video.html` 首張封面），其餘下方圖片一律加上 `loading="lazy"`。

---

## 3. WCAG AA 對比度規範（淺色模式 `#fdfbf4` 背景）
- `--text`: `#2b2725`（對比度 `14.29:1`）
- `--text-muted`: `#5f5752`（對比度 `6.79:1`，原 `#6b635e` 為 `5.68:1`，並全面移除 `.skill-label`、`.footer-copyright` 等處降低對比的 `opacity: 0.78 / 0.8`）
- `--accent`: 淺色模式由 `#967155`（`4.23:1`，未達 4.5）微調加深為同色相暖焦糖棕 `#825f45`（對比度 `5.52:1` ✅）；深色模式 `[data-theme="dark"]` 維持 `#d99b64`（對比度 `7.98:1` ✅）。
