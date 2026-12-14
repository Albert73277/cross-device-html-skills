---
name: building-cross-device-html
description: "Use when creating, refactoring, or auditing standalone single-file offline HTML pages, illustrated handbooks, travel itineraries, or interactive SVG/map/photo-lightbox/table reports targeting desktop, iPadOS Safari, iPadOS Quick Look, iOS/iPhone, Android Chrome (360px-412px), and A4 print; or when fixing sticky header #top jump failures, backdrop-filter clipped dropdowns, SVG drop-shadow stalls, zero-JS Quick Look controls, images that do not zoom when tapped on iPad, 100dvh/safe-area lightbox clipping, or mobile horizontal overflow. (单文件HTML/离线手册/游记攻略/路书/SVG地图图解/灯箱照片放大/图片点击放大无效/文件App预览/隔空投送/iPad/手机安卓适配)"
metadata:
  display_name: "跨设备单文件 HTML 构建"
  author: "Albert73277"
  version: "1.1.0"
  license: "MIT"
---

# Building Cross-Device Standalone HTML

## Overview

Single-file offline HTML handbooks fail in predictable ways across four targets at once: **iPadOS Safari** (WebKit sticky/backdrop-filter quirks), **iPadOS Quick Look** (JavaScript disabled), **Android Chrome 360px–412px** (tiny viewports, dynamic toolbars, sticky `:hover`), and **A4 Print** (clipped scroll containers and leaked UI chrome).

**Core principle:** Build one deterministic offline HTML document that degrades gracefully without JS, isolates scrolling locally to wide diagrams/tables, respects safe areas and dynamic viewports, and preserves clean A4 pagination.

**REQUIRED SUB-SKILL:** When generating or patching HTML deliverables over 300 lines or containing Base64 images, also follow `resilient-chunked-delivery` (never write monolithic inline blobs; patch or assemble via deterministic Python scripts).

## When to Use

- Building or refactoring a standalone `.html` guide, handbook, itinerary, or visual report for mobile, tablet, offline sharing, and printing.
- Fixing `#top` scroll failure on sticky headers, off-screen TOC sheets inside `backdrop-filter` bars, dead SVG buttons in Quick Look, unreadable shrunk SVGs on 360px phones, or clipped lightboxes.
- **Not for:** Server-rendered multi-page web apps, React/Next.js SPAs, or quick throwaway prototypes with no mobile/offline/print target.

## Cross-Device Failure & Fix Matrix

