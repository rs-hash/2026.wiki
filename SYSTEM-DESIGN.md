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


# R — Requirements & Scope (Lead Frontend System Design)

**`R` (Requirements) is where you take control of the room in the first 5 minutes—you define what the product does (Functional), prove which quality constraints actually shape the frontend (Non-Functional), and attach a small set of numbers that justify every decision you make later.**

The difference between Senior and Lead here is simple: a Senior asks *"What features do you want?"* and writes down a wish list. A Lead **proposes** a tight MVP, explains *why* each non-functional constraint matters mechanically, and gets fast confirmation so 40+ minutes stay open for Architecture, Data, APIs, and Deep Dives.

---

## 1. Functional Requirements — Deep Dive (90 seconds live)

Every frontend system design prompt breaks down into the same six functional categories. Walk through them quickly and **propose defaults** instead of turning the start of the interview into an interrogation.

1. **Core user journeys (the main loop)**
   * Identify the 3–4 actions that create value: **discover/read**, **narrow/find** (search, sort, filter), **act/mutate** (create, edit, react, save), and **move deeper** (paginate, open detail view).
   * *Lead habit:* Separate **must-have read flows** from **heavy authoring flows**. In a News Feed, reading + reacting + commenting is core; building a rich multi-file media editor is a separate 45-minute interview.
2. **Content & media shapes**
   * Pin down whether items are uniform (rows in a table) or mixed/variable-height (plain text, rich text with mentions/links, single image, multi-image carousel, embedded video, link preview cards).
   * *Why it matters later:* Uniform heights allow trivial fixed-size windowing (`index * rowHeight`). Variable heights force measured size caches (`ResizeObserver`), intrinsic media aspect ratios (`width`/`height`) to stop layout shift, and typed rich-text nodes instead of raw HTML.
3. **Roles, visibility & permissions**
   * Name who can view vs. create vs. edit/delete (anonymous visitor, signed-in member, owner/author, moderator/admin).
   * *Why it matters later:* Public anonymous views can be edge-cached (`s-maxage`) or statically generated; personalized or role-gated views need `private` caching and server-enforced authorization (client checks only hide buttons—never protect data).
4. **Freshness & collaboration mode**
   * Classify the prompt into one of four modes right away so you don't over-engineer:
     * **Snapshot / on-demand:** User refreshes or navigates (docs, order history).
     * **Soft real-time (seconds to minutes):** New items arrive behind a *"Show N new items"* banner so scroll position never jumps (feeds, dashboards).
     * **Low-latency push (sub-second, single author per record):** Messages and presence stream live (chat, notifications, live scores).
     * **Multi-writer collaborative:** Two people edit the same document/cell simultaneously (needs OT or CRDTs—only claim this when the prompt asks for it).
5. **Edge & lifecycle states**
   * Call out the states candidates forget until the UI breaks: **first-time empty state**, **no-search-results state**, **partial failure** (one widget fails while the rest of the page renders), **validation errors**, **undo / soft delete**, and **deep links** (opening a URL straight to item `#482` or comment `#19`).
6. **Explicit out-of-scope parking lot**
   * Name 3–4 adjacent systems you are intentionally skipping: authentication/signup flows, billing, ML ranking/recommendation logic, server-side video transcoding, and moderation tools.

---

## 2. Non-Functional Requirements — Deep Dive (2 minutes live)

Never recite all nine NFRs like a textbook. Pick the **4–5 that change the design** for the prompt in front of you, and state the exact mechanism each one triggers.

| NFR Category | Question to Answer | Design Consequence It Triggers |
| :--- | :--- | :--- |
| **Performance & responsiveness** | How fast must first content appear and respond to input? | Sets LCP (`<= 2.5s`), INP (`<= 200ms`), CLS (`<= 0.1`), and initial JS (`<= 170 KB` gzip/Brotli) budgets |
| **Scalability & session depth** | How many items live on screen and accumulate over 30 minutes? | Chooses pagination vs. `content-visibility: auto` vs. virtualization, plus cache eviction caps |
| **Reliability & offline tolerance** | What happens on subway drops, 500s, or double-clicks? | Picks read-only cache vs. IndexedDB mutation outbox, `Idempotency-Key`, and retry backoff |
| **Device & network baseline** | What is the slowest device we promise feels smooth? | Anchors design to mid-tier mobile CPU + 4G RTT (`~100–150ms`) instead of a desktop on fiber |
| **Accessibility (a11y)** | How do keyboard and assistive-tech users complete core flows? | Requires semantic HTML, WCAG 2.2 AA contrast (`4.5:1` text, `3:1` UI), focus restoration, `aria-live` |
| **Internationalization (i18n)** | Which languages, calendars, and reading directions ship? | Drives ICU message catalogs, `Intl` formatting, UTC storage, and RTL CSS logical properties |
| **Security & privacy** | Where does untrusted input or third-party code enter? | Enforces structured AST/sanitization, nonce CSP, `HttpOnly`/`SameSite` cookies, iframe sandboxing |
| **SEO & link previews** | Must search crawlers and chat apps read rendered HTML? | Pushes public routes to SSR/SSG/ISR instead of pure CSR |
| **Observability & operability** | How do we measure regressions without flooding telemetry? | Sets RUM percentiles (`p50`/`p75`/`p95`), batched event flushing, and sampling rates |

---

## 3. Client-Side Math — How to Pick Only Useful Numbers (90 seconds live)

Skip backend disk capacity unless asked. Do **at most three** quick calculations that directly defend an engineering decision you will make later:

* **JSON vs. media weight:**  
  `20 items × 1.5 KB JSON = 30 KB` raw (`~7 KB` compressed). One unoptimized photo is `150–400 KB`—proving immediately that **image sizing, codecs, and JS bundle size** beat micro-optimizing JSON field names.
* **Memory over a long session:**  
  `300 scrolled items × 40 DOM nodes = 12,000 live nodes`. One decoded `1200 × 800` RGBA bitmap uses `1200 × 800 × 4 bytes ≈ 3.84 MB` in RAM (`50` retained photos ≈ `192 MB`)—justifying responsive `srcset` sizing and virtualization/windowing.
* **Request or telemetry bursts:**  
  * *Input burst:* `6 keys/sec × 50,000 concurrent typers = 300,000 QPS` without debounce/cache—justifying `150–250ms` debounce, minimum query length, prefix caching, and `AbortController`.
  * *Event burst:* `1M DAU × 50 impressions/day = 50M events/day` (`~580/sec` avg, `3,000–5,000/sec` peak)—justifying client batching (flush every `5s`, at `20` events, or on `visibilitychange` via `navigator.sendBeacon`) plus `1–5%` sampling on non-error traces.

