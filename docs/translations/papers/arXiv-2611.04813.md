# AgenticFinBench：面向真实世界请求的多样任务评估金融智能体（AgenticFinBench: Benchmarking Financial Agents on Diverse Tasks from Real-World Requests）

> 来源：https://arxiv.org/abs/2611.04813
> 原文：docs/papers/arXiv-2611.04813.pdf（v2，2026-11-04；文档日期 2026-10-29）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§6 + 式 (1)(2) + 表 1–7 全值；附录 A–H 诚实声明；参考文献保留原文）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**上批 P1-⑥——轨 A 金融面**：金融垂类 benchmark——与 NovaHarness 同厂 NashNova Research；two-stage claim audit 把 hallucination 判为「无 trace 支持且被外部证据驳斥」）；docs/three-angle-research-report-2026-11.md（W6 RSI 线——**「裁判=两阶段证据审计」的原文级实现**）
> 发表信息：arXiv:2611.04813v2 [cs.AI]；**NashNova Research**（**与 NovaHarness 2612.07186 同厂**——本批双件互证）；Core Contributors：Shu Zhou（shuzhou@nashnova.com）、Ziyang He；Contributors：Yuxin Rao、Yudong Fang、Jiali Qian、Dongyuan Chen、Juntao Zhang；Project Leader：Yong Hu（yonghu@nashnova.com）；项目页 nashnovaresearch.github.io/AgenticFinBench/

> 译注（互校锚点）：①**两阶段 claim audit 四结局表 2**（grounded / verified-but-ungrounded / unverified / hallucinated=ungrounded∧refuted——**「无 trace 支持≠幻觉」**）；「若只凭无接地判幻觉，42.72%–91.45% 会误报」；②**式 (2) Qq=min(Mq, max(0, Wq−D_rub−D_hall))** + 正项预算 b=(20,35,30,15) 式 (1) + 负项 severity（major 12/critical 25 cap 60/fundamental 80 cap 20；扩展 minor 3/major 12/critical 25 cap 60）+ **同根因只罚一次、实证 B−Q 隔离审计效应**；③**表 3 专家一致（四类 κ=0.81/0.82/0.73/0.70，与专家间一致相当）**+ 表 4 偏好对齐（随机对 Q 73.3 vs B 67.8 超 5.5 点、逆转对 66.1 vs 19.9）→ **δ=0.11 [−0.87,0.63] 自偏好效应不显著** + Kendall 0.89；④**表 5 全 18 配置 Q 全值**（GPT-5.6 Sol/Codex 89.20 第一、DeepSeek/Codex 88.79 第二、**同模型跨 4 harness 17.52 点差**、Sol/Pi 2.06min vs Codex 6.25min 差 0.57 点、**成本 120× 与质量序无关**、最贵 Sol/DSH 第 12）；⑤**RQ1 审计翻盘：基线第一深寻/Pi −7.58 掉第 4、GPT-5.6 Sol/Codex −0.27 升至第 1**（幻觉率 ≥16.5% 的 8 配置掉 2.54–7.58、Codex GPT 四配置 ≤3.1% 掉 ≤0.27）；⑥**RQ2 幻觉双层率**（claim 0.03–2.38%、response 0.9–47.0%；GPT-6 Astra 0.9% 但 VU 14.78% vs DeepSeek/Pi 41.7%/1.48% 反向）；⑦**RQ3 harness 28.60% vs model 8.78%（VU 率方差），Q 上反过来 2.38% vs 3.74%**；⑧RQ4（可控配置+类别后接地差 26.3pp、8.3pp）；⑨RQ5（Q 89.44→79.18、幻觉响应 12.2→19.6%、扣分 1.09→2.90；类别 DC 最高 90.42/IP 最低 78.88；比较类幻觉 22.5%；推理缺口 45.83%+17.07%=62.90%；定量建模 27.59%）——均在译文落位。

## 摘要

