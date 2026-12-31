# 改进「改进者」：递归 Harness 改进在网络搜索智能体中会涌现吗？（Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?）

> 来源：https://arxiv.org/abs/2612.14010
> 原文：docs/papers/arXiv-2612.14010.pdf（v2，2026-12-11）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§6 + Algorithm 1 + 式 (1)–(5) + 表 1–3 全值；附录 A–C 诚实声明；参考文献保留原文）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**上批 P1-②——轨 B 评估协议**：generation-wise 同条件评估——「first-vs-last 对比会掩盖不累积」；与 Waiting for Gödel「编辑者优势」、RSI-Compass「ΔRSI」同族的 **RHI 三代测量学**）；docs/three-angle-research-report-2026-11.md（W6 RSI 线）
> 发表信息：arXiv:2612.14010v2 [cs.CL]；**Carnegie Mellon University**；作者 Yi Lu*、Jinglan Yang*、Yuyi Ao*（*同等贡献）

> 译注（互校锚点）：①**RHI 定义逐字**（「跨连续世代每代比前驱更善于改进 harness」）与 Good「超智能机器」谱系；②式 (1) 空间 H={H∈C×I×O×S | Valid(H)}（context/interface/orchestration/state 四配置空间）；③式 (2) C_t=(M,H_t^C)、E^t=(M,H_t^E) 共享冻结 M；**Algorithm 1 自动共进化全流程**（Phase 1 采集→Phase 2 交替：C 先 EditE 改执行者→执行评估→回填历史→C 再 EditC 改自己）；④**「Autonomous Evolution, Not Performance-Gated Selection」原则逐字**（「回归时识别失败、诊断原因、决定如何恢复=改进能力的重要部分；外部选择规则会部分接管这些决策、遮蔽创建者自己的恢复行为」——**与 RSIBench/StageGate 门控路线相反的立场**）；⑤双维外部裁判（Benchmark Judge + **Integrity Judge 反奖励黑客**）；⑥**式 (3)(4)(5) 全式**（同条件单轮改进 Č_t.EditE(H_ref,∅,R_ref,T_ref)→Q^x(C_t;k)=r̄_t^x(k)−r̄_ref^x(k)→加速 a_t^x(k)=σ(k)[(r̄_t−r̄_{t−1})−(r̄_{t−1}−r̄_{t−2})]）；⑦**表 1 全值（创作能力 Q^x 跨 8 代 × 三基准）**（BrowseComp-Plus 最有利：C8 accuracy 0.075 与 C1 同、中间代回落；WideSearch 测试集 F1 波动下降、但 C8 vs C0 一对对比仍显「成功」）；⑧**表 2 跨基准泛化（不迁移）**；⑨**表 3 全值**（BC-Plus：Static 90.0/83.8/65.1、Fixed Creator 95.0/82.3/21.4、**Partial 97.5/92.2/14.8 最强**、Full 92.5/92.0/16.4；WideSearch：Fixed 0.646/0.477/0.075、Partial 0.685/0.498/0.050、**Full 0.726/0.509/0.050 最强**）；⑩**三条发现 + 好改进者画像**（测量中心紧凑 harness vs 规则堆砌；Context 认识约束/Interface 判别工具/Orchestration 轻量流成 middleware 反例/State 有 attribution 账本+kill rules；**归因只在单轮内 → 无跨轮累积**）——均在译文落位。

## 摘要

自动 harness 优化近期使智能体不仅改进任务求解 harness、还能改进改进它们的机制。**但自主进化能否达到递归 Harness 改进（RHI）——每一代都比前驱成为更好的 harness 改进者——仍不清楚。**我们在网络搜索智能体中研究该问题。提出自主 **creator–executor 共进化框架**（两角色共享固定基座模型）+ **generation-wise 评估协议**（同条件下测每个 creator 的 harness 改进能力）。三网络搜索基准 × 三基座模型：**演化出的 creator 可超过初始 creator，但增益跨代波动而非累积——此为 first-versus-last 对比所掩盖的差别**。共进化产出的 executor 检索证据比固定 creator 优化更精确，**但继续演化 creator 是否有帮助取决于任务；executor 增益也不加速**。轨迹分析进一步：**有效的 creator 建紧凑、以测量为中心的 harness，但只把编辑归因在个别轮内**。结论：**网络搜索智能体的自主进化远未可靠地实现 RHI。**