---

## 4. Ready-to-Use Opening Script (Adapts to Any Prompt)

1. **Functional:** *"For the MVP, I'll cover viewing `<items>`, searching/filtering, `<primary mutation>`, and deep-linking to a single item—including empty, loading, and partial-error states. I'll leave `<heavy adjacent system>` out of scope unless you'd like it included."*
2. **Freshness & roles:** *"I'll assume signed-in members with soft real-time updates—new items sit behind a banner instead of jumping the viewport—rather than simultaneous multi-user editing."*
3. **Non-Functional & baseline:** *"Our floor is a mid-tier Android device on 4G, targeting `LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1` at p75, WCAG 2.2 AA accessibility, and RTL-ready `Intl` localization."*
4. **Check-in (one sentence):** *"Before I sketch the architecture and state model, is there any constraint here—like offline editing or strict SEO—you want me to prioritize?"*

---

## 5. Three Mistakes That Cost Lead Points in `R`

* **Asking open-ended questions with no point of view:** Asking *"Should we support mobile? Should it be accessible? Should it be fast?"* wastes time—the answer is always yes. State them as defaults and move on.
* **Over-scoping into distributed systems:** Promising CRDT conflict resolution, full offline SQL sync, and multi-region WebSockets for a prompt that only needed cursor pagination and optimistic likes traps you in complexity you can't finish cleanly.
* **Dropping your budgets after minute 5:** If you promise `INP <= 200ms` in `R`, explicitly point back to it in `O` (for example, explaining why you split a heavy modal chunk or wrapped filter updates in `useTransition`).

# A — Architecture & High-Level Design (Lead Frontend System Design)

**`A` (Architecture) takes 10–15% of the round (6–8 minutes)—you choose where HTML is produced, sketch the page zones and data flow, draw module and React boundaries that let multiple engineers ship safely, and isolate third-party code so one bad script cannot take down the page.**

A Senior candidate draws boxes for `Header`, `Sidebar`, and `Feed`. A Lead explains **why** each box lives on the server vs. client, **which direction** dependencies are allowed to flow, and **what happens** when one panel is slow or throws at runtime.

---

## 1. Rendering & Delivery Model (90 seconds live)

Pick the rendering mode from two questions you already answered in `R`: **does this route need SEO or fast first paint**, and **how personalized or fresh is the HTML**?

| Strategy | Where HTML Builds | Strengths | Trade-offs | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **CSR** (Client-Side Rendering) | Browser after JS downloads and runs | Cheap static CDN hosting; smooth stateful transitions | Slower LCP on mid-tier mobile; weak SEO without pre-rendering | Auth-gated dashboards, editors, internal tools |
| **SSR** (Server-Side Rendering) | Origin/edge server on each request | Fast HTML arrival with fresh personalized content | Higher TTFB and server compute per view | Feeds, search results, logged-in storefronts |
| **Streaming SSR / RSC** | Server in progressive chunks | App shell and primary content paint before slow panels finish | Harder full-page CDN caching; stricter server/client serialization rules | Pages pairing fast core content with slower side widgets |
| **SSG** (Static Site Generation) | Build time | Fastest CDN TTFB; near-zero origin load | Full rebuilds break down at millions of routes | Docs, marketing pages, help centers |
| **ISR** (Incremental Static Regen) | Build time + timed/on-demand background refresh | CDN speed with bounded staleness | Short window where users see stale copy after edits | Product detail pages, news articles, public catalogs |

* **Hydration trade-off:** Full-page hydration attaches listeners across the whole tree before input settles, hurting `INP`. **Selective hydration** (via independent `<Suspense>` boundaries) and **islands architecture** hydrate visible and interacted regions first while leaving static chrome inert.

---

## 2. UI Zone Sketch & Unidirectional Data Flow (90 seconds live)

Keep the wireframe rough—4 to 5 boxes max—then trace one read and one user action end to end.

```text
+-------------------------------------------------------------------+
| Sticky Header: brand, global search, notifications, viewer menu   |
+---------------+-----------------------------------+---------------+
| Left Nav      | Primary Workspace                 | Context Rail  |
| (routes,      | - Filter / sort bar (URL state)   | (filters,     |
|  saved views) | - List / canvas / feed stream     |  trends, or   |
|               | - Pagination sentinel / banner    |  detail pane) |
+---------------+-----------------------------------+---------------+
```

Map classic **MVC** cleanly onto modern frontend layers so business logic never leaks into JSX:

```text
Route / Loader (starts parallel data + chunk fetches)
        |
        v
Controller / Application Layer (feature hooks, command handlers, retry & optimistic rules)
        |                                       ^
        v                                       | (dispatches user intent, never raw fetch)
Model / Client Store                            |
  - Server cache (normalized entities + TTL)    |
  - URL state (filters, sort, active item)      |
  - Ephemeral UI state (open modal, draft)      |
        |                                       |
        +-------------> View Layer -------------+
                        (pure presentational components + design-system primitives)
```

* **Why loaders beat mount-time fetches:** Starting API calls in the route loader (or Server Component) in parallel with JS chunks eliminates parent-to-child fetch waterfalls on 4G (`100–150ms` saved per avoided round trip).

---

## 3. Code & Module Boundaries (90 seconds live)

Organize code so 10–30 engineers can edit features in parallel without merge conflicts or circular imports.

| Pattern | Dependency Rule | Strengths | Trade-offs | Use When |
| :--- | :--- | :--- | :--- | :--- |
| **Technical layers** (`components/`, `hooks/`, `api/`) | UI -> hooks -> API | Zero setup on small apps | Files for one feature scatter across the repo; easy to create tangled imports | Prototypes and apps with `< 5` engineers |
| **Feature-sliced modules** (`features/feed/`, `entities/post/`, `shared/ui/`) | `app -> features -> entities -> shared` (strictly one-way) | Clear ownership per squad; lint rules block cross-feature coupling | Small intentional duplication between sibling features | Most production apps (`5–30+` engineers) |
| **Finite state machines** (`idle -> validating -> submitting -> error`) | Explicit state + event transition table | Makes impossible UI combinations (loading + error + success) unrepresentable | Extra upfront modeling for simple boolean toggles | Checkout, multi-step forms, uploads, auth |
| **Micro-frontends** | Independently built/deployed UI slices wired via shell router | Org-level deploy autonomy across separate release schedules | Duplicate bundles, shared design-system drift, cross-slice state seams | Large orgs where deploy coupling is the bottleneck |