| Target / Symptom | Root Cause | Required Fix |
|---|---|---|
| `#top` link does nothing when scrolled down | `id="top"` placed on `position: sticky` `.topbar` (already at viewport `y=0`) | Put non-sticky `<div id="top" class="top-anchor"></div>` at start of `<body>` + JS `scrollToTopSmooth` |
| Sticky `.topbar` stops sticking / Quick Look zooms out whole page | `body { overflow-x: hidden }` breaks sticky; without `html { overflow-x: clip }`, any wide child triggers iOS Quick Look WKWebView viewport shrink-to-fit (page squeezed to left ~68% with blank right strip) | Use `html, body { overflow-x: clip; }`, `html { -webkit-text-size-adjust: 100%; }`, and `.page { overflow-x: clip; }` (`@media screen`, preserving `overflow-y: visible`) |
| Mobile TOC dropdown clips off left edge | `backdrop-filter` on `.topbar` creates a containing block; `.toc-drawer` is `position: relative` | Put `position: relative` on `.topbar-inner`; on `<=680px` set `.toc-drawer { position: static }` + `.toc-sheet { left: 10px; right: 10px; width: auto }` |
| TOC / Lightbox dead in iPadOS Quick Look | JS is stripped/disabled in Quick Look WebView | Use native `<details>`/`<summary>` for TOC; use hidden `<input type="radio" class="comp-radio">` + `<label>` + pure-CSS `:checked ~` for SVG toggles |
| Tapping a photo does nothing on iPad (works on desktop) | Zoom is JS-only; Files Quick Look renders with JS disabled, so taps never reach the lightbox handler | Wrap every zoomable `<img>` in `<a class="photo-zoom" href="#zfig-N">` + zero-size `#zback-N` anchor + `.zoom-exit` sibling; promote the SAME img with `.photo-zoom:target > img { position: fixed; ... }`; JS handler calls `e.preventDefault()` so the lightbox still wins when JS exists |
| WebKit stalls or clips SVG `<g>` glow | CSS `filter: drop-shadow(...)` / `transition: filter` on SVG `<g>` | Force `filter: none !important`; animate `opacity` only (`transition: opacity 0.2s ease`) |
| SVG diagram unreadable, blows out Grid column, or compact SVG gets blown up 2× on 360px phone | `width: 100%` crushes `760px+` `viewBox`; CSS Grid `1fr` / Flex items default to `min-width: auto`, so `.diagram-scroll` expands the parent Grid cell past `100vw`; blanket `min-width: 540px` also doubles narrow dual-column SVGs (`viewBox` ≤ `420`) | Wrap SVG in `.diagram-scroll` (`width: 100%; max-width: 100%; min-width: 0; overflow-x: auto`); set `min-width: 0` on **all** Grid/Flex children containing scroll wrappers (`.cols > *, .map-dual > *`) or use `minmax(0, 1fr)`; scope `min-width: 540px–560px` away from narrow SVGs (`.diagram-scroll.is-compact svg, .map-dual .diagram-scroll svg { min-width: 0 }`) + hide their `.scroll-hint` |
| Lightbox / `.to-top` clipped by bars or notch | `100vh` ignores dynamic toolbars; missing `viewport-fit=cover` & safe-area | Add `viewport-fit=cover`, `height: 100vh; height: 100dvh; overscroll-behavior: contain;`, `env(safe-area-inset-*)` |
| Closing Lightbox jumps scroll position | `el.focus()` scrolls page to refocused trigger | Always call `el.focus({ preventScroll: true })` |
| Buttons stay highlighted after touch tap | Unscoped `:hover` sticks on touch devices | Wrap hover rules in `@media (hover: hover) and (pointer: fine)`; add `-webkit-appearance: none; touch-action: manipulation; -webkit-tap-highlight-color: transparent` |
| Interactive SVG nodes dead / detail panel blank in Quick Look or iPad touch | Detail pane populated only by JS; `<g>` misses iOS touch tap or `e.target.closest` throws on SVG `#text` node | Wrap `<svg>` in `.svg-stage` (`position: relative`) with percentage `<label class="svg-hit" for="nd-<id>">` overlays (`z-index` higher on inner badges than outer containers); put hidden `.nd-radio` inputs before `.canvas-card` & `.detail-card-pane`; pre-render `.nojs-cards` toggled via `:checked ~` and gate JS vs. no-JS with `html.js-ready` |
| Portrait photos cropped inside `aspect-ratio` containers | `height: 100%` inside `aspect-ratio` (without explicit `height`) resolves to `auto` in Flex/Grid and clips vertical images; in iPad WebKit `<button>` or flex scroll containers, `aspect-ratio` on `<img>` can collapse to `0px` | Use intrinsic ratio boxes (`position: relative; width: 100%; height: 0; padding: 56.25% 0 0 0; overflow: hidden;`) with inner `img` / `.photo-zoom` set to `position: absolute; inset: 0; width: 100%; height: 100%;` and `.is-portrait img { object-fit: contain; object-position: center top; }`. Never omit `.still-strip` or secondary galleries from `.nojs-cards` |
| Split panel clips on `1024×768` or wrong layout on iPad portrait; `.to-top` override ignored | Width-only breakpoints ignore tablet orientation; wrapped 2-row topbars exceed `100dvh - 84px`; `@media` hide rules placed before base rules lose cascade; missing `min-height: 0` breaks Safari flex scroll | Drive side-by-side vs. stacked via `@media (min-width: 721px) and (orientation: landscape)` vs. `@media (orientation: portrait), (max-width: 720px)`; subtract wrapped topbar height (`112px` for `721–1159px`); add `min-height: 0` on Grid/Flex panels; place `@media` overrides **after** base rules |
| Print clips tables/SVGs or shows UI | Scroll wrappers clip print; `.scroll-hint` / controls visible | In `@media print`: hide `.topbar,.lightbox,.to-top,.scroll-hint,.ctrl-btn`; reset `.diagram-scroll,.table-wrap { overflow: visible !important }` & `min-width: 0 !important`; `.comp-group { opacity: 1 !important }` |

