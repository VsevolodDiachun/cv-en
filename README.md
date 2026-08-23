# Vsevolod Diachun

**Full-Stack Web Developer** · React · Next.js · TypeScript · Node.js · Linux/DevOps

Ukraine · [vsev.diachun2002@gmail.com](mailto:vsev.diachun2002@gmail.com) · +380 (68) 05 35 395
[GitHub](https://github.com/VsevolodDiachun) · [LinkedIn](https://www.linkedin.com/in/vsevolod-diachun-1ab826206/)

---

## Profile

Full-stack developer with commercial experience since 2023. I specialise in Next.js (App Router, SSR/SSG, Server Components) and TypeScript — from public portals with localisation and accessibility requirements to internal corporate CRMs and admin panels. In parallel I administer production servers and hosting infrastructure, so I cover the full cycle: from UI to server configuration and hardening. Background in cybersecurity.

---

## Technical Skills

**Frontend** — TypeScript, JavaScript, React 19, Next.js 16 (App Router, Server Components, Server Actions, SSR/SSG/ISR, streaming), Vite, TanStack Query, Zustand, Redux Toolkit, React Hook Form + Zod, next-intl, Leaflet, NextAuth, MUI / MUI X, Headless UI, Tailwind CSS, SASS, list virtualisation, PWA / Service Workers, responsive layout, WCAG 2.1 AA / EN 301 549

**Backend** — Node.js, Express, NestJS, PHP/Laravel, REST API, WebSocket, authentication and sessions, Stripe

**Databases** — MySQL, PostgreSQL, Prisma ORM, migrations

**Mobile** — React Native, Expo, NativeWind, Reanimated, Gesture Handler

**DevOps / Infrastructure** — Linux (Ubuntu), Nginx, Docker Compose, CI/CD (GitHub Actions), automated deployment, aaPanel, CloudPanel, Cloudflare, SSL/acme.sh, DNS, VPS deployment, bash automation, iptables

**Other** — Git/GitHub, SEO and technical optimisation, performance tuning

---

## Experience

### Full Stack Web Developer — SWIT (Site Web IT)

*Ternopil, Ukraine · November 2023 — present*

- Full development cycle for web applications: from architecture and UI to backend, deployment and maintenance.
- Development of commercial projects on Next.js + TypeScript, working with SSR and server-side logic.
- Integration of REST APIs, third-party services and payment systems.
- Production environment setup: Linux, Nginx, Docker, Cloudflare, SSL.
- Building CI/CD pipelines: automated build, linting and type checks on every pull request, deployment to staging and production with rollback support.
- Diagnosing and resolving production errors, deployment issues and server configuration problems.

---

## Key Projects

**Ternopil Travel** — multilingual tourism portal for the Ternopil region
`Next.js 16 (App Router, SSR/streaming) · React 19 (React Compiler) · TypeScript · Tailwind CSS v4 · Leaflet · NextAuth v5 · TanStack Query`
Built solo from scratch: ~80k lines of TypeScript, 57 routes, 130 commits. Public side — locations, tours, routes, guides, events, blog, reviews, global search; CMS — CRUD for 20 entities with a role-based access model (denials take precedence over grants) and a media library.

- Localisation in three languages (uk/en/pl) with next-intl, static generation per locale and middleware-based routing.
- Interactive Leaflet map with server-side filtering, marker clustering and state synchronised through the URL.
- Forms with react-hook-form + zod (a shared validation schema for the client and Server Actions), server state on TanStack Query.
- Performance: streaming with Suspense, incremental revalidation via cache tags, image optimisation through `next/image`.
- Technical SEO: dynamic per-locale sitemaps and robots, hreflang, JSON-LD structured data (`TouristAttraction`, `Event`), OpenGraph images.
- CI/CD: automated build, linting and type-check on every push, `jsx-a11y` and axe checks in the pipeline, automated deployment.
- Work on bringing the public side in line with WCAG 2.1 AA / DSTU EN 301 549:2022: semantic landmarks, focus and modal management, ARIA patterns, a palette reworked for contrast, `jsx-a11y` in CI.

**Molokia** — B2B/HoReCa platform for a Ukrainian dairy brand
`Next.js (App Router, Server Components) · TypeScript · SSR/ISR · next-intl · MySQL · Prisma · Tailwind CSS`
Multi-region localisation with phone validation for several countries, OTP authentication, web push via Service Worker, two-way CRM integration, dynamic sitemap.

- Accessibility pipeline (eslint-plugin-jsx-a11y, axe-core in CI) in line with DSTU EN 301 549.
- Handling state across server and client: cookie vs. localStorage in Server Components, lazy tab initialisation to avoid repeated requests.
- End-to-end UTM parameter propagation and browser cache control via HTTP headers at the Nginx level.

**Internal CRM / admin systems (NDA)** — corporate management panels for internal use
`React 19 · TypeScript · Vite · TanStack Query · Zustand (immer + persist) · React Hook Form · React Router · MUI X · Headless UI · react-virtualized · Axios · Tailwind CSS · PWA`
Large SPAs with a modular feature-sliced architecture: fully typed API contracts, server state on TanStack Query with invalidation and optimistic updates, client state on Zustand with filters synced to the URL. Token authentication with axios interceptors and centralised error handling, role-based access at the router level, virtualised tables with batch operations, multi-build configuration for several white-label versions from a single codebase, PWA with an auto-update service worker. Product details under NDA.

**Bank Store / Account Offer Module** — module for working with banking products
`Next.js · TypeScript · MUI · MUI X Charts`
Complex component architecture, analytical charts, reusable components, backend API integration.

**MonBlanche** — mobile e-commerce application for the European market
`React Native · Expo · TypeScript · NativeWind · React Query`
Navigation, animations (Reanimated), gesture handling, responsive UI.

**E-PROFI** — job-search web application for the energy sector (Ministry of Education and Science of Ukraine)
`Next.js · Server Auth · Redux Toolkit · TypeScript`

**Telegram Bot (Lurely)** — bot for an online store
`Node.js/Express · React · Redux Toolkit · TypeScript · node-telegram-bot-api · MySQL`

**Web server and hosting infrastructure administration** — maintaining hundreds of domains on aaPanel/CloudPanel
`Ubuntu · Nginx · Cloudflare · acme.sh · bash`
Bulk server and domain management through bash scripts (batch operations on configs, automated SSL issuance and renewal, dry-run and idempotency); reverse proxy setup and real IP restoration behind Cloudflare; Nginx and firewall hardening (iptables, ssl_reject_handshake, default 444); troubleshooting file permission and Git-based deployment issues on production servers.

**Educational Courses** — 8 original courses on web development and cybersecurity, published on GitHub.

---

## Education

- **Master's Degree, Cybersecurity** — Ternopil Ivan Puluj National Technical University, 2023–2024
- **Bachelor's Degree, Cybersecurity** — Ternopil Ivan Puluj National Technical University, 2021–2023
- **Associate Degree, Computer Science** — Technical Vocational College of TNTU, 2017–2021

---

## Languages

Ukrainian — native · English — B1 (actively improving with a tutor)

---

## Soft Skills

Independent problem solving · working with large codebases · systematic approach and attention to detail · fast adoption of new technologies · focus on code quality and maintainability