* **Lead guardrail:** Enforce layer rules automatically with ESLint import boundaries (`no-restricted-imports` / dependency-cruiser) in CI—conventions written only in docs erode within a month.

---

## 4. React Boundary Design (60 seconds live)

Draw three explicit boundaries inside the component tree:

1. **Server vs. Client boundary (`"use client"`):** Keep data loading, markdown/AST parsing, heavy formatters, and secret access in Server Components. Push `"use client"` down to interactive leaves (search input, reaction button, drawer toggle). When a client wrapper needs server-rendered content inside it, pass it through `children` or named slots (`<FilterDrawer>{serverResults}</FilterDrawer>`) instead of importing the Server Component inside the client file.
2. **Streaming boundary (`<Suspense>`):** Wrap independent slow panels (recommendations rail, comment thread, analytics card) in separate `<Suspense>` boundaries with fixed-size skeletons matching final geometry so `CLS` stays `<= 0.1`.
3. **Failure boundary (`ErrorBoundary`):** Place an Error Boundary around every independent widget and route segment so a thrown render error degrades one card with a retry button instead of blanking the whole screen.

---

## 5. Third-Party & Untrusted Code Isolation (30 seconds live)

* **UI isolation:** Render ads, payment fields, maps, and untrusted user embeds inside `<iframe sandbox="..." loading="lazy">` with strict `allow` permissions and explicit `width`/`height` reservations.
* **Script scheduling:** Load analytics, chat widgets, and session-replay scripts after main hydration (`defer` or idle scheduling) so they never compete for the main thread during initial `INP`.
* **Compute isolation:** Move heavy client work (CSV parsing, search indexing, image resizing, diffing) into a **Web Worker** so the main thread keeps its `16.6ms` frame budget at 60Hz.

---

## 6. Ready-to-Use Transition Script

1. **Rendering:** *"Because this route needs fast first paint and personalized data, I'll use Streaming SSR with Server Components for the shell and initial slice, keeping `"use client"` on interactive leaves."*
2. **Layers & modules:** *"I'll structure the repo with feature-sliced modules and one-way imports (`app -> features -> entities -> shared`), keeping server cache separate from URL and local UI state so components stay thin."*
3. **Resilience:** *"Each secondary panel gets its own `<Suspense>` skeleton and Error Boundary, and any third-party embed runs in a sized, sandboxed `<iframe>`."*
4. **Check-in (one sentence):** *"Next I'll define the normalized client data model and state ownership—any area of this architecture you want to zoom in on first?"*

---

## 7. Three Mistakes That Cost Lead Points in `A`

* **Marking the root layout `"use client"`:** Ships data-fetching and formatting dependencies to every browser and erases the bundle budget (`<= 170 KB`) set in `R`.
* **Defaulting to micro-frontends for a single product team:** Introduces runtime duplication, shared-routing complexity, and inconsistent UX without solving an actual org-scale deploy bottleneck.
* **Drawing components without naming failure isolation:** Leaving out `<Suspense>` granularity, Error Boundaries, and third-party sandboxing signals you haven't operated a high-traffic page with flaky dependencies.


# D — Data Model & Client State (Lead Frontend System Design)

**`D` (Data Model) takes 15–20% of the round (8–10 minutes)—you design a single source of truth on the client so mutations never leave stale copies behind, split state into strict ownership buckets, choose the right browser storage tier, and pick a pagination model that stays stable under live updates.**

A Senior candidate pastes the backend JSON response straight into React state (`const [items, setItems] = useState([])`). A Lead normalizes shared entities, types rich content safely, prevents impossible UI flag combinations, and ties storage and pagination choices directly to the budgets set in `R`.

---

## 1. Entity Schema & Normalization (2 minutes live)

Nested API trees (`items[i].author.avatarUrl`) duplicate the same entity across dozens of cards. Updating a user's display name or toggling a reaction on a reshared item forces full-tree scans and creates drift when one copy updates and another does not.

Store **flat entity dictionaries (`Record<EntityId, Entity>`)** alongside **ordered lists of IDs**:

```ts
type EntityId = string;

type RichTextNode =
  | { type: 'text'; value: string }
  | { type: 'mention'; userId: EntityId; label: string }
  | { type: 'link'; href: string; label: string }
  | { type: 'hashtag'; tag: string };

interface MediaAsset {
  id: EntityId;
  url: string;
  width: number;
  height: number;
  alt: string;
  placeholder?: string; // Tiny blurhash / dominant color
}

interface UserEntity {
  id: EntityId;
  handle: string;
  displayName: string;
  avatarUrl: string;
}

interface ItemEntity {
  id: EntityId;
  authorId: EntityId;
  body: RichTextNode[];
  media: MediaAsset[];
  createdAt: string; // ISO-8601 UTC; format at display time with Intl
  reactionCount: number;
  viewerHasReacted: boolean;
  childCount: number;
}
```

* **When NOT to normalize:** Purely read-only, non-overlapping detail pages (such as a single static article or receipt) stay simpler as a keyed query document—normalize as soon as the same entity appears in multiple lists, drawers, or live updates.
* **Why `RichTextNode[]` beats raw HTML strings:** Server-parsed typed AST nodes let React render mentions, hashtags, and protocol-validated links as real components with automatic text escaping and zero raw HTML injection.
* **Why `width` and `height` sit on every `MediaAsset`:** The browser computes `aspect-ratio` before image bytes arrive, reserving exact vertical space and holding `CLS <= 0.1`.

---

## 2. State Ownership Buckets & React Tooling (2 minutes live)

Mixing remote server data, URL parameters, and ephemeral UI flags into one global store is the #1 cause of stale views and broken browser Back buttons. Assign every piece of state to exactly one owner:

| State Bucket | Examples | Primary Owner (Generic / React) | Re-render & Lifecycle Rule |
| :--- | :--- | :--- | :--- |
| **URL state** | Active tab, filters, sort order, search query, open item ID | Router path + query params | Shareable, bookmarkable, survives hard reload |
| **Server cache** | Entities, paginated lists, permissions, counts | Normalized cache (TanStack Query, RTK Query, Relay) | Keyed by query params; TTL + background revalidation |
| **Shared high-frequency UI** | Multi-select IDs, split-pane width, live socket buffer | External selector store (Zustand, Redux Toolkit, Jotai) | Atomic selectors re-render only subscribed leaves |
| **Low-frequency app config** | Theme, locale, time zone, viewer session metadata | Dependency injection / React Context (split state + dispatch) | Changes rarely; avoids waking every consumer on ticks |
| **Local leaf UI** | Dropdown open, hover state, unsaved input draft | Component state (`useState` / `useReducer`) | Co-located at the lowest component that needs it |
| **Derived values** | Filtered rows, subtotal, form validity, badge counts | Pure calculation during render (memoize only if costly) | Never mirrored into state via `useEffect` |

