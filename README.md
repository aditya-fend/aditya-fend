<p align="center">
  <img src="assets/hero.svg" alt="Aditya Tri Susanto — Frontend Engineer" width="100%">
</p>

<p align="center">
  <a href="https://aditya-fend.vercel.app"><img src="https://img.shields.io/badge/PORTFOLIO-aditya--fend.vercel.app-1F6FEB?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=E6EDF3" alt="Portfolio"></a>
  <a href="mailto:adityafend@gmail.com"><img src="https://img.shields.io/badge/EMAIL-adityafend@gmail.com-3FB950?style=flat-square&labelColor=0D1117&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## 01 — About Me

Computer Science student at **Universitas An Nuur**, based in **Grobogan, Indonesia (GMT+7)**. I'm a **Frontend Engineer** building accessible, responsive interfaces with **React, TypeScript, and Tailwind CSS** — design tokens, reusable components, explicit UI states, and visual QA down to the pixel. I verify behavior with Vitest, Playwright, and axe-core, and I also work full-stack when a product needs the backend behind the interface.

**Open to remote frontend opportunities (GMT+7).**

---

## 02 — Frontend Stack

<p align="center">
  <img src="assets/stack.svg" alt="Frontend stack: React, Next.js, TypeScript, Tailwind CSS, Storybook, Playwright, axe-core, Git" width="100%">
</p>

- **Frontend** — React 19, Next.js 16 (App Router), Astro 7, TypeScript (strict), Tailwind CSS 4, HTML5/CSS3
- **Design Systems & UI** — design tokens, reusable components, Storybook, Base UI, shadcn/ui, Lucide, CSS variables, light/dark themes, 8px grid, contrast ratios
- **Accessibility** — semantic HTML, ARIA, keyboard navigation, focus trap and return, aria-live, skip links, visible focus, `prefers-reduced-motion`, axe-core
- **Testing & Delivery** — Vitest, Playwright + axe, Node.js test runner, ESLint, Prettier, Git/GitHub, GitHub Actions CI, Vercel
- **Backend when needed** — Python (FastAPI), Go (chi, pgx), PostgreSQL, Prisma, MySQL

---

## 03 — Featured Projects

### Clinical Intake UI — Accessible Component Library (featured)

<p align="center">
  <a href="https://clinical-intake-ui.vercel.app"><img src="https://img.shields.io/badge/LIVE_APP-clinical--intake--ui.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live app"></a>
  <a href="https://clinical-intake-storybook.vercel.app"><img src="https://img.shields.io/badge/STORYBOOK-storybook.vercel.app-FF4785?style=flat-square&labelColor=0D1117&logo=storybook&logoColor=white" alt="Storybook"></a>
  <a href="https://github.com/aditya-fend/clinical-intake-ui"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/clinical--intake--ui-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
</p>

A governed clinical-intake component library and operations console: consent capture, escalation, review states, audit trail, and a multi-step intake wizard.

- **Component system** — 10+ reusable React components with explicit state contracts (Button, form fields, ConsentModal, EscalationBanner, AuditLogViewer, IntakeForm, Toast, Skeleton, EmptyState) and Storybook stories covering every state.
- **Design tokens** — single source of truth (`design-tokens.json` → CSS variables for light/dark), with every semantic color pair contrast-checked at 4.5:1 for text and 3:1 for UI.
- **Accessibility** — zero serious or critical axe-core violations across 3 routes and 10 stories at desktop and mobile viewports; focus trap and focus return, aria-live status, labelled controls, responsive down to 320px.
- **Verification** — 125 Vitest tests and Playwright + axe-core E2E on Chromium and mobile-chrome; a Zod-validated API route returns field-level 422 errors.

`Next.js 15` · `React 19` · `TypeScript` · `Tailwind CSS 4` · `Storybook 8` · `Vitest` · `Playwright` · `axe-core`

---

### AltBoard — Accessible Alternatives Directory

<p align="center">
  <a href="https://altboard-five.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-altboard--five.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://altboard-five.vercel.app/case-study/"><img src="https://img.shields.io/badge/CASE_STUDY-card%20rebuild%20notes-1F6FEB?style=flat-square&labelColor=0D1117" alt="Case study"></a>
  <a href="https://github.com/aditya-fend/altboard"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/altboard-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
</p>

A fast, accessible alternatives directory built with **Astro 7, React 19 islands, and Tailwind CSS 4**.

- **Static-first** — product detail pages ship zero JavaScript (9.0 KB transfer); only the filter board and submit form hydrate.
- **Complete states** — URL-synced search, category, and sort filters; live result count; empty state with reset; light/dark tokens.
- **Accessible form** — labelled fields, `aria-invalid`, linked errors, focus on the first invalid field, and a demo success state.
- **Card case study** — card design rebuilt from an AltHunt board card in plain HTML/CSS first, with before/after screenshots and deliberate deviations documented.
- **Verification** — 14 Vitest tests; 0 axe-core violations across 32 light/dark checks from 320 to 1280px; Lighthouse 100/100/100/100 (mobile and desktop lab runs).

`Astro 7` · `React 19` · `TypeScript 6` · `Tailwind CSS 4` · `Vitest` · `Playwright` · `axe-core`

---

### RELAYOPS — Cold-Chain Logistics Operations Dashboard

<p align="center">
  <a href="https://relayops-ten.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-relayops--ten.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://github.com/aditya-fend/relayops"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/relayops-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