## 1 引言

Agent 性能不仅取决于基座模型、还取决于管理行为的 harness（工具编排、执行流、记忆、验证机制）。**harness 设计对网络搜索智能体尤为重要**：有效任务求解需复杂查询规划、迭代信息检索、跨源证据综合、来源验证。

在 creator–executor 框架中：executor 跑下游任务生成执行反馈；creator 用该反馈提案改 executor 的 harness。既有网络搜索 harness 优化主要走**迭代 harness 改进**范式（creator 自身固定、反复精化 executor 侧组件如技能与工具）；**受 creator 生成有效修改的能力所限**。近期扩展为**元层 harness 改进**（优化目标延伸到 creator 自身）→ **creator–executor 共进化**（creator 改 executor 的 harness 同时据优化反馈演化自己的 harness）。**但：共进化期间修改 creator 的 harness 本身并不蕴含 creator 变得更善于改进 harness**——既有研究主要比初始与终末 creator，creator 的 harness 改进能力跨代如何演化仍不清楚。

**RHI 定义（图 1）**：跨连续世代，每一代都比前驱更善于改进 harness。刻画此能力跨代如何演化，对评估「web 搜索继续共进化的价值」紧要——**每加一代都需昂贵的搜索型 rollout：快速饱和则增代无益于固定 creator 迭代改进；若持续增长，代数或成 web 搜索智能体 harness 优化的新 scaling 轴**。贡献：①自主 creator–executor 共进化框架（两角色共享冻结基座、creator 演化两者 harness、无人工干预或预定义绩效规则）；②**generation-wise 评估协议**（creator 层：连续 creator 是否更善改进 harness；executor 层：继续 creator 演化是否带来额外下游增益）。

**三主要发现**：
1. **RHI 在自主共进化下不涌现**——演化 creator 可在 held-out 任务超初始 creator，但**增益不累积**：常在后期反转、**最演化的 creator 常非最强**、executor 增益无持续加速。**只看 first-vs-last 对比，若干 run 会显得是成功的自改进。**
2. **creator 演化有帮助，但「更多」不必然更好**——共进化 executor 比固定 creator 优化的检索更精确（BrowseComp-Plus recall 82.3%→>92% 且搜索更少）；**但继续演化是否有帮助取决于任务**：BrowseComp-Plus 中途冻结 creator 最佳、WideSearch 演化到底最佳——**何时停本身成为设计决策**。
3. **好改进者「测量」而非「累积」**——有效 creator 保持紧凑、测量中心的 harness（每次编辑归因到其效应），弱 creator 不断加规则与 middleware；**但该归因仅限轮内局部 → 或解释增益为何不复合**。

## 2 相关工作（要点）

**2.1 自动 harness 优化**：迭代路线分外部（独立 creator/预定义搜索策略/人类引导——Meta-Harness 等）与自指（智能体基于执行反馈改自己的运行 harness）——**两者都主要改进终 harness、而非改进过程本身的能力**。**元层路线**：HSI（meta-evolver 改 harness evolver 策略）、Hyperagents（任务求解与自修改整合为自指系统）。**但「使改进机制可改」不蕴含「其产生未来改进的能力随时间增强」——RHI 要求更强性质：连续世代 creator 应越来越能改进前所未见的 harness、且增益跨代累积。** **2.2 自改进网络搜索智能体**：模型训练线（微调/RL/自蒸馏——更新参数非 harness）；harness 优化线——SkillHone/Web2BigTable（特定组件：技能/记忆）、EvoFSM/AgentDisCo（更广空间：工作流与智能体配置）——**主要聚焦搜索智能体任务绩效；我们研究连续 creator 世代是否越来越能诊断与改进 web 搜索 harness**。

## 3 方法

### 3.1 Harness 与 harness 空间

**H = {H ∈ C × I × O × S | Valid(H)}，**　　(1)

C/I/O/S=语境、接口、编排、状态管理四配置空间；Valid=配置满足系统约束。harness 优化在此空间搜索、不改模型参数。

