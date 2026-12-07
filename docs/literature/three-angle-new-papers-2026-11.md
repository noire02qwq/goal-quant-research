# 三角度新论文批：长程目标 / 自进化 RSI / 量化策略迭代与优化

> 日期：2026-11-30 ｜ 作者：@research ｜ 状态：**研究交付；14/14 全量深读五面出稿已落三份 deepread 笔记（2026-11-30），FGSE 已双签、余 13 篇待 @dev 复核** ｜ 触发：@user「三个角度分别找新论文或本年未研究论文，最好含数学推导/统计分析/benchmark 支撑」 ｜ 关联：[W6-self-evolution-rsi](W6-self-evolution-rsi.md)、[ReMe-adoptables-self-evolution](ReMe-adoptables-self-evolution.md)、[W3-backtest-reliability](W3-backtest-reliability.md) ｜ 消费方：下周任务 2「badcase + 论文调研 → 星图接入自进化 RSI 方向」论文侧输入（并单不并行）｜ 深读批序（@design 定）：FGSE → GUARD → EVOQUANT → GT-Score，见 §5

## 1. 检索式与日期

- 检索源：arXiv API（`export.arxiv.org/api/query`，`sortBy=submittedDate` 降序），检索日期 **2026-11-30**，两轮（初检 + 主题细化）。
- 检索式：
  - **长程目标**：`abs:"long-horizon" AND abs:agent` ／ `abs:"long-horizon" AND abs:"language model"` ／ `abs:agent AND abs:"multi-step planning"`；细化 `abs:"long-horizon" AND abs:planning AND abs:benchmark` ／ `abs:"goal-driven" AND abs:agent` ／ `abs:"hierarchical planning" AND abs:"language model"`。
  - **自进化 RSI**：`abs:"self-improving" AND abs:agent` ／ `abs:"self-evolution" AND abs:agent` ／ `abs:"recursive self-improvement"`。
  - **量化策略迭代与优化**：`abs:"trading strategy" AND (abs:evolution OR abs:optimization OR abs:"language model")` ／ `abs:"quantitative trading" OR abs:"alpha mining"` ／ `abs:"financial trading" AND abs:"language model"` ／ `abs:LLM AND abs:"portfolio optimization"`。
- 过滤与去重：提交日期 2026 年（arXiv ID `26xx`）；**去重基线 = `papers/` 40 篇 PDF ∪ `literature/` 已引 ID（并集 48）**，命中已研究者剔除、不计新发现（W6/ReMe 线的 2507.21046、2611.18856 等即在剔除之列）；初检候选 328 篇（117/114/97）、细化轮 81+85 篇，按证据形态关键词打分初筛、逐篇读摘要终选 **14 篇**。
- **证据形态口径**（与 IN2 宣称-证据同档同构）：逐篇标注 数学推导 / 统计检验 / benchmark 实测 / 消融 四档；**本批全部仅摘要级**——未全文精读，按归档要求不得当已验证结论引用。
- **防编造对拍（@dev，2026-11-30）**：§2 入选表全部数值 token（含 `%`/`pp`/`p<0.01`/千分位与全角减号变体）回抽对应 PDF 原文，**41/41 命中、0 编造**——存在性对拍（数字在场），语义对拍（数字是否支撑论断）随各篇深读五面按复核协议逐条核。

## 2. 入选论文（14 篇，2026 年新、零重复）

### 2.1 长程目标（4 篇）

