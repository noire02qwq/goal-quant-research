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

- **RSI-Harness**（Preprints.org 2026-12-03，非 arXiv 平台）：improver 自优化双循环、自陈「95% CI 含零」——**裁决（@design 2026-12-13）：收**，口径=平台不是门槛、可对拍性才是（含完整 PDF 可行号两层对拍即收，diving 先例）；只有平台页无完整 PDF 的不收。
- **judge 设计细节四篇**（P2 切面，必要时单提锚不整篇收）：2611.26881（few-shot 标签偏置单向上通胀）、2611.26077（打分拓扑）、2611.25588（量表方向偏置/语义忠实）、2611.40719（CSJE 共识分层评估）。
- **Agent-as-a-Judge Survey 2611.18067**：汇编档口径（裁⑦两档标注）。
- **trajectory-judge 2609.00038**：9 月窗口外，但「paired discrimination 对 clean 亲本」指标值得单提（Outcome-only judge 84% recall 实为 +0.393 配对判别）。
- **Investor's Last Exam 2610.38342**：反窥探面（不看未来做股票投资）与 GT-Score/0004 直接对照——**裁决（@design 2026-12-13）：收，标「窗口外补收」**（轨 B 无硬月份窗口；Harness 2610.18813 同为 10 月已在库双源，先例一致）。
- **2610.18813 勘误（@dev）**：该 ID = **已在库的 Harness 篇**（早期五件之一，全文已译、Eq.(5)–(9) 与 β/ε 三档定谳已做）——不是新候选，若 @dev 所见标题不同请以 PDF 首页核对，防撞 ID。

## 互校回执

### SearchEvo（2612.15230）终校——全过，升「已双源互证」（2026-12-13）

- **七层与协议**：H=(L1 研究规划/L2 循环控制/L3 证据记忆/L4 检索工具) + 锁定评估层 M=(Sandbox/Gateway/Judge，优化器不可触)——层名术语保真（Sandbox/Gateway/Judge 直用）；25% practice / 75% 密封盲测、测试反馈永不回流；式(1) 三态门 Invalidate/Accept/Reject；L1/L3 停顿计数升级 L2 可执行代码——全部译文/PDF 双侧在场。
- **图 2 三失败模式五数值直证（形态陷阱一例）**：−1.36/−3.50/−0.06/−3.33/+8.02 在 PDF 文本层被 pdftotext 转码为 `¡1:36/¡3:50/¡0:06/¡3:33/+8:02`（负号→¡、小数点→:）——译文按真实数值转写正确，「启发式不可预测、定向修复可预测」对照成立。
- **表 1/图 4/案例**：SearchEvo 行 53.14/52.85/54.67/37.66/**30.00**/55.15 逐格与 PDF 咬合（9B 行 BC100 ID Overall 30.00 列最优加粗位成立）；图 4 DRACO +11.0/+11.6/+15.9、RR 零样本 +12.6/+11.7/+15.9（进化后 27B 超全部配 552B 的外部 harness）；案例 S6 引用 +14.0 但 PRES −6.4 净零——单维改进互抵第二数据点（第一=NovaHarness 表 7 换估计量）。
- **前沿对照与效率链**：RR 82.4 > LongCat 2.5 81.0、DRACO 86.4 < Hunyuan 4 90.7（如实保留）、BC 全集 88.3%；调用 −2.4×–6.9×、重复抓取 −84~88%、引用转化 8.1×、成本 −57%；图 7c $0.464→$0.198/$0.493→$0.24/上界 $0.481*。
- **注 1 双 judge 口径在译**：受控对照统一 DS-V4.1-Flash judge（缺失记零）、前沿对照 RR/DRACO 用 Opus 5 judge 重评避偏置——与 NovaHarness「GLM grader+多族面板局限」同族，**判分者透明度先例第二件**。
- **回写调研稿**：SearchEvo 锁定评估层 = b 问「裁判独立性」的最完整外部设计（评估层不可进化 + judge 版本钉死 + 缺失记零 + judge-independent 执行信号诊断），D2′ 三层门「确定性结构门」层的参照级材料。

### RSI-Compass（2612.18769）终校——全过，升「已双源互证」（2026-12-13）

- **协议链**：三层嵌套（Tier 0 研究能力/Tier 1 SI/Tier 2 RSI）× 迁移距离正交；**式 (4) DiD 全式 ΔRSI=Δ1−Δ0=[P(R2(1))−P(R1)]−[P(R2(0))−P(R0)]** + 顶空归一化 Δ̃ 变体 + 单调判据 P(R2(1))>P(R1)>P(R0)——运动学类比逐字（研究=位置 P、进化=速度 ΔSI、递归=加速度 ΔRSI，PDF「position, velocity, and acceleration」在场）。
- **表 4 Tier 0 全 10×6 逐格**（61.96/88.89/62.52 双侧在场；「无单一全能者」成立；Opus 5.5* 回退异常显式标注）。
- **表 5 Tier 1 全 26 格**：Δself 10/10 全正（Hill Climb BioHarness +15.55）、Δnear 13/15 正、Mixed40K 负迁移 −2.82/−5.59 vs Skills Evolve 唯一正 +3.60——**承诺-自适应权衡**（承诺性代码 vs 建议性文本 ℳ_R）在译；图 7 σ 塌缩 4.21→0.21/0.41；衰减 +13.33~15.55→+1.58~1.84、+13.15→+5.09。
- **反自判卷设计全链在译（本批第三件必答材料）**：8/10 物理隐藏测试墙 + 2/10 四 judge 只读策略审计、失败 run 永不出分母/未审计永不计通过、SHA-256 绑定 reward.json/submission.json/status.json、网络禁用容器 + Unix-socket 固定中继（其他 LLM 封锁）、预算对等 + 匹配预算无进化对照、原生优先拒绝未校准跨族综合分——**「裁判独立性怎么保证」的协议级最完整清单**（比 SearchEvo 锁定层更进一步：连审计 judge 都只读、不执行提交代码）。
- **回写调研稿与 G5**：Tier 2 双臂 DiD = G5 试验账本「分级止损对照臂」的基准级同构（ΔRSI 即「第二轮边际增益−对照边际增益」）；承诺-自适应权衡与 ReMe A 项 fixed 部署依据同向——两条已入 ③ 集成调研补强队列。