* **Lead guardrail:** Copying props or server responses into local `useState` and syncing them with `useEffect` introduces an extra render commit and silent drift when the upstream record refreshes.

---

## 3. UI Lifecycle State Modeling (60 seconds live)

Replace loose boolean clusters (`isLoading`, `isError`, `isEmpty`, `isRefetching` — `2^4 = 16` combinations, most invalid) with a **discriminated union** so impossible UI states fail at compile time:

```ts
type CollectionSlice =
  | { status: 'idle'; ids: []; nextCursor: null; hasMore: true; pendingNewIds: [] }
  | { status: 'loading-initial'; ids: []; nextCursor: null; hasMore: true; pendingNewIds: [] }
  | {
      status: 'ready' | 'loading-more';
      ids: EntityId[];
      nextCursor: string | null;
      hasMore: boolean;
      pendingNewIds: EntityId[]; // Buffered behind a "Show N new items" pill
      inlineError?: { code: string; retryable: boolean };
    }
  | { status: 'fatal-error'; ids: []; nextCursor: null; hasMore: false; pendingNewIds: []; errorCode: string };
```

* **Why `inlineError` sits inside `'ready'`:** If page 3 fails while pages 1–2 are already visible, keep the rendered items on screen and show a local retry button at the bottom instead of wiping the whole list with a full-page error state.

---

## 4. Browser Persistence & Caching Tiers (90 seconds live)

Match persistence to data sensitivity, payload size, and main-thread cost:

| Storage Tier | Typical Capacity | I/O & Data Format | Sent on HTTP Requests | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **In-memory JS** | Tab RAM budget (cap entry count / LRU) | Sync, JS objects | No | Active normalized store & view buffers |
| **Cookies** | `~4 KB` per cookie | Sync (`document.cookie`), strings | Yes (matching domain/path) | Auth tokens (`HttpOnly`, `Secure`, `SameSite=Lax`) |
| **`sessionStorage`** | `~5 MB` per origin | Sync (blocks main thread), strings | No | Single-tab multi-step form drafts |
| **`localStorage`** | `~5 MB` per origin | Sync (blocks main thread), strings | No | Tiny UI prefs (theme, density, collapsed rail) |
| **IndexedDB** | Large browser-managed quota | Async, structured clone / blobs | No | Offline read snapshots & mutation outbox queue |
| **Cache API** | Large browser-managed quota | Async, `Request` / `Response` pairs | No (Service Worker controlled) | App shell bundles & immutable static media |

* **Memory cap math from `R`:** Bound in-memory list caches (e.g., retain at most `300–500` records or evict off-window decoded media) so a tab left open all afternoon never balloons RAM. Include a `schemaVersion` integer on persisted IndexedDB records so deploys can wipe or migrate incompatible shapes cleanly.

---

## 5. Pagination & Live Ordering Strategy (90 seconds live)

| Strategy | Request Token | Strengths | Trade-offs | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Offset (`page`, `limit`)** | Skip `N` rows | Random jump to page `7`; simple query | Live inserts/deletes shift offsets, causing duplicates or skipped rows | Static admin tables, finite search catalogs |
| **Cursor (`after`, `limit`)** | Opaque token encoding `(sortKey, uniqueId)` | Stable traversal under live writes; fast index seek | Forward/backward only (no arbitrary page jump) | Infinite feeds, timelines, comment threads, chat |
| **Time window (`start`, `end`)** | Bounded UTC interval | Immutable historical windows cache cleanly at CDN | Uneven event density requires dynamic bucket splitting | Logs, telemetry charts, calendars |

* **Deduplication & scroll stability:** Deduplicate incoming IDs with a `Set` when appending a cursor page. Buffer newly pushed items in `pendingNewIds` and prepend them only when the user clicks the banner (or is already at `scrollTop === 0`), preventing sudden scroll jumps (`CLS <= 0.1`).

---

## 6. Ready-to-Use Transition Script

1. **Normalization:** *"I'll normalize shared records into flat `byId` maps and store ordered ID arrays per view so a single mutation updates every occurrence on screen."*
2. **State separation:** *"Filters and active item IDs live in the URL, remote records live in the server cache, and only ephemeral drafts and toggles stay in local component state—with derived values computed on render."*
3. **Pagination & persistence:** *"I'll use opaque cursor pagination anchored to `(createdAt, id)`, buffer live arrivals in `pendingNewIds` to protect scroll stability, and persist offline reads in versioned IndexedDB rather than synchronous `localStorage`."*
4. **Check-in (one sentence):** *"Next I'll define the transport, API contracts, and mutation consistency in `I`—anything in the state shape you want to adjust first?"*

---

## 7. Three Mistakes That Cost Lead Points in `D`

* **Using offset pagination on a live feed:** Immediately triggers duplicate cards when a single new item lands between page 1 and page 2.
* **Storing large JSON caches or auth tokens in `localStorage`:** Synchronous JSON serialization stalls the main thread (hurting `INP`), and readable tokens turn any XSS bug into instant session hijacking.
* **Duplicating server entities inside Zustand/Redux alongside a query cache:** Creates two competing caches that go out of sync after mutations or background refetches.


# I — Interface Definition & API Design (Lead Frontend System Design)

**`I` (Interface Definition) takes 15–20% of the round (8–10 minutes)—you pick the transport protocol, choose the API and real-time delivery model, prevent request waterfalls, guarantee safe retries on flaky connections, and map error codes to predictable UI recovery.**

A Senior candidate lists two REST endpoints (`GET /items` and `POST /items`). A Lead specifies **how bytes move over mobile networks**, **why one push channel fits better than another**, and **how duplicate writes or out-of-order responses are prevented**.

---

## 1. Transport Layer Comparison (60 seconds live)

Start at the wire layer because latency on a 4G mobile link (`~100–150ms` RTT) punishes extra round trips and head-of-line blocking:

| Protocol | Framing & Connections | Header Compression | Head-of-Line Blocking Behavior | Key Takeaway |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP/1.1** | Plain text; one active request per TCP connection (`~6` parallel connections per origin) | None (repeated cookies/headers every call) | Blocks at the **HTTP** layer per connection | Forces domain sharding and bundling workarounds |
| **HTTP/2** | Binary frames; multiplexed parallel streams over a single TCP connection | **HPACK** | Eliminates HTTP blocking, but one lost TCP packet still stalls all streams on that socket | Default baseline for APIs, assets, and SSE |
| **HTTP/3 (QUIC)** | Binary frames over UDP with independent streams (`0-RTT` / `1-RTT` handshake) | **QPACK** | Packet loss stalls **only** the affected stream | Strongest win on lossy cellular and roaming networks |

---

## 2. API Style & Real-Time Channel Selection (3 minutes live)

Match the read/write API and push channel to the freshness mode you locked down in `R`:

| Mechanism | Direction | Strengths | Trade-offs & Guardrails | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **REST + Cursor** | Request / response | Native HTTP/CDN caching (`ETag`, `Cache-Control`), simple status codes and debugging | Over-fetching or chained requests unless shaped by a BFF endpoint | Public reads, CRUD resources, paginated feeds |
| **GraphQL** | Request / response | Client picks exact fields across nested graphs; typed schema across web/iOS/Android | Harder edge caching on `POST`; enforce **persisted queries**, depth limits, and query cost caps | Multi-platform apps with distinct screen payloads |
| **RPC / tRPC** | Request / response | Shared end-to-end TypeScript contracts with low boilerplate | Couples client and server release cycle / monorepo | Full-stack TypeScript teams shipping together |
| **Short Polling** | Client interval | Stateless servers, cacheable responses, trivial operations | Empty responses drain mobile battery and inflate QPS | Low-urgency status checks (`30–60s` interval) |
| **Long Polling** | Held client request | Passes restrictive corporate proxies; near-real-time delivery | Reconnect churn and held server worker slots | Fallback when streaming connections fail |
| **SSE** (`EventSource` / streamed `fetch`) | Server -> client | Runs over HTTP/2 multiplexing; built-in `Last-Event-ID` resume | One-way only (writes still use HTTP `POST`/`PUT`/`DELETE`) | New-item banners, notifications, live counters, AI token streaming |
| **WebSockets** | Full duplex | Lowest per-message framing overhead for high-rate two-way messages | Stateful sockets, sticky load balancing, heartbeat pings, idle RAM cost | Chat, multiplayer presence, live trading boards |
| **WebRTC** | Peer-to-peer (UDP/SRTP) | Sub-100ms media and data channels | Requires signaling server + STUN/TURN relays for NAT traversal | Voice/video calls, screen sharing |

* **Hybrid pattern Leads call out:** Pair **REST/GraphQL** for initial pages and mutations with **SSE** for one-way server notifications—save stateful WebSockets strictly for interactive two-way sessions.

---

## 3. Concrete Endpoint & Event Contracts (2 minutes live)

Write out two crisp contracts—one paginated read and one idempotent mutation—so the interviewer sees how your Data Model (`D`) plugs directly into the wire format:

```http
GET /v1/feed?cursor=eyJ0cyI6MTc2NjM3OTIwMCwiaWQiOiJwXzkxIn0&limit=20 HTTP/1.1
Accept: application/json
```

```json
{
  "items": [
    {
      "id": "p_90",
      "authorId": "u_14",
      "body": [
        { "type": "text", "value": "Shipped the new table view with " },
        { "type": "mention", "userId": "u_22", "label": "@maya" }
      ],
      "media": [
        {
          "id": "m_7",
          "url": "https://example.com",
          "width": 1200,
          "height": 800,
          "alt": "Benchmark chart comparing render times"
        }
      ],
      "createdAt": "2026-12-21T22:10:00Z",
      "reactionCount": 18,
      "viewerHasReacted": false,
      "childCount": 3
    }
  ],
  "entities": {
    "users": {
      "u_14": {
        "id": "u_14",
        "handle": "dev_sam",
        "displayName": "Sam",
        "avatarUrl": "https://example.com"
      }
    }
  },
  "pageInfo": {
    "nextCursor": "eyJ0cyI6MTc2NjM3NTAwMCwiaWQiOiJwXzcxIn0",
    "hasMore": true
  }
}
```

```http
POST /v1/items/p_90/comments HTTP/1.1
Content-Type: application/json
Idempotency-Key: 9f4c2a10-6b2e-4f1a-9a3b-1c8e7d4f2011

{ "body": "Looks super clean on mobile." }
```

* **Why return side-loaded `entities.users`:** The client merges referenced users directly into its normalized `entities.users` dictionary in a single round trip without issuing `N+1` profile requests.
* **Why `Idempotency-Key` is mandatory on writes:** Generate a UUID once when the user submits. If a tunnel drops the response and the client retries, the server recognizes the key and returns the original created comment instead of posting a duplicate.

---

## 4. Data-Fetching Orchestration & React Integration (60 seconds live)

* **Eliminate waterfalls:** Trigger route data fetches in parallel with code chunks (**render-as-you-fetch** via route loaders or Server Components + `<Suspense>`) instead of waiting for nested components to mount and fire sequential `useEffect` calls.
* **Cancel stale reads:** Pass `AbortController.signal` into every query driven by user input (search, filter, tab switch) and guard state writes with a monotonic request ID or query key so slow earlier responses never overwrite newer results.
* **Optimistic vs. pessimistic writes:**
  * **Optimistic (`useOptimistic` or query-cache `onMutate`):** Apply low-risk, reversible updates immediately (reactions, bookmarks, list reorder), retain the previous snapshot, and roll back with a retry action if the server rejects.
  * **Pessimistic:** Keep an explicit submitting state until server confirmation on irreversible, financial, or inventory-locked writes (checkout, transfers, permission revocation).

---

## 5. Error Contract & Retry Policy (60 seconds live)

Return a consistent JSON envelope (`{ "error": { "code": "...", "message": "...", "retryable": true, "requestId": "..." } }`) and wire status codes to distinct UI actions:

| Status Code | Meaning | Client Behavior |
| :--- | :--- | :--- |
| `400` / `422` | Invalid input or validation failure | Never retry; map field errors inline next to the offending inputs |
| `401` | Expired or missing session | Single-flight token refresh (deduplicate concurrent refreshes); redirect to sign-in if refresh fails |
| `403` / `404` | Forbidden or missing resource | Never retry; render explicit permission or not-found state without leaking private existence |
| `409` | Version or state conflict (e.g., stale edit) | Fetch latest server version and prompt user to review/merge rather than silently overwriting |
| `429` | Rate limited | Honor `Retry-After` header; pause background polling and apply exponential backoff with jitter |
| `5xx` / network drop | Transient server or connectivity failure | Retry idempotent `GET`s and keyed mutations (`2–3` attempts, exponential backoff + random jitter, e.g., `400ms -> 900ms -> 2.1s`); queue offline low-risk writes in IndexedDB |

---

## 6. Ready-to-Use Transition Script

1. **Transport & API:** *"Over HTTP/2 and HTTP/3, I'll serve cursor-paginated reads via REST with side-loaded normalized entities, paired with a lightweight SSE stream for new-item notifications instead of keeping stateful WebSockets open for passive browsing."*
2. **Waterfalls & writes:** *"Route loaders kick off initial fetches alongside code chunks to avoid waterfalls. Low-risk mutations update optimistically with a client-generated `Idempotency-Key` and snapshot rollback on failure."*
3. **Resilience:** *"Only transient `5xx` and network drops auto-retry with exponential backoff and jitter, while `429` honors `Retry-After` and `401` shares a single in-flight refresh promise."*
4. **Check-in (one sentence):** *"Next I'll dive into `O`—network/runtime performance, accessibility, internationalization, and security—any API edge case you want to stress-test first?"*

---

## 7. Three Mistakes That Cost Lead Points in `I`

* **Defaulting to WebSockets for one-way notifications:** Pays sticky load-balancer, heartbeat, and idle-memory costs when HTTP/2 SSE solves the requirement natively.
* **Retrying mutations without an `Idempotency-Key`:** Turns a brief mobile packet drop into duplicate comments, orders, or charges.
* **Retrying every failed status code blindly:** Hammering `400`, `403`, or unthrottled `429` responses amplifies outages and wastes user battery.

# O — Optimizations, Accessibility, i18n & Security (Lead Frontend System Design)

**`O` takes 35–40% of the round (15–20 minutes)—this is where you redeem every budget you promised in `R` (`LCP <= 2.5s`, `INP <= 200ms`, `CLS <= 0.1`, initial JS `<= 170 KB`, WCAG 2.2 AA, RTL i18n, and XSS/auth safety) by naming the exact browser mechanism and its trade-off.**

A Senior candidate rattles off buzzwords (*"lazy load, debounce, memoize, add ARIA, sanitize HTML"*). A Lead ties each optimization to **the bottleneck it removes** (network bytes, main-thread blocking, layout/paint cost, RAM growth, assistive-tech operability, or untrusted input boundaries).

---

## 1. Network & Asset Delivery (4 minutes live)

* **Compression strategy:** Pre-compress static JS, CSS, and SVG artifacts at build time using **Brotli** (higher compression ratio than gzip, zero runtime CPU hit). For dynamic API JSON responses, use fast **gzip** or low-level Brotli (`level 4–5`) so server CPU does not spike under peak QPS.
* **HTTP caching tiers:**

| Asset Class | `Cache-Control` Header | Why |
| :--- | :--- | :--- |
| Content-hashed JS / CSS / fonts | `public, max-age=31536000, immutable` | Filename hash busts cache on deploy; zero revalidation round trips |
| Public, non-personalized API reads | `public, s-maxage=30, stale-while-revalidate=120` | CDN serves warm responses instantly while refreshing in the background |
| Personalized / authenticated API reads | `private, no-store` | Prevents shared CDNs or proxies from leaking one user's payload to another |

* **Bundle discipline (holding `<= 170 KB` compressed):**
  * Split bundles by **route** and by **heavy interaction** (rich composer, lightbox modal, chart library, code editor).
  * Enforce pure ESM named imports (`sideEffects: false` in package metadata) so bundler tree shaking drops unused exports.
  * Prefetch likely next-route chunks on link hover/focus or viewport entry (`<link rel="prefetch">`) only when `navigator.connection?.saveData` is false.
* **Media delivery (solving the `3.84 MB` decoded bitmap math from `R`):**
  * Serve `AVIF` / `WebP` through an image CDN resized to container breakpoints via `srcset` and `sizes` so mobile never downloads desktop-width bitmaps.
  * Put `fetchpriority="high"` (and omit `loading="lazy"`) on the single above-the-fold **LCP** image; apply `loading="lazy"` and `decoding="async"` below the fold.
  * Reserve exact layout boxes with `width`, `height`, and CSS `aspect-ratio` so images never shift content (`CLS <= 0.1`).

---

## 2. Runtime, Rendering & React Speed (5 minutes live)

### Scaling Large Lists & DOM Weight

| Technique | Mechanism | Strengths | Trade-offs | Use When |
| :--- | :--- | :--- | :--- | :--- |
| **Pagination** | Render `20–50` items per view | Tiny DOM, native browser Find (`Ctrl+F`) works out of the box | Extra click to move between pages | Tables, search catalogs, admin lists |
| **CSS `content-visibility: auto`** | Browser skips layout and paint for off-screen nodes | Keeps real DOM intact (`Ctrl+F` works), near-zero JS | Needs `contain-intrinsic-size` estimate to stop scrollbar jumps | Medium streams (`100–1,000` items) |
| **Windowing / Virtualization** | Mount only visible viewport rows + overscan buffer | Constant live DOM node count even at `100k` rows | Dynamic heights require a measured size cache (`ResizeObserver`); breaks native `Ctrl+F` | Huge feeds, logs, data grids |

### Browser Frame Budget (`< 16.6ms` at 60Hz)
* **Compositor-only animations:** Animate `transform` and `opacity` exclusively. Animating `height`, `top`, `left`, or `margin` forces layout reflow and repaint across sibling elements.
* **Avoid layout thrashing:** Never alternate DOM style writes and geometric reads (`getBoundingClientRect()`, `offsetHeight`) inside a loop—batch all reads before writes, or read dimensions asynchronously from `ResizeObserver`.
* **Defer non-critical scripts:** Load analytics, chat widgets, and secondary embeds after initial hydration (`defer` or `requestIdleCallback`) so they never contend with early taps (`INP <= 200ms`).