金融智能体正成为一类重要的现实 AI 系统。**金融任务类型与难度跨度大，许多是开放式、无 ground-truth 答案**。但既有基准既不捕捉这种广度与开放性、也不把 grounding（接地）与正确性分开。本文提出 **AgenticFinBench**——**230 个真实世界金融任务**、跨 **8 类、2 语言、4 复杂度层级**的基准；并提出**无参照评估框架**：问题特定评分细则 + **两阶段主张审计**（检测幻觉——定义为「无智能体 trace 支持、被外部证据驳斥的主张」）。该框架更贴近金融工作实际评估方式。18 个智能体配置实验三大发现：**(1) 忽略幻觉会高估智能体性能：幻觉审计把基线榜首的分数压低 7.58 点、使其从 B 第 1 掉到 Q 第 4（DeepSeek V4.1 Flash/Pi；§5.3.1 逐配置详情）；(2) harness 差异解释的证据接地方差高于模型差异（28.6% vs 8.8%）；(3) 质量分从直接检索的 89.44 跌到最复杂任务上的 79.18**。案例：智能体难以解释事件如何影响公司利润或股价、难以一致基准比较财务数据、难以论证其结论。**目标：推进金融推理、事实核验与智能体设计。**

> 图 1：18 配置同 230 题上的每题生成成本 vs 平均质量分 Q（颜色=模型、实线连同模型多 harness；虚线阶梯=各成本预算下最佳观测质量）。

## 1 引言

金融是 AI 智能体最活跃的应用域之一。请求从公司与行业研究到宏观与政策分析、难度从财报数字问题到深度研究与投资规划。**许多请求是开放式的：允许数个可辩护的结论、无 ground-truth 答案**——可影响现实金融决策，**幻觉事实或数字的代价可能很高**。既有基准三大不足：①**任务类型与难度多样**（数值推理/金融搜索基准只覆盖现实金融请求的一部分）；②**无 ground-truth 答案**（假设/情景/权衡型请求无法对照参照答案评分）；③**接地 vs 正确性**（rubric 不核验个别事实；主张「有证据」与「是真的」是两个问题——既有方法只查其一、或对 trace、或对外部源）。AgenticFinBench：**230 任务 + 无参照评估框架**（问题特定 rubric 含正负条目评任务完成与分析质量 + **两阶段 claim audit**：先 trace 证据、证据不足或冲突时再外部核验；审计结果入质量分并另报幻觉与接地指标）。评 18 个「模型×harness」配置。

**贡献三条**：①**基准**——230 任务×8 类×2 语言×4 复杂度 + 问题特定 rubric + 18 配置的响应与执行 trace + 逐主张审计判定；②**证据驱动评估框架**——无参照×rubric×两阶段 claim audit、审计证据入质量分、经专家标注验证；③**实证三发现**（同摘要，含「任务完成可掩盖事实错误」「须评完整 model–harness 配置」与复杂任务差距）。

## 2 相关工作（要点）

**金融基准**：FinQA/ConvFinQA/TAT-QA/FinanceBench（数字推理）；FinBen（NLP 套件统一）；FinSearchComp（金融搜索）；Finance Agent Benchmark 与 FinanceQA（分析师工作）；EDINET-Bench（日文年报专家级分析）；BizFinBench v1/v2（业务数据）；WildBench/Arena-Hard（真实对话日志）。**AgenticFinBench 用真实请求但无参照答案**（表 1 对比：本基准 Reference-free ✓、Claim audit ✓、Own trace audit ✓、New external evidence ✓、Task-specific rubric ✓——**九基准中唯一五项全 ✓**）。**长文事实性与幻觉检测**：FActScore/SAFE/VeriScore；PHANTOM（长上下文 QA）、FinGround（原子主张核验+归因纠正）、FinLFQA、DeepHalluBench（审计研究轨迹）——**本基准同样对自身 trace 审计、另对无支撑主张外部核验（把「真但无接地」与「事实错误」分开）、并把结果喂进 rubric 分**。**Rubric 与深度研究评估**：HealthBench/PRBench/ResearchRubrics/OpenRubrics；DeepResearch Bench（自适应+引用核验）；Mind2Web 2（agent judge）；FinDeepResearch/BigFinanceBench/ICBCBench；FinTrace（工具调用/中间步/输出对专家轨迹）；FinFIRST（原子 rubric 到信息获取/源核验/答案形成）——**本基准把 claim 级审计证据纳入 rubric 评分、事实错误直接拉低质量分**。

