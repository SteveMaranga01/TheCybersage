# Cybersage Architecture & Development Documentation

> **Live Production System:** [cybersage.dev](https://cybersage.dev)  
> **Brand & Engineering Practice:** Cybersage — Abakwe Carrington (Infrastructure & Systems Architect)  
> **Codebase:** `cybersage-v3`

---

## 1. Project Overview & Philosophy

Cybersage is a bespoke, high-performance portfolio and commercial agency platform engineered from the ground up for **Abakwe Carrington**. Rather than relying on boilerplate templates, third-party component libraries, or generic styling kits, every interaction, 3D transformation, shader effect, and security layer was engineered custom for this platform.

### Core Architectural Principles

1. **Hardware Acceleration over Main-Thread Overhead**: Interactions (such as custom cursor positioning and 3D rotations) bypass React's virtual DOM reconciliation loop, leveraging raw `requestAnimationFrame` and direct GPU transforms.
2. **Zero-Downtime Defensive Engineering**: Every external API call (GitHub statistics, Claude AI chat, Resend transactional emails) incorporates strict fallbacks, timeouts, caching, and rate-limiting protections.
3. **Adaptive Breakpoint Segregation**: Heavy scroll-jacking, 3D transforms, and pinning effects run strictly on desktop devices (`>= 768px` or `>= 1024px`). Mobile devices receive high-speed, native non-scroll-locked flows.
4. **Machine-Readable Discovery (AEO & GEO)**: Designed not only for traditional search engines (Google), but also for generative AI models (Perplexity, ChatGPT, Claude) through comprehensive Schema.org graphs and standardized `/llms.txt` specifications.

---

## 2. Technology Stack & Implementation Details

| Layer | Technologies Used | Implementation Details |
|---|---|---|
| **Core Framework** | Next.js 16.2.6 (App Router), React 19.2.4, TypeScript 5 | Server Components, Streaming SSR, React Compiler enabled, route handlers, dynamic OpenGraph generation |
| **Styling & Design Tokens** | Tailwind CSS v4, PostCSS, Custom Design Tokens | `@theme inline` tokens, Satoshi variable font, Instrument Serif, responsive clamping (`clamp()`) |
| **Motion & Scrubbing** | GSAP 3.15, ScrollTrigger, SplitText | Smooth scroll scrubbing, character-level 3D flip-up text reveals, pinning sequences, GSAP ticker integration |
| **UI Transitions & Physics** | Framer Motion 12.39 | Spring physics (`useSpring`, `useMotionValue`), magnetic button pulls, `AnimatePresence` modal and route reveals |
| **Typography & Micro-Animations** | Anime.js 4.4 | Scramble text engine (`scrambleText`) with randomized glyph perturbation and settle durations |
| **Smooth Scrolling** | Lenis 1.3 | Inertial smooth scrolling tied directly to GSAP ticker (`lagSmoothing(0)`), automatically disabled on mobile |
| **3D & WebGL Graphics** | Three.js 0.184, @react-three/fiber 9.6, @react-three/drei 10.7 | Canvas particle wavefield, wireframe torus knot geometry, real-time constellation distance networks |
| **Pure CSS 3D Transforms** | CSS 3D (`preserve-3d`, `rotateX`, `rotateY`, `translateZ`) | 16:9 rectangular prism (Cube) project showcase with dynamic face swapping buffer |
| **CSS Houdini & Shaders** | CSS `@property`, Mask Composite XOR | `@property` registered angles for smooth conic gradient rotation, hairline liquid metal borders, specular pointer reflections |
| **AI & Conversational Layer** | Anthropic SDK 0.98 (`claude-haiku-4-5-20251001`), Thinking-Orbs 0.3 | Streaming chat over chunked `ReadableStream`, prompt injection jailbreak guards, server-side payload limits |
| **Transactional Email** | Resend 6.12 | Server-side transactional email pipeline with embedded base64 brand assets and styled HTML templates |
| **External Telemetry** | GitHub REST API v3, GitHub Contributions API | Live commit activity, deduplicated event streams, 1-hour ISR (`next: { revalidate: 3600 }`) |
| **Security & Headers** | Custom Proxy/Middleware (`proxy.ts`), Content-Security-Policy | Cryptographic base64 UUID nonces, strict CSP, frame-ancestors locking, permission policies |
| **Hosting & Deployment** | Vercel Edge Network | Edge caching, analytics, `/pricing` multi-zone reverse proxy rewrites |

---

## 3. Directory & File Architecture

```
TheCybersage/
├── .git/                                # Version control history
├── marketing/                           # Brand collaterals and promotional PDF flyers
│   ├── Cybersage_Flyer.pdf
│   └── Cybersage_Flyer.png
├── public/                              # Static public assets (images, fonts, text)
│   ├── certificates/                    # Accredited diplomas and PDF credentials
│   ├── fonts/                           # Satoshi variable font binary files (.woff2)
│   ├── logo/                            # Client & brand vector logos
│   ├── projects/                        # High-resolution screenshots of shipped systems
│   ├── sage/                            # Favicons, Apple touch icons, brand marks
│   ├── llms.txt                         # AI search engine machine-readable summary
│   ├── llms-full.txt                    # Comprehensive context file for generative LLMs
│   ├── hero_vide_new.mp4                # 4K-rendered atmospheric hero loop
│   └── cybersage_og.png                 # Base social share image
├── src/
│   ├── proxy.ts                         # Edge security proxy: Nonce generation & CSP
│   ├── app/                             # Next.js App Router root
│   │   ├── api/                         # Backend route handlers
│   │   │   ├── chat/route.ts            # Claude AI streaming chat endpoint
│   │   │   ├── contact/route.ts         # Resend transactional email endpoint
│   │   │   └── github/route.ts          # GitHub activity & contribution grid proxy
│   │   ├── favicon.ico                  # Dynamic multi-resolution site icon
│   │   ├── globals.css                  # Global styles, Tailwind v4 theme, Houdini properties
│   │   ├── layout.tsx                   # Root HTML shell, fonts, JSON-LD Schema.org graph
│   │   ├── manifest.ts                  # PWA Web App Manifest definition
│   │   ├── not-found.tsx                # Custom branded 404 page with matrix scramble
│   │   ├── opengraph-image.tsx          # Dynamic SVG/Canvas OG image generator (Node.js runtime)
│   │   ├── page.tsx                     # Main client page layout orchestrator
│   │   ├── robots.ts                    # Dynamic robots.txt generation
│   │   └── sitemap.ts                   # Dynamic sitemap.xml generation
│   ├── components/                      # Bespoke React UI components
│   │   ├── AIAssistant.tsx              # Conversational recruiter modal with streaming AI
│   │   ├── About.tsx                    # Personal bio, animated statistics count-up
│   │   ├── Contact.tsx                  # Footer CTA, social links, contact modal dialog
│   │   ├── ContactCanvas.tsx            # Three.js constellation network with distance lines
│   │   ├── Credentials.tsx              # Accreditations, live GitHub grid, resume download
│   │   ├── CurrentlyBuilding.tsx        # Active live builds & technical previews (Wytnest, Orion)
│   │   ├── CustomCursor.tsx             # Zero-rerender dual-element hardware cursor
│   │   ├── FAQ.tsx                      # Accordion FAQ synced with FAQPage Schema
│   │   ├── Hero.tsx                     # Video card, scramble text, desktop pin-and-release
│   │   ├── HeroCanvas.tsx               # Three.js particle field & wireframe torus knot
│   │   ├── Marquee.tsx                  # Scroll-accelerated client logo carousel
│   │   ├── Navbar.tsx                   # Floating glass navigation with desktop mega-menu
│   │   ├── PageLoader.tsx               # 5-panel GSAP preloader with readiness tracking
│   │   ├── PricingPromo.tsx             # Architectural tier showcase with sticky pinning
│   │   ├── Process.tsx                  # 4-stage delivery methodology showcase
│   │   ├── Projects.tsx                 # Pinned 3D CSS prism & responsive mobile cards
│   │   ├── ScrollRevealText.tsx         # Word-by-word scroll-linked brightness ramp
│   │   ├── Services.tsx                 # Accordion breakdown of engineering capabilities
│   │   ├── Stack.tsx                    # Floating tech stack vocabulary & marquee
│   │   ├── StudioMarquee.tsx            # Infinite ticker of architectural keywords
│   │   ├── SystemsBlueprint.tsx         # Interactive layered architectural diagram
│   │   ├── TechTicker.tsx               # High-density technology stack ticker
│   │   └── Testimonials.tsx             # Client endorsement slider & proof points
│   └── lib/                             # Shared client utilities and hooks
│       ├── SmoothScroll.tsx             # Lenis + GSAP ScrollTrigger sync layer
│       ├── useIsMobile.ts               # Viewport breakpoint detection hook
│       ├── useReducedMotion.ts          # System accessibility motion preference hook
│       └── useSplitReveal.ts            # Character-level 3D flip-up GSAP SplitText hook
├── next.config.ts                       # Next.js configuration, caching headers, rewrites
├── package.json                         # Project dependencies and script declarations
├── postcss.config.mjs                   # PostCSS configuration for Tailwind v4
├── tsconfig.json                        # Strict TypeScript compilation options
├── vercel.json                          # Deployment overrides and redirect rules
└── README.md                            # Public repository guide and IP protections
```

---

## 4. Comprehensive File-by-File Breakdown

### Root & Configuration

* **`next.config.ts`**: Configures the Next.js engine with React Compiler enabled (`reactCompiler: true`), gzip/brotli compression, and image optimization (AVIF & WebP support). Defines cache-control headers:
  - 1-year immutable caching for `/fonts/`, `/logo/`, `*.woff2`, and `*.png`.
  - Dedicated CORS and caching headers for `/llms.txt` and `/llms-full.txt`.
  - Security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Permissions-Policy`).
* **`package.json`**: Declares dependencies spanning modern frameworks (Next.js 16, React 19), animation libraries (GSAP, Framer Motion, Anime.js, Lenis), 3D graphics (Three.js, React Three Fiber), and backend SDKs (Anthropic, Resend).
* **`tsconfig.json`**: TypeScript compiler setup configured for `ES2022`, strict type-checking, JSX preservation, and path aliasing (`@/*` -> `./src/*`).

### Edge & Routing (`src/proxy.ts` and `src/app/`)

* **`src/proxy.ts`**: The edge security gateway. Intercepts incoming requests, generates a cryptographically secure base64 UUID nonce, constructs a strict Content-Security-Policy (CSP), and injects both the CSP and `x-nonce` into request and response headers.
* **`src/app/layout.tsx`**: The master document shell. Imports `Instrument_Serif` via Google Fonts and Satoshi via local `@font-face`. Reads `x-nonce` from headers and injects a single comprehensive Schema.org `@graph` script containing `Person`, `Organization`, `WebSite`, `ProfilePage`, `FAQPage`, `ItemList`, and `SpeakableSpecification`.
* **`src/app/page.tsx`**: The root client entry point (`'use client'`). Coordinates the top-level state (preloader completion), mounts the `CustomCursor`, wraps the page tree in `SmoothScroll`, and sequentially renders every portfolio section. Includes a hidden crawler-friendly `<article>` for SEO.
* **`src/app/globals.css`**: The design system stylesheet. Declares CSS Houdini `@property` variables for `--beam-angle` and `--metal-angle`. Configures the Webkit mask composite XOR trick for metallic hairline borders, cursor-reactive specular highlights (`.metal-highlight`), and responsive heights for the projects section.
* **`src/app/opengraph-image.tsx`**: Server-side dynamic OpenGraph image generator using `next/og` on the `nodejs` runtime. Reads local brand logos and background textures via Node `fs.readFileSync`, embeds them as base64 data URIs, and renders a 1200x630 social share card.
* **`src/app/not-found.tsx`**: Custom branded 404 page featuring an Anime.js text scramble animation, status code display, and integrated `CustomCursor`.
* **`src/app/manifest.ts`**, **`robots.ts`**, **`sitemap.ts`**: App Router programmatic endpoints providing dynamic PWA manifest, crawl instructions, and canonical sitemaps.

### API Route Handlers (`src/app/api/`)

* **`src/app/api/chat/route.ts`**: Connects to the Anthropic API (`claude-haiku-4-5-20251001`). Enforces strict server-side validation: verifies allowed roles (`user`, `assistant`), caps history to the last 20 messages, truncates prompts over 1200 characters, and binds the model to a non-negotiable executive persona with prompt injection guards. Streams responses back as a chunked `ReadableStream`.
* **`src/app/api/contact/route.ts`**: Form submission pipeline using Resend. Reads local brand logos as base64 strings, validates input fields, formats an HTML email notification, and delivers messages directly to Carrington's inbox.
* **`src/app/api/github/route.ts`**: Live proxy fetching GitHub profile metrics, deduplicating consecutive push events, and querying the past year's contribution grid. Cached with Next.js ISR for 1 hour (`revalidate: 3600`).

### UI Components (`src/components/`)

* **`CustomCursor.tsx`**: High-performance dual-element cursor (inner dot + lagging ring). Directly manipulates DOM transforms for position, runs a `requestAnimationFrame` lerp loop for the trailing ring, and checks element boundaries (`[data-cursor]`, `[data-theme="dark"]`) to trigger variant animations.
* **`PageLoader.tsx`**: Curtain preloader featuring 5 vertical panels that slide upward in stagger via GSAP. Paces loading progress toward 90% while reading document readiness, instantly completing when `window.onload` fires.
* **`Hero.tsx`**: Cinematic hero section containing an atmospheric background video, Anime.js scramble text reveals for headline copy, and desktop-exclusive GSAP ScrollTrigger pinning that shrinks and dims the hero card as the user scrolls.
* **`HeroCanvas.tsx`**: Interactive Three.js canvas rendering a dynamic 2D sine-wave particle grid alongside a rotating wireframe `torusKnotGeometry`.
* **`Projects.tsx`**: Pinned 3D CSS prism showcase on desktop screens. Translates scroll progress into rotational Euler coordinates across a 16:9 prism. Implements `deriveFaceImages` with `SWAP_RADIUS` to swap project textures dynamically on cube faces. Degrades gracefully to clean vertical cards on mobile.
* **`SystemsBlueprint.tsx`**: Interactive architectural layer diagram replacing standard linear resumes. Features an SVG interactive progress track across 7 layers (Edge, Gateway, Services, Cache, Database, Access, Deploy) with principle breakdowns and verified production proofs.
* **`Credentials.tsx`**: Displays verified educational degrees, professional certifications with downloadable PDFs, a magnetic physics download button, and the live GitHub contribution grid with a pulsing status dot.
* **`AIAssistant.tsx`**: Floating AI conversational drawer. Includes dynamic prompt shuffle (`SUGGESTION_POOL`), an SVG goo metaball indicator (`feGaussianBlur` + `feColorMatrix`), and integration with `thinking-orbs`.
* **`Navbar.tsx`**: Floating glass navigation header with difference blend mode, scroll direction awareness, mobile accordion menu, and a desktop mega-menu with live project and service previews.
* **`Contact.tsx`**: High-conversion footer section featuring an interactive flip-reveal CTA, social links, full contact modal with status indicators, and an interactive background canvas.
* **`ContactCanvas.tsx`**: WebGL interactive constellation network. Points drift within a 3D bounding box; when points come within distance threshold (`THRESH2`), lines are generated and buffered directly into a GPU `lineSegments` attribute.
* **`Stack.tsx`**: Monochromatic typography showcase featuring seeded pseudorandom floating technical keywords placed in boundary zones to prevent hydration mismatches.
* **`Services.tsx`**: Interactive accordion presenting 5 core architectural service capabilities with custom expanding icons and technical keyword chips.
* **`Process.tsx`**: 4-stage methodology timeline (Discovery, Architecture, Build & Ship, Launch & Support) with hover previews and split-text reveals.
* **`Marquee.tsx`**: Scroll-reactive logo wall featuring real client marks. Speeds up when the page is scrolled and pauses when hovered.
* **`Testimonials.tsx`**: Client proof carousel featuring endorsements, client company logos, and verified deliverables.
* **`FAQ.tsx`**: Interactive accordion resolving commercial, remote, and technical questions. Mirrors `FAQPage` Schema.org data for SEO.
* **`PricingPromo.tsx`**: Dedicated engagement tier preview with desktop sticky headline pinning and a direct link to the `/pricing` deployment.
* **`StudioMarquee.tsx` & `TechTicker.tsx`**: High-density infinite marquees highlighting tools, languages, and protocols.
* **`ScrollRevealText.tsx`**: Editorial text lighting utility that illuminates paragraphs word-by-word via GSAP ScrollTrigger based on viewport scroll position.

### Utility Library (`src/lib/`)

* **`SmoothScroll.tsx`**: Integrates Lenis smooth scrolling with GSAP ScrollTrigger. Updates ScrollTrigger on every Lenis scroll event and binds Lenis updates to the GSAP ticker (`lagSmoothing(0)`). Disabled on mobile screens `< 768px`.
* **`useSplitReveal.ts`**: Custom hook wrapping GSAP `SplitText`. Splits text into individual characters and animates them with a 3D flip-up hinge (`rotateX: 90 -> 0`, `perspective: 800`). Automatically handles cleanups and respects `prefers-reduced-motion`.
* **`useReducedMotion.ts`**: React hook listening to the `(prefers-reduced-motion: reduce)` media query to disable heavy animations for accessible environments.
* **`useIsMobile.ts`**: Subscribes to window resize events to detect viewports below 768px.

---

## 5. Architectural Flowcharts & Diagrams

### A. Request & Security Middleware Lifecycle

```mermaid
flowchart TD
    Client["Client Browser Request"] --> Proxy["src/proxy.ts (Edge Middleware)"]
    Proxy --> GenNonce["Generate Base64 UUID Nonce"]
    GenNonce --> GenCSP["Construct Strict Content-Security-Policy"]
    GenCSP --> AttachHeaders["Inject CSP & x-nonce into Request Headers"]
    AttachHeaders --> Layout["src/app/layout.tsx"]
    
    Layout --> ReadNonce["Read x-nonce from Headers"]
    ReadNonce --> InjectScript["Inject Nonce into JSON-LD Schema Script"]
    InjectScript --> PageRender["src/app/page.tsx (Render Portfolio Shell)"]
    
    PageRender --> RouteChat["POST /api/chat (Claude AI Stream)"]
    PageRender --> RouteContact["POST /api/contact (Resend Email)"]
    PageRender --> RouteGitHub["GET /api/github (ISR Cached GitHub Activity)"]
```

### B. Custom Cursor Zero-Rerender Event Pipeline

```mermaid
flowchart LR
    subgraph DOMEvents ["DOM Event Dispatcher"]
        MouseMove["mousemove (Passive)"]
        MouseOver["mouseover (Element Bounds)"]
        MouseDown["mousedown / mouseup"]
    end

    subgraph DirectDOM ["Direct Hardware Layer (0% React Overhead)"]
        DotWrap["dotWrapRef.current.style.transform"]
        RingWrap["ringWrapRef.current.style.transform"]
        RAFLoop["requestAnimationFrame Lerp Loop"]
    end

    subgraph ReactState ["Selective React State"]
        SetVariant["setVariant (default / link / view / drag / hire / ask)"]
        SetDark["setIsDark (data-theme Inversion)"]
        SetClicking["setClicking (Spring Scale)"]
    end

    MouseMove --> DotWrap
    MouseMove --> RAFLoop
    RAFLoop --> RingWrap
    MouseOver --> SetVariant
    MouseOver --> SetDark
    MouseDown --> SetClicking
```

### C. Interactive 3D CSS Prism (Cube) & Scroll Engine

```mermaid
flowchart TD
    Scroll["User Scroll Delta (Window)"] --> Lenis["Lenis Smooth Scroll Engine"]
    Lenis --> GSAP["GSAP ScrollTrigger (pin: true, scrub: 1)"]
    GSAP --> Progress["Scroll Progress Normalized (0.0 to 1.0)"]
    
    Progress --> TransformCalc["getCubeTransform(progress)"]
    Progress --> SegmentCalc["sceneFromProgress(progress)"]
    
    TransformCalc --> CubeTransform["Apply rotateX / rotateY to Prism Container"]
    SegmentCalc --> ActiveFace["Determine Active Front Face Index"]
    
    ActiveFace --> BufferEngine["deriveFaceImages(stopIdx, SWAP_RADIUS=3)"]
    BufferEngine --> SwapCards["Mount/Unmount Images on 6 Prism Faces"]
    BufferEngine --> AnimateCard["AnimatePresence Slide Left/Right Project Card"]
```

### D. Claude AI Recruiter Assistant Streaming Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor User as Client Browser
    participant Comp as AIAssistant.tsx
    participant Route as /api/chat/route.ts
    participant Claude as Anthropic API (Claude Haiku)

    User->>Comp: Select suggestion or type message
    Comp->>Route: POST payload { messages }
    Route->>Route: Validate schema & sanitize roles
    Route->>Route: Truncate history (max 20) & chars (max 1200)
    Route->>Claude: Stream prompt + System Persona Lock
    Claude-->>Route: Return Chunked text_delta stream
    Route-->>Comp: Stream ReadableStream (Transfer-Encoding: chunked)
    Comp->>Comp: Ingest chunk via TextDecoder
    Comp-->>User: Render fluid paragraphs with MessageOrb
```

### E. Page Component Hierarchy

```mermaid
flowchart TD
    Root["RootLayout (layout.tsx)"] --> CustomCursor["CustomCursor"]
    Root --> PageLoader["PageLoader (5-Panel Curtain)"]
    Root --> SmoothScroll["SmoothScroll (Lenis + GSAP Provider)"]
    
    SmoothScroll --> Navbar["Navbar (Floating + Mega Menu)"]
    SmoothScroll --> Main["main (Content Tree)"]
    
    Main --> Hero["Hero (Video Card + Scramble + Pin)"]
    Hero --> HeroCanvas["HeroCanvas (R3F Particles + Torus Knot)"]
    Main --> TechTicker["TechTicker"]
    Main --> About["About (Bio + CountUp Stats)"]
    Main --> Projects["Projects (3D Prism Desktop / List Mobile)"]
    Main --> Marquee["Marquee (Client Wall + Scroll Acceleration)"]
    Main --> CurrentlyBuilding["CurrentlyBuilding (Wytnest / Orion)"]
    Main --> Stack["Stack (Floating Vocabulary + Monolith)"]
    Main --> Services["Services (Accordion Breakdown)"]
    Main --> Process["Process (4-Stage Delivery System)"]
    Main --> SystemsBlueprint["SystemsBlueprint (Interactive SVG Blueprint)"]
    Main --> Credentials["Credentials (Degrees + GitHub Grid)"]
    Main --> Testimonials["Testimonials (Endorsement Slider)"]
    Main --> FAQ["FAQ (Accordion + Schema Mirror)"]
    Main --> PricingPromo["PricingPromo (Sticky Tier Preview)"]
    Main --> StudioMarquee["StudioMarquee"]
    Main --> Contact["Contact (Flip CTA + Contact Modal)"]
    Contact --> ContactCanvas["ContactCanvas (R3F Constellation Network)"]
    
    SmoothScroll --> BackToTop["BackToTop (Scroll-triggered FAB)"]
    SmoothScroll --> AIAssistant["AIAssistant (Streaming Recruiter Drawer)"]
```

---

## 6. The Five Development Phases

```mermaid
flowchart LR
    P1["Phase 1: Genesis<br/>Scaffold, Preloader, AI Assistant"] --> P2["Phase 2: Mechanics<br/>Cursor Engine, Dynamic OG, Security"]
    P2 --> P3["Phase 3: Positioning<br/>Systems Architect Pivot, Process, Reviews"]
    P3 --> P4["Phase 4: Hardening<br/>Strict Nonce CSP, AEO/GEO, Hero Pin"]
    P4 --> P5["Phase 5: 3D & Polish<br/>3D CSS Prism, Liquid Metal, Mega-Menu"]
```

### Phase 1: Core Foundation & Identity (May 19–21, 2026)
* Initialized from Next.js App Router with TypeScript.
* Built the GSAP 5-panel page preloader (`PageLoader.tsx`) with readiness-driven progress tracking.
* Deployed the initial AI Recruiter Assistant powered by Claude Haiku.
* Built live GitHub integration with deduplicated push events and a contribution grid.

### Phase 2: Bespoke Interaction Mechanics (May 22 – June 2, 2026)
* Created `CustomCursor.tsx` to eliminate per-pixel React state updates by transitioning to direct DOM transforms and `requestAnimationFrame` lerping.
* Migrated domains to `cybersage.dev`.
* Engineered dynamic OpenGraph image generation (`opengraph-image.tsx`) on the Node.js runtime with base64 embedded brand marks.
* Implemented AI assistant guardrails against prompt injection and scope creep.

### Phase 3: Strategic Positioning & Conversion Engines (June 4 – June 26, 2026)
* Executed the brand positioning transition from "developer" to "Systems & Infrastructure Architect".
* Redesigned the Experience section with velocity skews and editorial layouts.
* Added `Testimonials.tsx`, `Process.tsx`, and `CurrentlyBuilding.tsx`.
* Added `/pricing` reverse-proxy routing in `next.config.ts` pointing to the Cybersage pricing deployment.

### Phase 4: Enterprise Hardening & Search Visibility (July 2026)
* Created `proxy.ts` middleware generating random UUID nonces for strict Content-Security-Policy headers.
* Overhauled SEO and AEO metadata: integrated Schema.org linked graphs, geo-targeting coordinates for Lagos, Nigeria (`NG-LA`), and standardized `/llms.txt` profiles.
* Engineered the desktop pin-and-release scroll transforms in `Hero.tsx`.

### Phase 5: 3D Engineering & Micro-Interactions (August – September 2026)
* Replaced the linear job history with the interactive `SystemsBlueprint.tsx`.
* Built the 16:9 3D CSS prism (Cube) project showcase with dynamic face swapping buffers in `Projects.tsx`.
* Implemented CSS Houdini `@property` conic gradients, XOR mask composition, and cursor-reactive liquid metal highlights in `globals.css`.
* Integrated `thinking-orbs` avatar into the AI Assistant.
* Added the mega-menu in `Navbar.tsx` and scroll-accelerated logo marquee in `Marquee.tsx`.

---

## 7. Performance, Accessibility & Engineering Guardrails

1. **Accessibility (`prefers-reduced-motion`)**:
   - Every major animation hook (`useReducedMotion`, `useSplitReveal`, `ScrollRevealText`, `Hero`, `Projects`) checks user accessibility settings.
   - When active, all GSAP pinning, scramble effects, 3D rotations, and Houdini edge animations are gracefully deactivated, rendering static, readable content immediately.
2. **Mobile Viewport Optimization**:
   - The Lenis smooth scroll engine automatically disconnects on viewports below 768px to preserve native iOS/Android momentum scrolling.
   - The desktop 3D CSS cube and scroll-jacking in `Projects.tsx` switch to native vertical cards (`MobileProjectCard`) on mobile devices.
3. **Cumulative Layout Shift (CLS) Prevention**:
   - All images use fixed aspect ratios with Next.js `<Image>` components and WebP/AVIF compression.
   - Font loading uses `next/font/google` for `Instrument_Serif` with `display: 'swap'` and self-hosted Satoshi variable `.woff2` files to prevent font flashing.
4. **Resilience to External API Failures**:
   - If the GitHub API hits rate limits (HTTP 403/429), `Credentials.tsx` catches the failure and displays a graceful fallback status without breaking the UI.
   - If Anthropic or Resend API keys are absent, endpoints return structured JSON errors that the client UI handles with informative user notices.