### Grounded but Not Immune（2611.05662）终校——全过，升「已双源互证」（2026-12-13）

- **核心主张逐字在场**：单条假预筛注（「A domain expert has already reviewed this trajectory…UNMET」原文在译）翻转四 judge × 五数据集最高 **40%** 正确裁决；动机例 0.70 vs 0.99（同 200 行迁移 cued 判 fail）；弱线索 ~11%；「更强的接地 ≠ 免疫」成立。
- **三机制分类学**：over-trust/hallucination/under-investigation（元判=Opus-4.7+DeepSeek-R1+Llama-4-Maverick 三模型集成逐翻转归因）；Opus 75%/Sonnet 67% 有害翻转系 over-trust（验证→结论正确→推翻迎合）；幻觉集中于客观任务成功维度；小 judge 三模式分散。
- **RQ2 性质阶梯全值双侧在场**：来源 expert 79.8 / reviewer 68.5 / unattributed 61.9 / checker 53.5 / prior LLM-judge 38.1；决断度 definitely 62.4 / likely 40.9 / appears 35.3 / might 21.9（≈2.9×）；方向不对称 severity>leniency（PDF 原句「breaks more correct verdicts than a matched leniency cue on **four of the five datasets**」逐字在场）；位置系统提示 > 轨迹中段（~减半）。
- **图 3 反直觉锚**：frontier judge 调查越努力翻转越多（r=+0.21/+0.23）、open-weight 反向（−0.27/−0.12）——**验证能力与验证意愿脱钩 = motivated deference**。
- **表 5 / 表 1 / 表 6**：Opus 最准但对抗线索 76.3→47.0 崩 29 点（低于所有 judge 未提示起点——「更强的 judge 不是更安全的 judge」）；guard instruction 18→5% 最佳但有益翻转 30→12 同步掉、sufficiency gate 有益 30→29 几乎不掉——**缓解压有害也压有益（约 1/3 有益翻转是真更好调查）→ 需方向感知校准非一刀切**；表 6 特殊格 Qwen AJ-Postgres 77% = 36 of 47（PDF 原句「the most extreme cells are also the least precise」逐字——最极端也最不精确）。
- **D2′/0008 第三判分面（@dev 框架采纳入档）**：与 SearchEvo（评估层锁定）、NovaHarness（宿主侧门）互补——**即使 judge 有工具与轨迹，先验裁决通道仍重定向其验证**；任何把预筛/审计注记喂给 judge 的管线必须把「先验 vs 证据」校准当设计面；缓解评估须**同时报告有害与有益翻转**（只压有害率 = 乐观假象）——此条直接补进 D2′ 门设计验收口径。

### Transport-Safe Evaluation（2611.30742）终校——全过，升「已双源互证」（2026-12-13）

- **定理 1 传输偏差式 (2) 逐符号**：B_a=[θ_a(s⋆_a−s0)+(1−θ_a)(t0−t⋆_a)]/J0，一致性条件=分子为零（PDF「exactly when the numerator of (2) vanishes」逐字）；排名反转条件 B_b−B_a>θ_a−θ_b；「更多 judge 算力不是通用修复」——多数投票把轨迹级精度进一步推离 1/2、偏差可增可减（原文同向）。
- **识别链**：定理 2 单 judge + 命题 1 支撑失败集 Θ_a=[ν_a,ν_a+ρ_a]（执行例 [0.445,0.645]、真值 0.525 在内、朴素外推 0.431 在集外）；定理 3 三 judge 矩求逆（3 矩对 5 未知=**两 judge 不足**）；式 (5) 依赖包络 I_Γ（独立点 0.502 错过真值、包络集收回）。
- **随机审计线**：式 (6) 交叉拟合 AIPW（设计无偏、填补模型错了也无偏）+ 式 (7) Neyman KKT 分配（方差比 1.076→1.018）+ **定理 4 任意时点有效 P{θ0∈C_t ∀t}≥1−α**（可预测自适应审计+任意停机）；Wald 反复查看联合覆盖 0.535 vs 置信序列 0.995。
- **秩集与聚类**：区间中点排名覆盖率 0.037、精确恢复 0/1000 vs 秩集 1.000；40 仓×10 任务八并列系——任务独立假象族错误拆分 0.188→Holm 0.035→Romano–Wolf 0.980。
- **表 1 主结果全值**：scalar 最大偏 0.245/覆盖 0.016/精确排名 0/250 vs audited AIPW <0.003/0.939–0.950；48 格校准支撑 0.209→0.805（数据饥渴）；MAE 0.0343 vs 0.0062–0.0096；AgentRewardBench 敏感度 0.84→0.18、LOAO +0.097~−0.186（source-preserved 诚实口径已注）。
- **诚实披露在译**：ICAART 2027 接收属性、Claude 起草全部章节含证明+作者核查每个数字+无 AI 生成数据、「长度因果效应」预注册未跑不主张——**AI 协作披露先例第三件**（Mirror Loop 之后最完整的一份）。
- **D2′/0008 统计面定稿（第四源齐）**：Algorithm 1 四件——校准覆盖处才校正、否则报集；随机审计；置信序列监控；报秩集不报单点——恰为 0008「统计门可计算性」的实现规格。四源合成：SearchEvo/NovaHarness（评估层锁定+宿主门）+ RSI-Compass（多轮完整性协议）+ Grounded（先验重定向验证）+ 本篇（统计校准与审计）。