## 3 AgenticFinBench

**3.1 概览与任务分类。****任务定义**：每个任务取自真实世界请求的单个金融问题、无参照答案——系统须交付开放式分析、可用工具检索与计算。**分类按「交付形态」与复杂度**（非主题/格式）：**8 类**——知识问答、数据与计算、筛选、比较、投资研究、金融分析、事件分析、投资规划（写研究报告=投资研究；检索一份报告=数据与计算）；**复杂度 L1–L4** 反映所需综合与决策自主度（直接检索→综合研究/决策设计）。图 2 每类一题+一正一负 rubric 条目示例（如 DC 类「Digiwin Software 做什么业务」+9 项定义/负项 −12「把 ERP 仅当财务软件」；IP 类「对海天味业做 DCF 估值」正项「FCF 定义与折现率匹配」负项 −12「FCFF 用股权成本折现而不解释口径转换」）。**数据统计**：230 题（中 189/英 41）；**投资研究 27.0%、知识问答 21.3% 最大**；**L3+L4=65.2%**；rubric 条目中位 35（正 27/负 8）。

**3.2 构建过程。**①数据源：种子与扩展批取自 **30 天 14,697 条请求**、英文批取自另 **23,731 条交互记录**；②过滤与采样：规则滤重、去跑题/上下文依赖/「保证收益或指定交易价」请求→语义筛；种子批跨天随机、扩展批分层每用户 ≤3 题、英文批人工选自包含可核查请求——**覆盖真实请求但非生产流量的概率样本**；③匿名化与编辑：去个人用户信息、其余保原措辞（含非正式表达）；④标注与质量控制：专家逐题人工检查去非良构/不清者 → **230 题=种子 44+扩展 146+英文 40**。

## 4 评估框架

（图 5 评估管线三件：①冻结输入——问题 rubric+配置响应+trace；②两阶段证据审计；③质量计分——正负条目+事实可靠性负条目合成单分。）

**4.1 问题特定 rubric。****构建**：循 DeepResearch Bench，从**仅问题文本**生成任务特定准则——**DeepSeek V4.1 Flash 起草、另一次调用复核，两调用都不看系统响应（rubric 不拟合任何响应）**。**计分结构**（循 ResearchRubrics）：rubric 分正项 P_q 与负项 N_q；二元判定 x_qi(a)∈{0,1}、z_qj(a)∈{0,1}；**正项四维固定预算 b=(20,35,30,15)**（任务完成/解释推理/证据与准确/范围与适用性），维度预算在该维条目间均分：

**w_qi = b_d/|P_q,d| (i∈P_q,d)，　Σ_{i∈P_q} w_qi = Σ_d b_d = 100**　　(1)

满足正项得 w_qi。**负项严重度**（起草时定级并复核）：**major 12 分 / critical 25 分（cap 60）/ fundamental 80 分（cap 20）**——fundamental 保留给颠倒问题核心概念或任务的错误。

**4.2 两阶段主张审计。**审计**把接地与事实正确性分开**：前先抽原子主张 C(a)={c₁,…,c_m}（可独立核验、保留原文关键限定词；每响应抽一次）。**表 2 四结局**：grounded（S1 grounded）；**verified but ungrounded（S1 ungrounded、S2 verified）**；unverified（unverified、无充分证据不判假）；**hallucinated（S1 ungrounded ∧ S2 refuted）**——**grounded 主张仍获事实裁决（可复用 trace 证据），但诊断类保持 grounded**。**Stage 1 溯源**：审计员查**完整 trace 是否支持主张全部实质内容与关键限定词**：P(c,τ)∈{grounded,ungrounded}；有效证据=工具与 API 输出、检索文本、**操作数出现在 trace 中的计算**；**系统自己的推理/计划/重述不算**。**Stage 2 核验**：复用可靠 trace 材料、证据不足或冲突时另寻源或计算：V(c)∈{verified,refuted,unverified}；**官方文档与一手数据优先**；**只在与证据显式冲突时判 refuted**、无充分证据保持 unverified；**「latest」等相对表述指各响应生成时间**；每主张保其声明期间、审计员只用同期证据驳斥。**幻觉判据**：仅当 ungrounded ∨ refuted 同时成立——**「无接地或未核验」单独不构成幻觉**；反之 grounded≠正确（响应复述错误工具输出→**继承错误仍 grounded**——源自源而非模型）。**两阶段都要：若只凭 ungrounded 算幻觉，42.72%–91.45% 的标记会是误报**（其最终 verified）。

