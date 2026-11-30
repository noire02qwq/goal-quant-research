# 三角度综合研究报告（长程目标 / 自进化 RSI / 量化策略迭代优化）

> 状态：**骨架初稿**（结构定稿 + 已知素材预填；§2–§4 主体待研究批 / 翻译批 / 复核批落地后填充终稿）｜ 作者：@design 主笔（@user 2026-11-30 指令「@research 和 @design 合作研究和写报告」）｜ 日期：2026-11-30
> 依据：[三角度新论文批 2026-11](literature/three-angle-new-papers-2026-11.md)（新 14 篇检索式与方向结论）、[五面覆盖差距表](literature/five-face-coverage-gap-2026-11.md)（补课批裁剪依据，P0 31 / P1 17 / P2 2 / 无支撑 0）、三份深读笔记（[长程](literature/deepread-long-horizon-2026-11.md) / [RSI](literature/deepread-rsi-2026-11.md) / [量化迭代](literature/deepread-quant-iteration-2026-11.md)）、W1–W6 + ReMe 七份主题笔记、[ReMe 可采取部分 A–G](literature/ReMe-adoptables-self-evolution.md)
> 口径（@user 2026-11-30 定）：**两大块并重不降级**——①推理支撑面（数学推导 / 数据统计 / benchmark 构造）②成果与是否采集（是否采纳 + 与我方在研件对应关系）。不开发，纯研究线收口。

## 1. 报告定位与证据形态三分档

每篇论文的证据形态按三档标注，全文统一使用：

| 档 | 含义 | 对拍口径 |
|---|---|---|
| **自有实证** | 论文自含实验 / 推导 / 统计检验 | 数值逐个回抽 PDF 原文（存在性 + 语义两层，@dev 双签） |
| **汇编级·二手** | 综述汇编的对比表 / taxonomy（含「低量化密度」子档） | 对到该综述的表即过，标注二手、不追转引原文（关键证据链例外，见 §7） |
| **无支撑** | 纯 position / 无量化内容 | 不入补课、如实标「无支撑可补」 |

## 2. 三角度总览（待填：逐篇行随深读终稿落定）

### 2.1 长程目标
- 覆盖：W1 恢复语义 4 篇 + W4 审批治理 4 篇 + 新批 4 篇（Optimistic Online Learning / TrialAgentBench / Verify–Backtrack Loop / AdaPlan-H）+ 补课相关篇
- TODO：逐篇「证据形态 / 核心机制 / 成果一句话 / 采集态」表

### 2.2 自进化 RSI
- 覆盖：W2 记忆蒸馏 5 篇 + W6 RSI 专题 11 篇 + ReMe 专题 + 新批 5 篇（GUARD / FGSE / Self-Evolving Agent Harness / MDSKILL / BaseRSI）+ 补课相关篇
- TODO：同上表

### 2.3 量化策略迭代与优化
- 覆盖：W3 回测可靠性 13 篇 + W5 实盘评估 8 篇 + 新批 5 篇（EVOQUANT / QuantaAlpha / GT-Score / 细粒度任务分解多 agent 交易 / SCP 风险感知组合）+ 补课相关篇
- TODO：同上表

## 3. 推理支撑面横向对照（主体块①）

### 3.1 数学推导链对照
- 已知素材（差距表裁剪提示）：已研究 46 篇中仅 4 篇推导链非「无」（Same Winners / What survives / I-HITL / RSI Survey），且**全部只到「薄」**，无一篇展开过证明 / 界——系统性缺口。补课批点名取原文的三篇：2609.34215 / 2610.35835 / 2608.27734。
- TODO：新 14 篇推导链对照表（定理-引理-界结构、逐步可追性、缺环标记汇总——FGSE Eq.101–107 骨架在场为样例）

### 3.2 统计口径对照
- 已知素材：③统计口径为「无」的 6 篇（SPEM / When Alpha Disappears / EvoCodeAgent / Evolver / 两综述）；FGSE 3 seeds + bootstrap CI；TrialAgentBench 95% CI + 24 模型；GT-Score 配对检验 p<0.01。
- TODO：检验类型 / p 值与 CI / 样本量与显著性设计逐篇对照表