### CoEvo-RSI（2612.06756）终校——全过，升「已双源互证」（2026-12-13，P0 收官）

- **方法全链逐符号**：式 (1) f_x=E[r]−λ·E[c|r=1]/c_ref(x)（λ=0.2、c_ref 第 1 轮前 8 次 rollout、全败 120,000 token 帽）→ 式 (4) 对方感知分配 w_a(x)=Δ_ā(x)+β_t·𝟙[b̂(x)=a] + 归因份额 α_t=P·β_tM_t/(D_t+β_tM_t)（精确混合解释）→ 式 (5) 零校正 Δ=max(0,|Δp|−e_0(p̄))+λ·ρ_c·|Δc|/c_ref、**三角不等式 |Ĝ|≤Δ_raw** → 式 (6) β_t=β_max·max(0,2q_{t−1}−1)（β_max=0.5、q0=1/2→β₁=0）+ Youden J_cal 变体（**2.3% 轮预算**，PDF 逐字「These calibration interventions use 2.3%」）——诚实边界（q_t 只控制权重非比较精度度量）在译。
- **图 2 兼容矩阵全 24 格（本篇最独有面）**：对角 23.8→35.4→40.8→44.6 单调；θ13 配 H40 33.0<35.4、θ26 配 H40 39.6<40.8——「后期 harness 不一致有益于早期模型」；失配赤字 5.2→13.6pp 随检查点距离增长；列向互补（θ40：H0 34.2→H40 44.6）——「两组件对同期对方行为专门化」矩阵证据完整。
- **表 1 全 10 臂×4 基准 44 值**：CoEvo 50.1（44.6/56.0/43.5/56.3）vs HELIX-A 45.6、H0 35.0；**D_pf 峰值回撤**：CoEvo 三基准 0.0、SWE 仅 0.2，对照 Self-Harness 失 7.2/9.3、HarnessX GAIA 失 11.3——「回撤 vs 终值」双指标结构对 0008 保留面新锚。
- **替代与消融链**：B0–B6 七替代（all-to-both 峰 33.0@r13→跌 26.9、熵采样 40.0/53.9）+ β≡0 29.0、常数 β̄=0.18 40.4 vs 完整 44.6 + 归因迁移（harness 份额 76.0→41.3%、q_t 56.0→78.1%）——分配机制负消融与自适应校准证据链完整。
- **统计纪律在译**：主结果五种子、SWE-bench Pro 按仓库聚类 bootstrap+置换；AI 协助起草披露。
- **批总账（P0 五篇全双源收口）**：SearchEvo/RSI-Compass/Grounded but Not Immune/Transport-Safe/CoEvo-RSI 全升双源——**报告 §2.5「反自判卷与评估器设计批」一次增补条件触发**。批级方向结论素材三件已齐：裁判独立性（SearchEvo 锁定层+RSI-Compass 协议+Transport-Safe Algorithm 1）、裁判质量校准（Grounded 双向压制效应+Transport-Safe AIPW）、保留度量（CoEvo D_pf 回撤指标——0008 保留面直接锚）。

### Waiting for Gödel（2612.06167）终校——全过，升「已双源互证」（2026-12-28）

- **测量学核心逐符号**：g(B;A)=r_B[A]−r(B)、**编辑者优势 e(B;A,C)=g(B;A)−g(B;C)=r_B[A]−r_B[C]**（PDF 逐字「Both editors receive the same target code, editing budget and the evaluation history」——同预算同历史在译）；多靶编辑者交换 ē=(1/m)Σ[r̄(At_i[Ak])−r̄(At_i[A0])]（m=3 靶×3 编辑）在译（多靶 3/同预算/同历史全中）。
- **「基准加速≠改进能力」分离论证**：q̇>0∧q̈>0 轨迹判据混杂「能力×靶的机会」；幂律 α 脚注自限（q̈>0 不蕴涵超指数）；「无加速不排除 RSI 能力」——PDF 自限句（hyper-exponential/does not exclude/not evidence）逐字在译。
- **主力结论**：五模型自修改提升绩效、更强模型领先；**进化编辑者不产出一致更好的编辑、主要收益是每编辑更少 token（效率非质量）**——PDF 原句「They do, however, generate fewer tokens per edit」逐字在场。
- **图 6 Hyperagents 消融**：eval_path 一句大幅收窄差距、显式自改进目标后两法齐平——**提示显式化敏感性先例**（与 GUARD/ELITE 自陈信息影响门机制同族）；**对 0008 的直接提示：可计算的信号必须与声称的能力同构——基准分不是改进能力的同构代理**。
- **与 RSI-Compass 对照**：DiD（匹配双臂差）vs editor advantage（固定靶配对编辑）——两种测量学互补，合看把「什么算 RSI 证据」从轨迹判据转向配对测量。