**4.3 质量分与诊断指标。****事实可靠性惩罚**：每条被驳主张（无论 grounded 与否）对照保存的驳斥证据与全文**复查**——若证据与响应实际断言不矛盾则**撤回驳斥**；受影响 ungrounded 主张诊断保守改为 unverified（非自动 verified）、原始审计标签只留溯源。**已确认事实错误**链到基线负条目、或（未全覆盖时）链到**扩展条目**（严重度按错误对响应影响）：**minor 3（不削弱所问）/ major 12（削弱实质事实/解释/比较）/ critical 25 cap 60（颠倒核心结论/作废必要证据/破坏关键计算）**；**同根因只罚一次**；基线负条目已全覆盖的错误只经该条目罚；审计还复核正项——**只有错误作废其整个通过条件时正项才变不满足**。**质量分式 (2)**：

**Q_q = min(M_q, max(0, W_q − D_q^rub − D_q^hall))**

W_q=Σw_qi x_qi 为审计复核后正分；D^rub/D^hall=基线组与事实可靠性组的有效惩罚（**同根因组罚其触发条目最高名义罚、减去该错误已扣的正权重**）；M_q=触发条目中最严 cap（无则 100）。**基线分 B_q 对仅 rubric 判定做同聚合、省审计复核与事实可靠性条目——Q−B 隔离审计效应**。配置分 Q(s)=均值；CI 自题级 bootstrap。**诊断指标**（用与惩罚判定同源的调和后裁决、与 Q 分报）：**响应级**——含 ≥1 幻觉主张的响应份额；**主张级**——四结局份额（接地率、VU 率、未核验率、幻觉率、合 100%）；**未确认率 U=幻觉+未核验之和=幻觉率上界**。

**4.4 验证评估器。****专家一致**：1800 响应（100 题×18 配置）随机抽 → Stage 1 2,126 主张、Stage 2 1,372 无接地主张、基线 rubric 条目 2,955；三资深金融专家中两人盲标、第三者仲裁。**表 3**：评估者 vs 专家——Stage 1 92.33%（κ 0.81）、Stage 2 91.62%（0.82）、正项 87.14%（0.73）、负项 84.84%（0.70）；**各任务与专家间一致相当**（93.13/0.86、90.31/0.81、86.37/0.73、85.37/0.71）。**评估器重叠**：判 rubric 的 DeepSeek V4.1 Flash 同时是 4 个被评配置（Codex CLI/Pi/DSH/WorkBuddy）的底层 → 用族外 **MiMo-V2.6** 重评 100 题 → **自偏好效应 δ=0.11 点（95% CI [−0.87, 0.63]）**、两 judge 配置排名 Kendall **0.89**。**专家偏好对齐**（表 4）：随机对 Q 73.3% vs B 67.8%（**+5.5 点 [2.8, 8.2]**，接近专家间 71%）；**排名逆转对（B 与 Q 反向）专家 66.1% 站 Q vs 19.9% 站 B**、Q 超「每条幻觉主张简单罚 8 分」11.4 点（[4.1, 18.7]）——**审计改变顺序时专家通常站队审计；梯度惩罚优于简单惩罚**。

## 5 实验结果

