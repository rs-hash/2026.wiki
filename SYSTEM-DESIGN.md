# Pillar 1 (R in R.A.D.I.O.).

1. Functional answers what the user can do, 
1. and Non-Functional answers how well it must hold up — jumping straight to budgets or math before naming the features leaves you sizing a system you haven't defined yet.

> Here is the clean, high-level checklist of every topic inside Functional and Non-Functional requirements so you can scan and run through them on any prompt before going deep.

# 1. Functional Requirements (What the System Does)

> These are the user-facing actions and rules. Cover them in 60–90 seconds so you lock scope early:
1. Core user journeys (MVP): The 3–4 actions the product cannot exist without (view/read, search/filter, create/edit/react, paginate/navigate).
1. Content & media types: Plain text, rich text (mentions, links, formatting), images, video, files, or live streams.
1. User roles & permissions: Viewer vs. author vs. editor vs. admin (what each role can see, edit, or delete).
1. Freshness & collaboration mode: Static snapshot, occasional refresh, live push updates, or multi-user simultaneous editing.
1. Edge & lifecycle states: Empty state, loading/skeleton state, partial failure, validation errors, undo/delete, and deep-linking to a specific item.
1. Explicit out-of-scope list: Adjacent features you deliberately park (auth/billing, ML ranking, video transcoding, admin moderation) unless the interviewer asks for them.

# 2. Non-Functional Requirements (How Well It Must Work)

> These are the quality attributes and constraints that drive every architecture, data, network, and optimization choice later:
1. Performance & responsiveness: Load speed, interaction smoothness, layout stability, and JS/asset payload limits.
1. Scalability & volume: Concurrent users, items per screen, session depth (memory/DOM growth over time), interaction burst rate, and telemetry volume.
1. Reliability & offline behavior: Slow/flaky network handling, retries without duplicate writes, cached read fallback, and offline write queues (if needed).
1. Device, browser & viewport support: Desktop vs. mobile web, low-end CPU/memory baseline, touch vs. mouse/keyboard, and responsive breakpoints.
1. Accessibility (a11y): Contrast, keyboard-only navigation, focus management, screen-reader announcements, text scaling, and reduced-motion support.
1. Internationalization (i18n) & localization (l10n): Translated strings, plurals, date/number/currency formatting, time zones, and RTL layouts.
1. Security & privacy: XSS protection, safe auth/session storage, CSRF/CORS boundaries, rate limiting, and isolating untrusted third-party content.
1. SEO & discoverability: Whether pages need search-engine indexing and link previews (public content) or sit behind login.
1. Observability & operability: Real-user metrics, error reporting, event batching/sampling, feature flags, and safe rollouts.


# 3. A — Architecture & High-Level Design

> Defines how HTML is produced, how code is split into modules, and how data moves between layers:
1. Rendering & delivery model: Where HTML builds and refreshes (CSR, SSR, Streaming SSR/RSC, SSG, ISR) and how interactivity attaches (full vs. selective/islands hydration).
1. UI zone & component tree sketch: Page regions (header, navigation, primary workspace, detail drawer/modal) and reusable design-system primitives.
1. Layer & data-flow separation: Separating route/data loaders, controller/business logic, state stores, and presentational views (MVC/MVVM adapted to modern apps).
1. Code & module boundaries: Organizing code by feature/domain vs. technical layer, enforcing one-way import rules, and deciding when micro-frontends are warranted.
1. React boundary design: Placing "use client" boundaries at interactive leaves, wrapping async panels in <Suspense>, and isolating failures with Error Boundaries.
1. Third-party isolation: Containing ads, analytics, maps, and untrusted embeds so they cannot block rendering or crash the app.

# 4. D — Data Model & Client State

> Defines the single source of truth on the client so updates stay consistent everywhere on screen:
1. Entity schema & normalization: Flat entity dictionaries (byId) plus ordered ID lists instead of deeply nested duplicated trees.
1. Rich & structured content types: Modeling mentions, links, formatting, and media metadata (width, height, alt) as typed nodes instead of raw HTML strings.
1. State ownership buckets: Keeping URL state, server cache, shared client UI state, Context config, and local leaf state strictly separate (plus derived values computed on render).
1. UI lifecycle state modeling: Representing idle, loading, success, empty, and error states (or finite state machines) without impossible flag combinations.
1. Browser persistence & caching tiers: Choosing among in-memory state, cookies, sessionStorage, localStorage, IndexedDB, and the Cache API.
1. Pagination & ordering strategy: Offset (page/limit), cursor (after/limit), or time-window bucketing, plus holding live arrivals behind a banner so scroll position never jumps.

# 5. I — Interface Definition & API Design

> Defines how the client and server communicate reliably across fast and flaky networks:
1. Transport protocol: HTTP/1.1, HTTP/2 multiplexing and header compression, and HTTP/3 (QUIC) behavior on lossy mobile links.
1. API style & contract shape: REST, GraphQL, or typed RPC/BFF endpoints, including request/response schemas and versioning.
1. Real-time & freshness channel: Short polling, long polling, Server-Sent Events (SSE), WebSockets, or WebRTC.
1. Data-fetching orchestration: Parallel render-as-you-fetch (route loaders / Server Components) vs. fetch-on-render waterfalls.
1. Mutation semantics & consistency: Optimistic vs. pessimistic writes, Idempotency-Key headers, rollback snapshots, retries with backoff and jitter, and offline outbox queues.
1. Error contract: Structured status codes (400, 401, 403, 404, 409, 429, 5xx) mapped to clear recovery actions.

# 6. O — Optimizations, Accessibility, i18n & Security

> Covers the mechanisms that keep the app fast, usable by everyone, and safe under untrusted input:
1. Network & asset delivery: Brotli vs. gzip compression, HTTP Cache-Control headers, route/interaction code splitting, tree shaking, prefetching, and responsive image/media delivery.
1. Runtime & rendering speed: Pagination vs. list virtualization vs. CSS content-visibility, compositor-only animations (transform/opacity), avoiding layout thrashing, and deferring non-critical scripts.
1. Input rate & race-condition control: Debouncing, throttling/requestAnimationFrame, IntersectionObserver/ResizeObserver, and AbortController + request sequence guards.
1. React rendering efficiency: Tree structure (pushing state down, children slots), stable list keys, useTransition/useDeferredValue, and targeted memoization.
1. Accessibility (a11y): Semantic HTML before ARIA, contrast, rem font scaling, keyboard navigation, focus traps/restoration, portals, useId(), roving tabindex, aria-live, and prefers-reduced-motion.
1. Internationalization (i18n): Externalized translations, ICU plurals, Intl date/number/relative-time formatting, UTC-to-local time zone conversion, and RTL CSS logical properties.
1. Security: XSS defense (auto-escaping, allowlist HTML sanitization, URL scheme checks, nonce CSP), HttpOnly/Secure/SameSite cookies + CSRF, CORS allowlists, rate limiting, and script integrity/sandboxing.

# 7. Production Operations & Team Guardrails (Lead Close)

> Covers how the system survives deploys, traffic spikes, and multiple engineers contributing over time:
1. Real-user telemetry: Core Web Vitals and API latency tracked at p50, p75, and p95, plus batched/sampled analytics events.
1. Error visibility: Unhandled error capture, React Error Boundary reporting, and uploaded source maps.
1. Safe rollouts & compatibility: Feature flags, staged rollouts, and keeping cached client state/API shapes compatible across deploys.
1. Automated CI guardrails: Bundle-size budgets, module-boundary lint rules, type checks, and automated accessibility checks.