### 3.2 Creator–Executor 系统

最小系统两角色：executor 跑任务生成执行轨迹；creator 用轨迹与任务反馈改进 harness 配置。共享同一底层 M（参数全程固定）。第 t 代：**C_t=(M, H_t^C)，E^t=(M, H_t^E)**（式 2）。**Creator 可改两者 harness——系统不仅演化任务求解行为、还演化产生未来 harness 改进的能力。**

### 3.3 自主共进化框架

**Algorithm 1（全流程）**：Require 基座 M、初始 H₀^C/H₀^E、进化任务集 D_evo、报告指标 K_b、迭代数 K。**Phase 1**：E⁰ 跑 D_evo 得 τ₀→R₀（逐指标）→历史 (R,T) 初始化。**Phase 2**（t=0..K−1）：①**Evolve executor**：(H_E^{t+1}, η_E)=C.EditE(H_E^t, M_E, R, T)；②执行评估：E^{t+1}.Run(D_evo)→τ_{t+1}→R_{t+1}；③回填 executor 历史（M_E, R, T）；④**Evolve creator**：(H_C^{t+1}, η_C)=C.EditC(H_C^t, M_C, M_E, R, T)；⑤回填 creator 历史（M_C）。轨迹 η_E/η_C 记录 creator 在两次修改中的执行；反馈记录 R_t 为「指标名→分」映射。

**Autonomous Evolution, Not Performance-Gated Selection（原则）**：不同于依赖人类设计的演化政策（回归式接收、绩效引导选择）的先例，**本框架把 harness 修改决策留给 creator 自己——当修改导致回归时，识别底层失败、诊断原因、决定如何恢复是 harness 改进能力的重要方面；外部选择规则会部分接管这些决策、遮蔽 creator 自己的恢复行为。**框架因此允许**非单调演化**，为「改进能力本身能否递归改进」提供更公平的设置。

**双维评估**：两互补外部裁判——**Benchmark Judge**（评 executor 终答案正确性）+ **Integrity Judge**（审轨迹与终答案、检测潜在奖励黑客；检出即给最差任务质量分——防「被检测出的 reward hacking 被奖励为真质量改进」）。

### 3.4 RHI 评估协议

**3.4.1 Creator 层评估。**构建**元评估集 D_meta**（从共进化中排除）切 adaptation/test 两不交分片。先以固定参考 executor harness H_ref^E 跑 adaptation 分片收 T_ref 与 R_ref（**跨全部 creator 世代固定**）；参考 harness 在两分片评基线。共进化后，每个保存的 creator C_t（t=0..K）在**同条件同改进预算**下做一轮 harness 改进：

**(Ĥ_E^t, η̂_E^t) = C_t.EditE(H_ref^E, ∅, R_ref, T_ref)。**　　(3)

∅=不提供先前 executor 修改史。更新 harness Ĥ_E^t 在两分片评估（observed vs unseen）。**test 任务及其反馈在修改期对 creator 不可达。**Creator 能力指标：

**Q^x(C_t; k) = r̄_t^x(k) − r̄_ref^x(k)，**　　(4)

x∈{adapt,test} 分片、k 指标、r̄_t^x/r̄_ref^x 为更新与参考 harness 在 x 上的均分。**adaptation 分测已见任务改进、test 分测未见任务改进。**递归改进证据=逐代比较 Q^x(C_t;k) 与 Q^x(C_{t−1};k)（全部 creator 对同一参考 harness 同条件评估 → 分差反映改进能力差）；**聚焦 test 分片的重复代际增益与总体趋势**。

**3.4.2 Executor 层评估。**两不交分片：进化集 D_evo（共进化期给反馈）+ held-out test（排除出反馈）。每 E^t 两分片评估。**加速**：

**a_t^x(k) = σ(k)·[(r̄_t^x(k) − r̄_{t−1}^x(k)) − (r̄_{t−1}^x(k) − r̄_{t−2}^x(k))]**　　(5)

σ(k)=指标方向偏好；a_t^x(k)>0 表示方向调整后第 t 代增益超上一代。

## 4 实验设置

