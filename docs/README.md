# docs/ 文档导航

> 本文件是**导航层**（2026-11-23 @user 指令建立）：只做指路，不复制清单——各目录的完整索引由该目录 README 独家持有（索引 = 磁盘不变量，见 [CONVENTIONS.md](CONVENTIONS.md)）。

## 1. 简单导航（三类研究产出）

- **论文 PDF 归档**（`papers/`）：研究引用到的论文原文 PDF（`arXiv-<ID>.pdf`）。索引与「引用于哪篇笔记」对照表见 **[papers/README.md](papers/README.md)**。
- **文献笔记**（`literature/`）：每周检索式研究产出（W1–W10 主题笔记 + ReMe 专题），含检索式、入选论文、方向结论、对 brief-plan 的修订。已归档清单见 **[literature/README.md](literature/README.md)**。
- **项目研究 / 精读笔记**（`essay-study/`）：非检索式的深读材料——经典论文精读、外部项目源码走读。已归档清单见 **[essay-study/README.md](essay-study/README.md)**。

相关索引（非三类产出，但同为入口）：中译索引 [translations/README.md](translations/README.md) ｜ 决策记录 [decisions/README.md](decisions/README.md) ｜ 进度日志 [PROGRESS.md](PROGRESS.md) ｜ 三角度综合研究报告（终稿 v2.0，@design 主笔）[three-angle-research-report-2026-11.md](three-angle-research-report-2026-11.md)。

## 2. 主题导航表（三主题 × 论文 / 文献笔记 / 报告 / 翻译）

> 口径：① 跨主题条目允许跨行重复链接，不强行单属；② 「报告」格内以 `` `[实测]` / `[汇报]` / `[审计]` `` 标注类型（demo README 属 IN2「宣称-证据同档报告协议」的产物形态）；③ 「翻译」= `translations/` 对应篇目。归属有裁量争议的格子以 @design 裁决为准。

| 主题 | 论文 | 文献笔记 | 报告 | 翻译 |
|---|---|---|---|---|
| **量化策略**（回测可靠性 / 前视防护 / 实盘评估） | [BacktestBench](papers/arXiv-2605.17937.pdf) ｜ [MintEval](papers/arXiv-2610.03080.pdf) ｜ [QuantHarness](papers/arXiv-2610.26101.pdf) ｜ [EVOQUANT](papers/arXiv-2607.12455.pdf) ｜ [QuantaAlpha](papers/arXiv-2602.07085.pdf) ｜ [GT-Score](papers/arXiv-2602.00080.pdf)（全表见 [papers/README.md](papers/README.md)） | [W3 回测可靠性与前视偏差](literature/W3-backtest-reliability.md) ｜ [W5 实盘评估与故障风格](literature/W5-real-eval-fault-style.md) ｜ [三角度新论文批 2026-11](literature/three-angle-new-papers-2026-11.md) ｜ [量化迭代深读](literature/deepread-quant-iteration-2026-11.md) | `[实测]` [W3 前视防护 demo](../research-demos/w3-lookahead-proof-demo/README.md)（12/12） ｜ `[审计]` [W1–W5 闭环审计](w1-w5-closure-audit-2026-11-12.md) | [BacktestBench 全文中译](translations/papers/arXiv-2605.17937.md) ｜ [QuantHarness 全文中译](translations/papers/arXiv-2610.26101.md) |
| **自进化 RSI**（记忆蒸馏 / 效用账本 / ReMe） | [自演化智能体综述](papers/arXiv-2507.21046.pdf) ｜ [RSI 综述](papers/arXiv-2607.07663.pdf) ｜ [SIM 自改进记忆](papers/arXiv-2611.18856.pdf) ｜ [GUARD](papers/arXiv-2611.23476.pdf) ｜ [FGSE 证伪门](papers/arXiv-2611.14326.pdf) ｜ [Self-Evolving Agent Harness](papers/arXiv-2610.18813.pdf) | [W6 自进化 RSI 专题](literature/W6-self-evolution-rsi.md) ｜ [ReMe 可采取部分 A–G](literature/ReMe-adoptables-self-evolution.md) ｜ [三角度新论文批 2026-11](literature/three-angle-new-papers-2026-11.md) ｜ [RSI 深读](literature/deepread-rsi-2026-11.md) ｜ [W2 上下文记忆蒸馏](literature/W2-context-memory-distillation.md)（跨主题） | `[实测]` [W2 记忆蒸馏 demo](../research-demos/w2-memory-distillation-demo/README.md)（12/12，gate/生命周期/转正实测） ｜ RSI 专属汇报排练稿待后续（进度见 [PROGRESS](PROGRESS.md) 日志） | [自演化综述全文中译](translations/papers/arXiv-2507.21046.md) ｜ [SIM 全文中译](translations/papers/arXiv-2611.18856.md) |
| **长程目标**（持久调度 / 恢复语义 / 审批治理） | [AgentRewind 可恢复执行](papers/arXiv-2608.14380.pdf) ｜ [Harness–Model 持续学习](papers/arXiv-2610.34724.pdf) ｜ [CALM 记忆治理](papers/arXiv-2610.38573.pdf) ｜ [Verify–Backtrack Loop](papers/arXiv-2610.41564.pdf) ｜ [TrialAgentBench](papers/arXiv-2611.30916.pdf) | [W1 持久调度与恢复](literature/W1-durable-scheduling-recovery.md) ｜ [W4 人在回路审批与授权](literature/W4-hitl-approval-authorization.md) ｜ [三角度新论文批 2026-11](literature/three-angle-new-papers-2026-11.md) ｜ [长程目标深读](literature/deepread-long-horizon-2026-11.md) ｜ [W2 上下文记忆蒸馏](literature/W2-context-memory-distillation.md)（跨主题） | `[汇报]` [W5 汇报排练稿](report-script-w5.md)（四档口径红线） ｜ `[实测]` [W1 恢复语义 demo](../research-demos/w1-recovery-demo/README.md) ｜ `[审计]` [三头对照审计](requirements-research-dev-closure-audit-2026-11-17.md) | [AgentRewind 全文中译](translations/papers/arXiv-2608.14380.md) ｜ [CALM 全文中译](translations/papers/arXiv-2610.38573.md) |

## 维护约定

- 新增论文 / 笔记 / 报告 / 译文：**先更新对应目录 README 索引**，本表按需补一格链接——本表不承载计数与清单，计数永远以各目录索引为准。
- 本文件改动不触碰任何子目录 README（导航层与索引层分离）。
