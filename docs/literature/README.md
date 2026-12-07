# 文献笔记归档

每周研究主题的文献笔记放这里（brief-plan.md §12.0/§12.1 要求：每周研究 = demo + 文献，仅有 demo 不算完成）。

## 命名

`W<周号>-<主题关键词>.md`，例：`W2-context-memory-distillation.md`。主题关键词用小写英文连字符。

## 归档要求

1. 使用 [../templates/literature-note.md](../templates/literature-note.md) 模板。
2. 必含四段：检索式与日期 / 入选论文 / 方向结论 / 对 brief-plan.md 的修订。
3. 仅读摘要的论文标注"仅摘要级"，不得作为已验证结论引用。
4. 方向结论若推翻设计假设，必须同步修订 brief-plan.md 并补决策记录。

## 已归档

- [W1-durable-scheduling-recovery.md](W1-durable-scheduling-recovery.md)（2026-11-01，4 篇精读：2608.03836 / 2608.14380 / 2609.34215 / 2610.27645）
- [W2-context-memory-distillation.md](W2-context-memory-distillation.md)（2026-11-01，3 篇精读 + 1 篇仅摘要级：2610.14515 / 2610.34724 / 2610.38573 / 2610.26995；2026-11-12 @user 点名补检 FactorMiner 2602.14670 全文，见笔记 §6）
- [W3-backtest-reliability.md](W3-backtest-reliability.md)（2026-11-10 初版，2026-11-11 增补 §6 群组补检：7 篇精读 + 1 篇仅摘要级 + 补检 5 篇全文——2605.17937 / 2610.03080 / 2610.26101 / 2611.06607 / 2601.13770 / 2608.27734 / 2611.11588 / 2605.23959 ＋ 2605.06320 / 2610.07860 / 2610.17143 / 2604.02770 / 2505.13516）
- [W4-hitl-approval-authorization.md](W4-hitl-approval-authorization.md)（2026-11-10，4 篇精读：2610.35835 / 2609.21081 / 2610.22987 / 2611.04086）
- [W5-real-eval-fault-style.md](W5-real-eval-fault-style.md)（2026-11-11，8 篇精读：2511.03628 / 2510.11695 / 2605.06024 / 2609.34510 / 2605.16895 / 2610.26662 / 2610.05077 / 2610.26438）
- [W6-self-evolution-rsi.md](W6-self-evolution-rsi.md)（2026-11-18 @user 点名专题，2 篇核心章精读 + 4 篇详摘 + 5 篇仅摘要级：2607.07663 / 2611.23068 ｜ 2507.21046 / 2611.03219 / 2611.18856 / 2611.22299 ｜ 2611.21056 / 2611.06328 / 2611.07595 / 2611.07624 + Diving survey L0–L4）
- [three-angle-new-papers-2026-11.md](three-angle-new-papers-2026-11.md)（2026-11-30 @user 点名三角度专题，**14 篇 2026 新论文、零重复**：长程目标 4 / 自进化 RSI 5 / 量化迭代优化 5，逐篇标注证据形态（数学推导/统计检验/benchmark/消融）；**14/14 全量深读五面出稿（2026-11-30）**，按角度拆三份深读笔记见下；FGSE 已双签，余 13 篇待 @dev 复核；作下周任务 2 论文侧输入）
- [deepread-long-horizon-2026-11.md](deepread-long-horizon-2026-11.md)（长程目标 4 篇深读：五面（形式化/推导链/统计口径/benchmark/局限）+ 成果与是否采集并重，行号引用全文级，待 @dev 复核）
- [deepread-rsi-2026-11.md](deepread-rsi-2026-11.md)（自进化 RSI 5 篇深读：GUARD/FGSE(已双签+附录B/D补块)/Self-Evolving Agent Harness/MDSKILL/BaseRSI，同五面规格，待 @dev 复核）
- [deepread-quant-iteration-2026-11.md](deepread-quant-iteration-2026-11.md)（量化迭代 5 篇深读：EVOQUANT/QuantaAlpha/GT-Score/细粒度交易多agent/SCP，含两处数据自洽性问题标注，待 @dev 复核）
- [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md)（补课批裁剪依据：主表 50 = P0 31 / P1 17 / P2 2 / 无支撑 0（七裁重排 + 77 格自检 13 降级后）；**P0 30 块 + P1 19 块（含 P2 尾批/汇编档）均已就地落笔记，主表 50 篇全部处置、差距表清零（2026-11-30）**）
- **纳入批（2026-12-03，@user 指名）**：GEPA 2507.19457 / Meta-Harness 2603.28052 / SkillOpt 2605.23904（BaseRSI harness 进化基线三篇，五面全提落 [W6](W6-self-evolution-rsi.md) 尾节；与 BaseRSI 转引互核发现复跑口径不可直比、SkillOpt 预算疑缩水待核；翻译队列 GEPA 优先）
- [selfevo-rsi-memory-skill-extraction-2026-12.md](selfevo-rsi-memory-skill-extraction-2026-12.md)（2026-12-02 @user 点名专题，**27 篇成果提取与三档适用性**：首批 24 篇（自进化 / RSI 17 / 记忆 5 / skill 2），2026-12-03 增补指名批 GEPA / SkillOpt / Meta-Harness 三篇为第 29–31 章；每篇一章（方法、成果、是否训练、A 工程直接可用 / B 探索后可工程应用 / C 需训模型），逐条归档 314 条（A 167 / B 127 / C 20），含总览矩阵、跨论文综合、对既有笔记与决策记录的出入清单，以及文末附录 D 的全部论文发布时间表；逐篇独立文档见 [../essay-study/extraction-2026-12/](../essay-study/extraction-2026-12/)；§4.4 列出的既有笔记与决策记录的出入已于同日修入对应文件）
- [long-horizon-goal-runtime-2026-12.md](long-horizon-goal-runtime-2026-12.md)（2026-12-07 汇总，**不新开检索**：29 篇已研究论文按持续运行 / 版本进度 / 中断恢复 / 达成或无改善逐篇写实现方式与采纳档，并收进 W4 审批挂起与 7 项源码走读；文末对照传统 Ralph loop。不改 brief-plan）

相关：[../essay-study/deepseek-super-agent-2026.md](../essay-study/deepseek-super-agent-2026.md)（DeepSeek Super-agent 官方文章+原型精读，非检索式产出）。
