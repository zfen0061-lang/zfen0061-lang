# Polo 的工程笔记

[English](https://github.com/zfen0061-lang/zfen0061-lang/blob/main/README.md) · [GitHub 主页](https://github.com/zfen0061-lang)

## 只用键盘，如何读完长对话框？

[M3E 用户反馈](https://github.com/matraic/m3e/issues/219) · [已合并的 PR #222](https://github.com/matraic/m3e/pull/222) · [主分支提交](https://github.com/matraic/m3e/commit/57753340d6376dea0452f96e9f01eb8eba4c79c9) · [维护者反馈](https://github.com/matraic/m3e/pull/222#issuecomment-8195826935)

原版按 Tab 可以到达页脚按钮，焦点却进不了可滚动的正文区。继续按 PageDown 也读不到下面的内容。

修复后，只有正文溢出且内部没有其他可用的 Tab 停靠点时，正文区才加入 Tab 顺序。插入链接、改变尺寸或替换正文时，组件会重新判断。这样既能用键盘滚动长文，也能避免短消息多出一次按键。

两个新增场景在原版均失败。修复后，Chromium 的 **42 个对话框场景全部通过**。其中一个测试会依次发送 Tab 和 PageDown，检查正文是否真的滚动。此次浏览器验证限于 Chromium。

## 数据更新时，用户正在编辑的内容怎么办？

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

## 第一条结果总是相关，为什么答案还会缺证据？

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

## 同一张证书被四个人同时申请，会签发几次？

[Certificate Admin Console](https://github.com/zfen0061-lang/certificate-admin-console) · [7 项验收结果](https://github.com/zfen0061-lang/certificate-admin-console/blob/main/ai/verification.md)

在并发验收中，4 个同时到达的请求、稍后的重试以及应用重启后的回放都得到相同结果。数据库只多出 1 张证书和 1 条签发审计记录。另一次导出验收中，两份 10 万行 CSV 顺序正确且逐字节相同。

在 [FitWise](https://github.com/zfen0061-lang/FitWise) 中，我处理了另一类重复写入。用户从旧页面提交的修改如果和新版本冲突，服务端会返回 HTTP 409。相同内容的重试不会增加版本号。[查看接口和浏览器测试](https://github.com/zfen0061-lang/FitWise/tree/main/tests)

以上开源提交均使用了 OpenAI Codex 辅助开发与测试。合并与评审状态以对应 PR 为准。