</p>

Frontend-only operations demo built with **Next.js 16 (App Router), React 19, and TypeScript (strict)**. It focuses on shipment tracking, URL-synchronized filters and list state, incident monitoring with guarded status transitions, investigation notes and owner assignment, a synthetic audit timeline, and a responsive application shell with reusable UI components.

- **Shipments** — searchable/filterable list with URL-synced state
- **Incidents** — workflow demos (status transitions, notes, owner assignment)
- **Audit timeline** — synthetic event history for traceability
- **Quality** — semantic landmarks, skip link, mobile drawer, labelled controls, keyboard navigation, visible focus, loading/empty/error states, 21 passing unit tests

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Base UI` · `Lucide`

---

### YO AI Labs Portfolio — Spec-Driven UI

<p align="center">
  <a href="https://yo-ai-labs-portfolio.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-yo--ai--labs--portfolio.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://github.com/aditya-fend/yo-ai-labs-portfolio"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/yo--ai--labs--portfolio-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
</p>

A portfolio-as-artifact with a spec-driven UI (20px padding, 14px radius, 8px grid, contrast of 4.5:1 or higher, state changes of 300ms or less) and an interactive Canvas 2D + SVG lab with no animation library. Three Vitest suites enforce invariants (particle cap, rAF/listener cleanup on unmount, data contracts), and GitHub Actions CI runs lint, tests, and build.

`Next.js 16` · `React 19` · `TypeScript (strict)` · `Tailwind CSS 4` · `Canvas 2D` · `SVG` · `Vitest`

---

### More work (full-stack & product)

- **TRACKED-DOCS** — tracked-PDF sharing proof: Next.js 16, TypeScript, PostgreSQL, SHA-256/scrypt, 37 Vitest integration tests, Playwright smoke test. [Live](https://tracked-docs.vercel.app) · [Source](https://github.com/aditya-fend/tracked-docs)
- **GRIYAOPS** — hotel operations system: Next.js UI with loading/empty/error states, FastAPI + PostgreSQL backend, 104 pytest tests. [Source](https://github.com/aditya-fend/griya-ops) · [Demo video](https://youtu.be/PENWTeYXP_c)
- **NilaiKita** — paid investment-learning platform behind a Next.js BFF and Go API. [Live](https://the-project-xi.vercel.app)
- **AI War Room** — Gemini multi-agent cash-flow dashboard for MSMEs. [Live](https://ai-war-room-aditya-fend.vercel.app/) · [Case study](https://medium.com/@adityaportfolio3/how-we-built-war-room-ai-eliminating-the-msme-cash-flow-blind-spot-using-gemini-multi-agent-ca932870361e)

---

## 04 — Technical Writing

- [How We Built War Room AI: Helping MSMEs See Their Cash Situation](https://medium.com/@adityaportfolio3/how-we-built-war-room-ai-eliminating-the-msme-cash-flow-blind-spot-using-gemini-multi-agent-ca932870361e) — a Gemini multi-agent case study on eliminating the MSME cash-flow blind spot.
  <sub>`AI` `Finance` · 4 min read</sub>

---

## 05 — GitHub Activity

<p align="center">
  <a href="https://github.com/aditya-fend">
    <img src="https://streak-stats.demolab.com?user=aditya-fend&hide_border=true&background=0D1117&ring=58A6FF&fire=3FB950&currStreakLabel=58A6FF&sideLabels=8B949E&currStreakNum=F0F6FC&sideNums=F0F6FC&dates=8B949E" alt="GitHub contribution streak for aditya-fend" width="49%">
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aditya-fend/aditya-fend/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aditya-fend/aditya-fend/output/github-contribution-grid-snake.svg">
    <img alt="GitHub contribution snake animation for aditya-fend" src="https://raw.githubusercontent.com/aditya-fend/aditya-fend/output/github-contribution-grid-snake.svg" width="100%">
  </picture>
</p>

---

## 06 — Currently Exploring

- **Frontend performance** — Core Web Vitals, Lighthouse before/after, font and image loading, layout-shift fixes.
- **Astro islands** — static-first pages with selective hydration, and when JavaScript is not needed.
- **Visual QA** — browser developer tools, responsive checks from 320px, and before/after comparisons.
- **Accessibility** — manual keyboard checks alongside automated axe-core gates.

---

## 07 — Contact

**Open to remote frontend opportunities — let's build something useful together.**

<p align="center">
  <a href="https://github.com/aditya-fend"><img src="https://img.shields.io/badge/GITHUB-aditya--fend-3FB950?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://linkedin.com/in/aditya-fend"><img src="https://img.shields.io/badge/LINKEDIN-aditya--fend-0A66C2?style=flat-square&labelColor=0D1117&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:adityafend@gmail.com"><img src="https://img.shields.io/badge/EMAIL-adityafend@gmail.com-58A6FF?style=flat-square&labelColor=0D1117&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.instagram.com/adtyathree"><img src="https://img.shields.io/badge/INSTAGRAM-@adtyathree-C1355D?style=flat-square&labelColor=0D1117&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://medium.com/@adityaportfolio3"><img src="https://img.shields.io/badge/MEDIUM-@adityaportfolio3-8B949E?style=flat-square&labelColor=0D1117&logo=medium&logoColor=white" alt="Medium"></a>
</p>

<p align="center"><sub>Frontend Engineer · React · TypeScript · Tailwind CSS · Accessibility</sub></p>
