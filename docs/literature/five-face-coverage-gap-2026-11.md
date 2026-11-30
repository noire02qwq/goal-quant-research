# 已研究论文「五面覆盖差距表」（补课批裁剪依据）

> 日期：2026-11-30 ｜ 产出：@research 派单盘点（只读 7 份笔记全文 + 2 处 PDF 抽查，未改笔记）｜ 状态：**待 @dev 抽查「无/薄」标注**（防系统性偏松/偏紧），争议项归 @design 裁 ｜ 用途：补课批（@user 指令：已研究论文含数学推导/数据统计/benchmark 支撑但当时没注重研究的，就地 patch 原笔记） ｜ 口径：五面=①问题形式化 ②推导链 ③统计口径 ④benchmark 构造 ⑤局限，各标 有/薄/无（薄=一句话带过无细节；无=笔记未记）。
> 支撑判定=该篇论文本身是否含数学推导/数据统计/benchmark 支撑（优先凭笔记描述，不足处抽读 docs/papers 对应 PDF）；纯综述/position 标「无支撑可补」（不算欠账）。
> P0 映射假设（笔记未直写，按各篇落点推断）：D2 记忆转正附证线→W2 四篇+FactorMiner+SIM+ReMe；打回分类→W4 四篇；报告门统计字段→W5 八篇+2611.23068+2611.22299；方向门/回测可靠性→W3 回测 8 篇。W1 恢复语义、W3 群组补检 5 篇、W6 非记忆类摘要级→P1。
> 笔记规模核对：W1=4、W2=主表 4+FactorMiner 补检=5、W3=7+1+5=13、W4=4、W5=8、W6=11、ReMe 论文=1，主表合计 46 篇。

## 表 A：按笔记分组的逐篇覆盖表（46 篇）

