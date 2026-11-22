# Hi, I'm Otto Liuhtonen

Product builder focused on AI-assisted software development, automation, and turning ideas into working products. Based in Tampere, Finland.

I build full-stack web platforms (mostly Next.js + Supabase) and data/ML tooling. Below are selected projects.

> Repositories marked **private** are not publicly viewable; they are listed to show the scope of the work. Details here are taken from the projects' own documentation.

## Skills

| Area | Technologies |
| --- | --- |
| Web | TypeScript, React 19, Next.js 16 (App Router, Server Actions, route handlers), Tailwind CSS 4 |
| Backend / data | Supabase (PostgreSQL, Auth, Storage, Row Level Security, RPC functions), SQLite, REST APIs, OpenAPI |
| Data / ML | Python, LightGBM, NumPy, pandas, time-series feature engineering |
| Tooling | Vitest, ESLint, GitHub Actions, Vercel, Nodemailer (SMTP) |

## Featured showcases

- **[Pesevä Platform](https://github.com/Hiirihii/peseva-platform-showcase)**: booking and operations platform for car-care providers
- **[Autosnabb Platform](https://github.com/Hiirihii/autosnabb-platform-showcase)**: data-collection platform for robotics training videos

The showcases are documentation-only; the source code is private. Much of the code in my projects is written by AI coding agents under my direction, and each showcase explains my role.

## Projects

### Pesevä Platform: car-care booking and operations platform
Public showcase: [peseva-platform-showcase](https://github.com/Hiirihii/peseva-platform-showcase) · Source: [peseva-platform](https://github.com/Hiirihii/peseva-platform) (private)

**Purpose.** A booking, calendar and operations platform built specifically for car-care service providers (not a generic CRM/ERP) and their customers. The MVP targets businesses in Finland.

**Key features**
- Public provider profiles and a booking flow that needs no customer account; confirmation by email and cancellation via a secure token link
- Provider management area: services, resources, vehicle classes, booking edit/move/cancel with history, customer list
- Three service models: fixed location, mobile (service area defined as a centre point plus radius in km) and hybrid
- Unclaimed provider profiles imported from market research that a business can later claim
- SEO: service, city and service-in-city landing pages, dynamic sitemap, canonical URLs, JSON-LD
- Public REST API (`/api/v1`) with API-key authentication, rate limiting, idempotent booking creation and an OpenAPI description

**Technologies.** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase, Nodemailer, Vercel.

**Architecture.** No separate backend: the Next.js app talks directly to Supabase, which is the source of truth. Data access is protected with Row Level Security and most database logic lives in RLS-protected RPC functions, with SQL migrations kept in the repository. Auth users, provider profiles, providers and customers are deliberately modelled as separate concepts (customers are booking parties, not accounts).

---

### Autosnabb Platform: data infrastructure for robotic car-interior cleaning
Public showcase: [autosnabb-platform-showcase](https://github.com/Hiirihii/autosnabb-platform-showcase) · Company overview: [autosnabb](https://github.com/Hiirihii/autosnabb) · Source: [autosnabb-platform](https://github.com/Hiirihii/autosnabb-platform) (private)

**Purpose.** A web platform for collecting first-person cleaning demonstration videos for embodied AI and Vision-Language-Action (VLA) research. It connects contributors (cleaners), admins and companies interested in the data.

**Key features**
- Public landing page, contributor application form with consent handling, and a company inquiry form
- Admin area: dataset and task management, contributor access control, review queue for submissions (approve/reject) and email notifications
- Token-based contributor pages and PIN-protected upload links
- Direct-to-storage video upload with signed URLs, so large files bypass the application server

**Technologies.** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase (Postgres, Auth, Storage), Nodemailer, bcryptjs.

**Architecture.** Next.js App Router with Server Actions and route handlers; Supabase provides the database, admin authentication and video storage. Contributors authenticate through tokens and PINs rather than accounts, and privileged operations run server-side only.

---

### Tekoälykehitys.fi: AI-assisted software development service site
[github.com/Hiirihii/tekoalykehitys](https://github.com/Hiirihii/tekoalykehitys) (private)

**Purpose.** Website and tooling for a Finnish AI-assisted software development service for small and medium-sized businesses.

**Key features**
- Marketing site with services, pricing principles and a blog
- AI project estimator: a customer describes a software need in free text, an LLM simulates the implementation as a step-by-step work plan, and deterministic application code (not the LLM) calculates a fixed price and delivery time
- LLM-generated interactive demo preview of the described software's core feature
- Quote request flow delivered by email

**Technologies.** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Anthropic Claude API, Nodemailer, Vitest, Vercel Analytics, GitHub Actions CI (lint, typecheck, tests, build).

**Architecture.** Stateless Next.js app with no database; pricing logic is isolated in a deterministic pricing engine, and the repository also documents product knowledge, decisions and specifications alongside the code.

---

### Knowledgebase AI: AI-powered internal knowledge base
[github.com/Hiirihii/knowledgebase-ai](https://github.com/Hiirihii/knowledgebase-ai) (private)

**Purpose.** An internal knowledge base with document search and cited answers (retrieval-augmented generation).

**Current state.** Frontend MVP: landing page, login, dashboard (stat cards, activity feed, documents table), light/dark theme and a reusable UI component set, running on mock data. The RAG backend is the intended direction (Supabase with pgvector) and is not implemented in this repository yet.

**Technologies.** Next.js, React 19, TypeScript, Tailwind CSS 4, lucide-react.

---

### Electricity price agent: Finnish day-ahead price forecasting
Local project (not yet published on GitHub)

**Purpose.** A modular Python system that collects Finnish (FI bidding zone) electricity market data and forecasts day-ahead spot prices with machine learning.

**Key features**
- Collectors for day-ahead prices (Volton public data, originally Nord Pool / ENTSO-E), Fingrid grid data and weather forecasts (Open-Meteo, including ECMWF previous-runs data)
- Model versions with weather features from multiple locations, regional aggregates and wind-power estimates; LightGBM-based
- Strong emphasis on temporal integrity: availability cut-offs for every input, DST-aware publication times and automated data-leakage (lookahead bias) audits
- CLI for fetching data, status and gap detection; unit tests

**Technologies.** Python, SQLite, LightGBM, pandas, NumPy, pytest.

**Architecture.** Collector classes behind a common base interface (the data source can be swapped), SQLite storage, and separate feature, model and audit layers.

---

## Older repositories

- [osmo-ui](https://github.com/Hiirihii/osmo-ui): Java API and user interface for interacting with different financial systems
- [Full-Stack-Open-2019](https://github.com/Hiirihii/Full-Stack-Open-2019) and [JAVA-MOOC-2019](https://github.com/Hiirihii/JAVA-MOOC-2019): course exercises

## Working style

I work with AI coding agents as part of my daily workflow, with an emphasis on clear specifications, milestone-based delivery, automated checks (type checks, tests, builds) and secure defaults (Row Level Security, server-only secrets).
