# Otto Liuhtonen

Agentic AI engineer and entrepreneur based in Tampere, Finland. I build tool-using AI agents over MCP, with evidence checks and real-model evaluation, and the web products around them, from specification to deployment.

## Project status key

- **Deployed**: running at a public URL that I verified is reachable. This says nothing about customers or usage; I make no adoption claims.
- **Functional prototype**: works end to end in my testing and, where noted, is deployed, but has had limited evaluation and no adoption claims.
- **Experiment**: exploratory, incomplete or not published.
- **Planned**: not built.

## Agentic AI

### Security Questionnaire Agent (deployed functional prototype)

Agentic RAG over a read-only MCP server: the model decides what to search, retrieval is keyword-based (SQLite FTS5/BM25), answers cite passages the harness has verified were retrieved, and missing evidence is reported as "insufficient evidence".

- Custom tool loop (no agent framework), TypeScript, Claude Sonnet 5.5, execution limits and traces, API with daily budget cap
- Evaluated with real model calls (9 questions, 4 runs across 2 rounds) with weaknesses documented: small self-graded set, unstable `scope` labels, unlabelled outside knowledge in some answers
- Embeddings and vector search are not used and no comparison has been measured
- Live demo: https://sqa.tekoalykehitys.fi
- Showcase and evaluation: [security-questionnaire-agent-showcase](https://github.com/Hiirihii/security-questionnaire-agent-showcase)

## Other projects

| Project | Status | Strengths shown | Showcase |
| --- | --- | --- | --- |
| Pesevä Platform | Deployed MVP ([app.peseva.fi](https://app.peseva.fi)); in development | Domain modelling for car-care providers; PostgreSQL with RLS and RPC functions; booking audit trail; idempotent public REST API | [peseva-platform-showcase](https://github.com/Hiirihii/peseva-platform-showcase) |
| Autosnabb Platform | Deployed MVP ([autosnabb.com](https://www.autosnabb.com)) | Consent, token and PIN access, signed direct uploads, human review workflow for video data | [autosnabb-platform-showcase](https://github.com/Hiirihii/autosnabb-platform-showcase) |
| Tekoälykehitys.fi | Deployed website ([tekoalykehitys.fi](https://www.tekoalykehitys.fi)); source private | Website reachable. The source contains a project estimator (an LLM drafts a work plan, deterministic code calculates price and time); I did not verify the estimator live for this review. Not showcased publicly | none |
| Electricity price forecasting | Experiment (local, unpublished) | Python/LightGBM day-ahead price model with data-availability cut-offs and leakage audits | none |
| Knowledgebase AI | Experiment (frontend on mock data) | UI only. The RAG backend is **planned** and not built | none |

Pesevä and Autosnabb contain no LLM features and are presented for product and engineering work, not as agent projects. Their source is private and available for technical review upon request.

## Background

Fleetwash Oy is my company: vehicle and facility cleaning in Tampere. Tekoälykehitys.fi is my software development offering for small businesses. I build tools for processes I know from running a business.

## How I work with AI coding agents

Most of my code is written by AI coding agents (Claude Code) under my direction. My part is problem definition, architecture, safety rules, test and evaluation design, review and deployment. I work from written specifications in small milestones, with type checks, tests and builds before something counts as done, and I document what is measured and what is not.

## Earlier work

[osmo-ui](https://github.com/Hiirihii/osmo-ui) (Java), course exercises ([Full-Stack-Open-2019](https://github.com/Hiirihii/Full-Stack-Open-2019), [JAVA-MOOC-2019](https://github.com/Hiirihii/JAVA-MOOC-2019)) and [Autosnabb](https://github.com/Hiirihii/autosnabb) (project overview).