## Core Implementation Patterns

### 1. Head, Viewport & Offline Assets

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
```

- Embed photos via Python Pillow with `ImageOps.exif_transpose(im)` before `thumbnail((1400, 2000))` and progressive JPEG (`quality=74–82`), or inline SVG.
- Use system font stacks (`"PingFang SC"`, `"Hiragino Sans GB"`, `"Microsoft YaHei"`, serif/sans fallbacks). Zero `http://` or `https://` links anywhere in `<head>` or `<body>`.

### 2. Sticky Topbar, Non-Sticky `#top` & Safe TOC Sheet

```html
<body>
  <div id="top" class="top-anchor" aria-hidden="true"></div>
  <header class="topbar">
    <div class="topbar-inner">
      <a class="tb-brand" href="#top">Title</a>
      <details class="toc-drawer" id="tocDrawer">
        <summary class="tb-toc-btn">目录</summary>
        <nav class="toc-sheet" aria-label="目录">...</nav>
      </details>
    </div>
  </header>
```

```css
html { -webkit-text-size-adjust: 100%; text-size-adjust: 100%; overflow-x: clip; }
body { overflow-x: clip; }
.top-anchor { position: relative; width: 0; height: 0; overflow: hidden; }
section, .chapter { scroll-margin-top: 66px; }

.topbar {
  position: sticky; top: 0; z-index: 120;
  -webkit-backdrop-filter: blur(10px); backdrop-filter: blur(10px);
  padding-left: env(safe-area-inset-left); padding-right: env(safe-area-inset-right);
}
.topbar-inner { position: relative; display: flex; align-items: center; justify-content: space-between; }
.toc-drawer { position: relative; }
.toc-drawer > summary { list-style: none; cursor: pointer; touch-action: manipulation; }
.toc-drawer > summary::-webkit-details-marker { display: none; }
.toc-sheet {
  position: absolute; right: 0; top: calc(100% + 10px);
  width: min(620px, calc(100vw - 24px));
  max-height: 76vh; max-height: 76dvh; overflow-y: auto; overscroll-behavior: contain;
}

@media (max-width: 680px) {
  .toc-drawer { position: static; }
  .toc-sheet { left: 10px; right: 10px; width: auto; top: calc(100% + 6px); max-height: 74vh; max-height: 74dvh; }
}
```

### 3. Zero-JS Interactive SVG + WebKit Sync

Place `<input type="radio" class="comp-radio">` **directly before** `.diagram-scroll` so CSS `~` combinators work with zero JavaScript in iPadOS Quick Look, while JS enhances attribute sync and active styling:

```html
<input class="comp-radio" type="radio" name="diagMode" id="diag-all" checked>
<input class="comp-radio" type="radio" name="diagMode" id="diag-g1">
<div class="diagram-controls">
  <label class="ctrl-btn" for="diag-all" data-target="all">全部</label>
  <label class="ctrl-btn" for="diag-g1" data-target="g1">局部</label>
</div>
<p class="scroll-hint">左右滑动查看完整图解 →</p>
<div class="diagram-scroll">
  <svg class="diagram-svg" viewBox="0 0 800 360">
    <g class="comp-group" data-comp="g1">...</g>
    <g class="comp-group" data-comp="g2">...</g>
  </svg>
</div>
```

```css
.comp-radio { position: absolute; opacity: 0; pointer-events: none; width: 0; height: 0; }
.comp-group { transition: opacity 0.2s ease !important; filter: none !important; }
#diag-all:checked ~ .diagram-controls label[for="diag-all"],
#diag-g1:checked ~ .diagram-controls label[for="diag-g1"] { background: var(--accent); color: #fff; }
#diag-g1:checked ~ .diagram-scroll .comp-group:not([data-comp="g1"]) { opacity: 0.16; }
```

In JS `change` listener, sync both `g.style.opacity = active ? '1' : '0.16'` and `g.setAttribute('opacity', active ? '1' : '0.16')` for Safari SVG attribute reliability.

### 4. Local Horizontal Scroll, Lightbox, Touch & Print

