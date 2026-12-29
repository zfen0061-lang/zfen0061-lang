# Polo 的项目与工程笔记

[English](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/README.md) · [中文作品集](https://zfen0061-lang.github.io/zh/) · [开源贡献](https://zfen0061-lang.github.io/zh/open-source/) · [交互式技术笔记](https://zfen0061-lang.github.io/zh/engineering/) · [GitHub 主页](https://github.com/zfen0061-lang)

我在莫纳什大学学习计算机科学，正在寻找软件工程和 AI 方向的实习。最近做的几个项目都涉及一个具体问题。系统给出结果后，使用者怎样回到原始材料，判断这个结果是否可靠？

> **所有项目名都能点开阅读。** 部分项目暂未开源，后续可能开放。带 🔒 的仓库地址仅限已获授权的账号访问，其他访客可能看到 GitHub 的 404 页面。以下三个交互示例使用虚构数据，不会访问私有系统。

## 最近在做什么

### [QuantLab 量化实验室](https://zfen0061-lang.github.io/zh/projects/quantlab/)

**Python · JavaScript · SQLite · DuckDB**　[模拟账本示例](https://zfen0061-lang.github.io/zh/projects/quantlab/#example) · [🔒 QuantLab](https://github.com/zfen0061-lang/QuantLab)

<a href="https://zfen0061-lang.github.io/zh/projects/quantlab/#example"><img align="right" width="24%" src="./art/quantlab.svg" alt="查看交互示例"></a>

一天没有发生任何成交，为什么收盘时的账户总额变了？我把交易判断、模拟成交、持仓估值和现金变动分开记录。可以从某一天的余额往前查，看到当时有哪些持仓、哪些委托成交了，哪些因为条件不满足而留在记录里。

研究假设经过人工核对后才能保存。修改条件会生成新版本，已冻结的版本能继续用后续日期的行情做前瞻观察。实验室目前只做研究和模拟，没有连接券商。

### [Job Gap Agent 求职助手](https://zfen0061-lang.github.io/zh/projects/job-gap-agent/)

**Flask · LangGraph · Pydantic · SQLite**　[核对三条岗位要求](https://zfen0061-lang.github.io/zh/projects/job-gap-agent/#example) · [🔒 job-gap-agent](https://github.com/zfen0061-lang/job-gap-agent)

<a href="https://zfen0061-lang.github.io/zh/projects/job-gap-agent/#example"><img align="right" width="24%" src="./art/job-gap-agent.svg" alt="查看交互示例"></a>

团队的项目使用了 PostgreSQL，能否在个人简历上写自己负责数据库？工作台把岗位原文、本人确认的经历和建议改写放在一起，让人能看清职责范围。证据不足时先追问，改稿时可以逐条采纳或拒绝。

同一个人可以保留多份岗位简历。回看旧版时，仍能找到对应的岗位要求和经历依据。内置示例可以离线体验，使用虚构档案。

### [KnowledgeOps AI 财报检索与 RAG](https://zfen0061-lang.github.io/zh/projects/knowledgeops-ai/)

**Python · Chroma · MySQL · 混合检索**　[追溯单季数字](https://zfen0061-lang.github.io/zh/projects/knowledgeops-ai/#example) · [🔒 KnowledgeOps-AI](https://github.com/zfen0061-lang/KnowledgeOps-AI)

<a href="https://zfen0061-lang.github.io/zh/projects/knowledgeops-ai/#example"><img align="right" width="24%" src="./art/knowledgeops-ai.svg" alt="查看交互示例"></a>

我在 Kotaemon 基础上开发了财报研究工作台。用户可以把同一市场的同行放在同一报告期比较，从利润表查到现金流量表，再通过引用回到原文。只有累计披露值时，用两期差额推算单季，并保留两份材料供核查。

检索时分别使用 Chroma 语义检索和 MySQL 全文检索，融合两组排序。加入表格识别后，历史回放里前五条结果命中证据的题数从 32/36 提高到 34/36。换用另外五家公司的 24 道试题，两版均为 11/24。这次改进能否推广到其他公司，还需要更多样本。

## 可以直接体验或运行的项目

| 项目与技术栈 | 具体做了什么 | 公开仓库 |
| --- | --- | --- |
| [QueueWeave LLM](https://zfen0061-lang.github.io/zh/projects/queueweave-llm/)<br>Go · WebAssembly · SSE | [回放 3,921 个请求](https://zfen0061-lang.github.io/queueweave-llm/)，比较调度策略。选定权重比 FIFO 多达标 457 次，同时多拒绝 108 次。服务耗时由公式模拟。 | [代码](https://github.com/zfen0061-lang/queueweave-llm) |
| [证书管理控制台](https://zfen0061-lang.github.io/zh/projects/certificate-admin-console/)<br>FastAPI · React · SQLite | [重放同一请求](https://zfen0061-lang.github.io/zh/engineering/#retries)，观察多个并发请求、重试和重启回放如何只产生一张证书和一条签发审计。 | [代码](https://github.com/zfen0061-lang/certificate-admin-console) |
| [镜序 FrameCue](https://zfen0061-lang.github.io/zh/projects/framecue-studio/)<br>Python · JavaScript · FFmpeg | 用照片起稿、核对口播、逐镜调整时长，最后在本机导出 MP4。 | [代码](https://github.com/zfen0061-lang/FrameCue-Studio) |
| [FitWise](https://zfen0061-lang.github.io/zh/projects/fitwise/)<br>TypeScript · Express · PostgreSQL | [体验多步测评](https://fitwise-assessment.onrender.com/)，刷新后继续，提交时处理版本冲突，跟踪七日计划。 | [代码](https://github.com/zfen0061-lang/FitWise) |
| [海岛战争 · 潮汐航线](https://zfen0061-lang.github.io/zh/projects/ocean-conquest/)<br>JavaScript · Canvas | [在浏览器里试玩](https://zfen0061-lang.github.io/play/ocean-conquest/)。四片海域、200 场战役，浏览器和抖音小游戏共用战斗逻辑。 | [代码](https://github.com/zfen0061-lang/ocean-conquest) |
| [Polo CopyTrade](https://zfen0061-lang.github.io/zh/projects/polo-copytrade/)<br>Python · SQLite · Playwright | 持久化委托意图，核对超时、重试和重启后的状态。已记录的是模拟资金验证。 | [代码](https://github.com/zfen0061-lang/polo-copytrade) |

## 其他私有项目

| 公开介绍 | 工程重点 | 仓库地址 |
| --- | --- | --- |
| [灵帧 FrameFlow](https://zfen0061-lang.github.io/zh/projects/frameflow-studio/)<br>Python · TypeScript · PostgreSQL | 单镜头重做、配音时长约束、修订锁定和渲染恢复。 | [🔒 私有](https://github.com/zfen0061-lang/FrameFlow-Studio) |
| [乡野集](https://zfen0061-lang.github.io/zh/projects/xiangye-platform/)<br>Java · Spring Boot · Vue 3 | 处理多角色订单、最后一件库存的并发争抢和整单回滚。12 项后端测试通过。 | [🔒 私有](https://github.com/zfen0061-lang/xiangye-platform) |
| [熬鹰 · 活动提醒](https://zfen0061-lang.github.io/zh/projects/aoying-monitor/)<br>Python · Playwright · SQLite | 跨重启识别重复事件、区分同秒记录、恢复未送达的通知。17 项离线测试通过。 | [🔒 私有](https://github.com/zfen0061-lang/aoying-monitor) |
| [极光创作台 Aurora](https://zfen0061-lang.github.io/zh/projects/aurora-creator-studio/)<br>JavaScript · MediaRecorder | 在浏览器内用少量照片、口播和不同叙事模板预览并录制竖屏短片。 | [🔒 私有](https://github.com/zfen0061-lang/aurora-creator-studio) |
| [Polaris Quant AI 北极星](https://zfen0061-lang.github.io/zh/projects/polaris-quant-ai/)<br>Python · pytest · Ruff | 设计阶段。已有基础包与模拟研究工作流的验收计划，交易引擎尚未实现。 | [🔒 私有](https://github.com/zfen0061-lang/Polaris-Quant-AI) |

## 开源补丁与工程验证

[浏览全部贡献](https://zfen0061-lang.github.io/zh/open-source/) · [试用三个交互示例](https://zfen0061-lang.github.io/zh/engineering/) · [英文验证记录](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/ENGINEERING.md)

### 只用键盘，如何读完长对话框？

[M3E 用户反馈](https://github.com/matraic/m3e/issues/219) · [已合并的 PR #222](https://github.com/matraic/m3e/pull/222) · [主分支提交](https://github.com/matraic/m3e/commit/57753340d6376dea0452f96e9f01eb8eba4c79c9) · [维护者反馈](https://github.com/matraic/m3e/pull/222#issuecomment-8195826935)

原版按 Tab 可以到达页脚按钮，焦点却进不了可滚动的正文区。继续按 PageDown 也读不到下面的内容。

修复后，只有正文溢出且内部没有其他可用的 Tab 停靠点时，正文区才加入 Tab 顺序。插入链接、改变尺寸或替换正文时，组件会重新判断。这样既能用键盘滚动长文，也能避免短消息多出一次按键。

两个新增场景在原版均失败。修复后，Chromium 的 **42 个对话框场景全部通过**。其中一个测试会依次发送 Tab 和 PageDown，检查正文是否真的滚动。此次浏览器验证限于 Chromium。

### 数据更新时，用户正在编辑的内容怎么办？

[Apache ECharts 用户反馈](https://github.com/apache/echarts/issues/12594) · [提交的修复与评审记录](https://github.com/apache/echarts/pull/22125) · [5 个回归测试](https://github.com/zfen0061-lang/echarts/blob/e3f858e966e711b2250d1781b664445aa2c333e4/test/ut/spec/component/toolbox/dataView.test.ts)

在柱状图里打开数据视图，再把周一的数值从 10 更新到 20。原版图表已经更新，编辑框里却还是 10。直接重建整个编辑框能刷新数据，也会丢掉用户刚输入的内容。

我的[补丁](https://github.com/zfen0061-lang/echarts/blob/e3f858e966e711b2250d1781b664445aa2c333e4/src/component/toolbox/feature/DataView.ts)保留原来的文本框，并记录上一次显示的内容。只有文本仍与记录相同时，才跟随图表刷新。用户已经键入的 15 会留在原处。这个处理针对内置编辑器，自定义内容由调用方管理。

| 测试场景 | 验收条件 |
| --- | --- |
| 连续两次更新 | 原文本框先显示周一 20，再显示周二 30 |
| 有未保存的输入 | 用户键入的 15 保留 |
| 只读模式下延迟更新 | 调整尺寸后数值更新，关闭后不会自行弹出 |
| 分类轴从横轴转到纵轴，标签相同 | 编辑标签后，写入当前纵轴 |
| 编辑途中替换坐标轴 | 保存草稿不会重新创建旧轴 |

同一组测试在上游 `bd49044` 上失败 3 项，另外 2 项用于保护已有行为。补丁版通过全部 5 项。完整 Jest 测试在本地通过 40 个套件、287 项测试。多条同向坐标轴的稀疏数组合并是另一个问题，本次保留了原有合并逻辑。

### 第一条结果总是相关，为什么答案还会缺证据？

[PaperMindAI 需求](https://github.com/sat-06/PaperMindAI/issues/21) · [提交的评测工具](https://github.com/sat-06/PaperMindAI/pull/44) · [标注数据](https://github.com/zfen0061-lang/PaperMindAI/blob/2dbd751b37e167a39de5e97c4f4468ed47fdc320/backend/scripts/retrieval_cases.json) · [测试](https://github.com/zfen0061-lang/PaperMindAI/blob/2dbd751b37e167a39de5e97c4f4468ed47fdc320/backend/tests/test_benchmark_retrieval.py)

我用 3 篇虚构的交通研究、9 页材料和 8 个问题验证检索链路。其中 2 题需要来自不同研究的证据。[脚本](https://github.com/zfen0061-lang/PaperMindAI/blob/2dbd751b37e167a39de5e97c4f4468ed47fdc320/backend/scripts/benchmark_retrieval.py)使用项目已有的切分与查询逻辑、本地 ONNX 嵌入、内存 SQLite 和 FAISS。准备好依赖与模型之后，可在 `backend/` 下离线复现。

```sh
python -m scripts.benchmark_retrieval --top-k 3
```

一题问两项公交研究的观察期各有什么局限。乡村研究没有覆盖周末，城市研究只追踪了两周。前者排第 1，后者排第 4。只看第一条命中，两份证据间的差距就被掩盖了。

| 每题取回页数 | 平均证据召回率 | 平均倒数排名 |
| --- | ---: | ---: |
| 1 | 87.5% | 1.00 |
| 3 | 93.75% | 1.00 |
| 4 | 100% | 1.00 |
| 6 | 100% | 1.00 |

每题按找回的必要证据比例计分。取前 3 页时，7 题拿满分，1 题只拿到一半，平均为 93.75%。[另一位社区用户在 Linux 上复现了 k 为 1、3 和 6 的结果](https://github.com/sat-06/PaperMindAI/issues/21#issuecomment-8189896328)。这组小样本用于说明指标差异，不能据此推断真实论文的回答准确率。

### 同一张证书被四个人同时申请，会签发几次？

[Certificate Admin Console](https://github.com/zfen0061-lang/certificate-admin-console) · [7 项验收结果](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md)

在并发验收中，4 个同时到达的请求、稍后的重试以及应用重启后的回放都得到相同结果。数据库只多出 1 张证书和 1 条签发审计记录。另一次导出验收中，两份 10 万行 CSV 顺序正确且逐字节相同。

在 [FitWise](https://github.com/zfen0061-lang/FitWise) 中，我处理了另一类重复写入。用户从旧页面提交的修改如果和新版本冲突，服务端会返回 HTTP 409。相同内容的重试不会增加版本号。[查看接口和浏览器测试](https://github.com/zfen0061-lang/FitWise/tree/main/tests)

以上开源提交均使用了 OpenAI Codex 辅助开发与测试。合并与评审状态以对应 PR 为准。
