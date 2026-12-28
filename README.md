<p align="center">
  <img src="assets/hero.svg" alt="Aditya Tri Susanto — Junior Full-Stack Developer" width="100%">
</p>

<p align="center">
  <a href="https://aditya-fend.vercel.app"><img src="https://img.shields.io/badge/PORTFOLIO-aditya--fend.vercel.app-1F6FEB?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=E6EDF3" alt="Portfolio"></a>
  <a href="mailto:adityafend@gmail.com"><img src="https://img.shields.io/badge/EMAIL-adityafend@gmail.com-3FB950?style=flat-square&labelColor=0D1117&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## 01 — About Me

Computer Science student at **Universitas An Nuur**, based in **Grobogan, Indonesia**, and a **Junior Full-Stack Developer** working with Python (FastAPI), TypeScript (Next.js), and PostgreSQL. I build web applications end-to-end — from database design and REST APIs to frontend and deployment — then verify the behavior with tests.

**Open to on-site & remote opportunities.**

---

## 02 — Technology Stack

<p align="center">
  <img src="assets/stack.svg" alt="Core stack: Python, FastAPI, PostgreSQL, Next.js, TypeScript, Tailwind CSS, Docker, Git" width="100%">
</p>

- **Backend** — Python, FastAPI, Pydantic, REST API, RBAC (14 rules, 104 pytest tests), MQTT (paho-mqtt)
- **Database** — PostgreSQL 16 (exclusion constraints, NUMERIC(12,2) invariants, btree_gist)
- **Frontend** — TypeScript 6 (strict), Next.js 16 (App Router), React 19, Tailwind CSS 4
- **Testing** — 104 pytest tests (backend) · 21 unit tests (frontend)
- **Ops** — NixOS, systemd, nginx, Docker Compose, Git/GitHub, Vercel

---

## 03 — Featured Projects

### TRACKED-DOCS — Tracked-PDF Sharing Proof (featured)

<p align="center">
  <a href="https://tracked-docs.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-tracked--docs.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://github.com/aditya-fend/tracked-docs"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/tracked-docs-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
  <a href="https://github.com/aditya-fend/tracked-docs/blob/main/docs/ai-verification.md"><img src="https://img.shields.io/badge/AI_VERIFICATION_LOG-docs--ai--verification-8B949E?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="AI verification log"></a>
</p>

Proof project built for a SendNow application: a vertical slice of tracked-PDF sharing. Owners sign up, upload a PDF (≤3 MiB, stored in Postgres), and create tracked links with optional expiry and passcode. Viewers open a token URL, pass a server-side passcode gate, and read the PDF rendered page by page. The owner sees total views, unique visitors, pages seen, average time per page, and recent views.

- **Security boundary** — only SHA-256 hashes of link tokens are stored; passcodes use salted scrypt. Owner isolation is enforced: another owner's documents, links, and analytics all return uniform `404`.
- **Data integrity** — real Postgres schema with foreign keys and database-level constraints; manual SQL migrations.
- **Verification** — 37 Vitest integration tests against real Postgres, a Playwright smoke test for the full owner → upload → passcode link → viewer → page events → analytics flow, and a written AI verification log documenting six real issues caught during the build, including two security-relevant input bugs and a production hydration mismatch.

`Next.js 16` · `TypeScript` · `PostgreSQL` · `pdfjs-dist` · `Vitest` · `Playwright`

---

### GRIYAOPS — Hotel Operations System

<p align="center">
  <a href="https://youtu.be/PENWTeYXP_c"><img src="https://img.shields.io/badge/DEMO_VIDEO-Watch_on_YouTube-FF0000?style=flat-square&labelColor=0D1117" alt="Demo video"></a>
  <a href="https://github.com/aditya-fend/griya-ops"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/griya-ops-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
</p>

Full-stack internal hotel operations system: reservations, guest folios (service charge + PB1 tax math), POS, staff shifts, night audit reports, and IoT room status via MQTT.

