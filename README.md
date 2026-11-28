# Otto Liuhtonen

Agentic AI engineer and entrepreneur based in Tampere, Finland. I build AI agents that do real business work: tool-using agents over MCP, retrieval over documents, structured and verifiable outputs, and the web products around them, from specification to deployment.

## Agentic AI project

### Security Questionnaire Agent (live demo)

An agent that drafts answers to customer security questionnaires from public documentation, cites its sources and says "insufficient evidence" instead of guessing.

- Custom tool-use loop over a **read-only MCP server**, Claude Sonnet 5.5, TypeScript
- Citations are verified by the harness (a cited passage must have been retrieved in that run); execution limits, trace, daily budget cap
- Evaluated with real model calls: 9 questions x 2 runs, manual grading, prompt-injection test (5/5 runs), about $0.03 per question. Known weaknesses are documented (small self-graded evaluation, label instability between runs)
- Live demo: https://sqa.tekoalykehitys.fi
- Showcase and evaluation: [security-questionnaire-agent-showcase](https://github.com/Hiirihii/security-questionnaire-agent-showcase)

## End-to-end product delivery

| Project | What it shows | Showcase |
| --- | --- | --- |
| Pesevä Platform | Booking and operations platform for car-care providers: Supabase with RLS and RPC functions, audit trail, idempotent public REST API. 100+ commits, 15 migrations. No LLM features | [peseva-platform-showcase](https://github.com/Hiirihii/peseva-platform-showcase) |
| Autosnabb Platform | Workflow for collecting robotics training videos: consent, token and PIN access, signed direct uploads, human review. Working internal MVP, no LLM features | [autosnabb-platform-showcase](https://github.com/Hiirihii/autosnabb-platform-showcase) |

Source code for these projects is private and available for technical review upon request.

## Other work (private, not showcased)

- **Tekoälykehitys.fi**: my AI-assisted software development business for Finnish SMEs. Includes an estimator where an LLM drafts a work plan and deterministic code, not the LLM, calculates price and delivery time.
- **Electricity price forecasting** (Python, LightGBM): day-ahead price model with explicit data-availability cut-offs and automated look-ahead-leakage audits. Local project, not published.
- **Knowledgebase AI**: a frontend prototype on mock data. The RAG backend (pgvector) is planned and **not** implemented.

## Focus areas

- **Agents and MCP**: tool-use loops, read-only tool design, structured output validation, execution limits, traces
- **Retrieval**: SQLite FTS5/BM25 in production use; embeddings and hybrid retrieval are next steps, not yet built
- **Evaluation and safety**: real-model evaluations with documented weaknesses, prompt-injection tests, evidence-bound answers
- **Business process automation**: questionnaires, bookings, data-collection workflows, bookkeeping automation in my own company
- **Stack**: TypeScript, Node.js, Next.js, Supabase/PostgreSQL, SQLite, Docker Compose, Anthropic API, Python

## Background

I run Fleetwash Oy, a vehicle and facility cleaning company in Tampere, and I have automated its bookkeeping myself. That is where the business-process focus comes from: I build tools for processes I have seen from the inside. I also run Tekoälykehitys, which builds custom software for small businesses.

## How I work with AI coding agents

Most of my code is written by AI coding agents (Claude Code) under my direction, and I say so in each showcase. My part is the problem definition, architecture, safety rules, test and evaluation design, review and deployment. I work in written specifications, one milestone at a time, with type checks, tests and builds before something counts as done, and explicit approval for product and security decisions. Each showcase lists what is measured, what is not, and what is missing.

## Earlier work

[osmo-ui](https://github.com/Hiirihii/osmo-ui) (Java), course exercises ([Full-Stack-Open-2019](https://github.com/Hiirihii/Full-Stack-Open-2019), [JAVA-MOOC-2019](https://github.com/Hiirihii/JAVA-MOOC-2019)) and [Autosnabb](https://github.com/Hiirihii/autosnabb) (project overview).