### Input Rate & Race-Condition Controls
* **Debounce (`150–250ms`):** Wait until bursty events pause before firing (search typeahead, draft autosave).
* **Throttle / `requestAnimationFrame`:** Cap execution to once per interval or paint frame (drag handles, canvas pan/zoom). Prefer `IntersectionObserver` over raw `scroll` listeners for infinite-scroll sentinels and impression tracking.
* **Batched telemetry:** Buffer impression and interaction events in memory and flush every `5s`, at `20` events, or on `visibilitychange` via `navigator.sendBeacon` so background tab closes still deliver without spawning one HTTP request per card.

### React Rendering Efficiency (In Order of Leverage)
1. **Push fast state down** into the smallest leaf component that reads it (typing, hover, timer ticks).
2. **Lift expensive trees up via `children` slots** so stateful wrappers (drawers, scroll containers) keep the same element reference and skip re-rendering heavy subtrees.
3. **Use stable domain `key`s (`item.id`)**—never array indices on lists that insert, reorder, filter, or delete.
4. **Separate urgent input from heavy renders:** Use `useTransition` for interruptible state updates (switching tabs, applying heavy filters) and `useDeferredValue` when passing a fast-changing value into a costly child you don't control.
5. **Memoize selectively (`React.memo`, `useMemo`, `useCallback`)** only around measured hot spots (such as virtualized rows receiving stable callbacks), or rely on the React Compiler where enabled.

---

## 3. Accessibility & Internationalization (3 minutes live)

### Accessibility (WCAG 2.2 AA)
* **Semantics before ARIA:** Use native `<header>`, `<nav>`, `<main>`, `<article>`, `<button>`, and `<a href>` first; native controls already provide keyboard activation, focusability, and role exposure.
* **Contrast & typography:** Meet `4.5:1` contrast for normal text and `3:1` for large text and UI boundaries in both light and dark themes (`prefers-color-scheme`). Size typography in `rem` so user font-size preferences scale cleanly without clipping containers.
* **Keyboard & focus management:** Keep logical `Tab` order and visible `:focus-visible` rings; render dialogs/menus via React `createPortal` to escape parent `overflow: hidden` / stacking contexts while trapping focus inside and restoring focus to the trigger element on `Escape`/close. Use roving `tabindex` inside composite widgets (tabs, toolbars, reaction pickers).
* **Screen readers & motion:** Wire reusable form controls with `useId()` (`htmlFor`, `aria-describedby`), announce async state changes (loaded items, saved comments, inline errors) via `aria-live="polite"`, keep interactive touch targets comfortable (`>= 24x24` CSS px WCAG 2.2 floor, `44x44` on mobile), and honor `prefers-reduced-motion: reduce`.

