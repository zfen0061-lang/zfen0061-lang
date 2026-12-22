<h1 align="center">Polo</h1>

<p align="center">
  <strong>AI applications &amp; backend engineering</strong><br>
  Computer Science at Monash University · Open to software and AI engineering internships
</p>

<p align="center">
  <a href="https://zfen0061-lang.github.io/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/PORTFOLIO.zh-CN.md"><strong>中文项目演示</strong></a> &nbsp;·&nbsp;
  <a href="https://fitwise-assessment.onrender.com/"><strong>Try FitWise</strong></a>
</p>

## What I build

I build software that lets people check an AI answer against its source. A financial figure should lead back to a filing. A claim about a candidate’s skills should lead back to their experience. When the evidence is missing, I want users to see the gap.

## Selected projects

| Project | What I built | Explore |
| --- | --- | --- |
| [**KnowledgeOps AI**](https://github.com/zfen0061-lang/KnowledgeOps-AI) | Extended [Kotaemon](https://github.com/Cinnamon/kotaemon) with Chinese-language research for A-shares and US filings. Python calculates financial metrics. Hybrid retrieval finds the supporting passages. | [Evaluation](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/EVALUATION.md) · [Backtest checks](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/tests/test_research_checks.py) |
| [**Job Gap Agent**](https://github.com/zfen0061-lang/job-gap-agent) | Built a local workspace for matching résumés to jobs. Applicants can inspect evidence, resume a review and approve edits before export. The offline demo needs no API key. | [Walkthrough](https://github.com/zfen0061-lang/job-gap-agent/blob/main/docs/v33-product.md) · [Implementation](https://github.com/zfen0061-lang/job-gap-agent/pull/2) |
| [**Certificate Admin Console**](https://github.com/zfen0061-lang/certificate-admin-console) | Handled tenant isolation, duplicate requests and audit records in a certificate issuance workflow. | [Acceptance tests](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md) |
| [**FitWise**](https://github.com/zfen0061-lang/FitWise) | Built a multi-step assessment that saves progress and detects conflicting edits using TypeScript, Express and PostgreSQL. | [Live app](https://fitwise-assessment.onrender.com/) · [Tests](https://github.com/zfen0061-lang/FitWise/tree/main/tests) |

## Engineering notes

- **Does better retrieval generalise?** I changed how financial tables are indexed and how much surrounding text is retrieved. Top-five evidence hits rose from **32/36 to 34/36** on historical replay. Both versions scored **11/24** on a separate five-company pilot. [Evaluation details](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/EVALUATION.md)
- **Why did the ETF chart have gaps?** Missing inputs for a flow estimate also hid valid share counts. I separated the checks and verified coverage across **eight ETF baskets**. [Data coverage](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/V5.zh-CN.md)
- **What happens when four requests arrive together?** Four concurrent requests for the same certificate produced **one certificate** in the acceptance test. [Verification log](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md)

## Tools I work with

**AI & data** · Python, LangGraph, Pydantic, pandas, MySQL FULLTEXT, Chroma  
**Web & backend** · TypeScript, React, FastAPI, Express, PostgreSQL, SQLite  
**Testing** · pytest, Playwright, GitHub Actions

I also work on [cross-platform gameplay in Ocean Conquest](https://github.com/zfen0061-lang/ocean-conquest/tree/main/src) and [order reconciliation in Polo CopyTrade](https://github.com/zfen0061-lang/polo-copytrade/tree/main/backend). Live execution remains under validation.