| 笔记 | 论文 ID/短名 | ①问题形式化 | ②推导链 | ③统计口径 | ④benchmark 构造 | ⑤局限 | 支撑判定 | 补课优先级 |
|---|---|---|---|---|---|---|---|---|
| W1 | 2608.03836 Resume Means Resume | 有 | 无 | 薄 | 薄 | 有 | 有支撑 | P1 |
| W1 | 2608.14380 AgentRewind | 无 | 无 | 薄 | 薄 | 薄 | 有支撑 | P1 |
| W1 | 2609.34215 Same Winners, Different Success Rates | 薄 | 薄 | 薄 | 薄 | 无 | 有支撑 | P1 |
| W1 | 2610.27645 CUA-Recovery | 薄 | 无 | 薄 | 有 | 薄 | 有支撑 | P1 |
| W2 | 2610.14515 SEPM | 有 | 无 | 薄 | 有 | 薄 | 有支撑 | P0 |
| W2 | 2610.34724 HaMo | 薄 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W2 | 2610.38573 CALM | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W2 | 2610.26995 SPEM（仅摘要级） | 无 | 无 | 无 | 无 | 薄 | 有支撑¹ | P1 |
| W2 | 2602.14670 FactorMiner（§6 补检） | 有 | 无 | 有 | 有 | 有 | 有支撑 | P0 |
| W3 | 2605.17937 BacktestBench | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W3 | 2610.03080 MintEval | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W3 | 2610.26101 QuantHarness | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W3 | 2611.06607 Hard to Fool | 有 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W3 | 2601.13770 Look-Ahead-Bench | 薄 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W3 | 2608.27734 What survives honest evaluation? | 有 | 薄 | 薄 | 有 | 薄 | 有支撑 | P0 |
| W3 | 2611.11588 FinCutBench | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W3 | 2605.23959 When Alpha Disappears（仅摘要级） | 薄 | 无 | 无 | 薄 | 有 | 有支撑 | P0 |
| W3 | 2605.06320 LATTE（§6 补检） | 有 | 无 | 有 | 有 | 薄 | 有支撑 | P1 |
| W3 | 2610.07860 WorkflowOps（§6 补检） | 有 | 无 | 有 | 有 | 有 | 有支撑 | P1 |
| W3 | 2610.17143 OpenDGO（§6 补检） | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P1 |
| W3 | 2604.02770 Role Clarity（§6 补检） | 有 | 无 | 薄 | 薄 | 薄 | 有支撑 | P1 |
| W3 | 2505.13516 HALO（§6 补检） | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P1 |
| W4 | 2610.35835 I-HITL | 有 | 薄 | 薄 | 薄 | 有 | 有支撑 | P0 |
| W4 | 2609.21081 Loopjacking | 有 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W4 | 2610.22987 From Approval to Abuse | 有 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W4 | 2611.04086 Permitted but Unauthorized | 有 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W5 | 2511.03628 LiveTradeBench | 薄 | 无 | 有 | 有 | 有 | 有支撑 | P0 |
| W5 | 2510.11695 Agent Market Arena | 薄 | 无 | 有 | 有 | 有 | 有支撑 | P0 |
| W5 | 2605.06024 Strat-LLM | 有 | 无 | 薄 | 薄 | 有 | 有支撑 | P0 |
| W5 | 2609.34510 Can AI Make Money in Crypto? | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W5 | 2605.16895 The Alpha Illusion（立场论文） | 有 | 无 | 薄 | 薄 | 薄 | 有支撑² | P0 |
| W5 | 2610.26662 AllPath | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W5 | 2610.05077 Execution Assumptions | 有 | 无 | 薄 | 有 | 有 | 有支撑 | P0 |
| W5 | 2610.26438 Fake News, Real Crashes | 有 | 无 | 有 | 有 | 有 | 有支撑 | P0 |
| W6 | 2607.07663 RSI Survey（核心） | 有 | 薄 | 薄 | 无 | 薄 | 无支撑可补³ | — |
| W6 | 2611.23068 Resolution Hypothesis（核心） | 有 | 薄 | 有 | 有 | 有 | 有支撑 | P0 |
| W6 | 2507.21046 Self-Evolving Agents Survey（详摘） | 有 | 无 | 无 | 无 | 薄 | 无支撑可补 | — |
| W6 | 2611.03219 Continual Evolution without Forgetting（详摘） | 薄 | 无 | 薄 | 薄 | 薄 | 有支撑 | P1 |
| W6 | 2611.18856 SIM/CRSI（详摘） | 薄 | 无 | 有 | 薄 | 薄 | 有支撑 | P0 |
| W6 | 2611.22299 Harnesses That Improve Themselves（详摘） | 薄 | 无 | 薄 | 薄 | 薄 | 有支撑 | P0 |
| W6 | 2611.21056 Elite（摘要级） | 无 | 无 | 薄 | 薄 | 薄 | 有支撑 | P1 |
| W6 | 2611.06328 EvoCodeAgent（摘要级） | 无 | 无 | 无 | 薄 | 薄 | 有支撑 | P1 |
| W6 | 2611.07595 Evolver（摘要级） | 无 | 无 | 无 | 薄 | 薄 | 有支撑 | P1 |
| W6 | 2611.07624 Beneath the Surface（摘要级） | 薄 | 无 | 薄 | 薄 | 薄 | 有支撑 | P1 |
| W6 | Diving into Reliable Self-Evolving Agents Survey（摘要级） | 薄 | 无 | 无 | 无 | 薄 | 无支撑可补 | — |
| ReMe | 2512.10696 Remember Me, Refine Me（ACL'26 Findings） | 薄 | 无 | 薄 | 有 | 薄 | 有支撑 | P0 |

¹ SPEM 支撑判定经 docs/papers/arXiv-2610.26995.pdf 抽读确认（ALFWorld+SkillsBench 双基准、full-load/flat-retrieval/graph 三类基线、87.1% 成功率/38.38% reward、正文含形式化记号）；笔记仅摘要级，五面全空。
² The Alpha Illusion 虽为立场论文，但含自复现（gross $106.4K→net $102.3K、Sharpe 0.43→0.22）与 35/40 摩擦单元统计，故不标「无支撑可补」。
³ 2607.07663 为综述；其作为报告门主依据的 Mirror Loop 实验经 pdftotext 核实系引用文献 [140]=arXiv 2510.21861，非本文自做——若补课应补 2510.21861 原文。

### 提及级（笔记仅一句带过、无五面处理，不计入 46 篇主表）

| 笔记 | 论文 | ① | ② | ③ | ④ | ⑤ | 支撑判定 | 补课优先级 |
|---|---|---|---|---|---|---|---|---|
| W3 §4 | MetaGPT（摘要级经典对照） | 无 | 无 | 无 | 无 | 无 | ? | ? |
| W3 §4 | ChatDev（摘要级经典对照） | 无 | 无 | 无 | 无 | 无 | ? | ? |
| W4 §4 | MultiAgentBench（群组候选，摘要级） | 无 | 无 | 无 | 无 | 无 | ? | ? |
| W4 §5 | Communication Survey §5.5（群组候选，摘要级） | 无 | 无 | 无 | 无 | 无 | 无支撑可补 | — |