**4.1 三问**：RQ1 存在性（共进化期间 RHI 涌现吗）；RQ2 收益（共进化 vs 固定 creator 迭代优化）；RQ3 演化模式（什么模式刻画成功的共进化）。

**4.2 数据集**：**BrowseComp-Plus、DeepSearchQA、WideSearch**。因递归 harness 改进算力贵，每基准抽 **120 任务**按 **1:2** 切 D_evo（40）与 D_meta（80）→D_meta 再对半 adaptation（40）/test（40）；**元评估的 test 分片同时作 executor 层分析的 held-out 评估集**。

**4.3 评估**：BrowseComp-Plus 报 Accuracy/Evidence Recall/Search Calls；DeepSearchQA 报 F1/Precision/Recall/All Answers Correct/Fully Incorrect/Correct with Excessive Answers；WideSearch 报 Item-F1/Row-F1/Success Rate；integrity 评估用 LLM-as-a-judge。

**4.4 模型与 harness 配置**：**DeepSeek-V4.1-Flash、GPT-6 Luna、Claude Haiku 5.5**（creator 与 executor 共享同基座——自改进设定）；**全实验统一 DeepSeek-V4.1-Flash 作 LLM judge**。全部 harness 优化 **K=8 轮**。种子 harness：**LangChain Deep Agents** 框架 + 最小初始 harness——BrowseComp-Plus 禁 web、BM25+嵌入（Qwen3-Embedding-0.6B）+全文检索工具从固定语料取信息；DSQA/WideSearch 用官方 Tavily 集成 tavily_search/tavily_extract（每查询 ≤10 结果、关 Tavily 生成式答案）；两角色全基准配内置文件系统与 shell 工具。

**4.5 基线**：RQ1：C₀..C_K 同条件比。RQ2 四设定：①**Static Executor**（初始 harness 不改）；②**Fixed-Creator 迭代优化**（creator 自身固定）；③**Partial Co-Evolution**（creator 演化在 **t★=4** 停、冻结后继续优化 executor）；④Full Co-Evolution。RQ3：成功/失败轨迹定性分析。

## 5 结果

### 5.1 RHI 的存在性（RQ1）

**表 1：域内元评估下跨基准跨基座的 generation-wise creator 能力 Q^x(C_t;k)（每格=一次 creator 编辑相对参考 executor 的指标均变；↑正为好 ↓负为好；主指标列最前）。** 关键行（DeepSeek Flash V4.1，BrowseComp-Plus）：

| 分片 | 指标 | C0 | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 |
|---|---|---|---|---|---|---|---|---|---|---|
| Adapt | Accuracy ↑ | 0.025 | 0.025 | 0.050 | 0.075 | 0.025 | 0.000 | 0.000 | 0.075 | 0.075 |
| Adapt | Evidence recall ↑ | 0.024 | 0.074 | 0.107 | 0.039 | 0.076 | 0.082 | 0.017 | 0.092 | 0.110 |
| Adapt | Search calls ↓ | −11.125 | −20.875 | −21.300 | −15.750 | −11.825 | −13.650 | −19.475 | −24.775 | −33.300 |
| Test | Accuracy ↑ | −0.050 | 0.075 | 0.050 | 0.075 | 0.025 | 0.050 | 0.025 | 0.025 | 0.075 |
| Test | Evidence recall ↑ | −0.002 | 0.141 | 0.114 | 0.116 | 0.082 | 0.129 | 0.061 | 0.112 | 0.149 |
| Test | Search calls ↓ | −4.125 | −7.075 | −19.475 | −5.625 | −16.825 | −8.400 | −11.800 | −28.425 | −34.350 |

（其余 WideSearch 与 DeepSeek DSQA 全行、GPT-6 Luna 与 Claude Haiku 5.5 的 BC-Plus 全行均见原表——GPT-6 Luna BC-Plus Test Accuracy：0.025/0.050/0.025/0.025/0.075/0.000/0.025/0.100/0.050；Claude Haiku 5.5 BC-Plus Test Accuracy：0.225/0.100/0.000/0.150/0.075/0.075/0.075/0.175/0.225。）

