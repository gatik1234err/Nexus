# NEXUS.GG — Gaming News & Mini-Games Platform
### ITM Skills University · B.Tech CSE 2025–29 · Semester II Case Study

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [File Structure](#2-file-structure)
3. [HTML Structure — Line by Line](#3-html-structure--line-by-line)
4. [CSS — Complete Explanation](#4-css--complete-explanation)
5. [JavaScript — Every Function Explained](#5-javascript--every-function-explained)
6. [LiquidEther WebGL System](#6-liquidether-webgl-system)
7. [Mini-Games Logic](#7-mini-games-logic)
8. [Leaderboard System](#8-leaderboard-system)
9. [Article System](#9-article-system)
10. [Design Decisions](#10-design-decisions)

---

## 1. Project Overview

NEXUS.GG is a fully client-side gaming news and entertainment platform delivered as a **single HTML file** (~1,870 lines). It requires no server, no build step, and no external frameworks beyond a CDN-hosted Three.js library.

### Core Technologies

| Technology | Version | Role |
|---|---|---|
| HTML5 | — | Page structure and semantic markup |
| CSS3 | — | All styling, animations, layout |
| JavaScript (ES6+) | — | Application logic, DOM manipulation |
| Three.js | r128 (CDN) | WebGL renderer for fluid simulation |
| Google Fonts | — | Typography (Playfair Display, Source Serif 4, DM Sans, Bebas Neue) |
| localStorage | Browser API | Persistent leaderboard data |

---

## 2. File Structure

The entire application lives in **one file**: `nexusgg-liquidether.html`

```
nexusgg-liquidether.html
│
├── <head>                    Lines 1–9
│   ├── Meta tags
│   ├── Google Fonts link
│   └── Three.js CDN script
│
├── <style>                   Lines 10–468
│   ├── CSS Custom Properties (:root)
│   ├── Reset styles
│   ├── Top bar / Header / Nav
│   ├── Page system (.page / .page.active)
│   ├── LiquidEther hero styles
│   ├── Content grid & card components
│   ├── Sidebar widgets
│   ├── Play page & game panels
│   ├── Leaderboard table
│   ├── Forum threads
│   ├── Article reader page (NEW)
│   ├── Footer / Toast
│   └── Responsive breakpoints
│
├── <body>                    Lines 469–880
│   ├── Top bar ticker
│   ├── Header + nav
│   ├── #page-home
│   ├── #page-news
│   ├── #page-play
│   ├── #page-leaderboard
│   ├── #page-forum
│   ├── #page-article (NEW)
│   ├── <footer>
│   └── Toast element
│
├── <script> — LiquidEther    Lines 881–1222
│   ├── createLiquidEther() factory
│   ├── Palette texture builder
│   ├── GLSL shaders (inline strings)
│   ├── Common (renderer manager)
│   ├── Mouse (input handler + auto-driver)
│   ├── AutoDriver class
│   ├── ShaderPass base class
│   ├── Advection, ExternalForce, Viscous,
│   │   Divergence, Poisson, Pressure passes
│   ├── Simulation orchestrator
│   └── Output (final render)
│
└── <script> — App Logic      Lines 1223–1870
    ├── scoreBox() helper
    ├── ARTICLES data array (12 articles)
    ├── FORUM_POSTS data array
    ├── TICKER data array
    ├── goPage() navigation
    ├── Ticker renderer
    ├── articleCard() / wideCard() templates
    ├── openArticle() reader
    ├── Home page render
    ├── News page render + filterNews()
    ├── Forum render
    ├── switchGame() game selector
    ├── Tic Tac Toe (initTTT, tttClick, etc.)
    ├── Reaction Test (startR, recordR, etc.)
    ├── Memory Match (initMemory, flipMem)
    ├── Leaderboard (loadLB, renderLB, etc.)
    ├── Toast system
    └── Init calls
```

---

## 3. HTML Structure — Line by Line

### 3.1 Document Head (Lines 1–9)

```html
<!DOCTYPE html>
```
Tells the browser this is an HTML5 document. Without this, the browser enters "quirks mode" which breaks many CSS behaviours.

```html
<html lang="en">
```
Sets the document language to English. This is used by screen readers, search engines, and the browser's spell-checker.

```html
<meta charset="UTF-8">
```
Declares the character encoding as UTF-8. This is required for emoji (🎮, 🏆, etc.) and special characters to display correctly.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
The viewport meta tag is essential for mobile responsiveness. `width=device-width` tells the browser not to zoom out by default. `initial-scale=1.0` prevents initial zoom.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
```
Opens a TCP connection to the Google Fonts server before the font is actually requested. This reduces font load latency by ~100–300ms.

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@...">
```
Loads four font families in a single request:
- **Playfair Display** — Serif font for headlines (editorial, magazine feel)
- **Source Serif 4** — Readable serif for article body text
- **DM Sans** — Clean sans-serif for UI elements, labels, buttons
- **Bebas Neue** — Display/condensed font for section headers and scores

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
```
Loads Three.js from Cloudflare's CDN (Content Delivery Network). Version r128 is specified because later versions moved `OrbitControls` and changed some APIs. The `THREE` global object is now available for use in our LiquidEther code.

---

### 3.2 Page System

The application uses a **single-page architecture** where all six page sections exist in the DOM simultaneously, but only one is visible at a time:

```html
<div id="page-home" class="page active"> ... </div>
<div id="page-news" class="page"> ... </div>
<div id="page-play" class="page"> ... </div>
<div id="page-leaderboard" class="page"> ... </div>
<div id="page-forum" class="page"> ... </div>
<div id="page-article" class="page"> ... </div>
```

**`.page`** — CSS rule: `display: none` — hides the element completely.
**`.page.active`** — CSS rule: `display: block` — makes it visible with a fade-in animation.

This means no page loads, no fetch calls, no router library. Switching pages is just a DOM class manipulation.

---

### 3.3 Top Bar

```html
<div class="topbar">
  <div class="topbar-ticker">
    <div class="topbar-ticker-inner" id="ticker"></div>
  </div>
  <div class="topbar-right">
    <a href="#">Newsletter</a>
    <a href="#">RSS</a>
    <a href="#">Login</a>
  </div>
</div>
```

The ticker scrolls continuously using a CSS animation (`tickroll`). The JavaScript doubles the ticker items (`[...TICKER, ...TICKER]`) so the animation loops seamlessly — when the first copy scrolls off the left edge, the second copy is already filling in from the right.

---

### 3.4 Header & Navigation

```html
<header>
  <div class="header-inner">
    <a class="logo" href="#">NEXUS<em>.GG</em></a>
    <nav>
      <button class="nav-link active" onclick="goPage('home',this)">Home</button>
      ...
    </nav>
  </div>
</header>
```

Key decisions:
- **`position: sticky; top: 0`** — The header scrolls with the page until it reaches the top, then stays fixed.
- **`<button>` not `<a href>`** — Navigation elements are buttons (not links) because they don't actually navigate to a new URL — they trigger JavaScript to swap visible sections.
- **`onclick="goPage('home', this)`** — `this` passes the button element itself to `goPage()` so it can add the `active` class for the underline indicator.

---

### 3.5 Article Page (New)

```html
<div id="page-article" class="page">
  <div class="article-back">
    <button class="back-btn" id="articleBackBtn"> ← Back </button>
  </div>
  <div class="article-hero-banner" id="articleHeroBanner"></div>
  <div class="article-page-wrap">
    <div class="article-page-header">
      <div class="article-page-cats" id="articleCats"></div>
      <h1 class="article-page-title" id="articleTitle"></h1>
      <p class="article-page-dek" id="articleDek"></p>
      <div class="article-page-byline"> ... </div>
    </div>
    <div class="article-body" id="articleBody"></div>
    <div class="article-tags" id="articleTags"></div>
    <div class="related-section"> ... </div>
  </div>
</div>
```

All `id` attributes here are **empty placeholder containers**. They are populated dynamically by `openArticle(id)` in JavaScript. This is a common pattern in single-page apps — the HTML is a template shell, and JavaScript fills it with data.

---

## 4. CSS — Complete Explanation

### 4.1 CSS Custom Properties (`:root`)

```css
:root {
  --bg: #f5f3ef;       /* Warm cream — main page background */
  --bg2: #ede9e2;      /* Slightly darker cream — sidebar/card backgrounds */
  --white: #ffffff;    /* Pure white — article card backgrounds */
  --ink: #111111;      /* Near-black — primary text and dark UI elements */
  --ink2: #333333;     /* Dark grey — secondary text */
  --muted: #888880;    /* Warm grey — captions, timestamps, metadata */
  --border: #d8d4cc;   /* Warm border — card borders, dividers */
  --red: #e8212b;      /* Brand red — accents, CTAs, category pills */
  --red-dark: #b8181f; /* Darker red — hover states for red elements */
  --red-pale: #fdf2f2; /* Very light red — blockquote backgrounds */
  --gold: #c8992a;     /* Gold — review scores, premium elements */
  --green: #1a7a4a;    /* Green — "great" review score boxes */
}
```

CSS Custom Properties (also called CSS variables) are declared on the `:root` pseudo-element (which represents the `<html>` tag). They can be used anywhere in the stylesheet with `var(--name)`. Changing a variable here automatically updates every element that uses it.

**Why use variables?** Without them, if we wanted to change the brand colour, we'd have to find and replace hundreds of hex values across the stylesheet. With variables, we change one line.

---

### 4.2 Reset

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
```

This is a universal CSS reset. By default, browsers add margin and padding to elements like `<h1>`, `<p>`, `<ul>`, etc. `margin: 0; padding: 0` removes these defaults so we start from a clean slate.

`box-sizing: border-box` changes how element width is calculated. By default (`content-box`), if you give an element `width: 200px` and `padding: 20px`, it becomes 240px wide total. With `border-box`, the padding is included inside the 200px — the element stays 200px total. This is almost universally preferred because it makes layout math predictable.

```css
html { scroll-behavior: smooth; }
```

Makes all scroll actions (including `window.scrollTo()` calls in JavaScript) animate smoothly instead of jumping instantly.

---

### 4.3 Sticky Header

```css
header {
  background: rgba(255,255,255,0.96);
  backdrop-filter: blur(8px);
  border-bottom: 3px solid var(--ink);
  position: sticky;
  top: 0;
  z-index: 200;
}
```

`position: sticky` — The element scrolls with the page normally until it reaches `top: 0`, at which point it "sticks" and remains fixed at the top of the viewport.

`z-index: 200` — Ensures the header renders on top of all scrolled content beneath it.

`backdrop-filter: blur(8px)` — Applies a blur effect to everything visible behind the header (requires the slight transparency from `rgba(255,255,255,0.96)`). This creates a frosted-glass effect.

---

### 4.4 Page Animation System

```css
.page { display: none; }
.page.active { display: block; animation: fadein 0.25s ease; }
@keyframes fadein { from { opacity: 0; } to { opacity: 1; } }
```

When `goPage()` adds the `active` class, the page transitions from invisible (`display: none`) to visible (`display: block`), and the `fadein` keyframe animation makes it fade in over 0.25 seconds rather than appearing abruptly.

---

### 4.5 Art Cover Gradients

```css
.art-cover.a1 { background: linear-gradient(135deg,#0f0c29,#302b63,#24243e) }
.art-cover.a2 { background: linear-gradient(135deg,#1a0505,#3d0b0b,#1a0505) }
/* ... (12 total) */
```

Each article has a unique CSS gradient "cover image". Because we can't load real images (this is a static file), these multi-stop gradients serve as visual article thumbnails. The `135deg` angle runs from top-left to bottom-right. The emoji `<span>` is positioned over this background using flexbox centering.

---

### 4.6 Ticker Animation

```css
.topbar-ticker-inner {
  display: flex;
  gap: 3rem;
  white-space: nowrap;
  animation: tickroll 45s linear infinite;
}
@keyframes tickroll {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
```

The ticker JavaScript creates **two copies** of the ticker items. So if the content is 1000px wide, the `topbar-ticker-inner` is 2000px wide. The animation moves it from `0` to `-50%` (i.e., -1000px), which is exactly one copy's width. Because `infinite` repeats the animation, it loops seamlessly — by the time the first copy exits the left edge, the identical second copy has taken its place.

`linear` means constant speed (no easing acceleration/deceleration). `mask-image` on the parent creates soft fade edges on left and right.

---

### 4.7 Article Card Component

```css
.article-card {
  display: grid;
  grid-template-columns: 1fr 120px;
  gap: 1rem;
  padding: 1.25rem 0;
  border-bottom: 1px solid var(--border);
  cursor: pointer;
  transition: background 0.1s;
}
.article-card:hover .ac-title { color: var(--red); }
```

`display: grid; grid-template-columns: 1fr 120px` — Creates a two-column layout. The first column (`1fr`) takes all available space. The second column is a fixed 120px thumbnail.

`transition: background 0.1s` — Any background colour change on this element will animate over 100ms.

`.article-card:hover .ac-title` — This is a **descendant hover selector**. When the mouse hovers over `.article-card`, the `.ac-title` inside it changes colour. This avoids needing JavaScript for hover effects.

---

### 4.8 Responsive Breakpoints

```css
@media (max-width: 900px) {
  .two-col, .news-layout, .forum-layout { grid-template-columns: 1fr; }
  .wide-grid { grid-template-columns: repeat(2, 1fr); }
  .fg { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 580px) {
  .wide-grid { grid-template-columns: 1fr; }
  .article-card { grid-template-columns: 1fr; }
  .ac-thumb { width: 100%; height: 130px; }
  .ttt-grid { grid-template-columns: repeat(3,80px); grid-template-rows: repeat(3,80px); }
  nav { overflow-x: auto; }
}
```

`@media (max-width: 900px)` — These styles only apply when the viewport is 900px or narrower (typical tablet size). Multi-column layouts collapse to single column.

`@media (max-width: 580px)` — Mobile phones. Grid columns collapse further, article thumbnails go full-width below the text, and the Tic Tac Toe cells shrink from 100px to 80px. `nav { overflow-x: auto }` makes the nav bar horizontally scrollable if buttons don't fit.

---

### 4.9 LiquidEther Hero Styles

```css
.liquid-hero {
  position: relative;
  width: 100%;
  height: 520px;
  overflow: hidden;
  background: #0a0514;
}

#liquidCanvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  touch-action: none;
}
```

`position: relative` on `.liquid-hero` creates a positioning context for the absolutely-positioned children inside.

`#liquidCanvas { position: absolute; inset: 0 }` — `inset: 0` is shorthand for `top: 0; right: 0; bottom: 0; left: 0` — the canvas fills the entire hero area perfectly.

`touch-action: none` — Tells the browser not to handle touch events (scroll, pinch-zoom) on this element, so our JavaScript touch handlers get them instead.

The `hero-content-overlay` sits above the WebGL canvas using:
```css
.hero-content-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, transparent 0%, rgba(5,2,14,0.85) 75%, rgba(5,2,14,0.97) 100%);
  pointer-events: none;
  z-index: 10;
}
```

`pointer-events: none` — The overlay is visually present but invisible to mouse/touch events. Clicks pass through to the canvas behind it. Only the elements inside the overlay that need interaction (buttons, links) override this.

---

## 5. JavaScript — Every Function Explained

### 5.1 `scoreBox(num, cls, verdict)`

```javascript
function scoreBox(num, cls, verdict) {
  return `<div class="article-score-box">
    <div class="asc-num ${cls}">${num}</div>
    <div><div class="asc-label">NEXUS.GG SCORE</div>
         <div class="asc-verdict">${verdict}</div></div>
  </div>`;
}
```

**Purpose:** Returns an HTML string for a review score display box.

**Why defined first:** This function is called inside the `ARTICLES` data array using `${scoreBox(...)}` inside template literals. Since JavaScript evaluates template literals when the variable is defined, `scoreBox` must exist before `ARTICLES` is declared. Without this ordering, the call would throw `ReferenceError: scoreBox is not defined`.

**Parameters:**
- `num` — The score number (e.g., `"9.2"`, `"10"`)
- `cls` — CSS class: `"great"` (green background) or `"mid"` (gold background)
- `verdict` — Short verdict sentence displayed below the score

---

### 5.2 `ARTICLES` Data Array

```javascript
const ARTICLES = [
  {
    id: 1,
    cat: 'reviews',
    art: 'a2',
    emoji: '⚔️',
    title: 'Dragon Age: The Veilguard...',
    dek: 'BioWare delivers...',
    author: 'Maria Santos',
    authorEmoji: '✍️',
    time: '4h ago',
    read: '12 min',
    score: '9.2',
    scoreClass: 'great',
    tags: ['RPG', 'BioWare', 'PS5', 'Xbox', 'PC'],
    body: `<p class="lead">...</p><h2>...</h2>...`
  },
  // ... 11 more articles
];
```

Each article is a JavaScript object. The `body` property is a **multi-line template literal** containing HTML. This HTML is later injected directly into the article reader page via `innerHTML`. This is a common pattern for data-driven content rendering without a framework.

`const` is used because we never reassign the `ARTICLES` variable itself (though the array's contents are not frozen — `const` only prevents reassignment of the variable, not mutation of the object).

---

### 5.3 `goPage(id, btn)`

```javascript
function goPage(id, btn) {
  // 1. Hide all pages
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));

  // 2. Deactivate all nav buttons
  document.querySelectorAll('.nav-link').forEach(b => b.classList.remove('active'));

  // 3. Show the requested page
  document.getElementById('page-' + id).classList.add('active');

  // 4. Activate the nav button (if provided)
  if (btn) btn.classList.add('active');

  // 5. Special: initialize Play page WebGL if navigating there
  if (id === 'play') setTimeout(initPlayLE, 100);

  // 6. Scroll to top for all pages except article (which manages its own scroll)
  if (id !== 'article') window.scrollTo({ top: 0, behavior: 'smooth' });
}
```

**`document.querySelectorAll('.page')`** — Returns a NodeList of all elements with class `page`. `.forEach()` iterates over them.

**`p.classList.remove('active')`** — Removes the `active` class from each page, setting `display: none` via CSS.

**`document.getElementById('page-' + id)`** — Constructs the element ID by concatenating the prefix `'page-'` with the `id` argument. For `goPage('home', btn)`, this selects `#page-home`.

**`setTimeout(initPlayLE, 100)`** — The Play page's WebGL element doesn't exist in the DOM until the page is visible (`display: block`). We wait 100ms to ensure the browser has rendered the page before initializing Three.js, which needs the element to have non-zero dimensions.

---

### 5.4 `openArticle(id)`

```javascript
let _prevPage = 'home'; // Module-level variable tracks previous page

function openArticle(id) {
  // Find the article by ID
  const a = ARTICLES.find(x => x.id === id);
  if (!a) return; // Guard clause — exit if article not found

  // Remember which page we came from (for the Back button)
  const activePage = document.querySelector('.page.active');
  _prevPage = activePage ? activePage.id.replace('page-', '') : 'home';

  // --- Populate the hero banner ---
  document.getElementById('articleHeroBanner').innerHTML =
    `<div class="art-cover ${a.art}" style="width:100%;height:100%">
       <span class="art-cover-emoji" style="font-size:8rem">${a.emoji}</span>
     </div>`;

  // --- Populate the header section ---
  document.getElementById('articleCats').innerHTML =
    pill(a.cat) +
    (a.premium ? pill('premium') : '') +
    (a.score ? `<span class="cat-pill reviews">Score: ${a.score}</span>` : '');

  document.getElementById('articleTitle').textContent = a.title;
  document.getElementById('articleDek').textContent = a.dek;
  document.getElementById('articleAvatar').textContent = a.authorEmoji || '✍️';
  document.getElementById('articleAuthor').textContent = a.author;
  document.getElementById('articleMeta').textContent =
    `${a.time} · ${a.read} · ${a.cat.charAt(0).toUpperCase() + a.cat.slice(1)}`;

  // --- Populate the article body ---
  document.getElementById('articleBody').innerHTML = a.body;

  // --- Populate the tags ---
  document.getElementById('articleTags').innerHTML =
    (a.tags || []).map(t => `<span class="tag-chip">${t}</span>`).join('');

  // --- Populate related articles ---
  const related = ARTICLES
    .filter(x => x.id !== id && (x.cat === a.cat || Math.random() > 0.5))
    .slice(0, 4);

  document.getElementById('relatedGrid').innerHTML = related.map(r => `
    <div class="related-card" onclick="openArticle(${r.id})">
      <div class="rc-thumb">
        <div class="art-cover ${r.art}" style="height:100%">
          <span class="art-cover-emoji" style="font-size:1.6rem">${r.emoji}</span>
        </div>
      </div>
      <div class="rc-body">
        <div class="rc-title">${r.title}</div>
        <div class="rc-meta">${r.author} · ${r.time}</div>
      </div>
    </div>`).join('');

  // --- Wire up the Back button ---
  document.getElementById('articleBackBtn').onclick = () =>
    goPage(_prevPage, document.querySelector(`[onclick*="${_prevPage}"]`));

  // --- Navigate to the article page ---
  goPage('article', null); // null = don't highlight any nav button
  window.scrollTo({ top: 0, behavior: 'smooth' });
}
```

**`ARTICLES.find(x => x.id === id)`** — Array.find() returns the first element where the callback returns true. Here, we find the article whose `.id` property matches the `id` argument.

**`activePage.id.replace('page-', '')`** — The active page element has an id like `'page-home'`. We strip the `'page-'` prefix to get `'home'` for use in `_prevPage`.

**`.textContent` vs `.innerHTML`** — We use `textContent` for plain text (title, author, etc.) and `innerHTML` only for content we control (the article body and HTML templates). Using `innerHTML` with user-provided strings is a security risk (XSS), but here the content comes from our own data array, so it's safe.

**`(a.tags || []).map(t => ...).join('')`** — The `|| []` is a fallback in case `a.tags` is undefined. `.map()` transforms each tag into an HTML string. `.join('')` combines the array into one string with no separator.

---

### 5.5 `pill(cat)` and `articleCard(a)`

```javascript
function pill(cat) {
  return `<span class="cat-pill ${cat}">${cat}</span>`;
}
```

Returns an HTML span for a category label. The class `cat-pill ${cat}` adds both the base class and a category-specific class (e.g., `cat-pill reviews`) which CSS uses to give each category a different colour.

```javascript
function articleCard(a) {
  return `<div class="article-card" data-cat="${a.cat}" onclick="openArticle(${a.id})">
    <div>
      <div class="ac-meta">${pill(a.cat)}${a.premium ? pill('premium') : ''}</div>
      <div class="ac-title">${a.title}</div>
      <div class="ac-dek">${a.dek}</div>
      <div class="byline"><strong>${a.author}</strong> · ${a.time} · ${a.read}</div>
    </div>
    <div class="ac-thumb">
      <div class="art-cover ${a.art}">
        <span class="art-cover-emoji">${a.emoji}</span>
      </div>
    </div>
  </div>`;
}
```

**`data-cat="${a.cat}"`** — A data attribute stores the category on the DOM element. This allows CSS and JavaScript to use it for filtering without re-rendering.

**`a.premium ? pill('premium') : ''`** — Ternary operator. If the article has a `premium` property, renders a premium badge; otherwise renders nothing.

**`onclick="openArticle(${a.id})"`** — Embeds the article's ID directly in the HTML string. When clicked, it calls `openArticle` with the correct numeric ID.

---

### 5.6 Ticker Rendering

```javascript
document.getElementById('ticker').innerHTML = [...TICKER, ...TICKER]
  .map(([t, m]) => `<span><b>${t}:</b> ${m}</span>`)
  .join('');
```

**`[...TICKER, ...TICKER]`** — The spread operator creates a new array containing all elements of `TICKER` twice. This doubles the content for seamless CSS animation looping.

**`.map(([t, m]) => ...)`** — Array destructuring in the callback parameter. Each element of `TICKER` is itself an array like `['BREAKING', 'GTA VI confirmed...']`. The `[t, m]` pattern unpacks these into `t` (tag) and `m` (message).

---

### 5.7 Home Page Rendering

```javascript
// Render first 6 articles as list cards
document.getElementById('homeArticles').innerHTML =
  ARTICLES.slice(0, 6).map(articleCard).join('');

// Filter trending articles, then pad with first 3 articles if fewer than 5
const trend = ARTICLES.filter(a => a.cat === 'trending').concat(ARTICLES.slice(0, 3));

// Render trending sidebar
document.getElementById('trendingList').innerHTML =
  trend.slice(0, 5).map((a, i) => `
    <div class="sli" onclick="openArticle(${a.id})">
      <span class="sli-num">${i + 1}</span>
      <span class="sli-title">${a.title}</span>
    </div>`).join('');

// Filter articles with review scores, render score sidebar
const revs = ARTICLES.filter(a => a.score);
document.getElementById('reviewScores').innerHTML = revs.slice(0, 4).map(a => `
  <div class="sli" style="align-items:center" onclick="openArticle(${a.id})">
    <div class="review-score ${a.scoreClass || ''}">${a.score}</div>
    <span class="sli-title" style="margin:0">${a.title}</span>
  </div>`).join('');

// Esports section: filter esports articles, pad if fewer than 3
document.getElementById('esportsGrid').innerHTML =
  ARTICLES.filter(a => a.cat === 'esports')
    .concat(ARTICLES.slice(4, 6))
    .slice(0, 3)
    .map(wideCard).join('');

// Reviews section
document.getElementById('reviewsGrid').innerHTML =
  ARTICLES.filter(a => a.cat === 'reviews')
    .slice(0, 3)
    .map(wideCard).join('');
```

---

### 5.8 `renderNews(cat)` and `filterNews(cat, btn)`

```javascript
function renderNews(cat = 'all') {
  // Default parameter: if no argument passed, cat = 'all'
  const data = cat === 'all' ? ARTICLES : ARTICLES.filter(a => a.cat === cat);
  document.getElementById('newsFeed').innerHTML = data.map(articleCard).join('');

  // Shuffle all articles randomly for "Most Read" sidebar
  const shuffled = [...ARTICLES].sort(() => Math.random() - 0.5).slice(0, 5);
  document.getElementById('mostRead').innerHTML = shuffled.map((a, i) => `
    <div class="sli" onclick="openArticle(${a.id})">
      <span class="sli-num">${i + 1}</span>
      <span class="sli-title">${a.title}</span>
    </div>`).join('');
}

function filterNews(cat, btn) {
  // Remove active class from all filter buttons
  document.querySelectorAll('.cfb').forEach(b => b.classList.remove('active'));
  // Add active class to clicked button
  btn.classList.add('active');
  // Re-render the news feed with the selected category
  renderNews(cat);
}
```

**`[...ARTICLES].sort(() => Math.random() - 0.5)`** — `Math.random()` returns a value between 0 and 1. Subtracting 0.5 gives a value between -0.5 and 0.5. The sort comparator uses this random value to produce a randomised order. We spread into a new array first (`[...ARTICLES]`) to avoid mutating the original.

---

## 6. LiquidEther WebGL System

### 6.1 Overview

LiquidEther is a GPU-accelerated fluid simulation ported from ReactBits to vanilla JavaScript. It uses a technique called **Eulerian fluid simulation** on the GPU via WebGL.

The simulation runs as a **pipeline of shader passes** each frame:

```
Advection → External Force → Viscous → Divergence → Poisson → Pressure → Output
```

Each pass reads from one or more WebGL render targets (FBOs — Frame Buffer Objects) and writes to another. This "ping-pong" buffer technique allows the GPU to process the entire fluid field in parallel.

### 6.2 `createLiquidEther(container, opts)`

```javascript
function createLiquidEther(container, opts) {
  // Merge user options with defaults
  opts = Object.assign({
    mouseForce: 20,
    cursorSize: 100,
    colors: ['#5227FF','#FF9FFC','#B19EEF'],
    autoDemo: true,
    autoSpeed: 0.5,
    // ...more defaults
  }, opts);
```

`Object.assign(target, source)` — Copies all properties from `source` (user options) onto `target` (defaults object). Properties in `source` override matching ones in `target`. The merged result is assigned back to `opts`.

### 6.3 Palette Texture

```javascript
function makePaletteTexture(stops) {
  const arr = stops.length === 1 ? [stops[0], stops[0]] : stops;
  const w = arr.length;
  const data = new Uint8Array(w * 4); // 4 channels: R, G, B, A per pixel

  for (let i = 0; i < w; i++) {
    const c = new THREE.Color(arr[i]);
    data[i*4+0] = Math.round(c.r * 255); // Red channel (0–255)
    data[i*4+1] = Math.round(c.g * 255); // Green channel
    data[i*4+2] = Math.round(c.b * 255); // Blue channel
    data[i*4+3] = 255;                    // Alpha (fully opaque)
  }

  const tex = new THREE.DataTexture(data, w, 1, THREE.RGBAFormat);
  tex.magFilter = THREE.LinearFilter; // Smooth interpolation between colours
  tex.needsUpdate = true;
  return tex;
}
```

This creates a 1-pixel-tall, N-pixel-wide texture where each pixel is one colour stop. The GLSL color shader samples this texture using the fluid velocity magnitude (0 to 1) as the X coordinate — low velocity maps to the left colour, high velocity to the right colour, with smooth interpolation between.

### 6.4 GLSL Shaders

All shaders are written as JavaScript string constants and passed to Three.js:

**`color_frag`** — The output shader. Maps velocity to colour:
```glsl
void main(){
  vec2 vel = texture2D(velocity, uv).xy; // Sample velocity field at this pixel
  float lenv = clamp(length(vel), 0.0, 1.0); // Convert 2D velocity to scalar magnitude
  vec3 c = texture2D(palette, vec2(lenv, 0.5)).rgb; // Lookup colour from palette
  vec3 outRGB = mix(bgColor.rgb, c, lenv); // Blend between background and palette colour
  float outA = mix(bgColor.a, 1.0, lenv); // Alpha: transparent where no motion
  gl_FragColor = vec4(outRGB, outA);
}
```

**`advection_frag`** — Moves velocity values along the current velocity field. Implements BFECC for accuracy:
```glsl
// Simplified: trace particle backwards in time by its current velocity
vec2 uv2 = uv - vel * dt * ratio;
gl_FragColor = vec4(texture2D(velocity, uv2).xy, 0.0, 0.0);
```

**`poisson_frag`** — Runs one Jacobi iteration to solve the pressure equation:
```glsl
// Average of 4 neighbouring pressure values, minus local divergence
gl_FragColor = vec4((p0 + p1 + p2 + p3) / 4.0 - texture2D(divergence, uv).r);
```

### 6.5 AutoDriver Class

```javascript
AutoDriver.prototype.update = function() {
  if (!this.enabled) return;

  const now = performance.now();

  // If user interacted recently, stop auto-animation
  if (now - this.manager.lastUserInteraction < this.resumeDelay) {
    if (this.active) this.forceStop();
    return;
  }

  // If mouse is hovering inside the element, stop auto-animation
  if (this.mouse.isHoverInside) {
    if (this.active) this.forceStop();
    return;
  }

  // Start auto-animation
  if (!this.active) {
    this.active = true;
    this.current.copy(this.mouse.coords);
    this.activationTime = now;
  }

  this.mouse.isAutoActive = true;

  // Move current position toward target
  const dir = this.target.clone().sub(this.current);
  if (dir.length() < 0.01) { this._pickTarget(); return; }
  dir.normalize();

  // Ramp up speed gradually (smooth start)
  let ramp = 1;
  if (this.rampDurationMs > 0) {
    const t = Math.min(1, (now - this.activationTime) / this.rampDurationMs);
    ramp = t * t * (3 - 2 * t); // Smooth-step easing function
  }

  this.current.addScaledVector(dir, Math.min(this.speed * dt * ramp, dist));
  this.mouse.setNormalized(this.current.x, this.current.y);
};
```

The `t * t * (3 - 2 * t)` formula is the **smoothstep** easing function. It maps `t` in [0,1] to a value that starts at 0, ends at 1, and has zero derivative at both ends — creating a smooth, natural-feeling acceleration.

### 6.6 Resource Management

```javascript
// Pause WebGL when element is not visible on screen
const io = new IntersectionObserver(entries => {
  const visible = entries[0].isIntersecting && entries[0].intersectionRatio > 0;
  visible && !document.hidden ? start() : pause();
}, { threshold: [0, 0.01, 0.1] });
io.observe(container);

// Handle browser tab visibility
document.addEventListener('visibilitychange', () => {
  document.hidden ? pause() : (running || start());
});

// Handle container resize
const ro = new ResizeObserver(() => {
  Common.resize();
  out.resize();
});
ro.observe(container);
```

These three observers form a complete resource management system:
- **IntersectionObserver** — Pauses GPU rendering when the canvas is scrolled out of view (saves battery and CPU)
- **visibilitychange** — Pauses when the user switches to another browser tab
- **ResizeObserver** — Recalculates canvas dimensions and FBO sizes when the window is resized

---

## 7. Mini-Games Logic

### 7.1 Tic Tac Toe

```javascript
// The 8 possible winning combinations (by cell index 0–8)
const WINS = [
  [0,1,2], [3,4,5], [6,7,8], // Rows
  [0,3,6], [1,4,7], [2,5,8], // Columns
  [0,4,8], [2,4,6]            // Diagonals
];

function tttClick(i) {
  if (!tttOn || tttState[i]) return; // Guard: game over or cell taken

  tttState[i] = tttTurn;  // Record the move
  const cells = document.querySelectorAll('.ttt-cell');
  cells[i].textContent = tttTurn;
  cells[i].classList.add(tttTurn, 'taken');

  // Check if current player has won
  const win = WINS.find(([a, b, c]) =>
    tttState[a] && tttState[a] === tttState[b] && tttState[b] === tttState[c]
  );

  if (win) {
    tttOn = false;
    win.forEach(idx => cells[idx].classList.add('win-cell')); // Highlight winning cells
    tttSc[tttTurn]++;
    updateTTTSc();
    setTTTSt(`Player ${tttTurn} wins! 🎉`, ...);
  } else if (tttState.every(v => v)) {
    // All 9 cells filled with no winner = draw
    tttOn = false;
    tttSc.D++;
    setTTTSt('Draw!', 'var(--gold)');
  } else {
    // Switch turns: X→O or O→X
    tttTurn = tttTurn === 'X' ? 'O' : 'X';
    setTTTSt(`Player ${tttTurn}'s Turn`, ...);
  }
}
```

**`WINS.find(([a, b, c]) => ...)`** — Checks all 8 win conditions simultaneously. Array destructuring unpacks `[0,1,2]` into `a=0, b=1, c=2`. The condition checks that all three cells have the same non-empty value.

**`.every(v => v)`** — Returns `true` if every element in the array is truthy. Since empty cells are `''` (falsy), this returns `true` only when all 9 cells are filled.

---

### 7.2 Reaction Test

```javascript
let rState = 'idle'; // State machine: idle → waiting → go → result / toosoon

function startR() {
  clearTimeout(rTimer); // Cancel any existing timer
  rState = 'waiting';
  setRPad('waiting', '🔴', 'Wait for green...', 'Get ready');

  // After a random delay between 1.5s and 5s, turn green
  rTimer = setTimeout(() => {
    rState = 'go';
    setRPad('go', '🟢', 'CLICK NOW!', '');
    rStart = performance.now(); // Record exact start time
  }, 1500 + Math.random() * 3500);
}

function recordR() {
  // Calculate elapsed time with millisecond precision
  const ms = Math.round(performance.now() - rStart);
  rState = 'result';
  rTimes.push(ms);
  updateRStats();
}
```

**`performance.now()`** — Returns time in milliseconds since the page loaded, with sub-millisecond precision. Far more accurate than `Date.now()` for timing measurements.

**`1500 + Math.random() * 3500`** — `Math.random()` returns [0, 1). Multiplying by 3500 gives [0, 3500). Adding 1500 gives [1500, 5000) — a random delay between 1.5 and 5 seconds.

---

### 7.3 Memory Match

```javascript
function initMemory() {
  const pairs = [...MEM_EMOJIS, ...MEM_EMOJIS]; // Create 8 pairs = 16 cards

  // Fisher-Yates shuffle algorithm — guaranteed uniform randomness
  for (let i = pairs.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [pairs[i], pairs[j]] = [pairs[j], pairs[i]]; // Swap using destructuring
  }
  // ...
}

function flipMem(card, em) {
  if (mLock || card.classList.contains('flipped') || card.classList.contains('matched')) return;

  card.classList.add('flipped');
  mF.push({ card, em }); // Add to "currently flipped" array

  if (mF.length === 2) {
    mMv++;
    mLock = true; // Lock: prevent flipping a third card during comparison

    const [a, b] = mF;
    if (a.em === b.em) {
      // Match found
      a.card.classList.replace('flipped', 'matched');
      b.card.classList.replace('flipped', 'matched');
      mM++;
      mF = [];
      mLock = false;
      if (mM === 8) { /* Game complete */ }
    } else {
      // No match: flip back after 900ms
      setTimeout(() => {
        a.card.classList.remove('flipped');
        b.card.classList.remove('flipped');
        mF = [];
        mLock = false;
      }, 900);
    }
  }
}
```

**Fisher-Yates shuffle** — The naive approach (`array.sort(() => Math.random() - 0.5)`) produces a slightly biased shuffle. Fisher-Yates guarantees perfectly uniform distribution by iterating backwards and swapping each element with a random element at or before it.

**`mLock`** — A boolean that prevents the player from flipping a third card while the "no match" flip-back timeout is pending. Without this, rapid clicking would corrupt the game state.

---

## 8. Leaderboard System

```javascript
function loadLB() {
  // Try to load saved data from localStorage
  try {
    lbData = JSON.parse(localStorage.getItem('nexusgg_lb3') || '[]');
  } catch {
    lbData = []; // If JSON is corrupted, start fresh
  }

  // If no saved data, seed with default entries
  if (!lbData.length) {
    lbData = [ /* 6 default entries */ ];
    saveLB(); // Save defaults to localStorage
  }

  renderLB();
}

function saveLB() {
  try {
    localStorage.setItem('nexusgg_lb3', JSON.stringify(lbData));
  } catch {} // Fail silently (e.g., private browsing, storage full)
}

function renderLB() {
  let data = lbF === 'all' ? [...lbData] : lbData.filter(e => e.game === lbF);
  data.sort((a, b) => b.score - a.score); // Descending sort by score

  const body = document.getElementById('lbBody');
  body.innerHTML = data.map((e, i) => {
    const rankClass = i === 0 ? 'r1' : i === 1 ? 'r2' : i === 2 ? 'r3' : 'rx';
    const rankSymbol = i === 0 ? '🥇' : i === 1 ? '🥈' : i === 2 ? '🥉' : `#${i+1}`;
    return `<tr>
      <td class="lbr ${rankClass}">${rankSymbol}</td>
      <td>...</td>
      ...
    </tr>`;
  }).join('');
}
```

**`localStorage.getItem(key)`** — Returns the stored string, or `null` if not found. `|| '[]'` ensures `JSON.parse` always receives valid JSON (empty array) even if nothing is stored.

**`JSON.stringify(lbData)`** — Converts the JavaScript array to a JSON string for storage. localStorage can only store strings.

**`data.sort((a, b) => b.score - a.score)`** — The sort comparator returns a negative number when `b > a` (putting `b` first), 0 when equal, or positive when `a > b`. This produces a descending (highest first) sort.

---

## 9. Article System

### 9.1 Article Body Format

Each article's `body` property is an HTML string with specific elements:

```html
<p class="lead">Opening paragraph — larger, bolder text</p>
<p>Regular body paragraphs</p>
<h2>Section heading</h2>
<p>More body text...</p>
<blockquote>Pull quote — key statement, styled with red border</blockquote>
<!-- For review articles only: -->
${scoreBox('9.2', 'mid', 'Verdict sentence here')}
```

These HTML elements are styled by `.article-body p`, `.article-body h2`, `.article-body blockquote`, etc. in the CSS.

### 9.2 Related Articles Algorithm

```javascript
const related = ARTICLES
  .filter(x => x.id !== id && (x.cat === a.cat || Math.random() > 0.5))
  .slice(0, 4);
```

This filters articles to exclude the current one (`x.id !== id`) and includes articles from the same category **or** (randomly) articles from other categories. The randomness ensures some variety in the related section on each visit. The `slice(0, 4)` limits to 4 results.

---

## 10. Design Decisions

### Why a Single HTML File?
The project specification required a demonstrable HTML/CSS/JS case study. A single file is universally openable — no npm install, no server, no configuration. The trade-off is that the file is large (~1,870 lines), but for a portfolio project this is acceptable.

### Why Vanilla JS Over React/Vue?
Frameworks add complexity (build tools, JSX, virtual DOM) that isn't necessary for a project of this scope. Vanilla JS forces a deeper understanding of DOM manipulation, event handling, and state management patterns.

### Why CSS Custom Properties?
The editorial colour palette is used in dozens of places across the stylesheet. Centralising it in `:root` variables means the entire colour scheme can be adjusted in ~10 lines.

### Why LiquidEther?
The WebGL fluid simulation elevates the project from a standard news site to something visually distinctive and technically impressive. The mouse-interactive nature demonstrates advanced JavaScript event handling, and the GPU shader pipeline demonstrates understanding of low-level rendering concepts beyond typical web development.

### Why `localStorage` for the Leaderboard?
localStorage is synchronous, zero-configuration, and works without any backend. It persists across browser sessions on the same device. For a case study project, it demonstrates state persistence concepts without the complexity of a database.

---

*NEXUS.GG — ITM Skills University · B.Tech CSE · Semester II HTML5/CSS/JS Case Study*
*Built with HTML5, CSS3, Vanilla JavaScript, Three.js r128 (LiquidEther WebGL)*
