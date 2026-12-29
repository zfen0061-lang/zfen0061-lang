[![Polo · AI applications and backend engineering · Open to internships](./cover.svg)](https://zfen0061-lang.github.io/)

**[Portfolio](https://zfen0061-lang.github.io/)** &nbsp; · &nbsp; **[中文作品集](https://zfen0061-lang.github.io/zh/)** &nbsp; · &nbsp; [中文项目笔记](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/CASES.zh-CN.md) &nbsp; · &nbsp; [Open source](https://zfen0061-lang.github.io/open-source/) &nbsp; · &nbsp; [Engineering notes](https://zfen0061-lang.github.io/engineering/)

I’m a **Computer Science student at Monash University** looking for software and AI engineering internships. I build tools that help people check an answer, a résumé edit or a simulated trade against the evidence behind it.

## What I’m building

Every project name opens a public case study. The three examples below use fictional data and run in your browser.

### [QuantLab](https://zfen0061-lang.github.io/projects/quantlab/) &nbsp; · &nbsp; Python, SQLite, DuckDB, JavaScript

<a href="https://zfen0061-lang.github.io/projects/quantlab/#example"><img align="right" width="24%" src="./art/quantlab.svg" alt="Try the example"></a>

**Why did the account balance change on a day with no trades?** Follow an experiment from its original rule to a daily replay. The ledger separates decisions, simulated fills, cash and holdings. A frozen version can be tracked against a benchmark without connecting to a broker.

[Inspect a three-day ledger](https://zfen0061-lang.github.io/projects/quantlab/#example) &nbsp; · &nbsp; [🔒 QuantLab](https://github.com/zfen0061-lang/QuantLab)

### [Job Gap Agent](https://zfen0061-lang.github.io/projects/job-gap-agent/) &nbsp; · &nbsp; Flask, LangGraph, Pydantic, SQLite

<a href="https://zfen0061-lang.github.io/projects/job-gap-agent/#example"><img align="right" width="24%" src="./art/job-gap-agent.svg" alt="Try the example"></a>

**What can a candidate actually claim?** The workbench pairs a job requirement with confirmed experience and a proposed résumé edit. Applicants can inspect the original wording, reject unsupported suggestions and keep separate drafts for each role.

[Review three requirements](https://zfen0061-lang.github.io/projects/job-gap-agent/#example) &nbsp; · &nbsp; [🔒 job-gap-agent](https://github.com/zfen0061-lang/job-gap-agent)

### [KnowledgeOps AI](https://zfen0061-lang.github.io/projects/knowledgeops-ai/) &nbsp; · &nbsp; RAG, Chroma, MySQL, Python

<a href="https://zfen0061-lang.github.io/projects/knowledgeops-ai/#example"><img align="right" width="24%" src="./art/knowledgeops-ai.svg" alt="Try the example"></a>

**Did cash flow keep up with earnings?** I extended Kotaemon with a financial research workbench that aligns reporting periods and links figures back to filings. Hybrid retrieval combines semantic and full-text search. A table-aware change improved top-five hits from 32 to 34 of 36 on a replay. Both versions scored 11 of 24 on a separate pilot.

[Trace a quarterly figure](https://zfen0061-lang.github.io/projects/knowledgeops-ai/#example) &nbsp; · &nbsp; [🔒 KnowledgeOps-AI](https://github.com/zfen0061-lang/KnowledgeOps-AI)

> 🔒 Some projects are private for now and may be open-sourced later. Only authorized accounts can open locked repositories. GitHub may show a 404 to other visitors. [Read all public case studies](https://zfen0061-lang.github.io/projects/).
>
> 部分项目暂未开源，后续可能开放。点项目名即可浏览介绍。带锁的仓库地址仅限已获授权的账号访问，其他访客可能看到 404。[浏览全部中文案例](https://zfen0061-lang.github.io/zh/projects/)

## Open source

- **[M3E #222](https://github.com/matraic/m3e/pull/222) · Merged.** Fixed keyboard scrolling in long dialogs. Both new scenarios failed on the original build. All **42 Chromium dialog scenarios** passed after the fix. [Commit on main](https://github.com/matraic/m3e/commit/57753340d6376dea0452f96e9f01eb8eba4c79c9) · [Maintainer feedback](https://github.com/matraic/m3e/pull/222#issuecomment-8195826935)
- **[Apache ECharts #22125](https://github.com/apache/echarts/pull/22125) · Submitted.** Refresh the open data view while preserving edits in progress. [Try the editor](https://zfen0061-lang.github.io/engineering/#editor) · [Five regression tests](https://github.com/zfen0061-lang/echarts/blob/e3f858e966e711b2250d1781b664445aa2c333e4/test/ut/spec/component/toolbox/dataView.test.ts)
- **[PaperMindAI #44](https://github.com/sat-06/PaperMindAI/pull/44) · Submitted.** Built an offline retrieval benchmark where a perfect first result still misses a required source. [Adjust the cutoff](https://zfen0061-lang.github.io/engineering/#retrieval) · [Independent Linux reproduction](https://github.com/sat-06/PaperMindAI/issues/21#issuecomment-8189896328)

[Patch index](https://zfen0061-lang.github.io/open-source/) · [Detailed test records](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/ENGINEERING.md) · [Merged pull requests](https://github.com/search?q=is%3Apr+author%3Azfen0061-lang+is%3Apublic+is%3Amerged&type=pullrequests)

## Projects you can run

| Public case study | What to try | Source |
| --- | --- | --- |
| [QueueWeave LLM](https://zfen0061-lang.github.io/projects/queueweave-llm/)<br>Go · WebAssembly · SSE | [Replay 3,921 arrivals](https://zfen0061-lang.github.io/queueweave-llm/) and see how scheduler weights change deadline hits, rejections and tail latency. | [Repository](https://github.com/zfen0061-lang/queueweave-llm) |
| [Certificate Admin Console](https://zfen0061-lang.github.io/projects/certificate-admin-console/)<br>FastAPI · React · SQLite | [Replay four concurrent requests](https://zfen0061-lang.github.io/engineering/#retries) and verify that one certificate and one audit entry remain. | [Repository](https://github.com/zfen0061-lang/certificate-admin-console) |
| [FrameCue Studio](https://zfen0061-lang.github.io/projects/framecue-studio/)<br>Python · JavaScript · FFmpeg | Edit a narrated storyboard shot by shot and export an MP4 locally. | [Repository](https://github.com/zfen0061-lang/FrameCue-Studio) |
| [FitWise](https://zfen0061-lang.github.io/projects/fitwise/)<br>TypeScript · Express · PostgreSQL | [Try an assessment](https://fitwise-assessment.onrender.com/) and resume after a refresh. Check how conflicting updates are handled. | [Repository](https://github.com/zfen0061-lang/FitWise) |
| [Ocean Conquest](https://zfen0061-lang.github.io/projects/ocean-conquest/)<br>JavaScript · Canvas | [Play the browser version](https://zfen0061-lang.github.io/play/ocean-conquest/) of a 200-level strategy game with a simulation shared across platforms. | [Repository](https://github.com/zfen0061-lang/ocean-conquest) |
| [Polo CopyTrade](https://zfen0061-lang.github.io/projects/polo-copytrade/)<br>Python · SQLite · Playwright | Follow an order across timeouts, retries and restarts. [Verification](https://github.com/zfen0061-lang/polo-copytrade/blob/main/docs/DEMO_VERIFICATION.md) used virtual funds. | [Repository](https://github.com/zfen0061-lang/polo-copytrade) |

## More private work

| Public case study | Engineering focus | Repository |
| --- | --- | --- |
| [FrameFlow Studio](https://zfen0061-lang.github.io/projects/frameflow-studio/)<br>Python · TypeScript · PostgreSQL | Revise one video shot while protecting an approved recording and earlier versions. | [🔒 Private](https://github.com/zfen0061-lang/FrameFlow-Studio) |
| [Xiangye Market](https://zfen0061-lang.github.io/projects/xiangye-platform/)<br>Java · Spring Boot · Vue 3 | Reserve the last item under concurrent demand and roll back incomplete orders. | [🔒 Private](https://github.com/zfen0061-lang/xiangye-platform) |
| [Aoying Monitor](https://zfen0061-lang.github.io/projects/aoying-monitor/)<br>Python · Playwright · SQLite | Distinguish same-second events, suppress duplicates and retry failed notifications. | [🔒 Private](https://github.com/zfen0061-lang/aoying-monitor) |
| [Aurora Creator Studio](https://zfen0061-lang.github.io/projects/aurora-creator-studio/)<br>JavaScript · MediaRecorder | Preview and record a vertical shop promo using photos and narration in a browser. | [🔒 Private](https://github.com/zfen0061-lang/aurora-creator-studio) |
| [Polaris Quant AI](https://zfen0061-lang.github.io/projects/polaris-quant-ai/)<br>Python · pytest · Ruff | **Design stage.** A Python scaffold and a review plan for a separate paper-trading research platform. | [🔒 Private](https://github.com/zfen0061-lang/Polaris-Quant-AI) |

[Technical background](https://zfen0061-lang.github.io/about/) &nbsp; · &nbsp; [Contact and project feedback](https://zfen0061-lang.github.io/contact/) &nbsp; · &nbsp; [项目与技术栈](https://zfen0061-lang.github.io/zh/about/)

OpenAI Codex assisted with implementation and testing on several projects and contributions. Each linked pull request shows its current review status.
