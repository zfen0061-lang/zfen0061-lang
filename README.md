[![Polo · AI applications and backend engineering · Open to internships](./cover.svg)](https://zfen0061-lang.github.io/)

**[Portfolio](https://zfen0061-lang.github.io/)** &nbsp; · &nbsp; **[中文作品集](https://zfen0061-lang.github.io/zh/)** &nbsp; · &nbsp; [中文项目笔记](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/CASES.zh-CN.md) &nbsp; · &nbsp; [Tech stack](https://zfen0061-lang.github.io/about/) &nbsp; · &nbsp; [Open source](https://zfen0061-lang.github.io/open-source/) &nbsp; · &nbsp; [Engineering notes](https://zfen0061-lang.github.io/engineering/)

I study **Computer Science at Monash University** and I’m looking for software and AI engineering internships. I build tools that let people trace a financial claim, test a scheduling decision or turn a rough brief into an editable film.

**Try it in your browser** &nbsp; [Trace 6 extra CSV matches](https://zfen0061-lang.github.io/csv-keycheck/?lang=en&demo=join) · [Find 10 missed tests](https://zfen0061-lang.github.io/pytest-rollcall/#en) · [Schedule 3,921 requests](https://zfen0061-lang.github.io/queueweave-llm/) · [Check a filing](https://zfen0061-lang.github.io/projects/knowledgeops-ai/#example) · [See a merged fix](https://github.com/matraic/m3e/pull/222)

> All [15 project write-ups](https://zfen0061-lang.github.io/projects/) are public. Seven repositories are open. The other eight are private for now and may be open-sourced later. 🔒 links require access and GitHub may show a 404 to other visitors.
>
> 项目名可直接打开介绍。部分源码暂未公开，后续可能开源。带锁的仓库仅限授权访问。[阅读中文项目介绍](https://zfen0061-lang.github.io/zh/projects/)

## Selected projects

### [QuantLab · Point-in-time research](https://zfen0061-lang.github.io/projects/quantlab/)

<a href="https://zfen0061-lang.github.io/projects/quantlab/#example"><img align="right" width="22%" src="./art/quantlab.svg" alt="Inspect a three-day ledger"></a>

**Python · DuckDB · Parquet · LightGBM · Optuna**

**Could the model have known this on the day it chose a stock?** QuantLab turns a research idea into rules I can inspect, then records each simulated order, fill and end-of-day balance. I changed the outcomes that were still unknown at each decision, retrained the model and repeated the search. **All 10,944 historical selection lists matched** in that run. The lab is for research and paper simulations.

[Inspect a three-day ledger](https://zfen0061-lang.github.io/projects/quantlab/#example) &nbsp; · &nbsp; [🔒 QuantLab](https://github.com/zfen0061-lang/QuantLab)

### [KnowledgeOps AI · Financial RAG](https://zfen0061-lang.github.io/projects/knowledgeops-ai/)

<a href="https://zfen0061-lang.github.io/projects/knowledgeops-ai/#example"><img align="right" width="22%" src="./art/knowledgeops-ai.svg" alt="Trace a figure to its sources"></a>

**MySQL 8.4 · Chroma · LlamaIndex · SQLAlchemy · FastEmbed**

**One quarterly figure can depend on two different filings.** I extended Kotaemon to compare Chinese and US disclosures, combine full-text and semantic search, and keep both citations when a quarter is derived by subtraction. Two migrations to MySQL reconciled **7,636 index relationships, 3,818 text chunks and 1,751 financial facts** across five SEC filings without re-embedding them.

[Trace a figure to its sources](https://zfen0061-lang.github.io/projects/knowledgeops-ai/#example) &nbsp; · &nbsp; [🔒 KnowledgeOps-AI](https://github.com/zfen0061-lang/KnowledgeOps-AI)

### [FrameCue Studio · 镜序 · Automated short-form editing](https://zfen0061-lang.github.io/projects/framecue-studio/)

<a href="https://zfen0061-lang.github.io/projects/framecue-studio/#case"><img align="right" width="22%" src="./art/framecue-studio.svg" alt="Follow the editing process"></a>

**Python · Flask · FFmpeg · Pillow · JavaScript**

**Start with 1–10 photos and a sentence about the audience.** A connected language model can draft the narration and shot list. FrameCue arranges the shots, fits the captions and lowers the music under speech. Edit one line, lock a shot, then export the MP4, cover, subtitles and post copy together. The research library indexes **5,517 public posts** across three platforms and links back to the originals.

[Follow the editing process](https://zfen0061-lang.github.io/projects/framecue-studio/#case) &nbsp; · &nbsp; [🔒 FrameCue-Studio](https://github.com/zfen0061-lang/FrameCue-Studio)

### [QueueWeave LLM · Inference scheduling](https://zfen0061-lang.github.io/projects/queueweave-llm/)

<a href="https://zfen0061-lang.github.io/queueweave-llm/"><img align="right" width="22%" src="./art/queueweave-llm.svg" alt="Run the scheduler in your browser"></a>

**Go · WebAssembly · Server-Sent Events**

**Who waits longer when more chats get a fast first token?** Re-run **3,921 requests** in the browser with the same arrival times and token counts. In a held-out window, one weighted policy beat FIFO by **457 deadline hits**, at the cost of 108 extra rejections and a longer tail. The browser and CLI share a Go scheduler. Service time is simulated.

[Run the scheduler in your browser](https://zfen0061-lang.github.io/queueweave-llm/) &nbsp; · &nbsp; [Source](https://github.com/zfen0061-lang/queueweave-llm)

### [Job Gap Agent · Evidence-based applications](https://zfen0061-lang.github.io/projects/job-gap-agent/)

<a href="https://zfen0061-lang.github.io/projects/job-gap-agent/#example"><img align="right" width="22%" src="./art/job-gap-agent.svg" alt="Check three requirements"></a>

**LangGraph · Pydantic · Flask · Playwright · Chrome Extension**

**Which résumé claim can the applicant defend in an interview?** A ten-node workflow compares six dimensions of a job description with confirmed experience, drafts a role-specific résumé and prepares follow-up questions. One snapshot covered **515 employer portals and 8,715 distinct job titles**. The BOSS Zhipin assistant lets the applicant select roles and review each greeting before contact.

[Check three requirements](https://zfen0061-lang.github.io/projects/job-gap-agent/#example) &nbsp; · &nbsp; [🔒 job-gap-agent](https://github.com/zfen0061-lang/job-gap-agent)

### [FrameFlow Studio · 灵帧 · Versioned AI editing](https://zfen0061-lang.github.io/projects/frameflow-studio/)

<a href="https://zfen0061-lang.github.io/projects/frameflow-studio/#case"><img align="right" width="22%" src="./art/frameflow-studio.svg" alt="Explore revision control for video"></a>

**FastAPI · PostgreSQL 17 · React 19 · Qwen3-4B · Kokoro**

**A voice-over runs half a second too long.** FrameFlow flags the sentence, lets the editor redo that shot and protects approved audio. A render is tied to an immutable JSONB revision, so editing can continue during export. A local acceptance run covered **71 passing tests** and a 20-second, four-shot cut.

[Explore revision control for video](https://zfen0061-lang.github.io/projects/frameflow-studio/#case) &nbsp; · &nbsp; [🔒 FrameFlow-Studio](https://github.com/zfen0061-lang/FrameFlow-Studio)

## More projects

| Project and tools | What you can verify | Source |
| --- | --- | --- |
| [CSV KeyCheck](https://zfen0061-lang.github.io/projects/csv-keycheck/)<br>JavaScript · Web Workers · Node.js | [Why did 8 matches become 14?](https://zfen0061-lang.github.io/csv-keycheck/?lang=en&demo=join) I built an offline tool that counts extra matches without building the whole join, points to the original lines and checks each XLSX cell on export. I reproduced the **6 extra pairs** in desktop Excel. | [Code](https://github.com/zfen0061-lang/csv-keycheck) |
| [pytest-rollcall](https://zfen0061-lang.github.io/projects/pytest-rollcall/)<br>Python · pytest · xdist | [Two green runs of 60 tests](https://zfen0061-lang.github.io/pytest-rollcall/#en) still missed 10 of 100. The CLI identifies the gaps, runs the missing tests and flags stale results. **186 case outcomes** across two packages matched independent full runs. | [Code](https://github.com/zfen0061-lang/pytest-rollcall) |
| [Certificate Admin Console](https://zfen0061-lang.github.io/projects/certificate-admin-console/)<br>FastAPI · React · SQLAlchemy Core | [Retry issuance](https://zfen0061-lang.github.io/engineering/#retries) after four simultaneous requests and a restart. One certificate and one audit entry remain. Two 100,000-row CSV exports matched byte for byte. | [Code](https://github.com/zfen0061-lang/certificate-admin-console) |
| [FitWise](https://zfen0061-lang.github.io/projects/fitwise/)<br>PostgreSQL · TypeScript · Express 5 | [Resume a multi-step assessment](https://fitwise-assessment.onrender.com/) after refresh. A row lock and revision check stop an older tab from overwriting a newer answer. | [Code](https://github.com/zfen0061-lang/FitWise) |
| [Xiangye Market](https://zfen0061-lang.github.io/projects/xiangye-platform/)<br>Java · Spring Boot · Vue 3 | Reserve the last unit under concurrent demand. If any line fails, the entire order rolls back. **12 backend tests** cover stock, roles and the order lifecycle. | [🔒 Private](https://github.com/zfen0061-lang/xiangye-platform) |
| [Ocean Conquest](https://zfen0061-lang.github.io/projects/ocean-conquest/)<br>Canvas · JavaScript · Node.js | [Play 200 scenarios](https://zfen0061-lang.github.io/play/ocean-conquest/) across four regions. The browser and Douyin builds share one simulation and preserve early save IDs. | [Code](https://github.com/zfen0061-lang/ocean-conquest) |
| [Aurora Creator Studio](https://zfen0061-lang.github.io/projects/aurora-creator-studio/)<br>Canvas 2D · Web Audio · MediaRecorder | Turn one to three shop photos into a portrait promo in a browser. Compare five story templates, add optional narration and record at 720 × 1280. | [🔒 Private](https://github.com/zfen0061-lang/aurora-creator-studio) |
| [Polo CopyTrade](https://zfen0061-lang.github.io/projects/polo-copytrade/)<br>Python · Playwright · Futures API | Reconcile uncertain responses before retrying an order. [Virtual-fund verification](https://github.com/zfen0061-lang/polo-copytrade/blob/main/docs/DEMO_VERIFICATION.md) covered four orders and a recovered cancellation. | [Code](https://github.com/zfen0061-lang/polo-copytrade) |
| [Aoying Monitor](https://zfen0061-lang.github.io/projects/aoying-monitor/)<br>Python · Playwright · SMTP | Distinguish same-second events, ignore old pages and resume failed notifications after restart. **17 offline tests** passed across monitoring and simulation. | [🔒 Private](https://github.com/zfen0061-lang/aoying-monitor) |

## Open source

**24 pull requests and one bug report in other open-source projects.** Stars belong to the upstream repositories. Counts and states are a snapshot from 30 Dec 2026. Follow each PR for current reviews and code changes.

| Upstream PR | Repo stars | What I worked on |
| --- | ---: | --- |
| [M3E #222](https://github.com/matraic/m3e/pull/222)<br>**Merged** | ★&nbsp;381 | Restored keyboard access to long dialogs. Two new regression tests failed on the original build. **42/42** Chromium dialog scenarios passed after the fix. [Merged commit](https://github.com/matraic/m3e/commit/57753340d6376dea0452f96e9f01eb8eba4c79c9) · [Maintainer feedback](https://github.com/matraic/m3e/pull/222#issuecomment-8195826935) |
| [REA #26551](https://github.com/morluto/rea/pull/26551)<br>Open PR | ★&nbsp;515,470 | Keep focused footer links visible under the language prompt on small screens. Checked at 320 × 540 with text at 125%. |
| [Orca #93592](https://github.com/stablyai/orca/pull/93592)<br>Open PR | ★&nbsp;222,763 | Let busy hosts cap concurrent Git jobs across workspaces and reuse successful directory listings. Keep the existing defaults. |
| [Apache ECharts #22125](https://github.com/apache/echarts/pull/22125)<br>Open PR | ★&nbsp;68,113 | Refresh a chart’s open data view without losing unsaved edits. [Try it](https://zfen0061-lang.github.io/engineering/#editor) · [Five regression tests](https://github.com/zfen0061-lang/echarts/blob/e3f858e966e711b2250d1781b664445aa2c333e4/test/ut/spec/component/toolbox/dataView.test.ts) |
| [pyparsing #831](https://github.com/pyparsing/pyparsing/pull/831)<br>Open PR | ★&nbsp;2,498 | Avoid copying the same grammar subtree repeatedly. An 80-level test went from 3,320 word copies to 81. |
| [Editor.js #3125](https://github.com/codex-team/editor.js/pull/3125)<br>Open PR | ★&nbsp;32,032 | Anchor the toolbar to a visible input when a hidden field comes first. Two new Cypress tests reproduced the bug. All 11 passed with the patch. |
| [PaperMindAI #44](https://github.com/sat-06/PaperMindAI/pull/44)<br>Open PR | ★&nbsp;2 | Built an offline retrieval benchmark. On 8 synthetic questions, MRR was 1.00 but Recall@3 was 93.75%. [Adjust the cutoff](https://zfen0061-lang.github.io/engineering/#retrieval) · [Linux reproduction](https://github.com/sat-06/PaperMindAI/issues/21#issuecomment-8189896328) |

<details>
<summary>View 17 more upstream patches</summary>

| Upstream PR | Repo stars | What I worked on |
| --- | ---: | --- |
| [MDX #2723](https://github.com/mdx-js/mdx/pull/2723)<br>Open PR | ★&nbsp;19,918 | Include exports added by recma plugins when compiling an MDX function body. |
| [Spotify Luigi #3559](https://github.com/spotify/luigi/pull/3559)<br>Open PR | ★&nbsp;18,813 | Use Python’s streaming gzip on Windows and keep the target’s atomic write behavior intact. |
| [Chartist #1571](https://github.com/chartist-js/chartist/pull/1571)<br>Open PR | ★&nbsp;13,471 | Draw bars from a custom baseline so a positive value can sit below its target. |
| [AntV G2 #8653](https://github.com/antvis/G2/pull/8653)<br>Open PR | ★&nbsp;12,700 | Align links to the visible edges of stacked bars when the maximum width limits the rendered bar. |
| [Prompt Toolkit #2230](https://github.com/prompt-toolkit/python-prompt-toolkit/pull/2230)<br>Open PR | ★&nbsp;10,647 | Offer a native directory separator on path completion without adding a second slash. |
| [Sphinx #15046](https://github.com/sphinx-doc/sphinx/pull/15046)<br>Open PR | ★&nbsp;8,132 | Keep Unicode letters and numbers when creating a default EPUB filename from a book title. |
| [AlaSQL #3407](https://github.com/AlaSQL/alasql/pull/3407)<br>Open PR | ★&nbsp;7,304 | Keep the parameter values bound when creating an index so later inserts use the same keys. |
| [Choices.js #1523](https://github.com/Choices-js/Choices/pull/1523)<br>Open PR | ★&nbsp;6,816 | Keep remove buttons outside listbox options in searchable multiple selects. |
| [Chrono #760](https://github.com/wanasit/chrono/pull/760)<br>Open PR | ★&nbsp;5,312 | Parse English dates such as “Monday after next” and keep the following time attached. |
| [autopep8 #888](https://github.com/hhatto/autopep8/pull/888)<br>Open PR | ★&nbsp;4,654 | Apply whole-file fixes when a line range covers every line, while respecting smaller selections. |
| [taze #362](https://github.com/made-in-common/taze/pull/362)<br>Open PR | ★&nbsp;4,315 | Exclude named workspace catalogs from dependency updates across pnpm, Yarn and Bun. |
| [spartan #2007](https://github.com/spartan-ng/spartan/pull/2007)<br>Open PR | ★&nbsp;3,039 | Disable combobox options when the parent control is disabled. |
| [Django Tables 2 #1078](https://github.com/jieter/django-tables2/pull/1078)<br>Open PR | ★&nbsp;2,005 | Let tables and columns add custom HTML attributes to sortable header links. |
| [Django REST JSON:API #1375](https://github.com/django-json-api/django-rest-framework-json-api/pull/1375)<br>Open PR | ★&nbsp;1,254 | Use serialized StringRelatedField values for relationship identifiers without another lookup. |
| [Advanced Camera Card #3043](https://github.com/dermotduffy/advanced-camera-card/pull/3043)<br>Open PR | ★&nbsp;1,253 | Keep the last media filter option clickable beyond the edge of a short drawer. |
| [Optimus UI #2664](https://github.com/openng-org/optimus-ui/pull/2664)<br>Open PR | ★&nbsp;878 | Position right-to-left overlays from the correct edge and keep panels inside the viewport. |
| [Frictionless #1918](https://github.com/frictionlessdata/frictionless-py/pull/1918)<br>Open PR | ★&nbsp;870 | Preserve four-digit years such as 0001 through a calendar field round trip. |

</details>

**Bug report · [QwenPaw #9554](https://github.com/agentscope-ai/QwenPaw/issues/9554) · ★ 38,829 upstream.** One valid notification arrived with 499 newer records for missing chats ahead of it. With 500, it never arrived in three passes. The AI-assisted [offline reproduction](https://zfen0061-lang.github.io/open-source/#notification-report) uses synthetic data and awaits independent verification.

[Search the patch index](https://zfen0061-lang.github.io/open-source/) · [Engineering evidence](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/ENGINEERING.md) · [Merged pull requests](https://github.com/search?q=is%3Apr+author%3Azfen0061-lang+is%3Apublic+is%3Amerged&type=pullrequests)

[Contact](https://zfen0061-lang.github.io/contact/) &nbsp; · &nbsp; [All projects](https://zfen0061-lang.github.io/projects/) &nbsp; · &nbsp; [中文技术栈](https://zfen0061-lang.github.io/zh/about/)

The interactive ledger, filing and résumé examples use fictional data. I used OpenAI Codex to help implement and test several projects and patches.