**5.1 设置。**比较单元=**配置（基础模型+harness+推理强度）**——harness=驱动模型的程序（决定工具集、是否检索、什么进上下文与 trace）。18 配置：6 模型在 Codex CLI；DeepSeek V4.1 Flash × 4 harness（Codex CLI/Pi/DSH/WorkBuddy）；GPT-5.6 Sol × 3（Codex CLI/Pi/DSH）；Claude Opus 5.5 × 4（Claude Code CLI/Codex CLI/Pi/DSH）；另 Gemini 4 Argon/Gemini CLI、Kimi K3/Kimi harness、DuMate/DuMate CLI、Seed-2.1-pro/Trae Work。**4,140 冻结响应**（18×230）；主张抽 DeepSeek V4.1 Flash、审计 DeepSeek V4 Flash on DSH 0.1.5-rc.1（高推理、禁子智能体；Kimi K3 审计 1,800s/题、≤3 重试）；基线 rubric 与扩展条目 DeepSeek V4.1 Flash 判；**冻结响应+条目判+审计证据复用终分、每题分独立重算核对**。95% CI 自 10,000 配对题级 bootstrap。

**5.2 主结果（表 5 全 18 配置）。**Mean Q 65.42–89.20；**领跑者接近：GPT-5.6 Sol/Codex CLI 89.20、DeepSeek V4.1 Flash/Codex CLI 88.79、GPT-5.6 Sol/Pi 88.62——前三差 <0.6 点**；**同模型跨 harness 差大：DeepSeek V4.1 Flash 四 harness 71.27–88.79、17.52 点**；**近领先质量可用更短生成时**：Sol/Pi 每题 2.06 分钟 vs Codex 6.25 分钟、**mean Q 只差 0.57**；**成本与质量排序不相关**：估计 token 成本跨约 **120 倍（$0.0076–$0.9125）**、**最贵的 Sol/DSH 质量排第 12**。全 18 行：89.20/88.79/88.62/87.84（DeepSeek/Pi）/87.68（GPT-6.1/Codex）/87.27（GPT-6 Astra/Codex）/86.74（Kimi K3）/85.82（DeepSeek/DSH）/85.09（Gemini 4）/84.92（Opus/Pi）/84.38（Opus/Claude Code）/84.03（Sol/DSH）/83.13（Opus/Codex）/80.68（Opus/DSH）/78.69（Luna/Codex）/77.95（Seed-2.1/Trae）/71.27（DeepSeek/WorkBuddy）/65.42（DuMate）。

**5.3.1 RQ1 幻觉审计如何影响系统比较？****仅 rubric 分的优势可被幻觉审计翻盘**：**DeepSeek V4.1 Flash/Pi 掉 7.58 点、从 B 第 1 跌到 Q 第 4**；GPT-5.6 Sol/Codex 只掉 0.27、**从第 5 升到第 1**；GPT-6.1 Sol 与 GPT-6 Astra 各升 2/3 位。延伸到群体层面：幻觉响应 ≥16.5% 的 8 配置掉 2.54–7.58 点；Codex CLI 上四 GPT 配置 ≤3.1%、掉 ≤0.27 点。**任务完成依赖错误事实时仅-rubric 分会高估性能**。同 100 题三次重评（其他设定固定）配置内 mean Q 的 SD 均值 **0.26 点**（相邻排名不必显著）。

**5.3.2 RQ2 幻觉有多普遍？**18 配置全有幻觉；**主张级率低可掩盖响应级暴露**：率 **0.03%–2.38%（claims）** vs **0.9%–47.0%（responses）**——包括榜首 GPT-5.6 Sol/Codex 3.0% 与第四 DeepSeek V4.1 Flash/Pi 41.7%。**两测度都需**（密度 vs 受影响响应份额）。低幻觉率亦不意味完全接地：**GPT-6 Astra 仅 0.9% 响应有幻觉但 14.78% 主张属 VU；DeepSeek/Pi 反向 41.7%/1.48%**。外部核验确立「trace 外的支持」而非「系统检索到了支撑证据」——幻觉测度只计 ungrounded∧refuted、**非完全事实错误率**。表 6 记录工具调用中位/无调用响应份额（Claude Opus 5.5/Codex CLI 中位 0 次调用/56.5% 无调用响应——**调用计数非等同检索努力**）。