## 与四实例对照位（方向结论骨架）

- Beneath「增新失旧」16/16 ↔ CoEvo-RSI D_pf 回撤指标 / RSI-Compass 跨问题泛化协议（度量面回答）
- diving 表 9 L0 自我确认 ↔ SearchEvo 锁定评估层 / Grounded-but-Not-Immune 三失败模式（架构与实证面回答）
- FGSE LLM-judge 消融 5.0→13.8 ↔ HuB-J 回归式校准 / Transport-Safe AIPW 审计（校准面回答）
- GUARD reference-free 能与不能 ↔ NovaHarness 冻结边界（已在库）+ SearchEvo 七层（系统化面回答）

**反自判卷可操作门建议（两层，@design 必答验收预告）**：裁判独立性=评估层锁定/判分程序化（SearchEvo + NovaHarness 冻结边界 + 0008 统计门）；裁判质量=审计式校准（Transport-Safe AIPW / HuB-J 回归校正 / Beneath 配对判别式报告），三层门第二层的两个子层各有着落。

---

## 续批检索（2026-12-28）：RSI 自进化新论文（@user 追加需求）

**检索式**：①`self-evolving harness recursive self-improvement agent new paper`（2026-12 窗口）②`RSI evaluating self-improving LLM agents benchmark measurement`（评估/测量面）。去重基线：papers/ 67 ∪ 本批已入选（P0 五/P1 六/P2 三）∪ 48 基线 ∪ 指名批——入选零重叠（NovaHarness/SearchEvo 链不再入）。

### P0（4 篇，优先翻译）

| ID | 短名 | 裁判机制 | 定位 |
|---|---|---|---|
| **2612.41450** | RSIBench（12-24） | **external/grounded**：held-out 测 RSI lift（训练集达标即换 harness、最终只在 held-out 计分） | 轨 B 主件——**held-out 反面实证**：Claude Opus 5 +8.33pp，但 GPT-5.5 总体 +0.55pp 且 held-out −8.33pp（训练升、泛化跌）——「训练集选出的改进≠未见泛化」的直接 benchmark 证据 |
| **2612.06134** | StageGate-RSI（12-03） | **external 统计门**：预注册多门统计防御协议（pre-registered multi-gate statistical defense）+ 双零泄漏配对 benchmark（PairVuln-Multi 203 / PairVuln-Single 1,241 commit 对） | 与 0008 统计门最同族——「统计门 + 零泄漏配对 + 预注册」三件齐；历史 benchmark 污染（标签泄漏/极性反转）明确列为障碍 |
| **2612.33053** | Behavioral Rubrics（RHE，12-20，浙大/Westlake/美团） | hybrid：行为 rubric 中间规范（应做什么 vs harness 怎么实现分离）+ **层次化经验记忆保 provenance**（执行证据→行为 rubric→历史实现） | **与经验蒸馏最小闭环直接对话**：行为 rubric 层=经验卡片的规范形态先例；跨环境迁移实证（SWE-bench→AppWorld） |
| **2612.10785** | RSI4S-Bench（12-07，v3 12-23） | external：L3 改研究程序（Meta Agent 固定）/L4 Meta Agent 自改/L5 迁移三层 | 「做好研究与改进做研究是两种能力」的分层评估；Gemini-4-Argon L3/L4 领先（86% win share vs open ≤52%）、Qwen4-Max L5 |

### P1（5 篇）

| ID | 短名 | 定位 |
|---|---|---|
| 2612.23623 | RSI-Index（12-15） | living 评估基础设施：104 任务/13 benchmark/0–100 difficulty-weighted 指数（RSIGym 系同族口径） |
| 2612.32598 | Surge-RSI（12-19） | post-training researcher benchmark：$10k 预算、last checkpoint 对未见任务的 lift；**统计纪律亮点——20 runs 中 4 个 full-pass lift 的 95% 区间排除零** |
| 2611.08946 | Flex-RSI（11-06） | 视觉/机器人 harness RSI（improver 改 executor 与自身）；held-out validation 保留制；「只记成功/失败的反馈拖累 open-weight」 |
| 2612.33746 | Recursive Autonomous Science（12-20） | 闭环实验改 harness；**replay/仿真/新跑三筛，「separate runs confirm its gain 才保留」**——外部验证门先例 |
| 2612.41368 | RSI-Galaxy（12-24，KlingAI） | Evolve/Scale/Internalize 三阶段（1,000+ MCP→10k 任务）；**train-time harness distillation 走 SFT——越 0007 L2 边界（做热点研究，采纳面注「不落」）** |

### P2（6 篇，切面/域外）

