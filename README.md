# HTML Rendering Methods — Slide Deck

A 1+ hour presentation on **where and when HTML is produced**: static HTML, traditional server-side rendering (SSR), single-page apps (SPAs), and modern hybrid (SSR/prerendering + hydration). Framework-agnostic with **Angular** (@angular/ssr) and **Analog.js** as examples in the hybrid section.

- **Format**: Markdown slides + [Reveal.js](https://revealjs.com/) (no build step).
- **Deploy**: Push to GitHub and enable GitHub Pages — no Actions or build required.

---

## Run locally

The deck loads `slides.md` via the Reveal.js markdown plugin. **External markdown requires a local web server** (opening `index.html` directly in the browser will not load the slides).

### Option 1: Python

```bash
# Python 3
python -m http.server 8000
```

Then open: **http://localhost:8000**

### Option 2: Node (npx)

```bash
npx serve .
```

Then open the URL shown (e.g. http://localhost:3000).

### Option 3: VS Code / Cursor

Use the “Live Server” extension and “Open with Live Server” on `index.html`.

---

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages** (or **Actions** if you prefer).
3. **Source**: choose **Deploy from a branch**.
4. **Branch**: `main` (or `master`), folder **/ (root)**.
5. Save. After a moment, the site will be at `https://<username>.github.io/<repo>/`.

No build step: GitHub Pages serves `index.html` and `slides.md` as static files.

---

## Contents

- **slides.md** — Slide content (all sections).
- **index.html** — Reveal.js viewer (CDN) and markdown plugin; points at `slides.md`.

Sections: Intro → Static HTML → Traditional SSR → SPAs → Modern hybrid (SSR/SSG + hydration) → Wrap-up and “when to choose what”.
