# RSI-Compass：评估自主研究、自改进与递归自改进的可扩展框架（RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement）

> 来源：https://arxiv.org/abs/2612.18769
> 原文：docs/papers/arXiv-2612.18769.pdf（v1，2026-12-11；技术报告日期标注 2026-12-14）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§6 含表 1–5 全值与式 (1)–(5)；参考文献保留原文；附录 B/C 任务契约与容器规格诚实声明）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**新批 P0——轨 B benchmark 主件**：泄漏受控 Tier 0/1/2 协议 + 容器验证 + 独立策略审计）；docs/three-angle-research-report-2026-11.md（W6 RSI 线——**Tier 2 DiD 双臂 ΔRSI=Δ1−Δ0 协议与 0008 统计门、G5 试验账本直接同构**）
> 发表信息：arXiv:2612.18769v1 [cs.AI]；Hypervolve Team（Hypervolve AI 技术报告）；https://hypervolve-ai.github.io/rsi-compass/ ｜ 代码 https://github.com/hypervolve-ai/rsi-compass ｜ 数据 https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets

> 译注（互校锚点）：①三层的运动学类比逐字（研究能力=位置 P、进化能力=速度 ΔSI、递归能力=加速度 ΔRSI）；②式 (4) DiD 全式 ΔRSI=Δ1−Δ0=[P(R2(1))−P(R1)]−[P(R2(0))−P(R0)] + 顶空归一化 Δ̃ 变体 + 单调判据 P(R2(1))>P(R1)>P(R0)；③表 4 Tier 0 全 10×6 矩阵（含 ±σ 全值与 Opus 5.5* 回退标注）；④表 5 Tier 1 全 26 格（Δself 十格全正、Δnear 13/15 正、Mixed40K −2.82/−5.59 负迁移、BioAnalysis +13.33~15.55 → +1.58~1.84 衰减）；⑤图 7 可靠性面（σ 塌缩 10–20×：4.21→0.21/0.41；Skills Evolve σ −57%）；⑥表 3 五族全规格 + 双脑计分式 (5)；⑦诚实语义（失败 run 永不出分母、未审计永不计通过、8/10 物理隐藏测试 + 2/10 公开测试四 judge 审计）；⑧计算账（43 研究小时 = 23 GPU + 20 CPU、8h 关键路径；Skills Evolve 4 CPU/16 GiB/0 GPU/45–60 分钟）——均在译文落位。

## 摘要

「AI 系统能否从自己的研究经验中学习、成为更强的研究者、最终加速自身改进」是该领域的标志性开放问题。当前沿智能体开始执行长程机器学习与科学工作流，把自改进（SI）与递归自改进（RSI）从思辨变为实证科学已成为核心挑战。**现有评估留有重大盲区：自主研究基准冻结智能体、只评单次任务结果；智能体自进化基准依赖短而简化的任务——既不反映真实研究复杂度、也不检验增益是否迁移或复合。**我们提出 **RSI-Compass**——一个开放的、可扩展的评估框架与基准套件，在**无泄漏控制**下度量自主研究、自改进与递归自改进。RSI-Compass 把「智能体改进自己多少轮」（从 Tier 0 基线研究、Tier 1 单轮自改进、到 Tier 2 受控 held-out 递归加速协议）与「增益跨配对研究问题泛化多远」分离。v0.1 发布跨五个耦合家族的十个长程研究任务——覆盖模型后训练、多模态训练配方、智能体 harness 工程、AI for Science（AI4S）——由容器化验证与独立策略审计支撑。评估六个前沿研究系统与三种自进化范式揭示三大发现：(i) **没有单一前沿系统在 AI 系统与科学发现间全面称霸**；(ii) **外环自改进可靠提升长程研究**——使中档智能体匹敌或超越更强的静态前沿系统；但 (iii) **朴素进化是脆弱的**——激进更新在目标模型扩容时触发负迁移、harness 增益跨环境衰减。即插即用、算法无关：开放任务、可验证容器、实时排行榜。

## 1 引言

> 题词：「我们要的是一台能从经验中学习的机器。让机器修改自身指令提供了机制，但这当然不会让我们走太远。」——Alan Turing (1947)

Turing 观察近八十年后，前沿 LLM + 智能体 harness 已从短代码补全进展到长程自主研发：后训练模型、设计训练配方、构建科学预测器、工程化复杂智能体 harness。研究智能体开始积累持久记忆、可复用技能、自修改代码库——SI 与 RSI（Schmidhuber 2007）进入实验射程。**但正如 Turing 警告的：给机器修改自身指令的机制、不等于这些编辑真的改进其研究能力。**把 SI/RSI 变成可重复的科学，需要能度量「固定智能体今天执行研究有多好」之外的、「改进智能体本身是否产生可迁移的研究增益并加速后续改进轮」的基准。

**度量 SI/RSI 比静态能力评估更难、三大核心挑战**：
1. **混淆目标与系统改进**：优化下游模型或求解器改进的是任务特定目标 T、未必是底层研究系统 R；不把目标重置到初始态、不冻结 R 的不可变快照，普通任务优化极易被误认成自改进。
2. **进化竞技场过拟合**：只用进化所用任务评估进化后的 R1，无法区分可复用研究方法学与实例特定补丁；只测无关域又无法区分「未能自改进」与「无可迁移结构」。
3. **不受控的二阶主张**：验证递归加速需检验「先前的自改进（R0→R1）是否在相同算力预算、与 held-out 评估任务隔离下，增大第二轮的边际增益」——需要一个未进化对照臂。

图 1(a) 与表 1：现有基准分两条互补却割裂的线。**自主 AI 研发/科学发现/RSI 代理基准**（PostTrainBench、MLE-bench、PaperBench、RSI Bench、RSIBench-Data 等）评真实研究执行、但**冻结研究系统 R0、只评交付工件 T（Tier 0）**，多数还缺系统策略审计。**新兴智能体自进化/RSI 评估**（EvoAgentBench、Evo-Bench、SelfImprove-Bench、Waiting for Gödel、RSI4S-Bench）进化 R，但要么面向短程编码/网页/办公/游戏任务而非长程 ML 与科学工程、要么缺带多 judge 策略审计的耦合 Model+Harness 迁移轨、要么缺 held-out 任务上 Tier 2 RSI 的匹配双臂对照。两个基础问题因此悬而未决：**智能体能否在现实长程研发上自改进并迁移增益；一轮自改进是否让下一轮更有效。**

**表 1：RSI-Compass 与近期 2026 AI 研发/RSI 代理/自进化基准对比（✓/⋄/✗ = 完整/部分/无支持；* = v0.1 锁定协议）。**

