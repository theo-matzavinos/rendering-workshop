# HTML Rendering Methods

**Where and when is HTML produced?**

Web frontend workshop — 1+ hour

---

## What we'll cover

- **Where** HTML is created: server vs client vs build time
- **Four main approaches**: static HTML, traditional server-side rendering (SSR), single-page applications (SPAs), modern hybrid (SSR/SSG + hydration)
- **Why it matters**: SEO, first load, interactivity, complexity

---

## Why it matters

| Concern           | Impact                                                                |
| ----------------- | --------------------------------------------------------------------- |
| **SEO**           | Search engines need content; where it’s rendered affects crawlability |
| **First load**    | Time to first contentful paint (FCP) and perceived speed              |
| **Interactivity** | When and how the page becomes responsive to the user                  |
| **Complexity**    | Build, deploy, and server vs client responsibilities                  |

---

## High-level spectrum (chronological)

**Where is HTML created?**

1. **Static** — at build time (or when written)
2. **Traditional SSR** — on the server, per request
3. **SPA** — in the browser, via JavaScript
4. **Hybrid** — on the server or at build, then enhanced (hydrated) on the client

The industry moved from server → to client → back to server (with client enhancement). We’ll follow that same order.

---

# 1. Static HTML

Baseline: HTML files, no server logic

---

## What is static HTML?

- **Pre-written `.html` files** — no server logic, no JS required for content
- **Where HTML is created**: At build time / when you write the file
- **Same HTML** for every request

---

## Static HTML — Pros

- **Simple**: Edit file, deploy, done
- **Fast**: No server compute; can be served from CDN
- **Cacheable**: Aggressive caching at edge and browser
- **No server needed**: Pure static hosting (GitHub Pages, Netlify, S3, etc.)

---

## Static HTML — Cons

- **No personalization**: Same content for everyone
- **No dynamic data**: No “live” data from DB or API in the HTML
- **Updates = redeploy**: Change content by changing files and redeploying

---

## When to use static HTML

- Marketing pages
- Documentation sites (e.g. generated from Markdown)
- Simple landing pages
- This slide deck

---

# 2. Server-rendered pages

Traditional server-side rendering (SSR): server generates full HTML per request

---

## What is traditional server-side rendering (SSR)?

- **Each request** hits a server; the server runs logic and **outputs full HTML**
- **Where HTML is created**: On the server, **per request** (or per route)
- **Examples**: PHP, ASP.NET, JSP, Rails, Django (server-rendered templates)

---

## Traditional SSR — Pros

- **Good SEO**: Full HTML in the response; crawlers see content
- **Fast first paint**: Browser gets ready-to-render HTML
- **No JS required for content**: Content is in the initial response
- **Dynamic data and auth**: Easy to tailor HTML to user/session/DB

---

## Traditional SSR — Cons

- **Server load**: Every request does work on the server
- **Higher TTFB**: Time to first byte depends on server and network
- **Often no interactivity** until you add JavaScript on top

---

## When to use traditional SSR

- Content-heavy, SEO-critical sites
- Dynamic content per user or session
- When you want “just HTML” from the server and add JS only where needed

---

# 3. Single-page applications (SPAs) — Client-side rendering

Empty shell + JS; data and rendering in the browser

---

## What is a single-page application (SPA)?

- Server sends a **minimal shell**: e.g. `index.html` + one or more JS bundles
- **JS** fetches data (APIs) and **renders the UI in the browser**
- **Where HTML is created**: In the browser, by JavaScript (DOM APIs or a framework)

---

## SPA — Request flow (concept)

1. **Request** → server returns HTML shell + JS
2. **Browser** loads and runs JS
3. **JS** fetches data (e.g. from API)
4. **JS** renders (or updates) the DOM

One clear round-trip: shell → run JS → fetch → render.

---

## SPA — Pros

- **Rich interactivity**: No full page reloads; app-like UX
- **Server can be simple**: Static host + API; backend decoupled from UI
- **Single codebase** for UI logic (routing, state) in the client

---

## SPA — Cons

- **Slower first contentful paint**: User often sees blank or loading until JS runs and renders
- **SEO challenges** without extra work (crawlers may not run JS or see delayed content)
- **Dependency on JS**: No content if JS is disabled or fails

---

## When to use SPAs

- Dashboards and internal tools
- Apps behind login (SEO less critical)
- When you prioritize app-like UX and can accept slower first paint

---

# 4. SSR and SSG — Modern hybrid

Server (or build) produces HTML again; hydration restores interactivity

---

## What is the modern hybrid?

- **Full (or partial) HTML** is produced **off the client** — at request time (SSR) or at build time (SSG)
- The **same app** (or part of it) then **“wakes up” in the browser** — **hydration**
- **Where HTML is created**: On the server (SSR) or at build (SSG); then enhanced on the client

---

## SSR vs SSG

- **SSR (server-side rendering)** — server, **per request** → dynamic or personalized pages
- **SSG (static site generation)** — **build time** for known routes → blogs, docs, marketing (often called _prerender_ in frameworks)

---

## SSR: first load vs after

- **First load**: Server renders HTML and sends it → good first paint and SEO
- **After that**: **Client takes over** — navigation, interactivity without full server round-trips (like a SPA)
- **Examples**: Next.js, Nuxt, **Angular via `@angular/ssr`**, **Analog.js**

---

## SSG in this context

- HTML generated **at build** for known routes
- Same **conceptual** benefit as static HTML, but the HTML is **generated from app code** (components, routes)
- **Examples**: `@angular/ssr` prerender, **Analog.js** static site generation

---

## Hydration — what it is

- After the server (or build) sends HTML, the **framework’s JS runs in the browser**
- It **attaches event listeners and state** to the **existing DOM** instead of replacing it
- Result: the page becomes **interactive** (“making the page interactive”)

---

## Hydration — cost and evolution

- **Cost**: Typically the **full app JS** runs on the client to hydrate (can be heavy)
- **Partial hydration / islands**: Only parts of the page are hydrated; rest stays static (e.g. islands architecture) — a possible next step; we won’t go deep here

---

## Modern hybrid — Pros

- **Good SEO and first paint** (HTML is in the response)
- **App-like interactivity** after hydration
- **Flexibility**: Per-route choice of SSR vs SSG

---

## Modern hybrid — Cons

- **More complex**: Server + client, deployment and environment (server vs browser)
- **Server-only code** must not leak into the client bundle
- **Hydration bugs**: Mismatches between server-rendered HTML and client expectations

---

## Framework examples (hybrid)

- **Angular**: **@angular/ssr** — SSR and SSG; hydration when the client app boots.
- **Analog.js**: Full-stack **Angular meta-framework** — SSR and SSG; hydration on the client after first HTML load.

---

# 5. Wrap-up

---

## Recap

1. **Static HTML** — build time; simple, cacheable, no server
2. **Traditional SSR** — server per request; good SEO, dynamic data
3. **SPA** — client-side rendering; rich UX, SEO and first paint challenges
4. **Hybrid** — SSR/SSG + hydration; SEO + first paint + interactivity, more complexity

---

## When to choose what (short guide)

- Simple pages, docs, marketing → **Static** (or SSG)
- Content + SEO + dynamic per user → **Traditional SSR** (or modern SSR)
- App-like, behind login, dashboards → **SPA**
- SEO **and** rich interactivity → **Hybrid** (SSR/SSG + hydration)

Thanks — questions?