```css
.scroll-hint { display: none; font-size: 11.5px; text-align: right; margin: 0 0 6px; }
/* Every Grid/Flex parent containing .diagram-scroll or .table-wrap MUST let tracks shrink below content width */
.cols > *, .cols-even > *, .map-dual > * { min-width: 0; }
.diagram-scroll, .table-wrap { width: 100%; max-width: 100%; min-width: 0; overflow-x: auto; -webkit-overflow-scrolling: touch; }
.diagram-svg { display: block; width: 100%; height: auto; }
button, .ctrl-btn, .tb-btn, .toc-drawer > summary {
  -webkit-appearance: none; appearance: none;
  touch-action: manipulation; -webkit-tap-highlight-color: transparent;
}
.lightbox {
  position: fixed; inset: 0; width: 100%; height: 100vh; height: 100dvh; z-index: 300;
  display: none; align-items: center; justify-content: center;
  overscroll-behavior: contain;
  padding: max(54px, calc(44px + env(safe-area-inset-top))) max(16px, env(safe-area-inset-right)) max(22px, env(safe-area-inset-bottom)) max(16px, env(safe-area-inset-left));
}
.lightbox.open { display: flex; }
.lightbox img { max-width: 94vw; max-height: 70vh; max-height: 70dvh; width: auto; height: auto; object-fit: contain; }
.to-top {
  position: fixed; z-index: 90; width: 44px; height: 44px; touch-action: manipulation;
  right: max(16px, env(safe-area-inset-right));
  bottom: max(18px, calc(12px + env(safe-area-inset-bottom)));
}
@media (hover: hover) and (pointer: fine) {
  .ctrl-btn:hover, .to-top:hover { border-color: var(--accent); }
}
@media (max-width: 680px) {
  .scroll-hint { display: block; }
  .diagram-scroll .diagram-svg { min-width: 540px; }
  /* Never force 540px+ width on compact/dual-column SVGs (viewBox <= 420) */
  .diagram-scroll.is-compact .diagram-svg, .map-dual .diagram-scroll .diagram-svg { min-width: 0; }
  .diagram-scroll.is-compact ~ .scroll-hint, .map-dual .scroll-hint { display: none; }
  .table-wrap .wide-table { min-width: 580px; }
  .ctrl-btn, .toc-drawer > summary, .toc-sheet a { min-height: 38px; }
}
@media print {
  .topbar, .lightbox, .to-top, .scroll-hint, .zoom-hint, .diagram-controls, .ctrl-btn { display: none !important; }
  .diagram-scroll, .table-wrap { overflow: visible !important; }
  .diagram-scroll .diagram-svg, .table-wrap .wide-table { min-width: 0 !important; }
  .comp-group { opacity: 1 !important; }
}
```

In JS: wire `scrollToTopSmooth` (`window.scrollTo({ top: 0, behavior: 'smooth' })` fallback `window.scrollTo(0, 0)`) to `.tb-brand` and `.to-top`; auto-close `#tocDrawer` on link click or outside click; toggle `document.body.style.overflow = 'hidden'`/`''` for lightbox and restore focus with `el.focus({ preventScroll: true })`; and avoid inline `style="..."` on viewport/overflow properties.

### 5. Zero-JS Tap-to-Zoom Photos (`:target`) + JS Lightbox Enhancement

A lightbox wired only with `img.addEventListener('click', ...)` silently dies in iPadOS Files Quick Look (JavaScript disabled) — the user taps a photo and nothing happens. Wrap the photo in a fragment link so the SAME `<img>` node is promoted to a fixed fullscreen layer by CSS, with no duplicate Base64 payload and no JavaScript:

```html
<span class="zoom-back" id="zback-3" aria-hidden="true"></span>
<a class="photo-zoom" id="zfig-3" href="#zfig-3" aria-label="点击放大查看图片">
  <img class="zoomable" src="data:image/jpeg;base64,..." alt="...">
</a>
<a class="zoom-exit" href="#zback-3" aria-label="关闭图片放大">×</a>
```