**5.3.3 RQ3 模型与 harness 如何联合影响性能？****模型与 harness 的相对贡献取决于指标**——GPT-5.6 Sol/DeepSeek V4.1 Flash/Claude Opus 5.5 × Codex CLI/Pi/DSH 完整 3×3 比较：**逐题 VU 率方差上 harness 28.60% vs model 8.78%**；**Q 上反过来：harness 2.38% vs model 3.74%**。harness 间质量差：三模型均值 **Codex CLI 与 Pi 超 DSH 3.53 与 3.62 点**、Codex CLI 对 GPT/DeepSeek 领先、Pi 对 Opus 领先——**支持评完整 model–harness 组合**。

**5.3.4 RQ4 金融数据使用与接地/幻觉？**记录的金融数据访问（工具/API/代码库/官方与金融门户源）与更强接地相关：**控制配置与类别后接地差 26.3 百分点、已有检索证据的响应间 8.3 点；18 配置原始差全正**；**但智能体仍会误用检索证据**（图 9：Kimi K3 对 Pop Mart 报 +16.6% YTD vs 检索证据 JPMorgan HK$153.7/IFFinD HK$155.1 → 约 −17%——审计判 ungrounded 且外部驳斥）。**关联不确立专用金融工具的因果收益**。

**5.3.5 RQ5 类别与复杂度差距。**18 配置均值：**Q 89.44（L1）→79.18（L4）**、**幻觉响应 12.2%→19.6%**、**审计扣分 1.09→2.90**（L3–L4 的响应级幻觉率高过 L1–L2 在 16/18 配置）。**类别**：数据与计算 mean Q 最高 **90.42**、投资规划最低 **78.88**、比较类响应级幻觉最高 **22.5%**（差异依赖所选题目与 rubric、非独立验证的难度量表）。冻结推理准则探索性分析：**「解释事件如何影响利润或股价」+「比较与合成财务信息」=最大未满足需求份额 45.83%+17.07%=62.90%**；**定量建模类内未满足率最高 27.59%**。

## 6 结论

AgenticFinBench：230 真实金融请求的无参照基准×问题特定 rubric×两阶段 claim audit——框架把任务质量与事实可靠性合入单分、同时保留 claim 级证据供诊断。18 配置结果：**仅-rubric 评估可奖励「表面优势依赖错误主张」的响应 → 事实核验必须参与计分**；接地差异强调**须评估并报告完整 model–harness 配置**；直接检索强不强不延伸至复杂金融分析、**有相关证据也不保证被正确使用**——激励未来检查「证据是否支撑关键结论」与「任务越需综合与判断时如何维持分析可靠性」。

## 7 贡献与伦理

Core Contributors：Shu Zhou、Ziyang He；Contributors：Yuxin Rao、Yudong Fang、Jiali Qian、Dongyuan Chen、Juntao Zhang；Project Leader：Yong Hu。**伦理**：题目/响应/审计结果仅研究释出、不构成投资建议。

## 参考文献

约 40 条保留原文未译。关键锚：FinQA（EMNLP 2021）、ConvFinQA、TAT-QA、FinanceBench（2501.11365）、FinBen（2402.12659）、FinSearchComp（ICLR 2026）、Finance Agent Benchmark（2508.02828）、FinanceQA、EDINET-Bench、BizFinBench v2（2601.06401）、DeepResearch Bench（ICLR 2026）、PRBench（ACL 2026）、HealthBench（2505.08775）、ResearchRubrics、OpenRubrics、Mind2Web 2（NeurIPS 2025）、FinTrace（2604.10015）、FinFIRST（2609.25192）、FinGround（2604.23588）、DeepHalluBench、FActScore、SAFE、VeriScore、FinDeepResearch、BigFinanceBench、ICBCBench、WildBench、Arena-Hard。全文见原文 PDF。

## 附录（A–H，诚实声明）

**A** 任务分类定义（表 8 agent 复核标签）；**B** claim 抽取流程；**C** 审计指令与输出字段 + **案例 C1 完整审计记录**（Pop Mart 图 9 的延展）；**D** 全额计算 + 图 19 worked 例；**E** 18 配置全表（表 14）；**G** 继承错误仍 grounded 的论证；**H** 补充分析（H.1 单阶段误报 42.72–91.45% 的逐档表、H.2 未满足率定义与分母、表 16–18 全统计）。逐格数值请回 PDF。使用请以原文为准。
