<div align="center">

# Michael Gordon
### Senior Full-Stack & Applied AI Engineer • Cloud & Distributed Systems Architect

[![Live Cloud Run Demo](https://img.shields.io/badge/Live_Cloud_Run_App-CompetitorLens_AI-0EA5E9?style=flat-square&logo=google-cloud)](https://competitorlens.ai.studio)
[![GitHub Portfolio](https://img.shields.io/badge/GitHub-mikegordondev-181717?style=flat-square&logo=github)](https://github.com/mikegordondev?tab=repositories)
[![Core Stack](https://img.shields.io/badge/TypeScript_%E2%80%A2_Python-React_%E2%80%A2_FastAPI-3178C6?style=flat-square&logo=typescript)](https://github.com/mikegordondev?tab=repositories)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Cloud_Run_%26_Vertex_AI-4285F4?style=flat-square&logo=google-cloud)](https://github.com/cirrus-cloudlab)

<p align="center">
  <b>10+ Years Building Production Web Platforms, High-Reliability Webhook Middleware & Cost-Capped AI Systems on Google Cloud.</b>
</p>

</div>

---

### Engineering Overview

Hands-on Senior Full-Stack & Applied AI Engineer and Technical Lead (CTO at The Lenscape Company Ltd.; Principal Architect at Cirrus Cloud Lab) operating on **AST / UTC-4 (US Eastern workday overlap)**. I design, test, and scale production software built around deterministic guardrails: **Google Cloud** serverless backends, **idempotent distributed queues**, **offline-first B2B commerce PWAs**, and **cost-capped agentic AI workflows**.

Having shipped commercial systems across North American, Caribbean, and international markets, I build software engineered to hold up under messy real-world conditions — strict third-party API rate limits, intermittent mobile connectivity, multi-tenant data boundaries, and predictable monthly cloud unit economics.

---

### Core Competencies & Architecture Matrix

| Architectural Domain | Technologies & Frameworks | Production Guardrails & Implementations |
| :--- | :--- | :--- |
| **Applied AI & FinOps Guardrails** | Google Vertex AI, Gemini API (Vision, Audio, Search Grounding, `responseSchema`), Anthropic Claude, OpenAI API, Local Gemma 4, Firecrawl, Crawl4AI | Multi-agent WhatsApp concierges, schema-locked OCR intake, private local-hardware LLM pipelines (`$0` token spend), 3-layer daily spend circuit breakers. |
| **Distributed Middleware & Data Integrity** | TypeScript, Node.js, Python (FastAPI), Google Cloud Tasks, Memorystore (Redis), PostgreSQL, Prisma ORM, Cloud Firestore, BigQuery | Atomic SQL booking locks (`SELECT ... FOR UPDATE NOWAIT`), Redis webhook echo-loop state hashes, API rate-limit buffers (`2–5 req/sec`), row-level tenant isolation. |
| **Serverless Google Cloud Infrastructure** | Google Cloud Run (Gen2), Cloud SQL (PostgreSQL/MySQL), Cloud Storage FUSE, Secret Manager, Cloud Build, Docker, Nginx | Stateful-to-stateless container migrations, least-privilege IAM, Private IP database hardening, scale-to-zero operational cost governance. |
| **Offline-First & Interactive Frontend** | React 19, Next.js, TypeScript, Capacitor Android (SDK 36), IndexedDB, Tailwind CSS v4, Three.js / WebGL, Vite 6, GSAP | Offline-first field commerce PWAs, IndexedDB mutation outboxes, client-side sub-1MB WebP compression, zero-layout-shift 60fps editorial interfaces. |
| **Testing, Verification & Observability** | Pytest, Vitest, Playwright, GitHub Actions (CI), Pydantic v2, Zod, Google Cloud Logging | End-to-end conversational and media-pipeline regression suites, strict runtime contract validation, structured real-time cloud error telemetry. |

---

### Featured Flagship Systems

> **Note on Repository Provenance & Commit History:** Several repositories below are sanitized reference architectures extracted from private commercial and internal production deployments. Git histories were intentionally squashed prior to open-sourcing to prevent historical secret or client-PII exposure.

#### 1. [CompetitorLens AI: Market Intelligence SaaS with 3-Layer FinOps Shield](https://competitorlens.ai.studio)
> **Domain:** Live Cloud Run SaaS & FinOps Engineering | **Stack:** React, TypeScript, Node.js/Express, Google Cloud Run, Firestore, Cloud SQL (PostgreSQL), Firebase Auth, Gemini Search Grounding  
> Live competitive-intelligence web app turning target company URLs into citation-backed executive briefs. Enforces server-side Firebase token verification, row-level PostgreSQL tenant isolation (`owner_user_id`), and a 3-layer FinOps cost shield: `$0.00` Firestore preset caching, rolling 24h per-IP rate limiting, and an automated daily USD spend circuit breaker. *(Companion enrichment engine: [`firecrawl-corporate-intelligence`](https://github.com/mikegordondev/firecrawl-corporate-intelligence))*

#### 2. [Closr: Event-Driven Agentic WhatsApp CRM & Booking Engine](https://github.com/mikegordondev/closr-agentic-crm)
> **Domain:** Applied Agentic AI & Transactional Systems | **Stack:** TypeScript, Node.js, Google Cloud Run, Vertex AI / Gemini, PostgreSQL, Firestore, BigQuery, Meta Webhooks  
> Headless 24/7 revenue and booking CRM ingesting Meta WhatsApp and Instagram webhooks into Cloud Run. Pairs natural LLM tool-calling with database-only authoritative pricing, atomic `SELECT ... FOR UPDATE NOWAIT` PostgreSQL slot locking against concurrent double-bookings, template-locked PDF quote dispatch, and BigQuery funnel analytics.

#### 3. [Meridian: Offline-First B2B Wholesale & Field Commerce PWA](https://github.com/mikegordondev/meridian-b2b-field-commerce)
> **Domain:** Offline-First Mobile & Multimodal AI | **Stack:** React, TypeScript, Capacitor Android (SDK 36), IndexedDB, Cloud Firestore, Gemini Vision, Google Drive OAuth, PDF.js  
> Multi-tenant regional wholesale platform (`TTD`, `USD`, `GYD`, `XCD`) built for intermittent warehouse connectivity. Features scoped Google Drive folder ingestion with content-hash deduplication (`$0` duplicate vision token spend), strict `WholesaleSkuSchema` enum parsing (`CASE`, `BALE`, `DOZEN`, `UNIT`), a Human-in-the-Loop quarantine gate for ambiguous tags, sub-1MB client-side WebP compression, IndexedDB offline outbox sync, and QuickBooks-ready export workflows.

#### 4. [Distributed Retail Integration & Sync Engine (LSWOO Core)](https://github.com/mikegordondev/cloudtasks-retail-sync-engine)
> **Domain:** Distributed Middleware & Rate-Limited Queues | **Stack:** TypeScript, Google Cloud Run, Google Cloud Tasks, Memorystore (Redis), Cloud SQL (PostgreSQL), Prisma ORM  
> Bidirectional headless commerce middleware synchronizing **5,991 SKU variants** between Lightspeed Retail POS and WooCommerce REST v3. Prevents infinite webhook echo loops via deterministic Redis payload state hashing and buffers outbound mutations through Google Cloud Tasks (`2–5 req/sec`) to avoid `HTTP 429` drops during peak retail traffic.

#### 5. [The Helm: Headless Multi-Agent WhatsApp Front-Desk Concierge](https://github.com/mikegordondev/the-helm)
> **Domain:** Multimodal Conversational Microservices | **Stack:** Python, FastAPI, Docker, Google Cloud Run, Vertex AI, Cloud Firestore, WhatsApp Cloud API, Pytest, Playwright  
> Evolved from live agency booking automation to handle unstructured 24/7 WhatsApp inquiries and `40s+` customer voice notes without rigid menu trees. Separates triage, technical scoping, and itemized multi-service quoting behind structured validation schemas and automated `Pytest` / `Playwright` test suites.

#### 6. [Autonomous Multi-Agent Content & Media Synthesis Pipeline](https://github.com/mikegordondev/autonomous-content-pipeline)
> **Domain:** Programmatic Media & Multi-Agent Workflows | **Stack:** Python, Remotion (React), FFmpeg, Google Cloud Neural2 TTS, ElevenLabs API, Pytest, Playwright  
> Three-phase media engineering pipeline combining quantitative YouTube outlier velocity scoring, structured scripting with Human-in-the-Loop state gates, automated Remotion video assembly, broadcast loudness normalization (`EBU R128 / -14 LUFS`), and automatic ElevenLabs-to-Google Cloud TTS failover.

---

### Additional Production & Specialized Architectures

* **[Firecrawl Corporate Intelligence Engine](https://github.com/mikegordondev/firecrawl-corporate-intelligence)** (`Python 3.11 • Firecrawl • Crawl4AI • Pydantic v2`) — Autonomous B2B discovery engine indexing **587 verified businesses** with an 8-tier executive seniority scoring algorithm, WhatsApp link normalization, and CMS/analytics stack fingerprinting.
* **[Phygital Cohort LMS: Hardware-Bound Authentication](https://github.com/mikegordondev/phygital-cohort-lms)** (`Node.js • React 19 • Cloud Firestore • Web NFC API`) — Vocational certification LMS combining physical NFC smartcard UID taps, browser hardware fingerprint binding, and ephemeral session tokens to prevent proxy attendance.
* **[Argon Design System & Motion Engineering Showcase](https://github.com/mikegordondev/argon-design-system)** (`React 19 • TypeScript • Tailwind CSS v4 • Motion 12 • GSAP • Vite 6`) — Editorial component and motion architecture featuring systematic Z-index token scales, configurable spring-physics micro-interactions, ScrollTrigger choreography, and Web Audio UI feedback.
* **[Serverless WordPress on Google Cloud Run Gen2](https://github.com/mikegordondev/gcp-serverless-wordpress-cloudrun)** (`Google Cloud Run Gen2 • Cloud SQL Proxy • Cloud Storage FUSE • Secret Manager • Docker`) — Legacy VM-to-serverless migration mounting Cloud Storage via FUSE with custom `302` media redirects to stream `500MB+` video assets around Cloud Run's `32MB` payload ceiling.
* **[The Nook: Messaging-First Digital Storefront](https://github.com/mikegordondev/the-nook)** (`Google Cloud Run • Docker • Nginx • Google Apps Script`) — Lightweight emerging-market storefront generating structured WhatsApp orders with bank-transfer and cash-on-delivery settlement flows.

---

### Engineering Principles

- **Deterministic Guardrails Around AI:** Keep pricing, inventory counts, and calendar locks inside transactional databases and strict validation schemas; let models handle unstructured human input rather than business math.
- **Zero-Trust & Tenant Isolation:** Enforce server-side token verification, row-level ownership filters, least-privilege service accounts, and Google Secret Manager isolation across every multi-tenant surface.
- **Resilience & Predictable Spend:** Build for intermittent networks, third-party rate limits, and hard daily FinOps ceilings before exposing endpoints to public traffic.

---

<div align="center">
  <sub>Engineered with guardrails in Port of Spain, Trinidad & Tobago (AST / UTC-4 • US Eastern Business Hours).<br/>Open to senior remote engineering roles, forward-deployed AI & Google Cloud builds, and production architecture audits.</sub>
</div>