```css
.zoom-back { display: block; width: 0; height: 0; overflow: hidden; }
.photo-zoom {
  display: block; width: 100%; height: 100%; line-height: 0;
  cursor: zoom-in; touch-action: manipulation; -webkit-tap-highlight-color: transparent;
}
.photo-zoom:target > img {
  position: fixed !important; inset: 0 !important;
  width: 100vw !important; height: 100vh !important; height: 100dvh !important;
  max-width: none !important; max-height: none !important;
  object-fit: contain !important; object-position: center !important;
  margin: 0 !important;
  padding: max(56px, calc(42px + env(safe-area-inset-top))) max(14px, env(safe-area-inset-right))
           max(24px, env(safe-area-inset-bottom)) max(14px, env(safe-area-inset-left));
  box-sizing: border-box; background: #0F1110;
  border: 0 !important; transform: none !important; filter: none !important;
  z-index: 500; cursor: zoom-out;
}
.photo-zoom:target + .zoom-exit {
  display: flex; align-items: center; justify-content: center;
  position: fixed; top: max(10px, env(safe-area-inset-top)); right: max(12px, env(safe-area-inset-right));
  width: 44px; height: 44px; border-radius: 50%;
  background: rgba(240, 239, 232, .96); color: #1B1B1B; font: 400 26px/1 system-ui, sans-serif;
  text-decoration: none; z-index: 501;
}
@media print {
  .zoom-back, .zoom-exit { display: none !important; }
  .photo-zoom:target > img { position: static !important; width: 100% !important; height: auto !important; padding: 0 !important; background: none !important; }
}
```

- **Reuse the same img node** (never a second `<img>` with the same Base64) so the file size does not double.
- A real `<a>` around the photo also satisfies iOS Safari's synthetic-click heuristic — a bare `<img>` can swallow the tap, while a linked image is reliably tappable on iPad and iPhone.
- **Close via `#zback-N`**, a zero-size anchor placed just above the photo, not `#top`; the page stays where it was instead of jumping to the document top.
- Keep `.photo-zoom { height: 100% }`: inside fixed-aspect frames (`.photo-frame`, `.card-thumb-frame`), image rules already use `height: 100%`; the anchor must pass a definite height through, or cover cropping breaks.
- `position: fixed` escapes an ancestor's `overflow: hidden` — but only while that ancestor has no `transform` / `filter` / `perspective`; keep hover transforms scoped to `@media (hover: hover) and (pointer: fine)`.
- When JavaScript IS available, the existing rich lightbox stays in charge: in the click handler call `e.preventDefault()` first so the anchor never changes the hash. The `:target` path then acts purely as the no-JS fallback.
- When generating or patching large single-file HTML, wrap images in the deterministic build/patch script (regex over `<img ... class="zoomable">` or `<figure class="plate...">`), with an assertion that wrapped count equals image count.
- Inside `aspect-ratio` containers (e.g. `.ql-frame { position: relative; aspect-ratio: 16 / 9; overflow: hidden; }`), anchor `.photo-zoom` with `position: absolute; inset: 0;` rather than `height: 100%` alone so vertical portraits with `object-fit: contain; object-position: center top;` never crop.

### 6. Dual-Mode Interactive Diagrams & Orientation Split (iPad Touch + Zero-JS Quick Look)

When a dashboard pairs an interactive SVG diagram with a detail panel, JS-only `<g>` listeners fail silently in iPadOS Quick Look and can miss touch taps or throw `e.target.closest is not a function` on SVG `#text` nodes in WebKit:

```html
<section id="panel-main" class="split-board">
  <input class="nd-radio" type="radio" name="nd-main" id="nd-a" value="a" checked>
  <input class="nd-radio" type="radio" name="nd-main" id="nd-b" value="b">
  <div class="canvas-card">
    <div class="diagram-scroll">
      <div class="svg-stage">
        <svg viewBox="0 0 880 560">...</svg>
        <label class="svg-hit" for="nd-a" data-node="a" style="left:2.7%;top:3.5%;width:94.5%;height:17.1%;z-index:2;"></label>
        <label class="svg-hit" for="nd-b" data-node="b" style="left:4.8%;top:37.5%;width:28.8%;height:9.6%;z-index:4;"></label>
      </div>
    </div>
  </div>
  <aside class="detail-card-pane">
    <div class="bc-bar js-only">...</div>
    <div id="body-main" class="detail-scroll detail-scroll-js"></div>
    <div class="detail-scroll nojs-cards">
      <article id="card-a" class="nojs-card">...</article>
      <article id="card-b" class="nojs-card">...</article>
    </div>
  </aside>
</section>
```