### Internationalization (i18n) & Localization (l10n)
* Externalize UI copy into lazy-loaded locale bundles with **ICU MessageFormat** for plurals and gender (never concatenate translated sentence fragments).
* Format dates, relative times, numbers, and currencies with native `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, and `Intl.NumberFormat`—converting stored UTC ISO-8601 timestamps to the viewer's time zone at render time.
* Write layout styles with **CSS logical properties** (`margin-inline-start`, `padding-inline`, `inset-inline-end`, `text-align: start`) so Arabic and Hebrew (`dir="rtl"`) mirror automatically without maintaining duplicate stylesheets.

---

## 4. Security — Defense in Depth (3 minutes live)

| Threat | Primary Control | Secondary Layer |
| :--- | :--- | :--- |
| **XSS (Cross-Site Scripting)** | Render typed `RichTextNode[]` AST via React auto-escaping; avoid `dangerouslySetInnerHTML` and untrusted JSX prop spreading (`{...userObj}`) | Allowlist HTML sanitizer (`DOMPurify`) when HTML is unavoidable; allow only `https:`/`http:` URL schemes (block `javascript:`/`data:`); nonce-based **CSP** without `unsafe-inline` |
| **Session theft & CSRF** | Store session tokens in `HttpOnly`, `Secure`, `SameSite=Lax` cookies (never `localStorage`) | Anti-CSRF token + strict `Origin`/`Referer` validation on state-changing requests |
| **Cross-origin data leak (CORS)** | Explicit `Access-Control-Allow-Origin` allowlist | Never pair wildcard `*` with `Access-Control-Allow-Credentials: true` |
| **Abuse / DDoS bursts** | Edge/gateway token-bucket rate limits returning `429` + `Retry-After` | Client exponential backoff with jitter + minimum input thresholds |
| **Compromised third-party code** | `<iframe sandbox>` for embeds/ads | Subresource Integrity (`integrity` hash) on external static CDN scripts |

---

## 5. Ready-to-Use Transition Script

1. **Delivery & runtime:** *"To hit `LCP <= 2.5s` and `INP <= 200ms`, I'll serve Brotli-compressed immutable bundles under `170 KB`, size responsive `AVIF`/`WebP` images with `fetchpriority="high"` on the hero media, virtualize long lists with `ResizeObserver` height caching, and wrap heavy filter updates in `useTransition`."*
2. **Accessibility & i18n:** *"Components build on semantic HTML, `rem` type, `useId()` wiring, portal focus restoration, `aria-live="polite"` announcements, `Intl` formatting, and CSS logical properties for RTL."*
3. **Security:** *"Typed AST rendering plus nonce CSP and protocol allowlisting block XSS, while `HttpOnly`/`SameSite=Lax` cookies and gateway rate limits protect sessions and endpoints."*
4. **Check-in (one sentence):** *"To wrap up, I'll cover Production Operations and Team Guardrails so we can measure regressions and ship safely—any area in `O` you'd like to go deeper on first?"*

---

## 6. Three Mistakes That Cost Lead Points in `O`

* **Memoizing everything reflexively:** Wrapping trivial components in `React.memo` and `useCallback` adds comparison overhead and code clutter when pushing state down or using `children` slots solves the re-render cleanly.
* **Using virtualization without mentioning dynamic heights or `Ctrl+F`:** Stating the trade-off (and when `content-visibility: auto` is enough) separates real production experience from memorized advice.
* **Treating security as "React escapes everything":** Interviewers probe directly for `href="javascript:..."`, `dangerouslySetInnerHTML`, third-party scripts, and tokens stored in `localStorage`.

# Production Operations & Team Guardrails (Lead Frontend System Design Close)

**The final 3–5 minutes of a 45-to-60-minute round are where you separate Lead from Senior—you prove you can detect regressions on real devices, roll out risky changes without breaking cached clients, and encode your architecture rules into CI so a growing team cannot drift.**

A Senior candidate stops as soon as the boxes, state shape, and optimizations are on the board. A Lead closes with **how this system behaves six months after launch**, when five squads ship daily and a mid-tier phone hits a slow release.

---

## 1. Real-User Monitoring (RUM) & Telemetry Discipline (90 seconds live)

Synthetic Lighthouse runs on a fast CI runner catch gross mistakes, but they never see real cellular packet loss, browser extensions, or a 30-minute scrolled tab. Track **field telemetry at `p50`, `p75`, and `p95`**—never averages, which hide slow tails on mid-tier hardware.

| Signal Category | Exact Metrics to Capture | Segment / Tag Dimensions | Alert Trigger Example |
| :--- | :--- | :--- | :--- |
| **Core Web Vitals** | `LCP`, `INP`, `CLS` (plus `TTFB` to split origin vs. client time) | Route template, device memory bucket, connection type, release SHA | `p75 INP > 200ms` or `p75 LCP > 2.5s` for 15 minutes post-deploy |
| **API & push health** | Latency (`p50`/`p75`/`p95`), status buckets (`4xx`, `429`, `5xx`), SSE reconnect rate | Endpoint template (never raw IDs), region | `5xx` rate `> 1%` or sudden spike in `429` throttling |
| **Long-session health** | JS heap snapshots (where supported), live DOM node count, dropped animation frames | Session duration (`< 2m`, `2–15m`, `> 15m`), list depth | Rising `INP` or memory growth after `> 200` scrolled items |
| **Business funnel health** | Primary interaction success rate, optimistic rollback rate, empty-state rate | Feature flag variant, locale, auth state | Optimistic rollback rate jumps above baseline (`> 0.5%`) |

* **Volume control (closing the loop from `R`):** Keep cardinality bounded (tag by route pattern `/items/:id`, never by raw `itemId` or `userId`). Batch non-error analytics in memory (flush every `5s`, at `20` events, or on `visibilitychange` via `navigator.sendBeacon`) and sample routine performance traces (`1–5%`), while capturing **100% of fatal errors and failed mutations** with rate caps per session so one looping bug cannot flood ingestion bills.

---

## 2. Error Visibility & Actionable Debugging (60 seconds live)

* **Layered capture:** Hook global `window.addEventListener('error')`, `window.addEventListener('unhandledrejection')`, and React `ErrorBoundary` `componentDidCatch` into one reporter tagged with `releaseSha`, `route`, `featureFlag` state, and the failing API `requestId` from `I`.
* **Private source maps:** Upload source maps during CI directly to the observability platform tied to the exact build SHA, and **strip public `.map` files from CDN output** so stack traces resolve to exact TypeScript lines without publishing source bundles.
* **Noise filtering:** Drop or bucket known third-party browser extension errors and aborted navigation fetches (`AbortError` from intentional `AbortController` cancellation) so on-call engineers never get paged for expected behavior.

---

## 3. Safe Rollouts & Cross-Deploy Compatibility (60 seconds live)

Browsers keep old tabs open for hours or days while new deploys land on the CDN. Treat every release as **two client versions talking to the backend at the same time**:

1. **Staged delivery & kill switches:** Gate major features behind server-evaluated feature flags (`internal -> 1% -> 10% -> 50% -> 100%`) with automated rollback if `p75` Web Vitals or error rates breach thresholds. Keep a client kill switch for high-risk widgets (live stream banner, rich embed renderer) that degrades cleanly to static fallback without a redeploy.
2. **Expand-and-contract API changes:** Add new fields optionally first, ship the frontend reading the new shape with fallback to the old shape, and remove deprecated fields only after old client versions drain from RUM telemetry.
3. **Chunk-mismatch recovery:** When a user navigates inside an hours-old tab and a lazy-loaded route chunk returns `404` after a deploy, catch the dynamic import failure and prompt (or perform once, guarded by a `sessionStorage` flag to prevent reload loops) a clean document reload to pick up the new manifest.
4. **Persisted cache versioning:** Bump `schemaVersion` on IndexedDB stores and offline mutation queues whenever record shapes change; either run a deterministic migration function or clear stale read snapshots while preserving un-synced user mutations.

---

## 4. Automated CI Guardrails for Multi-Team Scale (60 seconds live)

Architecture rules written only in a wiki decay as deadlines hit. Enforce the contracts from `R` through `O` automatically on every pull request:

| Guardrail | Tool / Mechanism | What It Protects |
| :--- | :--- | :--- |
| **Bundle-size budget** | CI bundle analyzer gate per route chunk | Blocks PRs that push initial compressed JS past `170 KB` without explicit review |
| **Module-boundary lint** | ESLint import restrictions / dependency graph check | Enforces one-way `app -> features -> entities -> shared` imports from `A` |
| **Strict type & API contract checks** | TypeScript strict mode + generated schema types (OpenAPI / GraphQL) | Catches breaking backend field renames at build time instead of runtime |
| **Accessibility checks** | Automated DOM/axe assertions in component tests + keyboard smoke flow | Catches missing accessible names, duplicate IDs, and broken dialog focus early |
| **End-to-end critical path** | Playwright smoke suite on throttled mobile viewport | Verifies initial load, cursor pagination, optimistic write + rollback, and offline error recovery |

---

## 5. Ready-to-Use Closing Script (Final 2 Minutes)

1. **Observability:** *"Post-launch, I'd track `LCP`, `INP`, and `CLS` at `p50`, `p75`, and `p95` segmented by route pattern, device tier, and release SHA, while batching routine events via `sendBeacon` and sampling non-error traces at `1–5%` so observability costs stay flat."*
2. **Rollout safety:** *"Because stale browser tabs outlive deploys, we'll ship behind staged feature flags with a widget kill switch, handle lazy-chunk `404`s with a single guarded reload, and version IndexedDB schemas so upgrades never drop queued user writes."*
3. **Team guardrails:** *"Finally, I'd lock our budgets into CI—route bundle limits, one-way module import lint rules, generated API types, and a throttled mobile smoke test—so the team keeps these guarantees as the codebase grows."*

---

## 6. Three Mistakes That Cost Lead Points in the Close

* **Reporting averages instead of percentiles:** Saying *"We'll monitor average load time"* hides the slow `p75`/`p95` mobile tail you anchored your entire design around in `R`.
* **Logging raw `AbortError`s or unbounded route labels:** Turns intentional race-condition cancellations into alert noise and explodes telemetry cardinality.
* **Assuming every user refreshes immediately after a deploy:** Ignoring stale lazy-chunk `404`s, dual API shapes, and versioned IndexedDB records is the classic gap between designing on a whiteboard and owning production traffic.