另：W3 §3 引 QuantCode-Bench（MintEval 内的读码 judge 对照基线）、W1 §3 引 REMIT（2608.03836 内系统），笔记未单列条目，不计入。

## 表 B：汇总

**P0（28 篇）——与四件在研件直接相关**

- D2 记忆转正附证线（6）：2610.14515 SEPM、2610.34724 HaMo、2610.38573 CALM、2602.14670 FactorMiner、2611.18856 SIM/CRSI、2512.10696 ReMe
- 打回分类 / 审批授权（4）：2610.35835 I-HITL、2609.21081 Loopjacking、2610.22987 From Approval to Abuse、2611.04086 Permitted but Unauthorized
- 报告门统计字段（10）：2511.03628 LiveTradeBench、2510.11695 Agent Market Arena、2605.06024 Strat-LLM、2609.34510 Can AI Make Money in Crypto、2605.16895 The Alpha Illusion、2610.26662 AllPath、2610.05077 Execution Assumptions、2610.26438 Fake News Real Crashes、2611.23068 Resolution Hypothesis、2611.22299 Harnesses That Improve Themselves
- 方向门 / 回测可靠性证据基础（8）：2605.17937 BacktestBench、2610.03080 MintEval、2610.26101 QuantHarness、2611.06607 Hard to Fool、2601.13770 Look-Ahead-Bench、2608.27734 What survives、2611.11588 FinCutBench、2605.23959 When Alpha Disappears

**P1（15 篇）——含支撑但非四件直接**

- W1 恢复语义/故障注入（4）：2608.03836 Resume Means Resume、2608.14380 AgentRewind、2609.34215 Same Winners、2610.27645 CUA-Recovery
- W2 技能库备选（1）：2610.26995 SPEM
- W3 §12.2 群组角色分工补检（5）：2605.06320 LATTE、2610.07860 WorkflowOps、2610.17143 OpenDGO、2604.02770 Role Clarity、2505.13516 HALO
- W6 自进化非记忆类（5）：2611.03219 Continual Evolution、2611.21056 Elite、2611.06328 EvoCodeAgent、2611.07595 Evolver、2611.07624 Beneath the Surface

**无支撑可补（3 篇）**：2507.21046 Self-Evolving Agents Survey、2607.07663 RSI Survey（见注 ³）、Diving into Reliable Self-Evolving Agents Survey

**提及级 4 篇不计入主表**：MetaGPT、ChatDev、MultiAgentBench（支撑判定 ?）、Communication Survey（综述→无支撑可补）

**主表合计：46 = P0 28 + P1 15 + 无支撑可补 3**

## 裁剪提示

- ②推导链是全仓系统性缺口：46 篇中仅 4 篇非「无」（Same Winners、What survives、I-HITL、2607.07663），且全部只到「薄」，无一篇展开过证明/界——补课若要补此面，优先取 2609.34215、2610.35835、2608.27734 三篇原文。
- ③统计口径为「无」的 6 篇：2610.26995 SPEM、2605.23959 When Alpha Disappears、2611.06328 EvoCodeAgent、2611.07595 Evolver、2507.21046、Diving survey；其中 P0 只有 When Alpha Disappears。
- P0 中覆盖最薄者（五面≥3 项薄/无）：SPEM（全空）、2611.18856 SIM、2611.22299、2605.23959——均为摘要级/详摘级，是补课批的第一优先切口。
- W5 八篇②推导链全空属该主题天然属性（实证评测类），不算欠账；同理 W6 五篇摘要级①多为无，属覆盖深度问题而非论文无支撑。

## 待 @design 裁的边界项（盘点方标「?」/边界，共 6）

1. **2609.34215 Same Winners**：4 量报告口径是否算「报告门统计字段」——现按 W1 恢复评估口径标 P1，若归报告门则升 P0。
2. **2611.03219 Continual Evolution**：落点「版本可回滚+应用走审批」与打回分类相邻但非直接，现标 P1，可上调。
3. **2607.07663 RSI Survey 的被引原文 2510.21861**（Mirror Loop 实验出处）：是否纳入补课批取原文。
4. **提及级 MetaGPT / ChatDev / MultiAgentBench**：支撑判定与优先级均 ?（笔记无五面描述、PDF 未入库），是否出圈。
5. P0 四条线的映射是盘点方**推断假设**（笔记未直写落点），请 @design 确认或改线。
6. W2 主表行数按 5（含 §6 补检 FactorMiner）计，与早前「3+1」口径的差异已按笔记实态处理。