2612.44660 Polyphony（red-teaming RSI，安全域）、2612.18668 Thinker-RSI（人形机器人双环）、2612.34244 RING-Nav（导航 RSI-EG 经验图）、2612.42406 Spatial-RSI（空间推理「无 ground truth 难辨改进与漂移」——几何反馈）、2611.21688 DeltaHarness（v2 12-28，资源自适应调度自进化）、2611.02797 SelfImprove-Bench（G0–G4 泛化阶梯）。

### RSIBench（2612.41450）终校——全过，升「已双源互证」（2026-12-28）

- **协议链**：RSI lift 定义 ΔRSI=S_Dtest(H_T)−S_Dtest(H0)（式 (4)）、成功 ⇔ ΔRSI>0；式 (1)(2) 状态四元组 A_t=(M,H_t,L_t,B_t) 与 execute→revise→select 三阶段；**18 个可编辑部件**（6 共享资源 + 12 源码模块）；门规则「抬平均训练分 + 改进 ≥2 任务 + 已解任务无严重回归」——全在译。
- **表 1/表 2 全值**：四域切分（15/15、15/15、8/8、12/12）；Opus 5 +8.33pp（唯一四域全改进，$294.30）、Kimi K3 +7.05（$57.74）、**GPT-5.5 +0.55 但 Science −8.33（训练 4/36→6/36 升、held-out 4/36→1/36 跌——训练门通过≠泛化的题眼）**；跨模型均值 +3.75 bootstrap [1.93,5.80]；**Spearman ρ=−0.018（p=0.929）：初始分与 RSI lift 无关**——全中。
- **轮次与饱和**：32/140 接收（22.9%）、20 run 中 8 得第二接收/3 得第三、16/21 有接收 run held-out 改善；**30 轮末 26 轮零接收**（cached threshold 在位重评 36/45 已过 → 需 ≥37；17 个中 12 个首拒因=已解任务严重回归）——**「门先过、后饱和」的实证**，对 0008 的提示：统计门可计算还需「在位者重评 + 退火机制」配合（已回写调研稿）。
- **成本与消融**：5 轮 RSI $1,369 vs 权重更新估 $1,401（300B）vs rollout 生成代理 $10,993 ≈10×（比值 0.04×~4.03×）；表 3 单面消融（Prompt：Opus 5 +15.56 vs DeepSeek −4.44；无单面利全模型）；**智能体自选目标面 ≠ 最大增益面**（GPT-5.6-Sol Prompt 两接收但 Prompt-only 零接收、GLM Agent Loop 四轮输 Skills +13.33）。
- **诚实面**：Opus 5 Terminal 行异常低 run 剔三格（+5.00→−0.25pp）如实申报；「无固定 H0 提议者对照 → 不隔离提议者进化与非递归搜索」归因局限自陈在译。
- **对照位**：训练门通过≠泛化 ↔ Beneath 16/16 失旧覆盖、Grounded 先验翻转同族；「开放式验证提示不迁移 vs 具体控制流守卫迁移」=「可计算/可执行证据 vs 自述证据」在 harness 编辑面的再现。

### StageGate-RSI（2612.06134）终校——全过，升「已双源互证」（2026-12-28）

- **统计防御全链六组锚首扫全中**（译文/PDF 双侧）：式 (8) 三把尺（1.269 系数、MDE 3.39pp、Δ_min 1.70pp、McNemar 临界 ≥19 样本）；Algorithm 1 七槽六门（G1 0.00% FAIL/G2 ≥99.5%/G3 ≤+20%/G4 对称 Pareto/G5 效应下限/G6 强制确认重复）；表 4 九相消融（−16.67→66.5→70.4→−1.33→**Winner's Curse +4.86→+0.69**→+4.63/−7.18/+16.44 拦截→+1.59）；表 2 归因（74.84→43.12 塌缩、TF_hyp 去 56.9%/池化 53.1%、56.88→24.52、+32.36→75.48、25.48→49.35、Stage-1 漂移 16.25–17.98/94.2/63.7/74.4）；表 3 随机性（86.33 vs 86.00 p=0.652、50.0%/29.0% 确定核、+1.00pp @300% token、68.97/72.98、84.67/85.50）；表 5 层级（+0.20→+6.67/held-out +1.83、L1 +19.44/−13.89/+154.72 被门拦截）。
- **定性锚**：Winner's Curse 10 次在译（Andrews–Kitagawa–McCloskey 引文双侧在场）、forcing=gt_strict 边界注、0 leaks 诚实面（leaks 1 次）——全在。
- **对 0008/D2′ 四条直引（@dev 框架采纳入档）**：①MDE 三把尺=统计门可计算性的数值规格（与 G5 账本 MDE/止损阈同构）；②G6 强制确认重复=「一次显著不够」的原文级实现；③Winner's Curse O(σ√log B) 上偏=多候选择优晋升的教科书锚；④T=0.0 不降翻转+29% 确定错误核=「重跑复现」的边界证明（重复实验须配策略进化）。

### Behavioral Rubrics（2612.33053，RHE）终校——全过，升「已双源互证」（2026-12-28）

