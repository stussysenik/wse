# WSE WRLD

> No clout. No hierarchy. Only Art.

Centralized platform for **Wholesome Era Crew** — a Brooklyn-based art collective. This repo is the home for the unified WSE digital ecosystem: website, market, auctions, events, and native apps.

## Repositories

| Repo | What | Stack | Status |
|------|------|-------|--------|
| **[wse](https://github.com/stussysenik/wse)** | Centralized platform (this repo) | Svelte 5 + Phoenix + Tauri | Starting |
| [wholesome-era-crew](https://github.com/stussysenik/wholesome-era-crew) | Original WSE app | Svelte 5 + Phoenix + Tauri | Working (17 pages, full API) |
| [auction-template](https://github.com/stussysenik/auction-template) | White-label auction platform | React + Rails + Phoenix | Working (MVP, real-time bidding) |
| [wse.world](https://www.wse.world) | Live website | External | Live |
| [breakdex-flutter](https://github.com/stussysenik/breakdex-flutter) | Breakdance trainer (separate product) | Flutter + Dart | Active |
| [breakdex-tauri](https://github.com/stussysenik/breakdex-tauri) | Breakdex Tauri experiment | Svelte 5 + Phoenix | Archived |

## The Stack Decision

### Evaluated Options

Through building breakdex (Tauri vs Flutter) and WSE (Svelte vs React), we tested multiple stacks side by side. Here's what we learned:

| Stack | Strengths | Weaknesses | Verdict for WSE |
|-------|-----------|------------|-----------------|
| **Svelte 5 + vanilla JS + JSDoc** | Tiny bundles, zero build complexity for types, real DOM, SEO-friendly, our design language | No native mobile APIs | **Winner for web + desktop** |
| React + TypeScript | Large ecosystem, good for complex state | Verbose, build complexity, TypeScript adds noise without value at our scale | Replaced by Svelte |
| Flutter + Dart | Best native APIs, one codebase for all mobile | Separate language (Dart), weak web (canvas blob), overkill for content sites | Only for breakdex (needs CoreML/AVFoundation) |
| Rails | Fast CRUD scaffolding | Redundant when Phoenix covers REST + real-time + admin | Replaced by Phoenix |

### Why Svelte + vanilla JS + JSDoc Is the Moat

- **No TypeScript.** JSDoc + `@ts-check` gives type safety in the editor without a build step, config files, or language complexity. For our codebase size, TypeScript adds friction, not value.
- **No framework bloat.** Svelte compiles to vanilla JS. No virtual DOM diffing, no runtime library. The browser runs our code, not a framework's code.
- **Real DOM.** Unlike Flutter web (canvas) or React (virtual DOM reconciliation), Svelte outputs real HTML elements. SEO works. Accessibility works. Browser DevTools work. Right-click works.
- **Custom design engineering.** We control every pixel with vanilla CSS + custom properties. No Tailwind utility soup, no component library defaults to override. The design IS the code.
- **Portable knowledge.** Vanilla JS + CSS + HTML is the web platform itself. It doesn't go out of style. Frameworks come and go; the platform stays.

### Why Phoenix/Elixir for Everything Backend

- **One backend, not two.** auction-template uses Rails + Phoenix. That's two servers, two languages, two ORMs for one product. Phoenix does everything Rails does (REST, CRUD, admin) PLUS real-time (WebSockets, Channels, GenServer).
- **The auction engine is already Phoenix.** GenServer state machines, per-auction processes, crash recovery, rate limiting — this is what Erlang/OTP was built for. 100K+ concurrent bidders on commodity hardware.
- **SQLite for dev, Postgres for prod.** Same Ecto schemas, same migrations. Portable local dev, robust production.
- **LiveView for admin.** No separate admin SPA. Server-rendered admin panels that share the same Ecto schemas as the API.

### Why Tauri for Desktop/Mobile

- **Same Svelte code.** The web frontend IS the desktop app. Tauri wraps it in a native window with access to filesystem, notifications, and system APIs.
- **Tiny binaries.** ~8MB vs Electron's ~150MB.
- **Mobile support.** Tauri 2 targets iOS and Android (maturing).

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                        WSE WRLD                            │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Svelte 5 + vanilla JS + JSDoc (one frontend)       │  │
│  │                                                      │  │
│  │  Site     Market    Auction    Events    Admin       │  │
│  │  pages    catalog   real-time  timeline  CRUD        │  │
│  │           + merch   bidding    + shows               │  │
│  └──────────┬───────────────────────────────┬───────────┘  │
│             │                               │              │
│        Vite build                     Tauri wrap           │
│        (web deploy)              (desktop + mobile)        │
│             │                               │              │
│  ┌──────────▼───────────────────────────────▼───────────┐  │
│  │  Phoenix/Elixir API                                  │  │
│  │                                                      │  │
│  │  REST endpoints    WebSocket Channels    LiveView    │  │
│  │  (products, artists,  (auction bidding,   (admin     │  │
│  │   events, sync)       live drops)         dashboard) │  │
│  │                                                      │  │
│  │  Stripe Connect ─── GenServer auction engine         │  │
│  │  (payments)          (state machine, anti-snipe,     │  │
│  │                       drop queues, rate limiting)    │  │
│  └──────────────────────────┬───────────────────────────┘  │
│                             │                              │
│  ┌──────────────────────────▼───────────────────────────┐  │
│  │  PostgreSQL (prod) / SQLite (dev)                    │  │
│  │  products, artists, events, shows, galleries,        │  │
│  │  auctions, bids, users, payments                     │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

## What Gets Merged Here

### From wholesome-era-crew (Svelte + Phoenix)
- All 17 pages (Home, Market, Roster, Gallery, Events, Archive, Shows, Admin, etc.)
- Design system (warm cream palette, DM Serif Display + Inter + Space Mono)
- Phoenix API (products, artists, events, shows, galleries, FAQs)
- Tauri config (desktop/mobile)
- Components (Nav, Footer, ProductCard, ArtistCard, Gallery, Marquee, Timeline, FaqItem)
- Offline-first data layer with static fallback

### From auction-template (Phoenix engine only)
- **Phoenix GenServer auction engine** — state machine, anti-snipe, drop queues, rate limiting, crash recovery
- **Ecto schemas** — auctions, bids, watchers, events
- **WebSocket channel handlers** — real-time bidding
- **Stripe Connect integration** — multi-party payouts
- **K-means++ color extraction** — per-artwork palette generation (port from Ruby to Elixir)

### NOT merged (dropped)
- Rails backend (replaced by Phoenix)
- React frontend (replaced by Svelte)
- TypeScript (replaced by JSDoc)
- Storybook (replaced by visual testing in-browser)

## Design System

The WSE design language is custom, not a framework:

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

Every component is vanilla CSS. No Tailwind. No component libraries. The design IS the engineering.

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
- Per-artwork color palette extraction
- White-label theming (CSS tokens swap the entire brand)

### Future
- Artist dashboard (manage own auctions, view sales)
- Merch drops with inventory queue system
- Event ticketing
- Mobile push notifications (Tauri)
- Analytics dashboard

## Lessons from Breakdex

Building breakdex across Tauri, Flutter, and Phoenix taught us:

1. **One codebase beats two.** Maintaining Tauri + Flutter doubled the work. WSE consolidates on Svelte + Phoenix.
2. **Phoenix replaces Rails.** REST + real-time + admin in one Elixir app. No need for a separate Ruby service.
3. **Google Drive for user media.** If WSE needs user-uploaded content (artist portfolios), Google Drive API (`drive.file` scope) costs $0 and users own their data.
4. **JSDoc > TypeScript for our scale.** Type safety without build complexity.
5. **Ship one thing.** Don't build five platforms. Build one and deploy it everywhere via Vite (web) + Tauri (desktop/mobile).

## Development

```bash
# Clone
git clone https://github.com/stussysenik/wse.git
cd wse

# Structure (planned)
wse/
├── web/          # Svelte 5 + vanilla JS + JSDoc
├── api/          # Phoenix/Elixir
├── desktop/      # Tauri config (wraps web/)
└── docs/         # Specs, vision, roadmap
```

## Links

- **Live site:** https://www.wse.world
- **GitHub:** https://github.com/stussysenik/wse
- **Collective:** Wholesome Era Crew, Brooklyn, NY
