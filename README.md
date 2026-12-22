# Hi, I'm Polo 👋

**Computer Science @ Monash University · AI Agent & LLM Application Developer**

I build practical AI applications and full-stack systems, with a focus on reliable agent workflows, retrieval quality, data integrity, and reproducible evaluation. I enjoy taking a product from problem definition through implementation, testing, and iteration.

[Portfolio source](https://github.com/zfen0061-lang/zfen0061-lang.github.io) · [Repositories](https://github.com/zfen0061-lang?tab=repositories) · [Contribution activity](https://github.com/zfen0061-lang#contributions)

## Featured AI Projects

### [KnowledgeOps AI](https://github.com/zfen0061-lang/KnowledgeOps-AI) — AI Financial Research & RAG Platform

A Chinese-first financial intelligence workspace for A-share and US equity research, extending the open-source [Kotaemon](https://github.com/Cinnamon/kotaemon) platform. Combines document retrieval, structured financial data, and market research in one application.

**Published implementation**
- SEC EDGAR filing discovery and ingestion, accession-based deduplication, structured financial observations, CNINFO A-share filings, company comparisons, and citation-linked research reports.
- Chroma vector retrieval + MySQL FULLTEXT, reciprocal rank fusion (RRF), optional cross-encoder reranking, and experimental table-aware indexing and parent context.
- Reproducible retrieval evaluation with candidate-rank and latency traces: V3 historical top-five evidence hits increased from **32/36 to 34/36**; both variants hit **11/24** on an independent five-issuer FinanceBench pilot.

**Latest development (local, not yet published)**
- A-share market dashboard: stock/index/ETF quotes, interactive K-line and intraday charts, watchlists, scheduled data refresh, cache and provider fallbacks.
- Financial screening and peer comparisons, announcement digests, shareholder disclosures, and ETF share-change analysis with source attribution. The local implementation documents a fiscal-period dataset of **5,584 A-share company records**.
- Strategy research lab: configurable factor screening, natural-language strategy drafts with structured validation, historical signal replay, portfolio simulations, benchmark comparisons, and drawdown/risk analysis; research simulations rather than live trading.
- Python market-data tool interfaces, background synchronization, and dedicated tests for screening, risk, portfolio simulation, market history, and data providers.

**Stack:** Python · Kotaemon · LlamaIndex · Gradio · MySQL · Chroma · SQLAlchemy · Alembic · pandas · OpenAI-compatible APIs · JavaScript · KLineChart

[Architecture](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/ARCHITECTURE.md) · [Evaluation](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/EVALUATION.md) · [Commit history](https://github.com/zfen0061-lang/KnowledgeOps-AI/commits/main/)

### [Job Gap Agent](https://github.com/zfen0061-lang/job-gap-agent) — AI Career Intelligence

A local-first AI career workspace that connects job discovery, evidence-based candidate assessment, and tailored resume generation.

- Orchestrates multi-step workflows using LangGraph, structured Pydantic outputs, SQLite checkpointing, and offline evaluations.
- Separates eligibility checks from skill-evidence matching; links recommendations to the original job description and verified candidate facts.
- Maintains a directory of **473 employers, including 363 with verified recruitment entry points** (documented V2.1 coverage).
- Supports versioned resume editing, review, DOCX/PDF export, and an offline demo without an API key.

**Stack:** Python · LangGraph · Flask · Pydantic · SQLite · DeepSeek API · Playwright

[Architecture](https://github.com/zfen0061-lang/job-gap-agent/blob/main/docs/architecture-v1.0.md) · [Product walkthrough](https://github.com/zfen0061-lang/job-gap-agent/blob/main/docs/v33-product.md) · [Commit history](https://github.com/zfen0061-lang/job-gap-agent/commits/main/) · [CI checks](https://github.com/zfen0061-lang/job-gap-agent/actions)

## Backend & Full-Stack Engineering

| Project | Engineering highlights |
| :--- | :--- |
| **[Certificate Admin Console](https://github.com/zfen0061-lang/certificate-admin-console)** · Technical assessment | Multi-tenant data isolation, transactional idempotency, audit trails, stable CSV streaming. All 7 documented local acceptance scenarios passed, including a 100,000-row export. **FastAPI · React · TypeScript · SQLAlchemy · SQLite**. [Verification](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md) · [Commits](https://github.com/zfen0061-lang/certificate-admin-console/commits/main/) |
| **[Polo CopyTrade](https://github.com/zfen0061-lang/polo-copytrade)** · Development / preview | Public signal collection, risk controls, durable order intents, uncertain-outcome reconciliation, and separate simulation and account-execution workspaces. No completed real-money execution cycle is claimed. **Python · JavaScript · SQLite · Playwright · REST APIs**. [Commits](https://github.com/zfen0061-lang/polo-copytrade/commits/main/) |
| **[FitWise](https://github.com/zfen0061-lang/FitWise)** · Full-stack demo | Multi-step assessment, persisted sessions, optimistic concurrency control, server-side access checks, PostgreSQL transactions, and automated API/browser tests. Payment is simulated. **TypeScript · Node.js · PostgreSQL · Playwright**. [Commits](https://github.com/zfen0061-lang/FitWise/commits/main/) |

## Other Projects

| Project | Highlights |
| :--- | :--- |
| **[Ocean Conquest: Tidal Routes](https://github.com/zfen0061-lang/ocean-conquest)** | Original 2D strategy game with 200 battles, randomized maps, rival AI and a shared browser/Douyin Mini Game engine. **JavaScript · Canvas 2D · Node.js**. Web build and local runtime tests; platform review not claimed. |
| **Polaris Quant AI** | Private early-stage research project exploring reproducible backtesting, strategy experimentation, risk review, and paper-trading architecture. |
| **[Developer Portfolio](https://github.com/zfen0061-lang/zfen0061-lang.github.io)** | Responsive developer portfolio with static export, project case studies, dark mode and automated browser checks. **Next.js · TypeScript · Tailwind CSS · Motion**. |

## Technical Toolkit

| Area | Technologies & concepts |
| :--- | :--- |
| **Languages** | Python · C++ · TypeScript · JavaScript · R |
| **AI & Agents** | LangGraph · LlamaIndex · DeepSeek API · OpenAI-compatible APIs · Pydantic · RAG · structured outputs · offline evals |
| **Retrieval & Data** | Chroma · MySQL FULLTEXT · hybrid search · RRF · cross-encoder reranking · PostgreSQL · SQLite · SQLAlchemy · Alembic |
| **Backend & Automation** | Flask · FastAPI · Node.js · REST APIs · Playwright · retries · deduplication · transactions · idempotency |
| **Frontend** | React · Next.js · Vite · HTML/CSS · Tailwind CSS · Gradio · Canvas 2D |
| **Testing & Delivery** | pytest · Vitest · Playwright · Docker · Git · GitHub Actions · GitLab CI · Linux/Bash |
| **Coursework & Analysis** | Haskell · Scotty · RxJS · pandas · R Shiny · dplyr · ggplot2 · Quarto |

## Current Focus

- Reliable agent workflows, tool integration, and evidence-grounded generation
- RAG retrieval evaluation, structured financial data, and citation quality
- Robust backend services, state management, and measurable engineering quality

Open to **AI Agent development, LLM application engineering, and software engineering internships**.