- **Data integrity** — 7-table PostgreSQL schema with `btree_gist EXCLUDE` (anti-double-booking at DB level), `NUMERIC(12,2)` money invariants, void-not-delete on charges
- **RBAC & audit** — 14 resource × action × role rules enforced in FastAPI dependencies; `audit_logs` with PII redaction; 104 pytest tests
- **Frontend** — 8-page Next.js UI with loading/empty/error states, responsive layout
- **Deployment** — Declarative NixOS (PostgreSQL, Mosquitto, nginx, systemd) + Docker Compose

`Python` · `FastAPI` · `PostgreSQL` · `Next.js` · `TypeScript` · `NixOS` · `MQTT`

---

### RELAYOPS — Cold-chain logistics operations dashboard

<p align="center">
  <a href="https://relayops-ten.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-relayops--ten.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://github.com/aditya-fend/relayops"><img src="https://img.shields.io/badge/SOURCE-aditya--fend/relayops-1F6FEB?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="Source code"></a>
</p>

Frontend-only operations demo built with **Next.js 16 (App Router), React 19, and TypeScript (strict)**. It focuses on shipment tracking, URL-synchronized filters and list state, incident monitoring with guarded status transitions, investigation notes and owner assignment, a synthetic audit timeline, and a responsive application shell with reusable UI components.