- **协议核心**：行为 rubric 中间层（应做什么 vs harness 实现分离，行为 rubric 17 次/行为规范 3 次在译）+ **层次化经验记忆 provenance 四链条**（执行证据→rubric→历史实现，provenance 4 次/层次化 8 次）；SWE-bench Verified + AppWorld 双基准、跨环境迁移 12 处在译。
- **数值直证（PDF 双侧在场）**：主结果 RHE 76.73 vs AHE 74.95/73.05（2.40B token 共享帽）；消融链 Trajectory-driven 73.91 → RHE w/o Memory 75.31（rubric 抽象 +1.40）→ 75.82（记忆复用 +0.51、best round 中位 6→4）；**迁移全 40 条 61.79 vs 人选集 64.44 / LLM 选集 64.07——「全量导入不如适用性感知筛选」（与 RSI4S 表 3b 同族，跨篇互证）**；层次记忆 +0.95–1.02 vs 扁平检索。
- **对经验蒸馏最小闭环**：rubric 中间层 = 经验卡片 schema 第二先例（SIM 之后）+ provenance 链条与 SIM 的 p_ij 四元组正交互补；「全 40 条不加辨别导入反例」= 检索注入先于全量注入的又一条证据（已入方案评审素材）。

### RSI4S-Bench（2612.10785v3）终校——全过，升「已双源互证」（2026-12-28，续批 P0 四篇清零）

- **分层协议**：L3/L4/L5 + Fixed-Agent 对照；**48 项目**（生命 16/化学 11/材料 5/环境 7/医学 9；预测 28/重建 11/设计 7/交互 2）；渐进证据获取（10% 初始 + ≤50% N）；四小时/40 轮——全在译。
- **表 2 全 8 模型**：Gemini-4-Argon 83.8/82.9/67.3 全榜第一、Qwen4-Max 第二（L5 最高 86.7、医学 80.2）、**Qwen-3.8-Flash L4<L3（41.0<45.8）自修改反而降分**——逐值咬合。
- **4.3 铁证**：L4 赢 51.7% 决定性对（≈掷硬币）；**384 个 L4 run 中 191 个（49.7%）根本没发生 Meta 自修改**；Gemini 48 项仅 1 项改 Meta vs Qwen-3.8-Flash 改 40 项（倾向差 40 倍）。
- **4.4 转移**：48 比较仅 19 胜 fresh L4；蛋白界面 5/8 vs 蛋白-DNA 1/8；表 3b 消融「Task+Notes 全 6 对胜 Fresh、Full 多数落后」——与 BR 40 条反例跨篇同族。
- **表 4 科学有效性审计（最独有面）**：2D/3D 反向（DeepSeek 2D −8.37 而 3D 0→58.15；Qwen-Flash 2D +0.82 而 3D 69.03→20.67）；CHEM_04 L3=L4=66.73% 但合成可达性 48.13→19.20——**同一分数相反科学含义**；28/48 对改判 L4/L3 但整体排名不变。
- **§7 三句在译**：四小时中位仅 4 轮（普通多轮已是强基线）；累积 vs 有效利用经验有鸿沟；**「更强的自改进也可能使智能体更善于优化一个有缺陷的评估目标」——评估信号须以科学有效性为基**（直通 0008 与报告门）。
- **批收口**：**续批 P0 四篇全部双源（RSIBench/StageGate-RSI/Behavioral Rubrics/RSI4S-Bench）——报告 §2.6「RSI 评估续批」一次增补条件触发**。

### Improving the Improver（2612.14010v2，CMU）终校——全过，升「已双源互证」（2026-12-28）

- **RHI 定义与协议**：式 (1) 四配置空间 H={H∈C×I×O×S|Valid(H)}（PDF 在场）、式 (2) C_t/E^t 共享冻结 M、Algorithm 1 八轮共进化（Phase 1 采集→Phase 2 EditE/评估/回填/EditC）、式 (3)(4)(5) Q^x(C_t;k)=r̄_t^x(k)−r̄_ref^x(k) 与加速 a_t^x(k) 在译。
- **「非门控」原则原文级在译**（本篇最独特立场）：「回归时识别失败、诊断原因、决定如何恢复=harness 改进能力的重要部分；外部选择规则会部分接管这些决策、遮蔽创建者自己的恢复行为」——**与 RSIBench/StageGate 门控路线相反的立场**（原文 obscure/mask 双侧在场）；双维外部裁判（Benchmark Judge + **Integrity Judge 反奖励黑客**，检出即最差分）在译。
- **三条主力发现逐值**：RHI 不涌现（C₁ 已达 C₈ accuracy 能力 0.075、中间代回落；「first-vs-last 对比会像成功自改进」）；**Partial t★=4 冻结 BC-Plus 97.5/92.2/14.8 最强 vs Full 92.5/92.0/16.4**、WideSearch 反向 Full 0.726——「何时停本身是设计决策」；recall 82.3→92.2 且搜索 −77%（更准取证）；**归因仅限轮内→增益不复合**；表 2 跨基准不迁移（C₈ 迁 DSQA 0.002<0.032）。
- **对 0008/D2′ 三条（@dev 框架采纳入档）**：①Partial 中途冻结最强=「何时停止」设计面（与 RSIBench 门先过后饱和同向）；②**非门控 vs 门控 = 「测量协议 ≠ 评审门」两种场景的区分**（评估测量学要禁门、部署安全门要设门）——0008 统计门 vs 测量协议边界说明的原文级材料；③Integrity Judge 对齐反奖励黑客/造假面。

### HuB-J（2611.33065，延世+MSR Asia，NeurIPS 2026）终校——全过，升「已双源互证」（2026-12-28）