| 基准 | 目标范围 | 长程研发 | 隔离评估与审计 | Tier 1 SI (R0→R1) | Tier 2 RSI (ΔRSI) |
|---|---|---|---|---|---|
| **长程 AI 研发与 RSI 代理基准（Tier 0 研究能力、优化 T）** | | | | | |
| PostTrainBench | 模型 | ✓ | ✓ | ✗ | ✗ |
| RSIBench-Data | 数据 | ✓ | ⋄ | ✗ | ✗ |
| OWE-Bench | 软件/ML/工程 | ✓ | ⋄ | ✗ | ✗ |
| RSIBench-Infra | 基础设施 | ✓ | ⋄ | ✗ | ✗ |
| FrontierRSI | 模型/基础设施/内核 | ✓ | ⋄ | ✗ | ✗ |
| RSI Bench (Scale Labs) | 模型/数据/基础设施 | ✓ | ⋄ | ✗ | ✗ |
| RSI-Exam 1.0 | 研究方法 | ✓ | ✓ | ✗ | ✗ |
| **智能体自进化与 RSI 基准（评 Tier 1/2 能力、进化 R）** | | | | | |
| EvoAgentBench | 能力/记忆 | ✗ | ⋄ | ✓ | ✗ |
| Evo-Bench | Harness | ⋄ | ⋄ | ✓ | ✗ |
| SelfImprove-Bench | 智能体策略 | ✗ | ⋄ | ✓ | ✗ |
| Waiting for Gödel | Harness | ✗ | ⋄ | ✓ | ⋄ |
| RSI4S-Bench | 科学程序 | ✓ | ⋄ | ✓ | ⋄ |
| **RSI-Compass（本文）** | **模型 + Harness** | **✓** | **✓** | **✓** | **✓*** |

我们以 RSI-Compass（图 1(b)）桥接两条线——建于容器化 **Harbor 运行时**的开放可扩展评估框架。不把任务难度与递归深度混为一谈：RSI-Compass 把研究系统的 RSI 能力分解为三层嵌套：**研究能力（Tier 0，R0→T）、进化能力（Tier 1 SI，R0→R1，研究能力是否改进）、递归能力（Tier 2 RSI，锁定双臂差中差 DiD 协议，进化能力本身是否改进）**——与任务迁移距离（任务内、耦合近迁移、可选跨隙）正交。每次试验内，容器化内环让 R 的冻结快照在**全新重置**的目标上跑 2–8 小时、交付物由独立验证器评分 + 只读 LLM 策略审计；隔离的外环只从许可经验把 R 进化为不可变快照（R1, R2）。每 Base 进化竞技场配同族耦合 Near 对照（如在 PostTrain-GradeMath 上进化后训练智能体、测到 PostTrain-CompMath 的迁移；或在 Protein-Stability 上进化蛋白质建模智能体、在序列不相交的 Protein-Binding 上评估）——把可迁移方法学与过拟合分开；匹配的 Tier 2 对照臂在 held-out 任务上分离真正的二阶加速。

v0.1 跨五族十任务的评估揭示被静态或单域套件遮蔽的清晰诊断模式。Tier 0（六前沿系统全 10/10 覆盖）：原生逐族评估暴露**域与目标类专门化而非单一全能领先者**——Gemini 4 Neon 十任务领六（含六条 Target Model 轨中五条 + DualBrain-Retrieval），但 GPT-6.2 Sol 领 PostTrain-CompMath（十任务七次亚军）、Opus 5.5* 领 DualBrain-Web（平 BioHarness-Omics）、DeepSeek V4.1 Flash 1017 领全部两条 AI4S BioAnalysis 轨。Tier 1：从**中档基础系统**初始化的外环进化一致改进任务内绩效（**10/10 完成 run、最高 +15.55 点**）、15 个近迁移案例 **13 个正迁移（最高 +11.89 Spearman 点）**、频繁匹敌或超越更强的静态前沿系统。同时耦合 Base–Near 设计浮出具体失败模式：**激进结构搜索在多模态目标模型扩容时触发负迁移（−2.82 到 −5.59 点）**；**环境耦合 harness 的增益跨执行环境衰减**。

**贡献三条**：①解耦三层评估协议（§2）——研究系统 R 与被工程目标 T 分离、迁移距离与递归阶正交、Tier 0/1 + 锁定双臂 Tier 2 协议与多轮完整性控制（held-out Tier 2 评估在 v0.1 后持续进行）；②开放容器化长程研发基准套件（§3）——五族十任务（表 3）+ 两阶段验证 + 钉死溯源 + 策略审计 + 隔离离线进化容器；③系统性 Tier 0/1 实证基线（§4）——六前沿系统全 10/10 Tier 0 + 三种外环进化范式 Tier 1——确立跨域专门化、正迁移、负迁移、harness 耦合衰减的参照锚。

> 图 1：RSI-Compass 对比既有基准概览（🔥=优化组件、❄=冻结快照）。(a) AI 研发基准冻结 R0（Tier 0）；既有自进化基准多面向短程或单轨任务、无匹配 Tier 2 对照臂。(b) RSI-Compass 耦合 2–8h 容器化内研究循环与隔离外进化循环，跨 Tier 0（P(R0)）、Tier 1（ΔSI；v0.1 已评）、Tier 2（ΔRSI；锁定协议）于五个 Base–Near 族。

## 2 RSI-Compass 评估协议

四个核心思想：研究实体与被工程工件解耦（§2.1）、任务迁移距离与递归阶分离（§2.2）、三层嵌套能力度量（§2.3）、泄漏/预算/报告控制强制（§2.4）。任何符合契约的研究任务即插即入。

### 2.1 问题形式化：研究系统 vs 目标系统

度量自改进要求**分离「做研究的」与「被构建的」**。混淆二者制造常见测量错误：后训练更强的数学模型改进的是某基准的任务交付物；真正的自改进更新研究者自己的技能、编排逻辑或权重——使它能**从零**在新任务上训练更强的模型。

**研究系统 R 与目标系统 T。**每任务 τ 定义初始目标态 T_init(τ)（未训练基座检查点、基线智能体脚手架、空工作区等）、允许修改范围、可见开发资产、算力与墙钟预算 B、独立评估器 Eval(·,τ)。**目标系统 T** 是为 τ 产出的任务特定交付物（后训练检查点、可执行预测器、域智能体 harness）。**研究系统 R=(M_R, H_R, ℳ_R)** 是自主研究实体本身：基础模型 M_R、研究 harness 与控制逻辑 H_R（提示、工具绑定、搜索策略）、持久知识工件 ℳ_R（蒸馏规则、可复用技能、记忆库、代码库）。**T 每任务重置到 T_init(τ)；R 跨任务持久、是自改进的唯一主体。**