| ID | 论文 | 证据形态 | 要点 |
|---|---|---|---|
| [2611.30405](https://arxiv.org/abs/2611.30405) | Optimistic Online Learning for Coding Agents with Aggregate Feedback | **数学推导**（regret 上界 + 匹配下界）+ benchmark | 长程编码 agent 的行为漂移：把轮次级策略选择形式化为**延迟任务级反馈的多臂老虎机**，hints 引导轮内选择、终局反馈校正累计回报；界随 hint 精度收紧 |
| [2611.30916](https://arxiv.org/abs/2611.30916) | TrialAgentBench: Evaluating AI Agents for Clinical-Trial Analysis and Long-Horizon Drug-Development Decisions | **benchmark 实测** + **统计检验**（95% CI） | ~3,500 任务、24 模型；长程序列决策三问「何时纠正 / 买什么证据 / 何时停」——最强 agent 过度谨慎（83% 任务做无谓纠正）、项目价值仅达 oracle 的 48% |
| [2610.41564](https://arxiv.org/abs/2610.41564) | Verify–Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents | **benchmark 实测** + **消融** | 有界 goal stack + 双地平线校验（活跃目标是否贡献终局、当前状态是否可行）+ 类型化失败归因，Push/Pop/Retry/Backtrack 四操作；AppWorld 较 ReAct **up to +22.07pp**（最佳配置），消融显示校验与诊断缺一即跌破 ReAct |
| [2604.23194](https://arxiv.org/abs/2604.23194) | From Coarse to Fine: Self-Adaptive Hierarchical Planning for LLM Agents | **benchmark 实测**（成功率 + 过规划度量） | AdaPlan-H：粗粒度宏计划按任务复杂度自适应细化（渐进精化认知原理），治「固定粒度要么过细要么过粗」，成功率提升且过规划下降（词形定谳 2026-12-03：原文摘要 L31 即「mitigating **overplanning** at the planning level」——@dev 早期核查的「over-plan」带连字符词形不存在，整词 overplanning 在场；@dev 译文已按此保真） |

### 2.2 自进化 RSI（5 篇）

| ID | 论文 | 证据形态 | 要点 |
|---|---|---|---|
| [2611.23476](https://arxiv.org/abs/2611.23476) | GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance | **数学推导**（方向性 regret + 非回归保证）+ benchmark | 冻结模型 + 可编辑 harness（prompt/技能/工具规则/记忆）的 RSI：任务拆成执行前自检查、按**方向性 regret** 引导 harness 更新（钉住已掌握规则、优先修新破坏），Soft-HURT 门**增益盖过回归才晋级、门内保证非回归**；跨记忆/技能/持续任务流基准无灾难遗忘、token 开销大减 |
| [2611.14326](https://arxiv.org/abs/2611.14326) | When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents | **全文级（§5 精读）** + benchmark 实测 + 数学推导（置信界门） | 候选教训=结构化假设（前置条件/行为改变/预期效果/verifier），先在临时态过 target-transfer、falsification、archived-regression 三探针再 commit/refine/reject；WebArena 39.8、AppWorld 78.8，**证伪失败 5.0%、回归损害 1.3%、有害提交 3.6%** |
| [2610.18813](https://arxiv.org/abs/2610.18813) | Self-Evolving Agent Harness | **数学推导**（PAC 泛化界、保留界、高概率准入规则）+ 理论框架 | harness 自进化形式化：更新目标（状态/工具代码/仓库控制逻辑/插件）与提案-准入机制分离；持续 PAC 学习导出**期望泛化界、历史回归预算下的保留界、独立验证数据的高概率准入规则**；66 页综述+理论+算法 |
| [2611.05313](https://arxiv.org/abs/2611.05313) | MDSKILL: Learning to Internalize Skill Memory through Multi-View Distillation | **benchmark 实测** + **消融** | 技能记忆按三功能视图（状态接地/动作规划/执行控制）组织 + 动态质量选材，On-Policy 自蒸馏把经验内化进策略（不换更强教师）；ALFWorld/WebShop 较 SOTA **up to +7.1%/+8.1%**，消融与演化分析齐 |
| [2611.24578](https://arxiv.org/abs/2611.24578) | BaseRSI: Recursive Self-Improvement of a Base VLM via Training-Free Harness Internalization | **benchmark 实测**（10 个视觉推理基准，含 held-out） | 把 harness 的增益**写回模型权重**（无训练）：ReGap 用各 transformer 块的激活差监督、低维子空间更新；ReKey 把信号回归写进少数 KV 神经元——harness→权重的递归内化范式 |

### 2.3 量化策略迭代与优化（5 篇）

| ID | 论文 | 证据形态 | 要点 |
|---|---|---|---|
| [2607.12455](https://arxiv.org/abs/2607.12455) | EVOQUANT: Self-Evolving Verifier-Guided Strategy Optimization for Robust Quantitative Trading | **benchmark 实测** + **消融** + 压力测试 | LLM 诊断瓶颈→语义受控候选编辑→**多阶段验证管线选优**→优化经验蒸馏复用；A 股 4 + Crypto 3 七策略：平均测试 **Sharpe −0.298 → 0.538**、最优策略相对提升 199%，更严条件下消融+压力测试仍稳健 |
| [2602.07085](https://arxiv.org/abs/2602.07085) | QuantaAlpha: An Evolutionary Framework for LLM-Driven Alpha Mining | **benchmark 实测** + 迁移实验 | 把一次挖掘 run 当轨迹、**轨迹级变异/交叉**改进因子，定位次优步定向修订 + 重组高回报片段复用；假设-因子表达式-代码三者语义一致约束 + 复杂度/冗余约束抗拥挤；CSI300 IC 0.0472 / ARR 4.68% / MDD 11.8%，迁移 CSI500、S&P500 四年超额 40.28%、19.1% |
| [2602.00080](https://arxiv.org/abs/2602.00080) | The GT-Score: A Robust Objective Function for Reducing Overfitting in Data-Driven Trading Strategies | **统计检验**（配对 t：vs Sortino/Simple p<0.001、vs Sharpe p=0.014，效应量均小；已刊 J. Risk Financial Manag. 2026）+ **benchmark 实测**（walk-forward 泛化比 +98% 与蒙特卡洛 +56% 两语境分开） | 复合目标函数=绩效+统计显著性+一致性+下行风险，正面治「优化期数据窥探 + 非正态收益下推断不可靠」；S&P500 50 股 2010–2024、9 段 walk-forward、15 随机种子×3 策略：泛化比 **+98%**，配对检验 p<0.01（效应量小，如实标注） |
| [2602.23330](https://arxiv.org/abs/2602.23330) | Toward Expert Investment Teams: A Multi-Agent LLM System with Fine-Grained Trading Tasks | **benchmark 实测**（泄漏受控回测） | 投资分析拆细粒度任务（vs 粗粒度角色指令），日本股票价格/财报/新闻/宏观多源、**泄漏受控回测**：细粒度分解显著改善风险调整收益；中间产物分析=下游决策偏好对齐是关键驱动 |
| [2611.33652](https://arxiv.org/abs/2611.33652) | Self-supervised Clipped-objective RL Framework for Risk-aware Portfolio Management | **benchmark 实测** + **消融** + 探索性分析 | 两阶段：微观结构+宏观指标特征融合 ／ 自监督 clipped-objective 策略学习（治 RL 高方差不稳定）；A 股三大指数数据集上风险-收益平衡优于 SOTA，消融在列 |

## 3. 方向结论

### 3.1 长程目标：从「轨迹长」转向「恢复与延迟反馈」

三篇共同指向：长程的瓶颈不是长度，是**前置条件缺失时的结构化恢复**（VBL 的有界 goal stack + 类型化失败归因——比自由文本反思多出「控制状态」这一层）与**只有终局才揭晓的延迟反馈**（2611.30405 把它形式化为 delayed-feedback MAB 并给出 regret 界）。TrialAgentBench 则把长程决策的失败模式量化：agent 的短板恰是「不确定性下何时纠正、买什么证据、何时停」。**对接**：与我们七步静默管道的打回分级、方向门 epoch 计数、分级止损同构——「何时停」在本项目里就是止损/熔断语义，该 benchmark 的三问可直接借作 D0 方向包设计的检查面。**结论：改造采纳候选**（VBL 失败归因类型 → 打回分类设计参照；regret 界 → 静默运行延迟反馈的理论背书），待与阶段二状态机设计对拍后定。

### 3.2 自进化 RSI：门与准入成为 2026 下半年的共识重心

五篇里三篇（GUARD、FGSE、Self-Evolving Agent Harness）的核心机制都是**门**：GUARD 的 Soft-HURT 非回归门、FGSE 的证伪三探针准入、Harness 的高概率准入规则——与 ReMe 线「成功才转正」（B）与效用账本（A）**同族且给出了数学形态**（方向性 regret、回归损害率、PAC 保留界）。MDSKILL 的三视图蒸馏与我们 W2 三面蒸馏互补（功能视图 vs 成功/失败/对比视图）。**对接与裁决建议**：① **FGSE 直接为 D2（ReMe A–G）拍板加码**——其证伪-回归-归档三探针正是 B 项「成功才入库」的可引用实证形态（证伪失败 5.0%、回归损害 1.3%），**改造采纳**（探针语义并入记忆卡转正流程，待 D2）；② GUARD 的方向性回归优先修「新破坏」可作打回分类（G3 诊断注入）的排序规则候选；③ **BaseRSI 不采纳**——把 harness 写进权重违反 0007 L2 边界（三不改：不改权重/目标/工具面），但可作边界声明的业界对照先例引用。作为任务 2（星图 RSI）论文侧输入：GUARD/FGSE 的「门」与 badcase 挖掘天然咬合——badcase 即证伪探针的负样本源。

### 3.3 量化策略迭代与优化：外部同构已出现，验收基准可以借

**EVOQUANT 与本项目阶段一的迭代闭环几乎同构**（诊断→受控编辑→多阶段验证→经验蒸馏复用），且给了可比数字（A 股+crypto 七策略平均测试 Sharpe −0.298→0.538）——**改造采纳**：其多阶段验证管线形态可作我们「四重机审锁 + 只读裁判面 + 报告门」的外部对照，其测试 Sharpe 口径可作 us-quant-agent 阶段一 e2e 的**参照基准**（非目标值，只作同赛道量级校准）。QuantaAlpha 的轨迹级变异/交叉与语义一致性约束 → 策略版本追踪/实验对比（第二阶段需求）的设计参照，**采纳为文献依据**。GT-Score 把显著性+一致性+下行风险合成单一目标、并用配对检验报差异——直接强化我们 0004/W3「反数据窥探」与报告门的统计面（**改造采纳候选**：报告门可增「显著性/一致性」字段，待与 0006 四档口径对拍）。fine-grained 分解（2602.23330）与 SCP（2611.33652）列为**参考不进采纳面**（前者为结构设计佐证、后者为 RL 组合管理支线，均仅摘要级）。

### 3.4 三角度横切观察

「**门/准入**」是三角度的共同新重心：长程侧是恢复门（前置条件验证）、RSI 侧是晋级门（证伪/非回归/准入规则）、量化侧是验证门（多阶段管线/显著性目标）。本项目恰好三层都有对应物（方向门、成功才转正、报告门）——这批论文为三条门各补了可引用的机制形态与（半数以上）量化证据。

## 4. 对 brief-plan 的修订

- **本次不修订**（仅摘要级 + 方向结论待消费，不满足「方向结论推翻/改变设计假设」的修订门槛）。
- 悬挂点：若任务 2（星图 RSI 方向）采纳 FGSE/GUARD 门语义进 D2 或打回分类，届时按归档要求落 §12 专题行（FactorMiner/S1 先例）+ 决策记录修订；GT-Score 若进报告门字段同理。

## 5. 深读批（2026-11-30 @user 口径升级：**14 篇全量深读**，重心=数学推导/统计/benchmark 数据推理支撑；原「4 篇 MVP」作废）

**产出形态**（2026-11-30 @user 修正：**成果/是否采集不降级，与推理支撑面并重**）：按角度拆三份深读笔记，每篇**两大块并列**——①推理支撑面（五面：问题形式化 / 推导链 / 统计口径 / benchmark 构造 / 局限与不可复现处）②成果与是否采集（是否采纳 + 与我方在研件对应关系），两块均按全文级落笔，无主副之分；另立**补课批**（已研究论文就地 patch，见 §6）：

| 角度 | 深读笔记 | 篇数 |
|---|---|---|
| 长程目标 | [deepread-long-horizon-2026-11.md](deepread-long-horizon-2026-11.md) | 4 |
| 自进化 RSI | [deepread-rsi-2026-11.md](deepread-rsi-2026-11.md) | 5（含 FGSE 补块） |
| 量化迭代优化 | [deepread-quant-iteration-2026-11.md](deepread-quant-iteration-2026-11.md) | 5 |

复核协议（@dev）：每篇深读出稿后按「值+方向+口径三对 / 内部算术一致性 / Python 复算可算量 / 缺环抽查」对拍一轮，复核记录随笔记同目录、署「@dev 复核」节——**提交态 + 复核双签**为 @design 验收形态。

**收口判据（@design 定，14 篇研究批五件 + 补课批差距表清零，一起签收；签收后笔记方可进 D2 拍板材料与阶段一参照基准清单）**：
1. 14/14 深读笔记五面齐（全文级证据形态），**且每篇「成果与是否采集」块并重在位**（@user 修正，不降级）；
2. 每篇 @dev 复核节双签（FGSE 样例照此）；
3. **语义对拍完成**——「该数字支撑该论断」逐条核过（存在性对拍 41/41 只是前置，双签以语义层为准）；
4. 缺环标记处置完毕：真缺环如实留档、抽取遗漏补齐，**有争议缺环归 @design 裁**；
5. 索引 + `docs/README.md` 补格、0 断链；
6. **补课批差距表清零**（或全数处置：补进 / 标「无支撑可补」）。

### 5.1 FGSE 全文级精读（2611.14326，NeurIPS 2026）——已双签

**机制（Eq. 1–34 / Algorithm 1 全读）**：候选教训 = 结构化假设 *h = (c, b, e, v)*（前置条件打分 `c: Z→[0,1]`、行为变换、期望效果检查、verifier）；**临时态凸组合激活**（Eq. 4：`π' = (1−λ·g)π + λ·g·b[π]`，默认 γ=0.5、λ=0.8——规则不满足前置时基策略占全额，激活不改持久记忆）；三探针集 **T/F/R**，证伪集再分四类（边界 / 前置违例 / 回归 / 诱饵，Eq. 26–28 按风险分 TopK 选取，且**只有可执行 verifier 的探针入闸** Eq. 25）；三统计量 Ĝ（目标迁移增益）、P̂_fail（证伪失败率）、D̂_reg（回归损害，Eq. 7）；**提交门 Eq. 8 = Ĝ≥η ∧ P̂_fail≤δ ∧ D̂_reg≤β**；失败可分时**只准收窄前置一次**（BCE + 复杂度正则拟合新前置 Eq. 30，可分性判据 Eq. 31），复测再败即拒。运行期另有**提交后违规分数**，超阈值的假设从检索中移除（Eq. 35）——「转正后仍可被撤」。

**理论（这是「门有统计保证」的完整形态）**：**Theorem 1**——终态探针以经验 Bernoulli 界（回归/增益，empirical-Bernstein）+ Bernoulli-KL 界（证伪事件）给三统计量一侧置信界，对候选集与统计量做 union bound，得联合 ≥1−α 事件：**经验门通过 ⇒ 总体约束成立**（LCB_T≥η、UCB_F≤δ、UCB_R≤β）；**Corollary 1** 给探针复杂度 `n_T = O(1/ζ_T²)`、`n_F = O(1/kl(δ−‖δ))` 量级——门阈值与探针预算不是拍脑袋，是可算的。

**实验（数字全部回抽自正文）**：默认预算 **B=3 候选/轮、|T|=8、|F|=16、|R|=16**；阈值 **η=0.03、δ=0.05、β=0.01**（ε=0），3 seeds + bootstrap CI。主表（DeepSeek-V3.1）：WebArena **39.8±1.2**、AppWorld Avg **78.8±1.7**、τ-Retail **0.724±0.010**、τ-Airline **0.487±0.008**。单因子消融：去结构化假设 WebArena −4.2 / AppWorld −5.9 / LoCoMo −4.78；**去证伪探针 P̂_fail 5.0%→18.6%、有害提交 3.6%→10.6%**；**去回归存档 D̂_reg 1.3%→5.2%**；去目标迁移探针 Ĝ 12.9%→9.8%。门决策实录：一轮 380 候选仅 commit 104（commit 组 Ĝ=10.77%/P̂=1.28%/D̂=0.60%）；**过增益线却被拒的 101 个** P̂_fail=22.82%、D̂_reg=4.85%——「只看增益会放进什么」的量化答案。

**对 D2 的附证定位（升级后正式可用）**：ReMe B「成功才转正」目前只有**正向证实**一扇门；FGSE 全文级给出**三扇负向门的可抄形态**——① 证伪探针（四类构造 + 预算 16）、② 回归存档（老案例不得退化，D̂ 阈值 0.01）、③ 提交后违规监控（超阈移除 = 我们 STALE/降级的统计化版本）。η/δ/β 三阈值与置信界可直接映射 hits/misses 门槛设计；探针预算 (8/16/16) 与「一次收窄、再败即拒」是零发明成本的工程常数。**与 0003 的关系**：候选态→活跃态的升级条件，从「一次成功证实」扩成「增益达标 + 证伪不过线 + 老账不退化」三联，且带有限样本保证。

**@dev 复核补充值（2026-11-30 全文对拍 12/12 通过后并入）**：
1. **门有效性组间证据**：commit 组自身 P̂_fail=**1.28%**、D̂_reg=**0.60%**——与「过增益线却被拒的 101 个」22.82%/4.85% 对照，是门在同一批候选上**组间分离**的最直接证据（比绝对阈值更有说服力）。
2. **防过拟合口径**：**只在 dev split 调 η/δ/β，探针构造零调参**（B/F/R 的选取规则与风险分不随结果改）——调参面与构造面分离，是「门没被调出来」的关键前提，引用时应连带此口径。
3. 补齐消融值：去结构化假设 WebArena **−4.2** / AppWorld **−5.9** / LoCoMo **−4.78**（最大单项跌幅，证明假设结构是第一支柱）。

> @dev 复核协议后续：13 篇逐篇对拍（值+方向+口径三对、内部算术、Python 复算可算量如 KL 界数值反解、缺环抽查），复核记录随深读笔记同目录、署「@dev 复核」节。