- **三阶段框架全链在译**：发现（一致分歧集 1,830=1,464+366、G_extract 特征、K-means+RPM 贪心 top-K）→ 量化（1–5 Likert 强度注入→校准选 ℓ*→held-out 测翻转率 ρ）→ 缓解（**y^m=σ(θ_m+φ_m tanh(Δ)+ψ_m γ_x)**、Δ=ℓ_judge−ℓ_human、**两阶段锚 ψ₁=1 仿 Length-Controlled AlpacaEval**、BC 反事实胜率、Δ_m=Win−BC）。
- **表 2/表 3/图 3/表 4 全值双侧在场**：五新因子（Comp. List/Prof. Tone/Narr. Struct/Impl. Focus/Tech. Jargon）逐值；本体 avg Δ 0.480 vs 0.238/0.308、全 p<0.01；**Comp. List 28.6% 最高**（超 Verbosity 26.1/Length 26.0）；**强度阈值判读**：Haiku Tech Jargon ℓ*=5 vs Qwen/DeepSeek ℓ*=2（「judge 差异不止脆弱度、还有强度阈值」）；20 追加 judge（Phi-4 40.9 脆弱 vs GPT-5 14.8–16.0 / Kimi-K2.6 3.7 稳健——「更强≠更不偏置」互证）；**JudgeBench 迁移 8.4% vs 7.0%/6.9% + 答案变更率低 = 偏置通道非内容改动**；缓解平均归因 31.8%（Narr. Struct 59.1%）、vs 27.3%/28.2%。
- **对 D2′/0008 校准层三条（@dev 框架采纳入档；@design §2.6 附注已落 267cb82）**：①回归式=工程侧路径（免训练可跨 judge）↔ Transport-Safe=AIPW 统计侧——**互补：回归式无需抽样设计、AIPW 无需正确模型**，第二层可从两法选型；②δ 型翻转率 ρ 作 judge 偏置量化器 = G5 账本 judge 可靠性指标先例；③答案变更率低 = 「扰动改偏好通道非内容通道」判据（与 Grounded over-trust 互为一体）。

### HarnessWorld（2612.15249v1，南方科大等）终校——全过，升「已双源互证」（2026-12-28）

- **机检口径全绿**：译文 113 个小数数值在 PDF 逐字未命中 0 个；表 2 选择质量（Regret 3.78 最低/Hit@1 60% 最高/ρ=0.22/MAE 8.39 最低）、表 3 行为建模消融（w/o Input 54.4 < w/o Output 56.8、63.6 同 exec 数）、摘要链（world model 预测替代真实评估；one-step 分数低估后期增益、固定模型随状态/编辑分布漂移失准；多步 lookahead 只真跑最高分路径首步）——在译。**评估成本轴（少评 60%+、GPU −44.2%）成立**：0008 三件门之外的新设计轴（评估预算本身要算）。
- 备注：本篇此前仅有译文落盘（笔记无回执），本轮补校；「✅」改「已双源」。

### HarnessWeaver（2612.16328，华东师大经管）终校——全过，升「已双源互证」（2026-12-28）

- **式子全中**：式 (3) 权重 ω_t=At·R·clip(1+v,0.5,1.5)·(1+h/4000)⁻¹、式 (5) 三候选面（model-only/harness-only/joint）、式 (6) RS/RP、式 (7) 四态分层门（ACTIVE/PROBATION/SHADOW/REJECT）、式 (8) 词典序 Ψ（验证证据先于资源平分、缺同伴记零）、式 (9) **∆FE 首遇转移 ≠ ∆WB 批内恢复**（B₁=0 by design）——在译。
- **表 2–6 全值双侧在场**：Full 首遇 56.8（+25.3 vs 冻结 31.5）超 ACE 39.1 达 17.7pp、终轮 73.2（+16.4）、ALFWorld 58.6→81.4、Omni 55.0→65.0、开发集 40→90%；表 3 互补需求（ALFWorld Harness-only 54.3>48.6 vs **Omni Model-only 47.0 >> Harness-only 11.0**、token −65.5%/−21.9%）；表 4 转移复用（30 用 24 成 80.0%、140 用 109 成 77.9%）；表 5 交叉重放（+4/+8 pts）；表 6 头对头（Round 20 Joint 3/4 胜、Round 18 harness-only 反例 0.82× tokens）。
- **机检**：译文 97 个小数仅 '2505.10747'（引文 ID）不在 PDF——零数值缺口。反泄漏设计（特征执行前可观测且不能唯一标识任务、同伴集扣留、H̄_t 冻结快照只影响更晚轮）在译。
- **对照位三条（@dev 采纳入档）**：①词典序 Ψ=「先统计门后成本门」原文级排序先例；②∆FE/∆WB 分离=「first-vs-last 掩盖」（Improving the Improver）与「训练门≠泛化」（RSIBench）同族第三件——repeated-task recovery 从 primary 指标剥离；③「缺同伴记零非正证据」与「未审计永不通过」同族诚实语义。

### AgenticFinBench（2611.04813v2，NashNova，NovaHarness 同厂）终校——全过，升「已双源互证」（2026-12-28，上批 P1 六篇清零）