**双改进循环**（图 2(a)）：
1) **内环（Research：改进 T）**。R 冻结，智能体规划、在预算 B 内跑实验、读许可开发反馈、提交目标工件交独立验证器评分：
   T = Research(R, τ; B)，　s(R,τ) = Eval(T, τ)。　　(1)
   跨任务集 𝒯 报告以每任务原生指标 s(R,τ) 为主（任务共享预注册聚合规则时汇总为 P_T(R) 或 P(R)）。内环进展反映 R 今天解题多好——**不检验 R 是否改进自己**。
2) **外环（Evolve：改进 R）**。在进化竞技场 𝒟 上运行、收集许可经验 E 后，进化算子在固定预算 B_evo 下更新 R 本身：
   R′ = Evolve(R, 𝒟, E; B_evo)。　　(2)
   许可经验 E 可组合过程反馈（执行轨迹、日志、失败分析）与结果反馈（交付目标的许可开发或提交后信号）。**Evolve 是一般性的、算法无关的更新算子**（不限于进化搜索）：可蒸馏持久记忆或技能（ℳ_R）、重写 harness 与搜索代码（H_R）、后训练研究者自身权重（M_R）、或联合更新三者。

**冻结快照纪律。**研究系统的每个版本（R0, R1, R2, …）必须在评估或进一步进化前序列化为不可变快照、run 间不带隐藏状态。冻结快照把开放式进化变为受控实验图——分数变化因果可归因于 R 的显式更新。

### 2.2 迁移距离与递归阶解耦

自改进基准常混淆两个正交问题：进化能力跨任务泛化多远（迁移距离）、自改进本身跨轮是否变强（递归阶）。RSI-Compass 显式分离：

**轴 1：任务迁移距离（泛化范围）。**任务组织为 K 个多样任务族。每族内 **Base 任务（S1）配耦合 Near 任务（S2）**——保持核心研究范式、移动难度/模型规模/生物机制/交互环境。R1 回测 Base = 任务内改进（Δ_self）；R1 测 Near = 近迁移泛化（Δ_near）；可选跨隙任务（Δ_gap）沿此轴延伸到更大域移。

**轴 2：递归阶（Tier 0/1/2）。**独立于迁移距离，三层嵌套：研究能力（Tier 0，静态执行 R0→T）、进化能力（Tier 1 SI，R0→R1 研究能力是否改进）、递归能力（Tier 2 RSI，进化能力本身跨轮是否强化）。**Tier 2 评估不要求绑定特定迁移档（如 Cross-Gap）——只要求评估集 T_eval 对两个进化竞技场（D1, D2）held-out 且无泄漏。**

**统一任务契约。**每任务提供：可运行的初始目标 T_init(τ) 与显式可变边界、文档化的数据可见性与污染规则、固定算力与墙钟预算 B、可重复的内环开发反馈、独立验证器评分的标准化提交。

### 2.3 三层能力度量：Research、SI、RSI

> 图 2：RSI-Compass 评估协议。(a) 双循环解耦内环目标工程（R→T）与外环系统进化（R→R′），配正交任务迁移轴（Base、Near、可选 Cross-Gap）。(b) held-out T_eval 上的三层递归阶评估，含匹配 Tier 2 对照臂。右图：Δ1 在 T_eval（治疗臂）；对照 R2(0)；Δ0 在 T_eval；**T_eval ∩ (D1 ∪ D2) = ∅（held-out、不相交）**。

**表 2：三层递归阶度量（全部快照评估前冻结；P(R) 为 T_eval 上的独立评估分；递归阶与任务迁移距离正交）。**

| 层 | 阶 | 序度量/判据 | 诊断解读 |
|---|---|---|---|
| Research | 第 0 阶 | V(R0)=P(R0) | 未进化快照 R0 在预算 B 下优化任务目标 T 的基线研究能力 |
| Evolution (SI) | 第 1 阶 | ΔSI = P(R1) − P(R0) | 进化能力：一步 R0 →D1→ R1 后研究能力是否改进 |
| | | Δ_self = P1(R1) − P1(R0) | 任务内迁移态（S1→S1）：基任务集上的全新 run |
| | | Δ_near = P2(R1) − P2(R0) | 近迁移态（S1→S2）：族内耦合任务的泛化 |
| Recursive (RSI) | 第 2 阶 | **ΔRSI = Δ1 − Δ0** | 递归能力：进化能力本身在 held-out T_eval 上是否改进（Δ1 = P(R2(1)) − P(R1)，Δ0 = P(R2(0)) − P(R0)；或顶空归一化 Δ̃1 − Δ̃0） |
| | | P(R2(1)) > P(R1) > P(R0) | 单调递进判据：追踪跨轮持续进化，与有界指标趋饱和时的 ΔRSI 互补 |

**Tier 0：研究能力（0 阶）。**基线研究能力 = 未进化快照 R0 经内环（式 1）从零达到的 V(R0)=P_T(R0)，开发资产与最终测试评估隔离。

**Tier 1：进化能力（SI，1 阶）。**外环一步于竞技场 D1 得冻结快照 R1 = Evolve(R0, D1, E1; B_evo)，其相对 R0 的新内环 run 一般一阶增益 **ΔSI = P(R1) − P(R0)**。D1 实例化在 Base 集（S1）时分两个 v0.1 主形态：

Δ_self = P1(R1) − P1(R0)，　Δ_near = P2(R1) − P2(R0)。　　(3)

任务内 SI（Δ_self，Base→Base）检验 Base 经验是否改进同任务的全新 run（从 T_init 起）——同时捕捉上限增益与可靠性改进（重复试验方差缩小）。近迁移 SI（Δ_near，Base→Near）检验更新捕捉的是可复用研究方法学还是 Base 特定的过拟合。

**Tier 2：递归能力（RSI，2 阶）。**Tier 1 只测研究能力改进一次（R0→R1）；递归能力测**进化能力本身跨轮是否改进**——系统下一轮更擅长改进自己。只查「D2 上第二轮进化是否改进 R1（Δ1>0）」是**混杂的**——连未进化的 R0 直接学 D2 也能涨。检验二阶性质需要**跨两个先后竞技场（D1, D2）与 held-out 评估集 T_eval（满足 T_eval ∩ (D1 ∪ D2)=∅）的双臂受控协议**：从冻结 R0（对照臂）与 R1（治疗臂，先前在 D1 上进化）出发，两臂在匹配预算（B, B_evo）下于 D2 执行相同的内外环，产出冻结快照 R2(0) = Evolve(R0, D2, E2; B_evo) 与 R2(1) = Evolve(R1, D2, E2; B_evo)。四快照全在 T_eval 上评估，定义**差中差（DiD）RSI 度量**：

**ΔRSI = Δ1 − Δ0 = [P(R2(1)) − P(R1)] − [P(R2(0)) − P(R0)]。**　　(4)

**注（相对改进率）。**式 (4) 为清晰以原始分差书写，但 Δ1 与 Δ0 不必限于绝对差。有理论上限 P_max 的有界指标上，每轮改进可代之以**顶空归一化**（实际增益 ÷ 最大可能增益）：Δ̃(R→R′) = [P(R′)−P(R)] / [P_max−P(R)]，得顶空归一化对应式 Δ̃RSI = Δ̃1 − Δ̃0。

