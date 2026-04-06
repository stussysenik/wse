# WSE WRLD

> No clout. No hierarchy. Only Art.

Centralized platform for **Wholesome Era Crew** — a Brooklyn-based art collective. This repo is the home for the unified WSE digital ecosystem: website, market, auctions, events, and native apps.

## Repositories

| Repo | What | Stack | Status |
|------|------|-------|--------|
| **[wse](https://github.com/stussysenik/wse)** | Centralized platform (this repo) | Svelte + Rails + Phoenix + Tauri | Starting |
| [wholesome-era-crew](https://github.com/stussysenik/wholesome-era-crew) | Original WSE app | Svelte 5 + Phoenix + Tauri | Working (17 pages, full API) |
| [auction-template](https://github.com/stussysenik/auction-template) | White-label auction platform | Rails 8 + Phoenix + React | Working (MVP, real-time bidding) |
| [wse.world](https://www.wse.world) | Live website | External | Live |
| [breakdex-flutter](https://github.com/stussysenik/breakdex-flutter) | Breakdance trainer (separate product) | Flutter + Dart + GLSL | Active |
| [breakdex-tauri](https://github.com/stussysenik/breakdex-tauri) | Breakdex Tauri experiment | Svelte 5 + Phoenix | Archived |

## The Stack — Creative Engineering Platform

Every language does one job. No redundancy, no overlap.

| Language | What it does | Where |
|----------|-------------|-------|
| **JavaScript + JSDoc** | UI logic, DOM interaction, Svelte components | WSE frontend |
| **CSS + custom properties** | Layout, typography, design tokens, animation | WSE frontend |
| **GLSL** | WebGL shaders — grain, blur, glow, generative art, per-artwork ambient effects | WSE + Breakdex |
| **WGSL** | WebGPU compute — next-gen shaders, parallel processing (color extraction on GPU) | Future |
| **Ruby** | Rails admin, Stripe payments, CRUD, rapid prototyping | WSE backend |
| **Elixir** | Phoenix real-time, auction engine, WebSockets, GenServer state machines | WSE backend |
| **Rust** | Tauri native commands, WASM modules, performance-critical processing | WSE desktop/mobile |
| **Dart** | Flutter UI, state management, platform channel orchestration | Breakdex |
| **Swift** | iOS native plugins — CoreML, Vision, AVFoundation, ARKit | Breakdex (via Flutter) |
| **Kotlin** | Android native plugins — ML Kit, CameraX | Breakdex (via Flutter) |
| **SQL** | Postgres queries, Ecto schemas, ActiveRecord models | Both |

### Two Products, Shared Philosophy

```
WSE WRLD (content platform)          Breakdex (native training tool)
├── Svelte 5 + JS + JSDoc            ├── Flutter + Dart
├── CSS + GLSL shaders               ├── Skia/Impeller + GLSL shaders
├── Rails (admin) + Phoenix (RT)     ├── Phoenix API
├── Tauri (desktop/mobile)           ├── Native iOS/Android
└── Postgres                         └── SQLite + Postgres + Google Drive
```

Different frontends because different requirements. Same backend philosophy (Phoenix). Same design engineering approach (own every pixel, no framework defaults).

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                         WSE WRLD                             │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Svelte 5 + vanilla JS + JSDoc                        │  │
│  │                                                        │  │
│  │  CSS ── layout, typography, design tokens (95%)        │  │
│  │  SVG ── icons, graphics, data visualization            │  │
│  │  Canvas ── custom drawing, image manipulation          │  │
│  │  GLSL ── GPU shaders (grain, glow, generative art)    │  │
│  │                                                        │  │
│  │  Site    Market    Auction    Events    Admin           │  │
│  └────────┬──────────────────────────────┬────────────────┘  │
│           │                              │                   │
│      Vite (web)                    Tauri (desktop/mobile)    │
│                                         │                    │
│                                    Rust (native perf,        │
│                                     WASM, custom commands)   │
│           │                              │                   │
│  ┌────────▼──────────────────────────────▼────────────────┐  │
│  │                    BACKEND                             │  │
│  │                                                        │  │
│  │  Rails 8 ─── the "office"                             │  │
│  │  ├── Admin dashboard                                   │  │
│  │  ├── Product/Artist/Event CRUD                        │  │
│  │  ├── Stripe Connect payments                          │  │
│  │  ├── Magic link auth                                  │  │
│  │  └── K-means++ color extraction                       │  │
│  │                                                        │  │
│  │  Phoenix ─── the "arena"                              │  │
│  │  ├── GenServer auction engine (state machine)         │  │
│  │  ├── WebSocket channels (real-time bidding)           │  │
│  │  ├── Live drops (FIFO queue, anti-snipe)              │  │
│  │  ├── Rate limiting                                    │  │
│  │  └── REST API for Svelte frontend                     │  │
│  │                                                        │  │
│  │  Shared: PostgreSQL ── one database, clear ownership  │  │
│  │  Rails writes: users, artists, products, payments     │  │
│  │  Phoenix writes: auctions, bids, watchers, events     │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### Why Rails + Phoenix (Not One or the Other)

Rails and Phoenix do different things well. Use both:

| | Rails 8 | Phoenix |
|---|---|---|
| **Role** | The "office" — admin, CRUD, payments | The "arena" — real-time, auctions, live events |
| **Strength** | Convention over configuration, rapid scaffolding, Stripe ecosystem | Fault tolerance, 100K+ concurrent connections, GenServer |
| **Joy** | `rails generate scaffold` and ship | "Let it crash" — processes recover automatically |
| **Data** | Writes users, artists, products, payments | Writes auctions, bids, watchers, live events |

They share one Postgres database. Rails manages the catalog, Phoenix runs the auction. No duplication — clear ownership boundaries.

## The Rendering Stack

WSE doesn't just use CSS. It layers four rendering technologies:

```
GPU Shaders (GLSL)    → per-pixel effects, grain, glow, generative     (the signature)
Canvas 2D             → custom drawing, color palettes, particles       (the wow)
SVG                   → icons, illustrations, data viz, animations      (the graphics)
CSS                   → layout, typography, color, spacing, responsive  (the structure)
```

### How They Work Together in a Component

```svelte
<div class="product-hero" style="--artwork-color: {palette[0]}">
  <!-- GLSL: ambient glow shader from artwork's dominant color -->
  <canvas bind:this={glCanvas} class="ambient-bg"></canvas>
  
  <!-- CSS: layout and typography -->
  <h1 class="product-title">{product.name}</h1>
  
  <!-- SVG: custom price badge -->
  <svg class="price-tag">
    <path d="..." fill="var(--accent)" />
    <text>${product.price}</text>
  </svg>
  
  <!-- Canvas 2D: color palette strip from K-means extraction -->
  <canvas bind:this={paletteCanvas}></canvas>
</div>
```

CSS does 95% of the work. Shaders are the 5% that make WSE look like nothing else on the internet.

## What Gets Merged Here

### From wholesome-era-crew (Svelte + Phoenix)
- All 17 pages (Home, Market, Roster, Gallery, Events, Archive, Shows, Admin, etc.)
- Design system (warm cream palette, DM Serif Display + Inter + Space Mono)
- Phoenix API (products, artists, events, shows, galleries, FAQs)
- Tauri config (desktop/mobile)
- Components (Nav, Footer, ProductCard, ArtistCard, Gallery, Marquee, Timeline, FaqItem)
- Offline-first data layer with static fallback

### From auction-template
- **Rails 8 backend** — admin dashboard, Stripe Connect, magic link auth, CRUD, color extraction
- **Phoenix auction engine** — GenServer state machine, anti-snipe, drop queues, rate limiting, crash recovery
- **Ecto schemas** — auctions, bids, watchers, events
- **WebSocket channel handlers** — real-time bidding
- **White-label theming** — CSS token swap for per-collective branding

### Rebuilt in Svelte (replacing React + TypeScript)
- Auction room UI → Svelte component with Phoenix channel
- Gallery views → Svelte with CSS transitions
- Admin views → Rails admin stays, or migrate to Phoenix LiveView
- All TypeScript → JSDoc + `@ts-check`

## Design System

Custom. Not a framework.

```css
/* Core palette */
--bg: #FFF8E5;        /* warm cream */
--fg: #302E2E;        /* charcoal */
--accent: #EE5340;    /* warm red (CTAs) */
--accent2: #96B5A4;   /* sage green */
--accent3: #647B6E;   /* muted teal */

/* Typography */
--font-display: 'DM Serif Display', serif;  /* headlines */
--font: 'Inter', sans-serif;                 /* body */
--mono: 'Space Mono', monospace;             /* accents */
```

Every component is vanilla CSS + custom properties. No Tailwind. No component libraries. White-label ready — swap one CSS file to rebrand the entire platform for a different collective.

## Platform Features

### Now (from wholesome-era-crew)
- Product catalog with 6 categories (prints, originals, tie-dye, upcycled, capsules)
- Artist roster with bios and featured work
- Art show archive with galleries
- Monthly curated galleries
- Event timeline
- Community page
- Admin CRUD dashboard
- Desktop + mobile via Tauri
- Offline-first with static data fallback

### Next (from auction-template)
- Real-time auction bidding (timed, live drop, open, fixed price)
- Anti-snipe countdown extension
- Stripe Connect payments (artists keep 100% minus Stripe's 2.9%)
- Magic link authentication (passwordless)
- Per-artwork color palette extraction (K-means++ in CIELAB)
- White-label theming (CSS tokens swap the entire brand)
- GLSL ambient backgrounds (per-artwork GPU-rendered glow)

### Future
- Artist dashboard (manage own auctions, view sales)
- Merch drops with inventory queue system
- Event ticketing
- Mobile push notifications (Tauri)
- WGSL compute shaders (GPU-accelerated color extraction, replacing CPU K-means)
- Generative art backgrounds (shader-based, unique per artwork)

## Philosophy: Rails to Ship, Phoenix to Scale

Rails is the fastest path from idea to revenue. The IPO track record is unmatched — Shopify, GitHub, Airbnb, Coinbase, GitLab all shipped on Rails first and optimized later. Nobody ever IPO'd by picking the perfect stack. They IPO'd by shipping.

```
Day 1:     Rails — move fast, build fast, make money
Day 1000:  Rails + Phoenix — add real-time where Rails can't go
Day 10000: Optimize hot paths if needed (Rust, Go, whatever)
```

Rails covers 90% of what a product needs — CRUD, admin, payments, auth, background jobs, file uploads. Phoenix covers the 10% Rails genuinely struggles with — tens of thousands of persistent WebSocket connections, real-time state machines, fault-tolerant auction engines.

Don't choose. Use both. One Postgres, clear ownership, each doing what it's best at.

## Lessons from Breakdex

Building breakdex across Tauri, Flutter, and Phoenix taught us:

1. **Pick the frontend for the job.** Svelte for content platforms (real DOM, SEO, custom CSS). Flutter for native tools (CoreML, camera, video editing). Don't force one into the other's job.
2. **Rails + Phoenix > picking one.** Rails is joy for CRUD/admin/payments. Phoenix is power for real-time. Together they cover everything. One Postgres, clear ownership.
3. **Rails when you need to make money.** If Breakdex ever needs subscriptions or payments, reach for Rails — `pay` gem, Stripe, `devise`, done. Phoenix stays as the sync/real-time engine.
4. **JSDoc > TypeScript at our scale.** Type safety without build complexity. The `@ts-check` pragma gives us everything we need.
5. **Shaders are the visual moat.** CSS handles layout. GLSL handles the "how did they do that." Every other art platform uses the same CSS — nobody else is running custom fragment shaders.
6. **Ship one thing.** Don't build five platforms. Build one and deploy it everywhere via Vite (web) + Tauri (desktop/mobile).

## Development

```bash
git clone https://github.com/stussysenik/wse.git
cd wse

# Structure (planned)
wse/
├── web/          # Svelte 5 + vanilla JS + JSDoc + GLSL shaders
├── rails/        # Rails 8 (admin, payments, CRUD)
├── phoenix/      # Phoenix (real-time, auctions, API)
├── desktop/      # Tauri config (wraps web/)
├── shaders/      # GLSL/WGSL shader library (shared)
└── docs/         # Specs, vision, roadmap
```

## Links

- **Live site:** https://www.wse.world
- **GitHub:** https://github.com/stussysenik/wse
- **Collective:** Wholesome Era Crew, Brooklyn, NY
