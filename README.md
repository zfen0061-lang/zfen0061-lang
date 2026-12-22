# Polo · AI applications & backend engineering

Computer Science at Monash University · Open to internships in AI engineering and software development

I build tools that help people check an answer against the evidence. In financial research, that means finding the right row in a filing. In a job search, it means tracing a skill match back to the job description and the candidate’s experience.

[Portfolio](https://zfen0061-lang.github.io/)  ·  [中文项目演示](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/PORTFOLIO.zh-CN.md)  ·  [Repositories](https://github.com/zfen0061-lang?tab=repositories)

## Selected work

### [KnowledgeOps AI](https://github.com/zfen0061-lang/KnowledgeOps-AI) · Financial research and historical simulation

I extended [Kotaemon](https://github.com/Cinnamon/kotaemon) with Chinese-language research for A-shares and US filings. Python handles the financial calculations, while MySQL FULLTEXT and Chroma retrieve passages for cited answers.

- **Retrieval evaluation.** Table-aware indexing and parent context improved top-five evidence hits from 32/36 to 34/36 in historical replay. Both versions scored 11/24 on a separate five-issuer pilot. [Read the evaluation](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/EVALUATION.md)
- **Data reliability.** I traced gaps in ETF charts to missing files and a rule that hid valid share counts whenever flows could not be estimated. I separated the two checks and verified eight fixed baskets. [See the coverage table](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/docs/V5.zh-CN.md)
- **Strategy testing.** The simulator records signal and execution dates separately, applies costs and lets users inspect individual fills, drawdowns and non-overlapping holding periods. [Explore the tests](https://github.com/zfen0061-lang/KnowledgeOps-AI/blob/main/tests/test_research_checks.py)

### [Job Gap Agent](https://github.com/zfen0061-lang/job-gap-agent) · Evidence-based job matching

A local career workspace that helps applicants compare their experience with a job description. It separates hard eligibility requirements from skills, links findings to the source text and lets users review a résumé before export.

I use LangGraph for resumable workflows, Pydantic for structured results and SQLite for checkpoints. A fictional profile and offline demo let reviewers try the workflow without an API key.

[Product walkthrough](https://github.com/zfen0061-lang/job-gap-agent/blob/main/docs/v33-product.md) · [Architecture](https://github.com/zfen0061-lang/job-gap-agent/blob/main/docs/architecture-v1.0.md) · [CI runs](https://github.com/zfen0061-lang/job-gap-agent/actions)

## Backend and full-stack projects

| Project | Engineering problem | Evidence |
| --- | --- | --- |
| [Certificate Admin Console](https://github.com/zfen0061-lang/certificate-admin-console) | Keep issuance, audit records and retries consistent across tenants. Four concurrent callers produced one certificate in the recorded test. | [Seven acceptance scenarios](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md) |
| [FitWise](https://github.com/zfen0061-lang/FitWise) | Persist a multi-step assessment and handle conflicting edits with TypeScript, Express and PostgreSQL. | [Live demo](https://fitwise-assessment.onrender.com/) · [Tests](https://github.com/zfen0061-lang/FitWise/tree/main/tests) |
| [Polo CopyTrade](https://github.com/zfen0061-lang/polo-copytrade) | Deduplicate public signals, persist order intents and reconcile uncertain outcomes. Live execution remains under validation. | [Implementation](https://github.com/zfen0061-lang/polo-copytrade/tree/main/backend) |
| [Ocean Conquest](https://github.com/zfen0061-lang/ocean-conquest) | Share a JavaScript strategy game engine between browser and mini-game builds. | [Engine and gameplay](https://github.com/zfen0061-lang/ocean-conquest/tree/main/src) |

**Daily tools** · Python, TypeScript, SQL, FastAPI, React, pandas, Playwright and GitHub Actions