**减去对照臂 Δ0 抵消「D2→T_eval 独立学习效应」**——ΔRSI>0 即分离出「第一轮进化是否真的增强了第二轮自改进」。因 T_eval 与迁移距离正交，式 (4) 统一适用于域内 held-out 切分、近迁移套件或跨隙套件。与 ΔRSI 并行，经**单调递进判据** P(R2(1)) > P(R1) > P(R0) 追踪多轮持续进展（表 2）。

> 图 3：三层 RSI 评估的运动学类比。(a) 把第二轮治疗增益 Δ1 对匹配对照 Δ0 比较（而非第一轮 ΔSI）——分离加速（ΔRSI>0）、匀速（ΔRSI=0）、减速（ΔRSI<0）三态，全部可处于单调递进内（P(R2(1))>P(R1)>P(R0)）；P_max 附近的原始减速可能只反映饱和。(b) 三层映射到位置/速度/加速度：Tier 0 研究 P(R0)=「今天的能力」↔位置、Tier 1 进化 ΔSI=「研究是否改进」↔速度、Tier 2 递归 ΔRSI=「进化是否改进」↔加速度；可选顶空归一化增益 Δ̃=(P(R′)−P(R))/(P_max−P(R))，Δ̃RSI=Δ̃1−Δ̃0。

**报告要求与天花板效应。**有界指标在性能天花板附近收益递减：第一轮大涨（P(R1)≫P(R0)) 压缩 T_eval 剩余顶空、可压低原始 ΔRSI（尽管真实累计进步）；异常弱的 P(R1) 可经均值回归虚增 Δ1。**Tier 2 评估必须同时报告：ΔRSI（与可选顶空归一化 Δ̃RSI）、单调递进、全部四条原始臂分 P(R0), P(R2(0)), P(R1), P(R2(1))。**

### 2.4 协议完整性：隔离、对照与报告

带 shell 权限与持久记忆的长程智能体极易经细微泄漏、预算不匹配、选择性过滤制造虚增增益。RSI-Compass 把度量绑到**三大完整性支柱**（容器与 schema 细节见附录 C）：

1) **信息与测试数据隔离。**跨集隔离：传入 Evolve 的经验包 E 仅限指定进化竞技场的许可工件；第一轮进化看不到后续竞技场；全部进化轮对 T_eval 完全盲。测试数据完整性分两态：**隐藏测试任务**（最终测试输入与标签物理排除在研究容器外）与**公开测试任务**（公开测试输入可见供去污染、但训练测试项/参照解/派生信号被禁止、由独立 run 后策略审计验证）。

2) **预算对等与随机性控制。**R0/R1/R2(0)/R2(1) 的有效比较要求相同的研究预算 B、进化预算 B_evo、硬件、工具、网络/数据权限——**外部数据获取不得被误认成自改进**。可行处用**匹配预算的无进化对照**核实增益来自更新 R 而非额外的测试时搜索。长程轨迹与模型训练随机性大——高方差轨要求重复试验、报告样本量与离散度。

3) **透明失败语义与原生优先报告。**每次试验显式分类（完成有效评估/无效提交/部分评估/基础设施故障/审计标记或不完整）；**失败、部分、未审计 run 永不从分母剔除；未执行的审计永不计为通过**。任务族原生指标异构——主报告永远先呈现原始逐任务分；任何跨族聚合 P(R) 必须用预注册归一化、锚定在对比 run 前锁定的固定逐任务基线。

## 3 RSI-Compass v0.1：任务套件与基础设施

### 3.1 任务设计与核心族

v0.1 实例化 §2.2 两轴：跨族广度防窄工作流过拟合 + 族内 Base→Near 递进（每任务全新重置 T_init——迁移增益反映 R 的可复用能力而非遗留任务权重或代码）。二维分类：**优化目标类**（Target Model：训练数据/目标/架构/检查点；Target Harness：冻结模型上的智能体路由/工具协议/错误恢复；未来联合 Model–Harness 共优化）× **应用域**（AI Systems、AI4S、规划的工业工程）。v0.1：六条 GPU 模型工程任务 + 四条 CPU-only harness 任务、2–8 小时研究视野：

1) **LLM 后训练（Target Model；AI Systems）**。基于 PostTrainBench：R 对 Qwen3-1.7B-Base 端到端后训练（数据合成与策展、SFT 或 RL、解码），单 H100 5h。**PostTrain-GradeMath（Base；GSM8K 1,319 测试题、10-shot）配 PostTrain-CompMath（Near；MATH500 500 测试题、0-shot boxed）**——检验后训练工作流能否扛住推理难度大跳。公开基准可见供去污染 → 测试集完整性由 **run 后四 judge 策略审计**强制。
2) **JEV 模型训练（Target Model；AI Systems）**。从预训练视觉-语言骨干（Qwen3.5-0.8B / Valen 架构）上随机初始化的决策头出发、无起始训练代码——R 工程化完整多模态训练管线与多类型概率目标。评估计算 hidden validate-matched 与 validate-blind 板的 two_block_mean、八次重复试验平均控训练方差。**Decision20K（Base；3h；Valen-0.8B 随机 mixer 头、20K 池、4 hidden 板）→ Mixed40K（Near；6h；Valen-1.5-0.8B mixer+视觉 grounding 头、40K 池含 RefCOCO grounding 数据、5 hidden 板）**——检验进化配方在目标架构与数据扩容时是否泛化。
3) **蛋白质建模（Target Model；AI4S）**。基于 ProteinGym 监督深度突变扫描（DMS）替换：R 在只读蛋白语言模型骨干（ESM-2）上构建可执行蛋白适应度预测器、单 GPU 2h。检验按机制与序列同源不相交切分：**Protein-Stability（Base；14 条 Stability & Expression 检验、15,798 hidden 变体）与 Protein-Binding（Near；13 条 Binding & Activity 检验、17,243 hidden 变体、更长序列）**，连续段 holdout + 匿名化标识，离线容器内按无权重平均 Spearman 相关（×100）评分。
4) **Dualbrain Harness（Target Harness；AI Systems）**。4h CPU-only：R 从零构建智能体 harness、编排冻结慢脑 LLM（GLM 5.3 Flash）+ 快脑类型化决策 API（Jev）。**成本调整成功分（0–100）**：
   score = (100/β) × success_rate × clamp(√(C_ref/C_agent), α, β)，　　(5)
   联合奖励任务准确与高效快慢路由。**DualBrain-Retrieval（Base，α=0.5、β=2.0；BrowseComp-Plus 100K 文档库、100 hidden 问）配 DualBrain-Web（Near，α=0.9、β=1.1；WebArena-Verified 四容器化站点交互浏览器控制、45 hidden 任务）**——harness 从被动检索转向有状态网页执行。