- **Shipments** — searchable/filterable list with URL-synced state
- **Incidents** — workflow demos (status transitions, notes, owner assignment)
- **Audit timeline** — synthetic event history for traceability
- **Quality** — 21 passing unit tests (Node.js test runner)

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Base UI` · `Lucide`

<details>
  <summary><strong>Interaction preview (recorded from the local app)</strong></summary>
  <br>
  <p align="center">
    <img src="assets/project/relayops-preview.gif" alt="Recorded interaction preview of the RELAYOPS dashboard: navigating shipments, filtering, and opening incident detail" width="100%">
  </p>
  <sub>Recorded locally from the running RELAYOPS app (Next.js dev server) and converted to GIF.</sub>
</details>

<sub>All data is synthetic. Workflow actions are local-only demos with no backend persistence and no real users.</sub>

---

### NilaiKita — Paid investment-learning platform

<p align="center">
  <a href="https://the-project-xi.vercel.app"><img src="https://img.shields.io/badge/LIVE_DEMO-the--project--xi.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
</p>

Three-sided learning platform (member / coach / admin) built around the payment and access path. I designed and built it end to end: a Go (chi + pgx, raw SQL) API, a Next.js BFF, and a PostgreSQL schema.

- **Billing** — subscription state machine with HMAC-SHA256 signed, idempotent webhooks; server-side pricing (client amount ignored)
- **Access & progress** — server-side premium gate; quiz-pass threshold (score ≥ 70) drives completion
- **Security boundary** — browser talks to the Next.js BFF only; `X-API-Secret` and `httpOnly` session stay server-side

`Go` · `Next.js` · `TypeScript` · `PostgreSQL` · `chi` · `pgx`

---

### AI War Room — MSME cash-flow analysis (Gemini)

<p align="center">
  <a href="https://ai-war-room-aditya-fend.vercel.app/"><img src="https://img.shields.io/badge/LIVE_DEMO-ai--war--room--aditya--fend.vercel.app-238636?style=flat-square&labelColor=0D1117&logo=vercel&logoColor=white" alt="Live demo"></a>
  <a href="https://medium.com/@adityaportfolio3/how-we-built-war-room-ai-eliminating-the-msme-cash-flow-blind-spot-using-gemini-multi-agent-ca932870361e"><img src="https://img.shields.io/badge/CASE_STUDY-Medium-8B949E?style=flat-square&labelColor=0D1117&logo=medium&logoColor=white" alt="Case study"></a>
</p>

A Next.js app that uses the Gemini API (`@google/genai`) to help surface MSME cash-flow blind spots, with CSV/XLSX data import and charted views. Built as a Gemini multi-agent case study (see the Medium write-up).

`Next.js` · `TypeScript` · `Gemini API` · `Recharts` · `Tailwind CSS`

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

<sub>Streak card is live from streak-stats.demolab.com. The contribution snake is generated from real GitHub contribution data by <code>.github/workflows/snake.yml</code> (Platane/snk) and will appear after the workflow runs once on GitHub.</sub>

---

## 06 — Currently Exploring

- **Backend depth** — FastAPI patterns, RBAC design, and PostgreSQL schema constraints in real systems.
- **Deployment** — NixOS declarative config, systemd service management, and nginx routing.
- **Frontend testing** — strengthening coverage around state, filtering, and workflow logic with Node.js test runner.

---

## 07 — Contact

**Open to remote opportunities — let's build something useful together.**

<p align="center">
  <a href="https://github.com/aditya-fend"><img src="https://img.shields.io/badge/GITHUB-aditya--fend-3FB950?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://linkedin.com/in/aditya-fend"><img src="https://img.shields.io/badge/LINKEDIN-aditya--fend-0A66C2?style=flat-square&labelColor=0D1117&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:adityafend@gmail.com"><img src="https://img.shields.io/badge/EMAIL-adityafend@gmail.com-58A6FF?style=flat-square&labelColor=0D1117&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.instagram.com/adtyathree"><img src="https://img.shields.io/badge/INSTAGRAM-@adtyathree-C1355D?style=flat-square&labelColor=0D1117&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://medium.com/@adityaportfolio3"><img src="https://img.shields.io/badge/MEDIUM-@adityaportfolio3-8B949E?style=flat-square&labelColor=0D1117&logo=medium&logoColor=white" alt="Medium"></a>
</p>

## 08 — Footer

<div align="center">

```text
▄▄▄      ▓█████▄  ██▓▄▄▄█████▓▓██   ██▓ ▄▄▄           █████▒▓█████  ███▄    █ ▓█████▄ 
▒████▄    ▒██▀ ██▌▓██▒▓  ██▒ ▓▒ ▒██  ██▒▒████▄       ▓██   ▒ ▓█   ▀  ██ ▀█   █ ▒██▀ ██▌
▒██  ▀█▄  ░██   █▌▒██▒▒ ▓██░ ▒░  ▒██ ██░▒██  ▀█▄     ▒████ ░ ▒███   ▓██  ▀█ ██▒░██   █▌
░██▄▄▄▄██ ░▓█▄   ▌░██░░ ▓██▓ ░   ░ ▐██▓░░██▄▄▄▄██    ░▓█▒  ░ ▒▓█  ▄ ▓██▒  ▐▌██▒░▓█▄   ▌
 ▓█   ▓██▒░▒████▓ ░██░  ▒██▒ ░   ░ ██▒▓░ ▓█   ▓██▒   ░▒█░    ░▒████▒▒██░   ▓██░░▒████▓ 
 ▒▒   ▓▒█░ ▒▒▓  ▒ ░▓    ▒ ░░      ██▒▒▒  ▒▒   ▓▒█░    ▒ ░    ░░ ▒░ ░░ ▒░   ▒ ▒  ▒▒▓  ▒ 
  ▒   ▒▒ ░ ░ ▒  ▒  ▒ ░    ░     ▓██ ░▒░   ▒   ▒▒ ░    ░       ░ ░  ░░ ░░   ░ ▒░ ░ ▒  ▒ 
  ░   ▒    ░ ░  ░  ▒ ░  ░       ▒ ▒ ░░    ░   ▒       ░ ░       ░      ░   ░ ░  ░ ░  ░ 
      ░  ░   ░     ░            ░ ░           ░  ░              ░  ░         ░    ░    
           ░                    ░ ░                                             ░      
```

</div>

<p align="center"><sub>Junior Full-Stack Developer · Python · FastAPI · TypeScript · Next.js · PostgreSQL</sub></p>