```css
.svg-stage { position: relative; width: 100%; }
.svg-hit { position: absolute; display: block; cursor: pointer; touch-action: manipulation; }
html.js-ready .nojs-cards { display: none !important; }
html:not(.js-ready) .js-only, html:not(.js-ready) .detail-scroll-js { display: none !important; }
.nojs-card { display: none; }
#nd-a:checked ~ .detail-card-pane #card-a,
#nd-b:checked ~ .detail-card-pane #card-b { display: block; }

@media (min-width: 721px) and (orientation: landscape) {
  .split-board { grid-template-columns: minmax(0, 1.35fr) minmax(300px, 1fr); height: calc(100vh - 112px); height: calc(100dvh - 112px); }
  .canvas-card, .detail-card-pane { height: 100%; min-height: 0; overflow: hidden; display: flex; flex-direction: column; }
  .detail-scroll { flex: 1; min-height: 0; overflow-y: auto; overscroll-behavior: contain; }
  .to-top { display: none !important; }
}
@media (orientation: portrait), (max-width: 720px) {
  .split-board { grid-template-columns: 1fr !important; height: auto !important; overflow: visible !important; }
  .canvas-card, .detail-card-pane { height: auto !important; overflow: visible !important; }
  .detail-scroll { overflow-y: visible !important; }
  .to-top { display: inline-flex !important; }
}
```

- Set `document.documentElement.classList.add("js-ready")` at script init; climb `while (el && el.nodeType !== 1) el = el.parentNode;` in JS event handlers before calling `.closest()` or `.getAttribute()`.
- Always place `@media` overrides **after** base rules (e.g., `.to-top { display: none }` after `.to-top { display: inline-flex }`).

## Verification Checklist (Mandatory Before Finishing)

1. **Static assertions (in build/patch script):**
   - Zero `http://` or `https://` URLs in `src`/`href`/head.
   - `<meta name="viewport" ... viewport-fit=cover>` present; `.top-anchor` present, no duplicate `id="top"`, and `id="top"` NOT on sticky `.topbar`.
   - `html, body { overflow-x: clip }`, `.page { overflow-x: clip }` on `@media screen`, Grid/Flex children `min-width: 0`, `-webkit-backdrop-filter` paired with `backdrop-filter`, `100dvh` paired with `100vh`.
   - Zero CSS `filter: drop-shadow` on SVG `.comp-group`; `@media print` hides `.scroll-hint` and resets `overflow: visible`.
   - Every zoomable image is wrapped exactly once: `class="photo-zoom"` count == zoomable image count == `class="zoom-exit"` count; ids unique.
2. **Real browser matrix (`desktop`, `1024×768` landscape, `768×1024` portrait, `412×915`, `375×812`, `360×740`) — use the built-in `browser` subagent in Antigravity:**
   - Zero console errors (`console.error === 0`).
   - `document.documentElement.scrollWidth <= window.innerWidth` at every viewport; `.topbar` spans full viewport width (`0` empty right margin in iOS Quick Look) and no `.map-wrap` / `<svg>` / `<table>` protrudes past `.page` (all horizontal overflow strictly inside `.diagram-scroll` / `.table-wrap`, while compact `<=420px` SVGs scale naturally without `min-width: 540px`).
   - All `<img>` satisfy `complete && naturalWidth > 0`.
   - Orientation split: `1024×768` & `1440×900` render left-right side-by-side without clipping wrapped topbars; `768×1024` & `375×812` render top-bottom stacked cleanly.
   - Interactive checks (both JS-enabled and a `<script>`-stripped Zero-JS copy): TOC `<details>` opens cleanly; `.svg-hit` labels & radio SVG controls switch detail cards and `opacity`; lightbox opens/closes and restores focus without scroll jump; clicking `#top` / `.to-top` scrolls to `scrollY === 0`.
   - Photo zoom, both paths: with JS, tapping a photo opens the lightbox and `location.hash` stays empty; without JS (or by navigating to `#zfig-N` directly), the same image becomes `position: fixed` covering the viewport, `×` is visible and returns the page to the same scroll offset. Test one image from each container type (fixed-aspect `.photo-frame`, `contain-*`, `.card-thumb-frame`, plain `<figure>`).