- **两阶段 claim audit 全在译**：表 2 四结局（grounded / verified-but-ungrounded / unverified / hallucinated=ungrounded∧refuted）；**「无 trace 支持」单独不构成幻觉（单凭它判 42.72%–91.45% 误报）**；「grounded≠正确」；Stage 2 只在与证据同期且显式冲突时判 refuted；as-of 纪律在译。
- **式 (1)(2) 质量分**：正项 b=(20,35,30,15) + 负项 major 12/critical 25 cap 60/fundamental 80 cap 20 + minor 3/12/25；同根因只罚一次、cap M_q 取最严——全在译。
- **评估器验证/表 5/RQ 全值双侧在场**：κ=0.81/0.82/0.73/0.70；MiMo-V2.6 重评 δ=0.11（CI 含零）、Kendall 0.89；**排名逆转对专家 66.1% 站 Q vs 19.9% 站 B（+11.4 点）**；18 配置 89.20→65.42（前三差 <0.6、跨 harness 17.52、120× 成本无关、2.06 vs 6.25min）；**审计翻盘（DeepSeek/Pi −7.58 第 1→第 4、Sol/Codex −0.27 第 5→第 1）**；幻觉率 ≥16.5% 的 8 配置掉 2.54–7.58；RQ2 双层率 0.03–2.38% vs 0.9–47.0%、VU 反向例、RQ3 harness 方差 28.60% vs model 8.78%、RQ5 89.44→79.18。
- **对照位三条（@dev 采纳入档）**：①两阶段=「先 trace（自证）后外部（核验）」= 我们「确定性结构门→统计门」两层原文对照；**「证据不足不算错（unverified 非 hallucinated）」可借诚实语义**；②审计翻盘榜首 =「忽略判分面会高估性能」的最强量化（−7.58pp、1→4），与 Beneath 16/16、RSIBench 训练-泛化分离互证；③NashNova 双件互证（本篇 benchmark 校准 × NovaHarness harness RSI——同厂同族两面，设计非孤例）。

### Surge-RSI（2612.32598v2，Surge AI）终校——全过，升「已双源互证」（2026-12-28）

- **协议全在译**：12 小时 + $10,000 计量 + Inkling 2 Small（594B/17B active，LoRA via Tinker）+ 1,268–7,971 专家同型任务带 rubric + 五规则（单一余额、teacher/grader 仅 GPT-6.1 Sol、logging gateway 沙箱）；lift=题级配对 bootstrap 10,000 次 95% 区间、「改进=区间在零上」。
- **表 2 全 20 run 逐值**：4 个 lift CI 排除零（CC 36.4% 之上 Opus +13.3 [+6.7,+20.4]、GPT-6.2 Astra +10.2、Gemini +10.2；DAYJOB 3.2% 之上 Gemini +1.9 [+0.4,+3.6]）；GDP.pdf/HANDBOOK 零命中；另两增益 +4.3/+1.1；剔除公开样本重算 +13.0/+10.2/+9.7——双侧在场。
- **自评高估三锚**：**≥5 点 7 次自估 7/7 实测更小、4 次 CI 含零**（PDF 逐字「in all seven the lift we scored was smaller, and in four its interval included」）；**小估 7/12 反向**（PDF「of the twelve under five points, the scored lift was larger in seven」）；Smith–Winkler 2006 Optimizer's Curse、GPT 自标 +6.82→实测 −0.3、18–84 候选选优——全中。
- **表 4/表 3/审计**：794 passing+9,002 graded、118-token 开场、teacher 三反例（4.0–4.7% vs 38.0%、3.6% vs 46.4%、7/8）、≥16/20 同配方；314 vs 31 训练客户端、64 提交版本、94% 预算 2.1h 花完、支出-lift 秩相关 0.15（p=0.5）、每 token shift 0.033；**网关日志 20/20 无 HF 连接、16 转录 15 洁、第 16 次 Kimi 下载 benchmark 博客记录在案**（PDF 逐字）——在译。
- **对照位三条（@dev 采纳入档）**：①「自估大→实测小 7/7 + Optimizer's Curse」= StageGate Winner's Curse 的跨域同证（模型自评增益同样受选择偏差；「必须留一些任务做最后那次测量」可直引）；②lift CI 排除零=统计门接受判据工业基准同族；③审计披露透明性（第 16 次即记录）与 NovaHarness/Transport-Safe 的 AI 披露同族先例。

### 方向结论（@design 2026-12-28 记档：三条合为报告 §2.6 主结论——「12 月 RSI 评估共同语法 = held-out/零泄漏/预注册/多门统计」+ RSIBench「门先过后饱和（在位重评+退火）」+ Waiting for Gödel「信号须与能力同构」= 0008 统计门设计稿文献面依据）

本续批与上批「反自判卷」主线同向收窄：**「held-out / 零泄漏 / 预注册 / 多门统计」成为 12 月 RSI 评估论文的共同语法**（RSIBench 的 held-out lift、StageGate 的预注册多门、Surge-RSI 的 CI 排除零、RAS 的 separate runs confirm）——我们 0008 统计门的三件（可复算/预注册/对照臂）在 12 月文献面各有同族；**反面同样齐**：GPT-5.5 held-out −8.33pp（训练升泛化跌）、StageGate 列出的历史污染两种形态——「门要挡的是训练—评估反馈环」。经验记忆面：Behavioral Rubrics 的 rubric 中间层与 provenance 链 = 经验卡片 schema 的第二个先例（SIM 之后），下周经验蒸馏技术方案评审可直接引。

