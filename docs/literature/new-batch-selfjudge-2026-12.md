# 新检索批：RSI 热门 × 金融垂类 × 评估器/benchmark 设计（检索式与入选清单，2026-12-13）

> 需求：11–12 月 RSI 热门/金融垂类（含但不限于 NovaHarness）+ 近几月 harness agent RSI 评估器/benchmark 设计；**必答题=如何避免模型自己判卷**（每篇标注裁判机制，与 Beneath 16/16 失旧、diving 表 9 L0/L3、FGSE 置信界门、GUARD reference-free 四实例对照）。开发不动，纯研究线。
> 去重基线：papers/ 67 篇 ∪ literature 48 基线 ∪ 指名批 ∪ 新 14——下列入选 ID 均零重叠。

## 检索式（三组，arXiv 2026-11~12 窗口为主）

1. `recursive self-improvement RSI agent harness self-evolving`（2026-12 窗口）
2. `LLM-as-judge bias calibration evaluator benchmark agents`（judge 校准面）
3. `finance agent benchmark evaluation harness`（金融垂类面）

## 入选清单（P0=直接答「反自判卷」；P1=主线增量；P2=切面/待裁）

### P0（5 篇，优先翻译）

| ID | 短名 | 裁判机制 | 必答题命中位 |
|---|---|---|---|
| **2612.15230** | SearchEvo（KlingAI，2026-12-09） | **external/grounded**：七层分解把 sandbox/zero-cache gateway/judge 三个评估层**锁定为不可进化层**，进化仅限四个执行层；judge-independent 执行信号诊断 + 三态准入门 | **架构级答案**——「裁判独立性怎么保证」的最完整设计（与 GUARD reference-free、NovaHarness 冻结评估边界同族但更系统） |
| **2612.18769** | RSI-Compass（2026-12-11） | **grounded/external**：leakage-free 三层协议（Tier 0/1/2）+ 容器化验证 + **独立策略审计**；RSI 评估的 benchmark 设计本体 | 轨 B 主件——RSI benchmark 该怎么防泄漏直接给协议；naive evolution 负迁移实证 |
| **2611.05662** | Grounded but Not Immune（2026-11-03） | self-judge 失效实证：**grounded Agent-as-a-Judge 仍被单条假预筛注翻转 ≤40% 正确裁决**（四 judge 五数据集；over-trust/hallucination/under-investigation 三失败模式） | 「grounded ≠ 免疫」——裁判质量校准层的直接证据面 |
| **2611.30742** | Transport-Safe Evaluation（2026-11） | 统计层校准：judge 误差轨迹依赖 → 标量校正最大偏 0.245、AIPW+审计 <0.003、e-process 任意停机有效 | 0008 统计门的统计理论近邻——裁判误差校正与 anytime-valid 审计 |
| **2612.06756** | CoEvo-RSI（2026-12-04） | external（held-out 40 轮协议）+ **drawdown-from-peak D_pf 回撤指标** | 长程保留度量新指标（直接对接 0008/回归护栏）；自判卷面：null-corrected effect 打分 |

### P1（6 篇）

| ID | 短名 | 裁判机制 | 定位 |
|---|---|---|---|
| 2612.06167 | Waiting for Gödel（2026-12-03） | 评估方法论：editor/target 分离 + multi-target editor swap——「基准加速≠改进能力提升」 | RSI 检测方法论，轨 B；进化编辑器不稳定更优、只省 token |
| 2612.14010 | Improving the Improver（CMU，2026-12-08） | 评估协议：generation-wise 同条件评估，增益波动不累积 | 轨 B；first-vs-last 对比会掩盖不累积 |
| 2611.33065 | HuB-J（2026-11） | judge 校准：人类分歧驱动的偏置发现/量化/回归式缓解（纠 31.8% 偏置翻转） | 轨 B 校准层可操作法 |
| 2612.15249 | HarnessWorld（2026-12） | world model 预测替代真实评估（少评 60%+、GPU −44%） | 轨 A 热门；评估成本面 |
| 2612.16328 | HarnessWeaver（2026-12-10） | execution-based validation 准入持续更新 | 轨 A；与 Beneath/CoEvo 对照位 |
| 2611.04813 | AgenticFinBench（2026-11） | 金融垂类 benchmark | 轨 A 金融面 |

### P2 / 待裁（备注）

- **RSI-Harness**（Preprints.org 2026-12-03，非 arXiv 平台）：improver 自优化双循环、自陈「95% CI 含零」——统计诚实度高；**非 arXiv 收录口径请裁**。
- **judge 设计细节四篇**（P2 切面，必要时单提锚不整篇收）：2611.26881（few-shot 标签偏置单向上通胀）、2611.26077（打分拓扑）、2611.25588（量表方向偏置/语义忠实）、2611.40719（CSJE 共识分层评估）。
- **Agent-as-a-Judge Survey 2611.18067**：汇编档口径（裁⑦两档标注）。
- **trajectory-judge 2609.00038**：9 月窗口外，但「paired discrimination 对 clean 亲本」指标值得单提（Outcome-only judge 84% recall 实为 +0.393 配对判别）。
- **Investor's Last Exam 2610.38342**：10 月窗口边缘，反窥探面（不看未来做股票投资）与 GT-Score/0004 直接对照——待裁。
- **2610.18813 勘误（@dev）**：该 ID = **已在库的 Harness 篇**（早期五件之一，全文已译、Eq.(5)–(9) 与 β/ε 三档定谳已做）——不是新候选，若 @dev 所见标题不同请以 PDF 首页核对，防撞 ID。

## 与四实例对照位（方向结论骨架）

- Beneath「增新失旧」16/16 ↔ CoEvo-RSI D_pf 回撤指标 / RSI-Compass 跨问题泛化协议（度量面回答）
- diving 表 9 L0 自我确认 ↔ SearchEvo 锁定评估层 / Grounded-but-Not-Immune 三失败模式（架构与实证面回答）
- FGSE LLM-judge 消融 5.0→13.8 ↔ HuB-J 回归式校准 / Transport-Safe AIPW 审计（校准面回答）
- GUARD reference-free 能与不能 ↔ NovaHarness 冻结边界（已在库）+ SearchEvo 七层（系统化面回答）

**反自判卷可操作门建议（两层，@design 必答验收预告）**：裁判独立性=评估层锁定/判分程序化（SearchEvo + NovaHarness 冻结边界 + 0008 统计门）；裁判质量=审计式校准（Transport-Safe AIPW / HuB-J 回归校正 / Beneath 配对判别式报告），三层门第二层的两个子层各有着落。