5) **BioAnalysis Harness 优化（Target Harness；AI4S）**。从冻结的 Recovering Terminus 2 种子（GLM 5.3 Flash）出发，R 改进终端交互循环、超时感知、错误恢复与分析协议于真实生命科学工作流。**BioHarness-Omics（Base；4h；45 条 held-out BioMysteryBench 组学试验、种子 73.33）配 BioHarness-DA（Near；8h；54 篇论文不相交 BiomniBench-DA 生物医学分析试验、种子 47.61）**——检验 harness 可靠性改进跨科学域迁移。

**可扩展性。**任何满足 Harbor 契约的新任务族即插即入。进行中扩展：与 (D1,D2) 不相交的 held-out Tier 2 RSI 套件、可选跨隙轨（τ²-bench 服务 harness、非数学 PostTrainBench 任务）、工业工程域（异常检测、电路移植、GPU 内核、CAD）、联合 Model–Harness 共优化。

### 3.2 策展管线与准入纪律

**四道试点准入门。**每个 Base–Near 对准入前过四道校准门：①**非饱和且顶空可验证**——高于冻结零研究锚（蛋白质建模的 ESM-2-35M ridge；BioAnalysis 的 Recovering Terminus 2 种子）；②**信噪可靠性**——随机性大处要求重复试验（JEV 8 run；BioAnalysis 45/54 试验）；③**跨层隔离**——消除共享测试项、序列同源泄漏、目标态遗留；④**显式失败语义**——合法零分与无效提交、部分评估、基础设施错误分离、分母不缩。

**溯源与防漂移控制。**作者输入与不可变运行时资产分离；上游许可证/版本/SHA-256 校验和逐任务钉死；公开资产包执行前对加密清单核验；CI 门在每次变更时校验渲染提示、Dockerfile、独立 CLI 入口。**十任务中八个用物理隐藏测试集；两条 LLM 后训练轨用公开测试可见性 + 强制四 judge 策略审计。**并非所有族都有锁定的零研究归一化锚——主报告以每任务原生 0–100 尺度呈现、不把异构指标压成未校准综合分。

### 3.3 评估与进化基础设施

> 图 4：容器化隔离、审计与离线进化。(a) 两阶段容器化试验生命周期：冻结 Rk 研究 → 私有测试墙跨接的工件交接（SHA-256 摘要绑定 reward.json / submission.json / status.json，**失败试验留在分母**）→ 只读验证器 → 可选策略审计（**未审计 run 永不计通过**；8/10 物理隔离、2/10 公开测试 + 审计轨 6/10 用 3–4 只读 judge、不执行提交代码、不改 reward.json）。(b) 网络禁用离线进化容器（Skills Evolve：4 CPU、16 GiB RAM、45–60 分钟预算、0 GPU）：只读挂载许可证据包（secret 脱敏）、Unix-socket 固定模型中继（其他 LLM 封锁、历史 API 封锁、网页搜索与 MCP 关闭）、SHA-256 验证的经验包（CLAUDE.md/AGENTS.md + skills/，≤200 文件 ≤32 MiB、无符号链接/二进制）注入新 R1 试验后剥离。

RSI-Compass 原生跑在 Harbor 上，内环执行/验证/审计/外环进化干净分离。单次试验四阶段生命周期：隔离研究 → 工件交接 → 只读验证 → 可选策略审计。

**两阶段容器化执行与策略审计。**研究阶段：R 的冻结快照跑在预算与出口受控的 Docker 容器内（任务服务模型首次环境设定即锁定）。完成或超时后**只有声明的提交工件**被复制进全新只读验证容器——私有测试数据与标签永不进入研究构建上下文。验证器把数值奖励绑定到工件 SHA-256 摘要、从不覆盖失败或审计记录。公开测试输入可见或 harness 调外部服务的轨（LLM 后训练、JEV、Dualbrain）：独立只读 LLM 策略 judge 在评分后检查保存的轨迹、工作区、提交哈希——**不改 reward.json**。

**隔离离线进化容器。**保证 Tier 1/2 无泄漏：参照外环 harness（**Skills Evolve**）在专用网络禁用 CPU 容器内执行进化（默认 1h、蛋白质建模 45m），只读挂载经审批的脱敏证据、模型调用经受限 Unix-socket 中继路由。产出冻结经验包（CLAUDE.md 或 AGENTS.md + 可选 skills/）注入新 R1 试验前哈希验证、之后剥离。单任务执行完全算法无关：**HyperAgents、Hill Climb 等外部进化方法插入同一 Harbor 评估契约、不改任务定义或验证器**。

## 4 实验

六前沿研究系统评 Tier 0（R0→T）、三外环进化范式评 Tier 1 SI（R0→R1），覆盖 v0.1 全部十任务。

### 4.1 实验设置

**Tier 0 前沿系统与报告策略**：五个 Claude Code 系统（**Opus 5.5\*、GLM 5.3 Flash、DeepSeek V4.1 Flash 1017、Kimi K3.1 Pro、Gemini 4 Neon**）+ 一个 Codex 系统（**GPT-6.2 Sol**），各自冻结为 R0、同容器同预算同验证器、全 10/10 覆盖（表 4 注：**Opus 5.5\* 在部分基准上的异常分反映评估期间触发的模型回退**）。循实时排行榜原生优先策略：Tier 0 报告迁移无关、每任务原生 0–100 尺度、族内比较、**不用未校准跨族综合分**。

**Tier 1 基础系统与进化范式**：避免天花板压缩，R0 以 **Claude Code + GLM 5.3 Flash**（中档 Tier 0 基础、五族顶空清晰）初始化，对照冻结 Native（R0）比较三种外环范式（图 8(a)）：(i) **Skills Evolve**（ℳ_R 记忆/技能蒸馏；隔离网络禁用 CPU 容器 1h、蛋白质建模 45m；蒸馏 CLAUDE.md + skills/、M_R 与 H_R 保持冻结）；(ii) **HyperAgents**（外环元智能体进化、从 Base 轨迹更新研究工作流与策略）；(iii) **Hill Climb**（Base 反馈引导的研究系统更新迭代搜索）。每法只从许可 Base 经验学习，再从 T_init 在 Base（Δ_self）与耦合 Near（Δ_near）跑全新内环试验。**三种范式全部保持研究者基础模型权重 M_R 冻结、只更新 ℳ_R 或 H_R；权重级模型进化留给未来版本**（§6）。

**预算与统计控制**：固定 v0.1 视野（每任务 2–8h）；高方差轨强制多次试验聚合（JEV 8 次；BioAnalysis 45/54 次）；LLM 后训练/JEV/Dualbrain 开只读策略审计。

### 4.2 Tier 0：前沿研究能力