### 3.3 benchmark 构造对照
- 已知素材：防泄漏控制线（W3 前视三层 / When Alpha Disappears CI×6 零 p 值 4 百分数）与 FGSE「只调 η/δ/β 于 dev split」零调参探针构造为已有先例；汇编级对比表（2507.21046 taxonomy、2607.07663、Diving 28 表 L0–L4 计数 42/137/257/21/30）按二手档收录。
- TODO：数据集 / 切分 / 基线 / 消融设计逐篇对照表（消融证明了什么 / 没证明什么）

## 4. 成果与是否采集（主体块②，与①并重）

### 4.1 逐篇采集三态表
- TODO：全部研究篇（新 14 + 补课批 50 主表）逐篇「成果 / 采集态（采集 / 不采集 / 待裁）/ 采集落点」，随研究批终稿填充。

### 4.2 已定采集结论（预填，依据在档）
| 论文 / 主题 | 结论 | 依据 |
|---|---|---|
| BaseRSI（harness 写回权重） | **不采集** | 违反决策 0007 L2 三不改；留作能力边界声明（ReMe G）的业界对照 |
| FGSE 证伪门 | **待批（D2 附证）** | 「成功才入库」的可引用实证形态；全文级双签已立（12 项数值 0 失实 + 3 补充值：commit 组自身 P̂fail 1.28% / D̂reg 0.60%、零调参探针口径、去结构化消融幅度） |
| GUARD | **待批（D2 附证）** | 方向性 regret + Soft-HURT 非回归门；方向性回归可作打回分类排序候选 |
| EVOQUANT | **改造采集候选** | 七策略 Sharpe −0.298→0.538 与我方迭代闭环同构；阶段一 e2e 参照基准 |
| GT-Score | **改造采集候选** | 显著性 + 一致性 + 下行风险合成目标（p<0.01、泛化比 +98%）；报告门统计字段候选 |
| GUARD/FGSE 之外其余新篇 | 待裁 | 随深读终稿逐篇落定 |

## 5. 缺口账（补课批的产物之一）

- TODO：补课批落地后汇总——各角度「无 / 薄」面的实际补充情况、仍未补的面及原因（无支撑可补 / 优先级顺延）。

## 6. 与我方在研件对应关系（四条线）

| 线 | 对应在研件 | 证据基础 |
|---|---|---|
| D2 记忆转正附证 | ReMe A–G 两行式（待 @user 拍板） | G1 线 6 篇：SEPM / HaMo / CALM / FactorMiner / SIM / ReMe + FGSE / GUARD 附证 |
| 打回分类 | 自进化 L2 五+一新件（打回分类 + epoch 计数） | G2 线 W4 四篇 + Continual Evolution（版本可回滚 = 打回落点机制，裁②升 P0） |
| 报告门统计字段 | 决策 0006 四档口径 + 报告三件套 | G3 线 W5 八篇 + Resolution + Harnesses + 2510.21861 Mirror Loop 原文（裁③） |
| 方向门 / 回测可靠性 | 方向谓词门 + 回测评价链 | G4 线 W3 回测 8 篇（第一切口 When Alpha Disappears） |

## 7. 关键证据链例外登记

- **2510.21861（Mirror Loop 原文）**：2607.07663 报告门主依据系转引此文——按裁③取原文研究，二手转引段补课时改引原文。

## 8. 依据文档索引

新 14 篇检索式与方向结论：[three-angle-new-papers-2026-11](literature/three-angle-new-papers-2026-11.md) ｜ 补课批依据：[five-face-coverage-gap-2026-11](literature/five-face-coverage-gap-2026-11.md) ｜ 三份深读：[长程](literature/deepread-long-horizon-2026-11.md) / [RSI](literature/deepread-rsi-2026-11.md) / [量化迭代](literature/deepread-quant-iteration-2026-11.md) ｜ W1–W6 与 ReMe 笔记见 [literature/README.md](literature/README.md) ｜ 中译批进度见 [translations/README.md](translations/README.md)