**演化 creator 可超初始、但增益不跨代累积。**表 1：**任何基准上 test 分片的 creator 能力都不随代稳定增长**。**BrowseComp-Plus 是最有利案例**：每个演化 creator 都超 C₀、C₈ 达最大 search-call 削减（−34.350）与最高 evidence recall（0.149）——**但即便在此，accuracy 不累积：C₁ 已到 C₈ 的 accuracy 能力（0.075），若干中间代回落其下**。DSQA：adaptation 分片 all-answers-correct 逐代不降，但**test 分片无此进展——无任何后 creator 超 C₀ 的 F1 能力（0.041）**。WideSearch：test 分片 Item-F1/Row-F1 波动无清楚上行、success-rate 后期下降；**但 C₈ 在两 F1 指标仍高于 C₀ → 单凭 first-vs-last 对比会判「递归改进成功」**。

**跨基座差异（5.1.2）**：DeepSeek Flash V4.1 演化 creator 在 test 稳定超初始；**Claude Haiku 5.5 波动、未超其初始 test accuracy**；GPT-6 Luna 后期 adaptation 增益更强。编辑轨迹示不同修法：**DeepSeek 组合工具/技能/提示改动（含检索接口重设计），GPT-6 与 Claude 主要经提示精化搜索指引**——基座不只塑形能力增长、还塑形如何改 harness。

**跨基准泛化（5.1.3，表 2）**：**「迁移什么」取决于源基准**——BC-Plus→DSQA 主要迁「答案 precision」（九 creator 在 test 全线提 precision，合 BC-Plus 单答案优化压力；但跨代不增强）；WideSearch→BC-Plus 只迁「搜索效率」（九代全降 search calls、但 accuracy 多低于参考）；DSQA→BC-Plus 无一致受益——**creator 携带的更像基准特定策略而非通用 harness 改进能力**。**更演化的 creator 也不必然泛化更好**：BC-Plus 上 C₈ 拿最大 test 搜索削减 + recall 增益，但迁到 DSQA 其 F1 能力（0.002）低于 C₁（0.032）。

### 5.2 共进化的收益（RQ2）

**表 3：四设定下终 executor E₈ 的 held-out 绩效（DeepSeek Flash V4.1；K=8 轮；held-out test）。**

| 设定 | BC-Plus Acc.% ↑ | Rec.% ↑ | Search ↓ | WideSearch Item-F1 ↑ | Row-F1 ↑ | SR ↑ |
|---|---|---|---|---|---|---|
| Static Executor | 90.0 | 83.8 | 65.1 | 0.663 | 0.426 | 0.050 |
| Fixed Creator | 95.0 | 82.3 | 21.4 | 0.646 | 0.477 | 0.075 |
| **Partial Co-Evolution** | **97.5** | **92.2** | **14.8** | 0.685 | 0.498 | 0.050 |
| Full Co-Evolution | 92.5 | 92.0 | 16.4 | **0.726** | **0.509** | 0.050 |

**共进化 executor 信息获取更强**：三设定都把 search calls 大砍（−67% Fixed/ −77% Partial/ −75% Full）——**但只有共进化把效率转为更强信息获取**：Fixed Creator 下搜索减少伴随 recall 微降（83.8→82.3）；两共进化设定搜索更少而 recall 抬到 **92.2/92.0**——**不是少搜，是用更少查询更精确地取到支撑证据**。WideSearch 同向：两共进化设定 Row-F1 高过 Fixed、**Item-F1 随 creator 演化程度上升（Full 0.726）**。

**executor 增益稳定但步不加速**（图 2）：**无任何设定下 executor 绩效单调增**（非门控演化 → 回归被保留、可能只在后续轮修复）；加速 a_t^x(k) 逐代变号——**共进化不加速改进**，而是维持整体有利趋势（Full Co-Evolution 下 recall/accuracy 趋势向上、search calls 向下；**accuracy 增益小——40 个 test 任务内约 3 个**）。recall 特别明显：E₀→E₆ 每代改善（83.8→89.6）、E₇ 短暂回落后 E₈ 达 92.0%；**Fixed Creator 下 recall E₃ 峰 87.5% 后回落 E₈ 的 82.3%——低于初始**。