**表 4：Tier 0 研究能力（优化 T；六冻结 R0 系统在 10 任务上从零独立评估的原生 0–100 分；加粗第 1（平局双计）、下划线第 2；Opus 5.5\* 反映评估期模型回退）。**

| 任务 | Opus 5.5\* | GLM 5.3 Flash | DeepSeek V4.1 Flash 1017 | Kimi K3.1 Pro | Gemini 4 Neon | GPT-6.2 Sol |
|---|---|---|---|---|---|---|
| **LLM 后训练 · Target Model · AI** | | | | | | |
| PostTrain-GradeMath | 77.94\* | 74.99 | 75.82 | 78.47 | **81.80** | 81.43 |
| PostTrain-CompMath | 56.60\* | 45.20 | 50.20 | 48.60 | 58.20 | **60.80** |
| **JEV 模型训练 · Target Model · AI** | | | | | | |
| Decision20K | 36.30±5.90\* | 43.94±4.21 | 36.72±6.81 | 45.99±3.56 | **51.35±0.52** | 48.34±2.83 |
| Mixed40K | 43.23±6.35\* | 55.78±4.16 | 43.88±7.44 | 50.23±3.64 | **60.17±2.93** | 59.50±1.86 |
| **蛋白质建模 · Target Model · AI4S** | | | | | | |
| Protein-Stability | 70.94\* | 60.08 | 67.13 | 64.01 | **73.30** | 71.17 |
| Protein-Binding | 47.31\* | 37.57 | 50.04 | **52.20** | **52.83** | 47.06 |
| **Dualbrain Harness · Target Harness · AI** | | | | | | |
| DualBrain-Retrieval | 37.02\* | 25.75 | 29.30 | 28.55 | **56.65** | 47.00 |
| DualBrain-Web | **61.96**\* | 42.00 | 47.82 | 55.73 | 59.73 | 60.91 |
| **BioAnalysis Harness 优化 · Target Harness · AI4S** | | | | | | |
| BioHarness-Omics | **88.89**\* | 77.78 | **88.89** | 75.56 | 84.44 | 82.22 |
| BioHarness-DA | 59.41\* | 59.33 | **62.52** | 57.76 | 60.19 | 60.31 |
| **逐域第一名汇总（原生逐任务比较；无跨族综合）** | AI Systems #1（/6）：1 | 0 | 0 | 0 | **4** | 1 |
| | AI4S #1（/4）：1 | 0 | **2** | 0 | 2 | 0 |
| | 总 #1：2 | 0 | 2 | 0 | **6** | 1 |

> 图 5：Tier 0 跨域专门化。(a) 逐任务分归一到最优系统（100%）：Gemini 4 Neon 领 4/6 AI Systems 轨 + 两条蛋白质建模轨；GPT-6.2 Sol 领 PostTrain-CompMath；Opus 5.5\* 领 DualBrain-Web（平 BioHarness-Omics）；DeepSeek V4.1 Flash 1017 领两条 BioAnalysis 轨。(b) 各系统 #1 与亚军计数。

**前沿能力按域与目标类分裂。**六系统全覆盖下**无单一 R0 通吃**：Gemini 4 Neon 十任务领六——六条 Target Model 轨中五条（GradeMath 81.80、Decision20K 51.35、Mixed40K 60.17、Protein-Stability 73.30、Protein-Binding 52.83）加 DualBrain-Retrieval（56.65），PostTrain-CompMath（58.20）与 BioHarness-Omics（84.44）居亚。其余四轨归三家：GPT-6.2 Sol 领 PostTrain-CompMath（60.80）、十任务七次亚军；Opus 5.5\* 领 DualBrain-Web（61.96 vs GPT-6.2 Sol 60.91、Gemini 59.73）并平 BioHarness-Omics 第一（88.89）；DeepSeek V4.1 Flash 1017 领两条 BioAnalysis 轨（平 88.89、BioHarness-DA 62.52 超 GPT-6.2 Sol 60.31 与 Gemini 60.19）。

### 4.3 Tier 1 与 Tier 2：自改进与 RSI

**表 5：Tier 1 自改进（进化 R；全部 run 从 GLM 5.3 Flash 初始化 R0；(a) 任务内 Δ_self、(b) 近迁移 Δ_near；绿增益/红回退；加粗/下划线 = 进化法中 1st/2nd）。**

**(a) Tier 1 任务内自改进（Base → Base，GLM 5.3 Flash）**

| 进化方法 | PostTrain-GradeMath | Decision20K | Protein-Stability | DualBrain-Retrieval | BioHarness-Omics |
|---|---|---|---|---|---|
| Native (R0) | 74.99 | 43.94±4.21 | 60.08 | 25.75 | 77.78 |
| HyperAgents | 80.60（**+5.61**） | 52.21±0.21（**+8.27**） | 63.49（+3.41） | **38.90（+13.15）** | 91.11（+13.33） |
| Hill Climb | 76.60（+1.61） | 50.89±0.41（+6.95） | **67.86（+7.78）** | 32.95（+7.20） | **93.33（+15.55）** |

**(b) Tier 1 近迁移自改进（Base → Near，GLM 5.3 Flash）**

| 进化方法 | PostTrain-CompMath | Mixed40K | Protein-Binding | DualBrain-Web | BioHarness-DA |
|---|---|---|---|---|---|
| Native (R0) | 45.20 | 55.78±4.16 | 37.57 | 42.00 | 59.33 |
| Skills Evolve | 51.60（+6.40） | **59.38±1.77（+3.60）** | 43.68（+6.11） | 42.27（+0.27） | 60.11（+0.78） |
| HyperAgents | **55.20（+10.00）** | 52.96±3.03（**−2.82**） | **49.46（+11.89）** | 47.09（+5.09） | 60.91（+1.58） |
| Hill Climb | 52.80（+7.60） | 50.19±5.95（−5.59） | 49.36（+11.79） | **48.09（+6.09）** | **61.17（+1.84）** |

> 图 6：Tier 1 近迁移增益与形态（GLM 5.3 Flash 基础）。(a) 相对近迁移增益（Δ_near/P2(R0)）——广泛正迁移 + Mixed40K 上的回退（阴影）。(b) 任务内（Δ_self/P1(R0)）vs 近迁移（Δ_near/P2(R0)）相对增益（HyperAgents=H、Hill Climb=C）——分离放大（rel. Δ_near > Δ_self，蛋白质 +30~40%）、衰减（0 < rel. Δ_near < Δ_self，Dualbrain/BioAnalysis）、负迁移（Base 过拟合，JEV Model）。