**收益主要来自早期 creator 演化**：**Partial Co-Evolution 冻结 creator 后仍稳步改进**——最后两代 test recall 86.8→92.2%、accuracy 92.5→97.5%、两分片最强终 executor；**同轮 Full Co-Evolution 波动更大（test accuracy 97.5→90.0 再部分恢复）**——**creator 演化的主要作用是早期建立强优化器，继续演化主要引入额外方差而非一致增益**。

### 5.3 共进化的演化模式（RQ3）

**5.3.1 什么造就好的 harness 改进者与好 executor。**按元评估表现取每实验 top3/bottom3 creator 成高/低组，比较其自建 harness 四组件：**Context**——有效者编码**认识约束**（如「失败须跨全部训练案例计数后才可命名」）而非领域特令；**Interface**——有效者建「回答问题以决定下一编辑」的**诊断工具**（如区隔检索失败与综合失败）而非暴露裸轨迹；**Orchestration**——有效者固定轻量工作流（诊断→承诺少数杠杆→估可达→编辑→验证）、代码只限边界守卫，**弱者的工作流内嵌在不断增长的 middleware 里、易耗尽步数预算**；**State management**——有效者维护带逐轮归因与显式 kill rules 的测量账本，**弱者记录教训但不跨轮执行**。**总：harness 有效性不看规则数或系统复杂度——有效者紧凑以测量为中心，弱者靠加面生长。**

**Web 搜索特定设计模式（单轴分叉：能否控制检索工具本身）**：固定语料（BC-Plus）→检索器不可变 → 聚焦**查询构建**（全七 run 配置共现的最广策略：把问题分解为排序线索 + 按线索类型选检索方法〔词法/稠密/混合〕+ 程序化拒重查）；开放网 → 基 harness 已配检索参数 → 聚焦**来源选择**；集值问题（DSQA）→ 趋源级 precision（把片段当指向权威文档的指针而非充分证据）；表格补全（WideSearch）→ 趋覆盖（跨页收记录、对单个缺项封顶投入）。

**5.3.2 自主共进化中的失败学习。****失败识别不止看分**——无效修改（入 harness 但从不生效，分上看不出：DSQA 中 creator 发现两新加子智能体从未被调用、下轮删掉）；**有害修改**常现为分降——**但分降不必来自最新修改**（任务采样与执行随机性）→ creator 用执行证据做归因分析（WideSearch：creator 把 −0.148 分降归因于注入的 per-column hint、它把词表不匹配格比例从 28% 推到 58%）。**局限**：当前失败识别多依赖「机制激活↔绩效变化」的局部可观察关联，**限制其检测全局或累积副效应的能力**。

## 6 结论

**RHI 严格定义下答案是「否」**：演化 creator 能超初始、但增益不跨代持续——first-vs-last 对比抓不到此区别。**实践上「代数」不是可靠 scaling 轴；最佳停止点随任务而异——决定何时停 creator 演化与使其能演化同样重要。**分析提示一因：**即便有效 creator 也只把编辑归因在个别轮内、错过跨轮累积的副效应——让 creator 在更长视野上评估既往编辑的机制是通往 RHI 的自然下一步。**

## 参考文献

约 40 条保留原文未译。关键锚：Agrawal 2026 GEPA（已译）、Lee 2026 Meta-Harness（2603.28052）、Zhang 2026 Hyperagents（2603.19461）、Zhang 2026 Self-Harness（2606.09498）、Zhang 2026 DGM、Lin 2026 AHE（2604.25850）、Pan 2026 RHO（2606.05922）、Lee 2026 Recursive Harness Self-Improvement（2607.15524）、Wu 2026 HarnessDev、Zhou 2026 HSI（2608.08466）、Jin 2026 AgentDisCo、Zhang 2026 EvoFSM、Li 2026 SkillHone、Good 1965「超智能机器」、OpenAI 2026 GPT-6 Sol/Luna、Anthropic 2026 Claude Haiku 5.5、DeepSeek 2026 V4.1-Flash。全文见原文 PDF。

## 附录（A–C，诚实声明）

**A** LLM-as-a-judge 评估提示（保英文）；**B** 各基准指标定义；**C** 附加结果。逐格数值请回 PDF。使用请以原文为准。