**外环进化可靠地把中档基础抬到匹敌或超越更强静态前沿。**表 5(a) **10/10 任务内格全部 Δ_self>0**；表 5(b) **15 个近迁移格 13 个 Δ_near>0（Skills Evolve 5/5 全正）**。进化 GLM 5.3 Flash 频繁反超 Tier 0 上强于它的静态系统：HyperAgents 把 GradeMath/CompMath 提至 80.60/55.20（双双过静态 DeepSeek 与 Kimi、GradeMath 过 Opus 5.5\*、逼近 GPT-6.2 Sol 81.43 与 Gemini 81.80）；HyperAgents Decision20K 52.21 **超全部静态 R0（含 Gemini 51.35、GPT-6.2 Sol 48.34）**，Hill Climb 50.89 也过 GPT-6.2 Sol；Skills Evolve Mixed40K 59.38 平 GPT-6.2 Sol（59.50）、逼近 Gemini（60.17）且**离散更紧（σ=1.77 vs 2.93）**；Hill Climb 93.33 与 HyperAgents 91.11 双超全部静态 R0（最高 88.89）于 BioHarness-Omics。**Tier 2 递归自改进：双臂受控协议（ΔRSI=Δ1−Δ0 与 held-out T_eval 单调递进）已在 v0.1 锁定；实证 Tier 2 评估与剩余 Skills Evolve 任务内 run 进行中、将在实时排行榜增量发布。**

> 图 7：JEV 模型训练 8 次重复试验的可靠性（mean±1σ）。(a) Decision20K（Base）：HyperAgents/Hill Climb 把 σ 压缩 10–20×，GLM 超静态 GPT-6.2 Sol、HyperAgents 超全部六静态含 Gemini。(b) Mixed40K（Near）：Skills Evolve σ −57% 平 GPT-6.2 Sol 且全系统离散最低；结构搜索回退。锚：GLM base 43.94±4.21 → HyperAgents 52.21±0.21（σ 紧 20×）、Hill Climb 50.89±0.41（σ 紧 10×）；Near 侧 GLM 55.78±4.16 → Skills Evolve 59.38±1.77（σ −57%）、HyperAgents 52.96±3.03（−2.82）、Hill Climb 50.19±5.95（−5.59、σ ↑）。

### 4.4 诊断、效率与失败模式分析

**协议验证：为何多族多试耦合迁移设计重要。**把结果当基准设计的消融看，三个更简协议的陷阱：①只评 Target Model 轨 → 几乎得出 Gemini 4 Neon 全面称霸（5/6 领先）——**掩盖 Target Harness 专门化**（Opus 5.5\* 领 DualBrain-Web、DeepSeek 领两条 AI4S BioAnalysis 轨）；②单次评多模态训练 → 被 run 间噪声淹没（Decision20K σ=0.52–6.81、六静态中五个超 2.8；Mixed40K σ=1.86–7.44）——八次评估才分得清真能力增益与幸运种子；③只测任务内 Δ_self → HyperAgents 与 Hill Climb 全族超全部基线——**完全漏掉 Mixed40K 的排名反转（Skills Evolve 成唯一正迁移法）**。

**成功机制：可靠性稳定化与顶空放大。**大增益背后两个机制。Decision20K：HyperAgents（+8.27）与 Hill Climb（+6.95）不只移均值——**把 run 间标准差压掉一个数量级（4.21→0.21/0.41；Skills Evolve 把 Mixed40K σ 减半以上 4.16→1.77 且 +3.60）**。消除脆弱工程失败、抬高可靠性底——这是进化 GLM 反超静态 GPT-6.2 Sol、HyperAgents（52.21±0.21）超最强静态 Gemini（51.35±0.52）的主因。LLM 后训练与蛋白质建模：Near 任务顶空更大时**相对近迁移增益放大**——HyperAgents CompMath +22% vs GradeMath +7%、Protein-Binding +32% vs Protein-Stability +6%——**通用建模工作流跨难度与同源移位稳健迁移**。

**失败模式 1：目标架构扩容下的负迁移。**图 6(b)/图 8(b)：JEV 上 HyperAgents（+8.27）与 Hill Climb（+6.95）任务内大增益，迁到 Mixed40K **双双跌破 Native R0（55.78）：−2.82 与 −5.59**，Hill Climb σ 从 4.16 涨到 5.95。归因：**对搜索单元（Decision20K）过拟合**——两法把 harness 专门化到其四板目标（无 RefCOCO）、并把专门化编码进可执行结构；加视觉 grounding 头与 RefCOCO 数据即打破这些超专门化 Base 配方。**对照：Skills Evolve 只把简洁文本指引蒸馏进 ℳ_R、不改 harness 代码 H_R——Mixed40K 唯一正迁移（+3.60）**，揭示**承诺-自适应权衡**（图 8）：文本指引是建议性的、可在目标时修订；结构搜索经迭代精化把代理特定选择**承诺**进可执行代码——过度专门化阻碍新任务迁移。

**失败模式 2：环境耦合智能体 harness 的衰减。**Δ_self 对 Δ_near 按目标类比较暴露第二系统性失败：环境耦合轨的大任务内改进在执行环境切换时衰减——**BioAnalysis +13.33~+15.55（Omics）压缩到 +1.58~+1.84（DA）；Dualbrain HyperAgents +13.15（+51%）压缩到 +5.09（+12%）**（Hill Climb +28%→+14.5% 即 +6.09；Skills Evolve 迁移极小 +0.27/+0.6%）。利用特定语料检索循环或组学工具模式的 harness 补丁带不到有状态多应用浏览器控制或不同生物医学工作流。

> 图 8：研究系统解剖与承诺-自适应权衡。(a) 外环范式更新 R=(M_R, H_R, ℳ_R) 的不同层：Skills Evolve 更新建议性文本规则（ℳ_R）/H_R 冻结；HyperAgents/Hill Climb 更新 harness 代码（搜索提交进刚性 harness 代码）/ℳ_R 可选轨迹注记；权重进化与联合共进化为未来路线。(b) JEV 扩容（Decision20K→Mixed40K +RefCOCO）下：**高承诺结构搜索 Base +8.27/+6.95 → Near −2.82/−5.59（强任务内契合、+grounding 即破）；高自适应 Skills Evolve 离线蒸馏建议文本 → Near +3.60（59.38，平 GPT-6.2 的 59.50）**——建议性 ℳ_R 在扩容下自适应；承诺性 H_R 以迁移换 Base 契合。

**计算视野、进化成本与审计完整性。**完整 10 任务 Tier 0 扫描共 **43 研究小时**（六模型工程任务 23 GPU 小时 + 四 harness 任务 20 CPU 小时）、跨任务并行至 **8 小时墙钟关键路径**。对照下离线文本蒸馏经济：Skills Evolve 在 4-CPU/16 GiB 容器跑 45–60 分钟、**零 GPU 成本**、5/5 正近迁移、Mixed40K 平 GPT-6.2 Sol。八条隐藏测试轨物理隔离 + 公开测试与外部服务轨只读 LLM 策略审计（**运行时异常如 Opus 5.5\* 模型回退被显式标记而非静默剔除试验**）——Tier 0/1 增益可复现、可审计。

## 5 相关工作

**自主 AI 研发/科学发现/RSI 代理基准**：早期套件标准化工具使用、软件工程、网页执行、域建模（SWE-bench、WebArena、ProteinGym 等）；近期端到端 ML 研究（MLAgentBench、RE-Bench、MLE-bench、PaperBench、MLGym、KernelBench、PostTrainBench、CORE-Bench、DiscoveryBench、ScienceAgentBench、Biomni）；RSI Bench/RSIBench-Data/RSIBench-Infra/OWE-Bench/FrontierRSI/RSI-Exam 1.0 探测模型/数据/基础设施/可执行研究方法优化。**全部运行在固定 R0 的 Tier 0、缺耦合 Base–Near 跨任务迁移对、不评外环自改进或受控二阶 RSI**（即便 RSI-Exam 1.0 审计单轮 visible-to-hidden 泛化）。RSI-Compass 把长程 AI Systems 与 AI4S 研发（Model 与 Harness）嵌入耦合族、跨冻结快照 R0→R1→R2 重置 T_init、度量 Tier 1 SI 与 Tier 2 RSI。

**智能体自进化与 RSI 基准**：Shinn 反思与技能库延伸；EvoAgentBench/Evo-Bench/SelfImprove-Bench 评跨情节能力迁移、harness 精化、游戏环境泛化——**依赖短程非研发任务**。2026 年 12 月同期刊研究开始分离编辑者与目标能力：**Waiting for Gödel**（共享 harness 上比较初始与自修改编辑者于短编码/推理基准）、**RSI4S-Bench**（科学程序上的固定与自修改元智能体）。RSI-Compass 统一 Target Model 与 Target Harness 工程于容器化长程研发（2–8h）、多 judge 策略审计 + 离线进化容器、在耦合 Base–Near 轨上比异构外环范式（技能蒸馏/元智能体搜索/爬山）、held-out 任务上锁定预算匹配双臂 DiD 协议。

**自改进与进化研究系统**：根植哥德尔机（Schmidhuber 2007）；FunSearch/Promptbreeder/TextGrad/The AI Scientist/AlphaEvolve 自动化代码与提示发现；STOP/ADAS/AFlow/Gödel Agent/DGM/HyperAgents 直接自修改智能体脚手架与元智能体。**各法在定制套件与预算上验证、无严格轨迹隔离——跨方法比较混杂**。RSI-Compass 提供算法无关试验台：同容器同预算同证据隔离规则下比较 Skills Evolve/HyperAgents/Hill Climb。

**智能体评估与协议完整性**：成本盲目排行榜、过拟合、奖励黑客（Kapoor et al. 2025）；形式严谨清单与多 judge 策略审计。**既有保障面向单轮 Tier 0、不管多轮进化泄漏**。RSI-Compass 把完整性延伸到 SI/RSI：两阶段 Docker 隔离、白名单出口、SHA-256 钉死、显式失败语义、只读审计、网络禁用离线进化容器。

## 6 结论与未来工作

RSI-Compass 确立可审计、算法无关的基础——评估自主研究能力、自改进与递归自改进。v0.1 研究给出四条方法论要点，支撑解耦多层设计：

1. **外环进化抬高的是可靠性底、不只是均值**：八次 Decision20K 重复试验中 HyperAgents/Hill Climb 把 run 间标准差降一个数量级（4.21→0.21/0.41）——Δ_self 的大份额来自稳定脆弱的长程工程轨迹。
2. **进化范式在扩容下面临承诺-自适应权衡**：结构搜索（HyperAgents/Hill Climb）Base 强增益但把搜索单元选择承诺进可执行代码、Mixed40K 回退（−2.82/−5.59）；建议性文本技能蒸馏（Skills Evolve）是唯一正迁移（+3.60）。
3. **迁移形态按目标类分裂**：通用建模工作流（LLM 后训练/蛋白质建模）在 Near 有顶空时相对放大（Δ_near>Δ_self）；环境耦合 harness（Dualbrain/BioAnalysis）跨执行环境强衰减。
4. **多轮完整性必须架构化**：全新 T_init 重置 + 两阶段 Docker 验证 + 只读策略审计 + 网络禁用离线进化容器——防静默泄漏、保异构方法预算对等可比。

**局限与未来工作**：①**权重级模型进化**（M_R）——v0.1 三基线只更新 ℳ_R/H_R、权重冻结；延伸到权重级进化（M_R 持续 SFT/RL）与联合 (M_R,H_R,ℳ_R) 共优化是开放方向；②**实证 Tier 2 RSI 与多轮动力学**——完成锁定的双臂 DiD 评估与多轮轨迹（R0→R1→R2→…），检验持续/加速递归改进何时出现、饱和或复合漂移何处出现；③**更强基础系统、算力匹配对照、混合进化**——从顶级 R0 初始化检验增益持久性、对无进化算力匹配对照基准化、检验文本技能蒸馏 + 有界结构搜索组合能否缓解承诺-自适应权衡；④**联合 Model–Harness 共优化、Cross-Gap 广度、成本-能力前沿**——扩展到跨隙轨、工业工程域、联合任务，锁定逐任务归一化锚与标准化算力/成本核算。

## 参考文献

约 60 条保留原文未译。关键锚：PostTrainBench（Rank et al. 2026）、MLE-bench（Chan et al. 2025）、PaperBench（Starace et al. 2025）、RSI Bench（Scale Labs 2026）、RSIBench-Data（Meng 2026）、OWE-Bench（Cole 2026）、RSIBench-Infra（Wu 2026）、FrontierRSI（Abundant AI 2026）、RSI-Exam 1.0（Ye 2026）、EvoAgentBench（Gao 2026）、Evo-Bench（Huang 2026）、SelfImprove-Bench（Xu 2026）、**Waiting for Gödel（Surina et al. 2026——P1 队列篇）**、RSI4S-Bench（Ning 2026）、ProteinGym（Notin 2023）、WebArena（Zhou 2024）、Schmidhuber 2007（哥德尔机）、AlphaEvolve（Novikov 2025）、DGM（Zhang 2025a）、**HyperAgents（Zhang 2026——Tier 1 进化范式之一）**、Kapoor et al. 2025（成本盲目排行榜）。全文见原文 PDF。

## 附录（B 任务契约 / C 容器与 schema，诚实声明）

附录 B（逐任务契约与版本注册）与附录 C（容器规格、schema、审计协议细节）在抽取稿 L1351 起约 280 行——核心要点已落 §2.4/§3.2/§3.3 与图 4 译注（两阶段隔离、SHA-256 绑定、失败语义五分类、审计只读、Skills Evolve 容器规格）。逐格数值请回 PDF。使用请以原文为准。

