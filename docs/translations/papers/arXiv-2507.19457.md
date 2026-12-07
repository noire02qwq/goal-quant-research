# GEPA：反思式提示进化可以胜过强化学习（GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning）

> 来源：https://arxiv.org/abs/2507.19457
> 原文：docs/papers/arXiv-2507.19457.pdf
> 翻译日期：2026-11-30 ｜ 范围：正文全译（§1–§7）；附录 A–L 未译见原文 ｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/W6-self-evolution-rsi.md（harness 进化基线三篇）、docs/literature/three-angle-new-papers-2026-11.md
> 发表信息：ICLR 2026（Oral）；arXiv:2507.19457v2，2026-02-14
> 作者：Lakshya A Agrawal、Shangyin Tan、Dilara Soylu、Noah Ziems、Rishi Khare、Krista Opsahl-Ong、Arnav Singhvi、Herumb Shandilya、Michael J Ryan、Meng Jiang、Christopher Potts、Koushik Sen、Alexandros G. Dimakis、Ion Stoica、Dan Klein、Matei Zaharia、Omar Khattab（UC Berkeley / Stanford / BespokeLabs.ai / Notre Dame / Databricks / MIT）
> 代码：https://github.com/gepa-ai/gepa

> 译注：原文 8000+ 行（含大量附录），按「连续分批翻译」交付，本文件随批次增长直至全文完毕；已译部分即最终内容。

## 摘要

大语言模型（LLM）越来越多地通过强化学习（RL）方法（如 Group Relative Policy Optimization, GRPO）适配下游任务，这类方法通常需要数千次 rollout 才能学会新任务。我们主张：语言的可解释性为 LLM 提供了远比「由稀疏标量奖励导出的策略梯度」更丰富的学习媒介。为检验这一点，我们提出 GEPA（Genetic-Pareto），一个充分融入自然语言反思的提示优化器：它从试错中学习高层规则。给定任意包含一个或多个 LLM 提示的 AI 系统，GEPA 采样轨迹（如推理过程、工具调用与工具输出）并以自然语言反思它们，从而诊断问题、提出并检验提示更新，并从自身尝试的 Pareto 前沿（Pareto front）中组合互补经验。凭借这一设计，GEPA 常常能把区区几次 rollout 变成巨大的质量提升。跨六个任务，GEPA 平均胜过 GRPO 6%、最高胜过 20%，而使用的 rollout 至多少 35 倍；GEPA 也以超过 10% 的优势胜过领先的提示优化器 MIPROv2（例如在 AIME-2025 上准确率 +12%），并作为代码优化的推理期搜索策略展现出可喜结果。代码已在 https://github.com/gepa-ai/gepa 发布。

> 图1：GEPA 提示优化器与 SOTA 提示优化器（MIPROv2）及 GRPO（24,000 rollouts）的学习行为对比。随着 rollout 采样增多，提示优化器的学习速度远快于 GRPO；GEPA 在最终分数上大幅超过两者。Test-set 星标展示在留出问题集上的性能差距。（原文位置：PDF 第 1–2 页）

## 1 引言

大语言模型（LLM）已经催生了把模糊的自然语言规约与检索、代码执行等工具相结合的智能体与系统。这引出问题：LLM 应当如何为下游性能而被优化？一个流行做法是可验证奖励强化学习（RLVR），例如 Group Relative Policy Optimization（GRPO）（Shao et al., 2024），它把成功指标当作 rollout 末端的标量奖励来估计策略梯度（Lambert, 2025）。这类 RL 方法虽然有效，但实践中通常需要数以万计的 rollout 才能拟合新任务——近期利用 GRPO 的工作动辄使用数十万 rollout 训练（Chen et al., 2025b; Wu et al., 2025b; Zhang et al., 2025; Jin et al., 2025; Si et al., 2025; Wang et al., 2025a; Chen et al., 2025a; Sha et al., 2025; Lin et al., 2025a; Peng et al., 2025; Song et al., 2025）。这种样本低效会迅速成为严重瓶颈：许多下游 LLM 应用调用昂贵的工具、自身采样推理预算有限，或根本无法微调最大、最强 LLM 的权重。

我们观察到：即便从高度复杂的 LLM 系统采样，rollout 也可以序列化为自然语言轨迹——其中无非是各 LLM 模块的指令、由此产生的推理链、工具调用，以及（在被折叠成标量奖励之前的）奖励函数内部工作信息（如编译器错误信息）。由于此类序列化轨迹对现代 LLM 而言极易理解，我们主张：通过反思这些轨迹、以自然语言刻意学习的算法，比标准 RL 方法更能利用 LLM 强大的语言先验。

我们提出 GEPA（Genetic-Pareto），一个面向复合 AI 系统的反思式提示优化器，它把文本反思与多目标进化搜索结合。GEPA 使用从新 rollout 中提取的自然语言反馈迭代地变异提示。每次变异中，候选提示从某个祖先派生，累积来自观察与 LLM 反馈的高层经验教训。为避免困扰贪婪式提示优化的局部最优，GEPA 维护一个 Pareto 前沿：不是只演化全局最优提示，而是在每个问题实例的顶尖提示中随机探索。这种多样化带来稳健的泛化并缓解陷入局部极小。

我们在多跳推理（HotpotQA; Yang et al. 2018）、数学（AIME、LiveBenchMath; Balunović et al. 2025; White et al. 2025）、指令遵循（IFBench; Pyatkin et al. 2025b）、隐私感知委托（PUPA; Li et al. 2025a）与检索增强验证（HoVer; Jiang et al. 2020）上评估 GEPA，使用开源（Qwen3 8B; Yang et al. 2025; Team 2025）与专有（GPT-4.1 Mini; OpenAI 2025）两类模型。我们发现 GEPA 泛化良好且样本高效：在 Qwen3 8B 上，它以至多少 35× 的 rollout 胜过 GRPO（24k rollouts）最高 20%，六任务平均增益 +6%。GEPA 还在全部基准与模型上超过此前 SOTA MIPROv2（Opsahl-Ong et al., 2024），取得 +13% 的聚合增益，是 MIPROv2 +5.6% 的两倍以上。定性来看，GEPA 学到的提示相当丰富：图 2 展示了为 HotpotQA 多跳问答系统的查询创建模块打造的提示节选；图 5 表明哪怕单次反思更新也常带来巨大增益。这些结果凸显：带语言反馈的反思式提示进化能改善样本效率与稳健泛化，为在数据或预算受限环境中优化复杂 AI 工作流提供了实用路径。我们还在 5.1 节展示 GEPA 作为 NPUEval（Kalade & Schelle, 2025）与 KernelBench（Ouyang et al., 2025）代码优化的推理期搜索策略，并在 5.2 节展示其在对抗性提示搜索中的应用。

> 图2：GEPA 为多跳问答系统第二跳文档检索生成的提示示例，及其种子提示。附录 L 对比了 GEPA 与 MIPROv2 在全部任务上的提示。（原文位置：PDF 第 2–3 页）

## 2 问题陈述

我们沿用相关工作把复合 AI 系统（compound AI system）定义为：由一个或多个语言模型（LLM）调用组成、可能穿插外部工具调用、以任意控制流编排的模块化系统。该定义覆盖现实世界中广泛一类的 LLM AI 系统，包括智能体、多智能体系统与 ReAct（Yao et al., 2023）、Archon（Saad-Falcon et al., 2025）等通用脚手架技术。沿 Soylu et al.（2024）、Khattab et al.（2024）、Opsahl-Ong et al.（2024）、Tan et al.（2025），我们把此类系统形式化为 Φ = (M, C, X, Y)：M = ⟨M1, …, M_|M|⟩ 为语言模块，C 规定控制流逻辑，X、Y 为全局输入/输出 schema。每个模块 M_i = (π_i, θ_i, X_i, Y_i) 是一个 LLM 子组件：π_i 是其（系统）提示（含指令与少样本示例），θ_i 是底层模型权重，X_i、Y_i 为输入/输出 schema。运行时，C 编排模块的顺序与调用——例如把一个模块的输出传给另一个、按条件调用模块、或使用工具 API。因此 C 可以以任意顺序、任意次数调用不同模块。

给定 Φ，令 Π_Φ = ⟨π1, …, π_|M|⟩ 为全部模块提示的集合，Θ_Φ = ⟨θ1, …, θ_|M|⟩ 为模块权重集合。可学习参数即 ⟨Π, Θ⟩_Φ。对任务实例 (x, m)——x 对应输入 schema X，m 含评估器元数据（如金标答案、评估细则、代码单元测试）——系统产生输出 y = Φ(x; ⟨Π, Θ⟩_Φ)。度量 µ : Y × M → [0, 1] 依据元数据 m 度量 y 的输出质量（如精确匹配、F1、通过率等）。优化问题定义如下（T 为任务分布）：

⟨Π*, Θ*⟩_Φ = arg max_{⟨Π,Θ⟩_Φ} E_{(x,m)∼T}[µ(Φ(x; ⟨Π, Θ⟩_Φ), m)]。　　(1)

我们采用这一一般化的问题表述（允许同时更新语言模块的提示与权重），以便在不同参数空间运作的优化算法之间比较（如 GEPA vs. GRPO）。

**样本高效优化。**许多现实场景中，rollout——具体即 Φ 的调用加 µ 的评估——在计算、金钱或时间上都很昂贵。优化器因此被限制在数据集 D_train = {(x, m)_i}_{i=1}^N 上至多 B 次 rollout（对 µ 有完全访问权）。目标是在不超出 rollout 预算 B 的约束下，找到最大化留出绩效的参数 ⟨Π*, Θ*⟩_Φ：

⟨Π*, Θ*⟩_Φ = arg max E_{(x,m)∼T}[µ(Φ(x; ⟨Π, Θ⟩_Φ), m)]，s.t. #rollouts ≤ B。　　(2)

核心挑战于是成为：如何从每一次昂贵的 rollout 中榨取最大学习信号，使复杂、模块化的 AI 系统在低数据或预算受限 settings 下有效适配？

## 3 GEPA：反思式提示进化

我们提出 GEPA（Genetic-Pareto），一个面向复合 AI 系统的样本高效优化器，其动机来自三条核心原则：遗传提示进化（本节）、使用自然语言反馈的反思（本节）与基于 Pareto 的候选选择（3.1 节）。图 3 给出 GEPA 总览，完整算法在图 4 中形式化。GEPA 接收以下输入：以待优化简单提示实例化的系统 Φ、训练数据集 D_train（由第 2 节所述任务实例 (x, m) 构成）、任务的标准评估度量 µ、反馈函数 µ_f（见第 3 节）与总 rollout 预算 B。注意 GEPA 只演化提示集合 Π_Φ，底层 LLM 权重 Θ_Φ 保持固定。

**遗传优化循环。**给定 AI 系统 Φ，目标是找到最大化任务绩效的 Π_Φ。GEPA 从仅包含基座系统的候选池 P 开始，每个候选是 ⟨Π, Θ_frozen⟩_Φ 的具体实例化。随后进入优化循环，反复提出新候选直到评估预算耗尽。候选经由反思式变异（reflective mutation）或交叉（crossover）从既有候选派生，由 rollout 反馈引导，每个候选从其父代与自身 rollout 继承学习信号，使 GEPA 沿遗传树累积知识。每次迭代，GEPA (i) 挑选有前景的候选，(ii) 在任务 minibatch 上提出并评估一个变体，

总体而言，这些设计决定让 GEPA 在展现强泛化的同时具备极高的样本效率。(iii) 若它胜过其父代，则连同世系记录加入 P，并在 D_pareto（用于选择的验证集）上评估。预算耗尽后，GEPA 返回在 D_pareto 上聚合绩效最佳的候选。

**反思式提示变异（Reflective Prompt Mutation）。**复合 AI 系统执行时产生的自然语言轨迹，为每个模块的行为与职责提供了丰富的可见性：它们捕获了中间推理与底层推理步骤。当这些轨迹与系统的最终结果（成功或失败）配对时，便具有可观的诊断价值——从业者可以把错误或成功回溯到模块级的具体决策。LLM 可以通过反思利用这些轨迹做隐式信用分配（credit assignment），把最终结果的责任归到相关模块。这一反思过程随后可用于对单个模块做定向更新，从而对整个系统的行为做出大幅且有效的修改。

给定当前优化循环迭代中要变异的候选（从 Pareto 前沿随机选出，见 3.1 节），GEPA 在从训练集随机采样的输入查询 minibatch 上执行该候选并追踪程序执行。从执行轨迹中，GEPA 提取模块的输入、输出与推理，并调用反馈函数 µ_f——它返回数值分数与文本反馈（含评估细节，如编译器错误信息、未通过的 rubric 等）。GEPA 按轮转（round-robin）策略从语言程序包含的 |M| 个模块中选择要更新的模块，然后向反思 LM 出示（当前提示、语言程序轨迹、分数、反馈），任务是把成败反思归因到提示要素并提出修订后的指令。更新后的模块与其余语言程序一起在 minibatch 上重新评估；若分数改进，新程序加入候选池。反思式提示更新的元提示见附录 C，完整算法见 Algorithm 1。

**评估轨迹作为诊断信号。**LLM 产生的文本是 AI 系统的执行轨迹（execution trace）；环境为计算奖励而产出的文本（例如给出奖励 0 之前的编译器错误信息）是评估轨迹（evaluation trace）。除对执行轨迹反思外，我们识别出第二个有价值的诊断信息源：许多评估指标会执行丰富的策略（如代码评估可能包含编译、执行与剖析），在计算标量奖励之前产出自然语言轨迹。我们提出利用这些评估轨迹做反思式信用分配与定向提示更新。GEPA 把奖励 µ 扩展为反馈函数 µ_f 来实现：µ_f 在评估过程中抽取文本轨迹，并把它们与最终分数一起作为 feedback_text 返回。可用时，这类反馈甚至可以是模块级的（如多跳系统中评估器可在每一跳后给出反馈）。实践中，某些领域有人工评分员能对 AI 系统响应打分并给出支撑其标量评分的详细反馈；可用时，可为 D_train 的每个实例增配此类人工解释，反思时 GEPA 可将其作为辅助 feedback_text 消费，引导定向提示更新——即便 rollout 的自然语言反馈有限或不可用。

> 图4：（左）GEPA 反思式提示进化的核心算法：迭代进行，每轮选择部分当前候选来演化（第 7 行），在 minibatch rollout 上执行选中的候选，并尽可能用特殊反馈函数 µ_f 收集模块级反馈（第 9–10 行，详见第 3 节），用 LLM 反思式更新提示（第 11 行），评估新提示实例化的系统是否改进了 minibatch 绩效（第 14 行）。若改进，GEPA 在完整 D_pareto 集上评估新系统候选，将其加入候选列表并标记父代。（右）核心算法使用的 SelectCandidate 子过程负责找出下一轮要演化的最佳候选：GEPA 首要的候选选择策略是在（全部任务实例的）Pareto 前沿中找非支配候选，并按其在 Pareto 前沿中的出现频率随机抽取一个。（原文位置：PDF 第 5 页）

> 图5：GEPA 的反思式提示变异系统性地吸收任务特定细节，带来大幅绩效提升。本图可视化 GEPA 的优化轨迹，展示图 25d（隐私保护委托任务 PUPA）的标注子树：从基座提示（候选 0）到最佳提示（候选 11）的演进以红箭头高亮，每步的关键提示变化标注在对应节点旁；各轮次的完整指令见附录 K.1。轨迹中的每次提示精炼都吸收了持续优化获得的针对性细节，展示 GEPA 如何积累经验教训持续推高任务绩效。（原文位置：PDF 第 7 页）

### 3.1 基于 Pareto 的候选选择

GEPA 是高度模块化的算法，支持多种候选选择策略，策略的选择决定探索–利用（exploration–exploitation）权衡。朴素做法是总是选表现最好的候选，但这常把优化器困在局部最优：一旦找到占优策略便难以超越，优化器耗尽预算也学不到新的、可能更好的策略。图 6a 展示了这种行为：找到新策略（第一个子节点）后，搜索反复试图精炼它、失败，最终耗尽预算。

为此，GEPA 采用基于 Pareto 的「illumination」策略（Mouret & Clune, 2015，见 Algorithm 2）：对每个训练实例记录所有候选中的最高分，形成 Pareto 前沿；在至少一个任务上取得最高分的候选被保留，被严格支配的候选被剪除。GEPA 从剪除后的集合中随机抽样候选，权重按每个候选领先的任务数计。该策略帮助 GEPA 逃离局部最优而不膨胀搜索：把资源集中在体现「制胜」策略的候选上，在优化预算内高效平衡探索与利用。

**Algorithm 1 GEPA：反思式进化提示优化器**（要点翻译）——输入：系统 Φ、数据集 D_train、评估度量 µ、反馈函数 µ_f、预算 B；超参：minibatch 大小 b、Pareto 集大小 n_pareto。流程：1) 把 D_train 切分为 D_feedback 与 D_pareto（|D_pareto| = n_pareto）；2) 初始化候选 P ← [Φ]，世系 A ← [None]；3) 对 D_pareto 中每个 (x_i, m_i) 计算 S_Φ[i] ← µ(Φ(x_i), m_i)；4) 当预算 B 未耗尽循环：k ← SelectCandidate(P, S)；j ← SelectModule(Φ_k)；M ← D_feedback 中大小为 b 的 minibatch；用 µ_f 收集 Φ_k[j] 在 M 上的反馈、分数与轨迹；π_j′ ← UpdatePrompt(π_j, feedbacks, traces[j])；Φ′ ← Φ_k 的副本、模块 j 更新为 π_j′；σ, σ′ ← M 上的平均分（前/后）；若 σ 改进：把 Φ′ 加入 P、k 加入 A，并对 D_pareto 中每个 (x_i, m_i) 计算 S_{Φ′}[i]；5) 返回在 D_pareto 上平均分最大的 Φ*。

**Algorithm 2 基于 Pareto 的候选选择**（要点翻译）——构建逐实例 Pareto 集：对每个 i，s*[i] ← max_k S_P[k][i]，P*[i] ← {P[k] : S_P[k][i] = s*[i]}；令 C 为 ∪_i P*[i] 中的唯一候选；反复把被 C 中其他候选支配的 Φ 收进 D 并移除；从各 P*[i] 中去掉 D 得 P̂*[i]；令 f[Φ] = Φ 出现在 P̂*[i] 的实例数；按 ∝ f[Φ_k] 的概率从 Ĉ 抽样 Φ_k，返回其在 P 中的下标 k。

## 4 评估

我们采用标准的 train/validation/test 切分。优化器对 train 切分拥有完全访问权（含文本与标签）用于程序调优；优化器可以通过追踪验证集分数来监控候选参数（如模型检查点）的表现（例如实现早停），但对验证实例内容的直接访问受限。我们在六个基准上评估——AIME-2025（Balunović et al., 2025）、LiveBench-Math（White et al., 2025）、HotpotQA（Yang et al., 2018）、IFBench（Pyatkin et al., 2025b）、HoVer（Jiang et al., 2020）与 PUPA（Li et al., 2025a）——每个基准都配有现成的复合 AI 系统与反馈函数。实验使用 Qwen3 8B（Yang et al., 2025）与 GPT-4.1 Mini（OpenAI, 2025），推理设置标准化；对比对象为 SOTA 优化器 MIPROv2（Opsahl-Ong et al., 2024）、Trace（含其 OptoPrime 优化器）（Cheng et al., 2024）、TextGrad（Yuksekgonul et al., 2025）与 GRPO（Shao et al., 2024）。附录 E 给出基准、系统与反馈函数（E.1）、模型与推理设置（E.2）、实验货币成本（E.3）与优化器配置（E.4）的更多细节。表 1、表 2 与图 10 汇总主要结果，由此得到以下观察：

**表 1：Qwen3 8B 下不同优化器的基准结果。**除 AIME 外，GEPA 与 GEPA+Merge 以远少于 GRPO 的 rollout 在所有基准上取得更好绩效。例如 IFBench：GEPA 仅用 678 次 rollout 即找到最优提示、取得 38.61%，胜过 GRPO 用 24,000 rollouts 的测试分 35.88%。

| 方法 | HotpotQA | IFBench | Hover | PUPA | AIME-2025 | LiveBench-Math | Aggregate | Improvement |
|---|---|---|---|---|---|---|---|---|
| Baseline | 42.33 | 36.90 | 35.33 | 80.82 | 27.33 | 48.70 | 45.23 | — |
| GRPO | 43.33 | 35.88 | 38.67 | 86.66 | 38.00 | 51.26 | 48.91 | +3.68 |
| MIPROv2 | 55.33 | 36.22 | 47.33 | 81.55 | 20.00 | 46.60 | 47.84 | +2.61 |
| GEPA | 62.33 | 38.61 | 52.33 | 91.85 | 32.00 | 51.95 | 54.85 | +9.62 |
| GEPA+Merge | 64.33 | 28.23 | 51.67 | 86.26 | 32.00 | 51.95 | 52.40 | +7.17 |
| 总优化预算（#rollouts）GEPA (+Merge) | 6871 | 3593 | 7051 | 2426 | 1839 | 1839 | 3936 | — |
| 总优化预算（#rollouts）GRPO | 24000 | 24000 | 24000 | 24000 | 24000 | 24000 | 24000 | — |

**表 2：GPT-4.1 Mini 上不同优化器的基准结果。**作为提示优化系统，GEPA 在闭源模型上开箱即用，胜过包括 MIPROv2（两种设置：仅指令优化「MIPROv2-No-Demos」与指令+少样本联合优化「MIPROv2」）、Trace（含 OptoPrime 优化器）与 TextGrad 在内的 SOTA 提示优化器。此外，GEPA 优化出的提示展现出强跨模型泛化：「GEPA-Qwen-Opt」完全为（且使用）较弱的 Qwen3-8B 优化，未经任何修改即在 GPT-4.1-Mini 上取得 +9% 增益，显著胜过为 GPT-4.1-Mini 直接优化（并使用）的全部基线（MIPROv2、TextGrad、Trace）。

| 方法 | HotpotQA | IFBench | Hover | PUPA | AIME-2025 | LiveBench-Math | Aggregate | Improvement |
|---|---|---|---|---|---|---|---|---|
| Baseline | 38.00 | 47.79 | 46.33 | 78.57 | 49.33 | 58.20 | 53.03 | — |
| Trace (OptoPrime) | 60.33 | 51.19 | 46.00 | 74.18 | 45.33 | 60.74 | 56.30 | +3.27 |
| MIPROv2-No-Demos | 38.00 | 52.04 | 51.33 | 91.85 | 48.67 | 60.97 | 57.14 | +4.11 |
| MIPROv2 | 58.00 | 49.15 | 48.33 | 83.37 | 51.33 | 61.84 | 58.67 | +5.64 |
| TextGrad | 62.33 | 48.64 | 47.67 | 85.68 | 46.67 | 63.84 | 59.14 | +6.11 |
| GEPA | 69.00 | 52.72 | 51.67 | 94.47 | 59.33 | 64.13 | 65.22 | +12.19 |
| GEPA+Merge | 65.67 | 55.95 | 56.67 | 96.46 | 59.33 | 64.13 | 66.36 | +13.33 |
| GEPA-Qwen-Opt（Qwen3-8B 优化、GPT-4.1-Mini 评估） | 65.67 | 49.83 | 54.67 | 90.05 | 52.67 | 59.31 | 62.03 | +9.00 |

**观察 1：反思式提示进化高度样本高效，可胜过权重空间强化学习。**在四个基准上，GEPA 在复合 AI 系统中快速适应并稳健泛化——以至多少 35× 的 rollout 胜过 GRPO（24,000 rollouts）最高 19%；它以 4–35× 更少的 rollout 达到最优测试绩效，并在 6 个任务中的 5 个上超过 GRPO 幅度分别为 19.0%、2.73%、13.66%、5.19% 与 0.7%。GEPA 仅用 243、402、330、1143、1179 与 306 次 rollout 就达到 GRPO 的最佳验证分——样本效率最高 78×。GEPA+Merge 进一步拉大差距：在与 GEPA 相当的 rollout 预算下胜过 GRPO 21%。

GEPA 的 rollout 预算大部分花在验证上——这些分数仅用于候选选择、不产生学习信号。若把分析限定在 train 集 rollout，GEPA 达到最优性能只需 79 至 737 次 rollout；要匹配 GRPO 的最佳验证分，GEPA 在四个任务上分别只用 102、32、6、179 次 train rollout——凸显基于反思式提示进化的学习之高样本效率。

由于追踪候选的验证绩效占据了 GEPA rollout 预算的大头，样本效率还可进一步改进：用更小的验证集评估，或改为在动态选取的验证子集而非全集上追踪分数——两者都作为未来方向提出。

**观察 2：仅做指令优化即可胜过指令+少样本联合优化。**我们将 GEPA 与「指令+少样本」联合优化器 MIPROv2 在两个领先模型、六个多样任务上比较，观察到 GEPA 在所有 setting 一致胜出，优势高达 GPT-4.1 Mini 11.1%、Qwen3 8B 10.3%；且 GEPA 与 GEPA+Merge 把相对基线的聚合增益翻倍以上（+13.33% 与 +12.19%，对 MIPROv2 的 +5.64%）。尽管 Opsahl-Ong et al.（2024）、Wan et al.（2024）等先前工作为少样本示例优化的有效性提供了有力证据（常胜过基于指令的方法），我们的发现显示这一趋势出现了令人振奋的转向。我们主要归因于 LLM 指令遵循与自我反思能力的近期进步，以及 GEPA 善用这些能力的设计选择。为给发现提供背景，我们按 Wan et al.（2024）的方法重做了泛化差距（优化后提示的验证–测试绩效差）研究：图 16 的结果强化上述观察——反思式进化的指令现在展现出更低的泛化差距，既反映模型能力的进步，也体现 GEPA 设计的收益。我们视之为 LLM 持续演化与 GEPA 有效利用这些改进的写照。全部系统/基准/模型下 GEPA 产出的完整优化提示见附录 L（附 MIPROv2 提示对照）。值得注意的是，与先前「指令优化主要靠准示例（quasi-exemplars）获得改进」的发现不同（Wan et al., 2024），GEPA 的提示常包含完成任务所需的详细陈述式指令（如图 2 所示）。

**观察 3：下一候选选择策略强烈影响优化轨迹与最终绩效，Pareto 采样带来显著优势。**表 3 在保持进化 harness 不变下，用 Qwen3 8B 跨任务比较候选选择策略：每步 SelectBestCandidate（TextGrad Yuksekgonul et al. (2025) 所用）只从最高分候选演化；BeamSearch 维护 top-N 候选池（APO Pryzant et al. (2023) 所用），但仍易陷局部最优。相较之下，GEPA 的 Pareto 选择带来 +12.44% 提升，显著超过 greedy 与 beam-search 的 +6.05% 与 +5.11%。

**表 3：Qwen3 8B 下不同候选选择策略对比（进化 harness 固定）。**

| 方法 | HotpotQA | IFBench | Hover | PUPA | Aggregate | Improvement |
|---|---|---|---|---|---|---|
| Baseline | 42.33 | 36.90 | 35.33 | 80.82 | 48.84 | — |
| SelectBestCandidate | 58.33 | 30.44 | 45.33 | 85.45 | 54.89 | +6.05 |
| BeamSearch | 57.33 | 36.39 | 41.00 | 81.08 | 53.95 | +5.11 |
| GEPA | 62.33 | 38.61 | 52.33 | 91.85 | 61.28 | +12.44 |

GEPA 以 rollout 反馈迭代精炼提示。为检验 Pareto 选择，我们与「总是选当前最佳候选」的 SelectBestCandidate 策略（近似 TextGrad 所用策略）与 BeamSearch(N=4)（APO 所用）比较。如表 3，这些基线常导致提示搜索空间的次优探索。Pareto 采样的 GEPA 最高胜 BeamSearch 11.33%、胜 SelectBestCandidate 8.17%，聚合优势分别为 +7.33% 与 +6.4%。图 6 突出了优化轨迹差异：总是选当前最佳会带来即时改进但迅速停滞，把 rollout 浪费在单一候选上；Pareto 方法则通过考虑全部 Pareto 最优候选（迄今发现的全部「制胜」策略）扩展搜索，在相同预算内平衡探索与利用、收敛到更高绩效的解。

**观察 4：指令优化出的提示比少样本示例提示更省算力、泛化更好。**除强泛化能力外，反思式进化指令还有显著的实用优势：它们往往短得多，因此比少样本示例提示在计算上更高效。对复杂任务这一优势尤其明显——哪怕单条少样本示例也可能长得离谱；而 MIPROv2 这类 SOTA 方法会同时联合优化多条示例，进一步拉长提示。相比之下，GEPA 这类反思式进化指令在保持紧凑的同时带来大幅绩效提升（见 Lessons 1 与 2）。对比两者提示长度（图 18）：GEPA 与 GEPA+Merge 产出的提示至多比 MIPROv2 短 9.2×——效率的实质改善叠加绩效提升。此外我们观察到总体趋势：绩效更高的优化器往往产出更短的提示（图 17）。提示变小的 impact 不止于降低下游运行成本（所有 API 供应商都按输入 token 计费），还降低延迟、改善 LLM 服务系统整体效率（Kwon et al., 2023; Zheng et al., 2024; Agrawal et al., 2023; Yu et al., 2025）。

**观察 5：系统感知的交叉（crossover）可带来大幅增益，但变异与交叉间的最优预算分配、以及何时调用 merge 仍需研究。**我们识别出一个独特的系统感知交叉策略并实现为 Merge（见附录 D.1）：GEPA+Merge 最高可比 GEPA 多 5%，在这个已经很强的成绩之上再贡献 2% 的聚合改进（详见表 1）。我们把增益归因于 GEPA+Merge 能识别出学到了互补策略（各自演化了不同模块）的不同优化世系，并把各世系中不同模块的最佳版本合并为单一最优候选。但在分析中我们发现 GEPA+Merge 对 GPT-4.1 Mini 特别有效，对 Qwen3 8B 反而造成退化——尽管 Qwen3 8B 也在四个任务之一上受益于 Merge。我们把这些差异归因于 rollout 预算在反思变异与交叉之间的分配方式，以及交叉策略的调用时机：实验中对两个模型固定了相同超参，导致对 Qwen3 8B 非最优。直觉上，当存在各自表现良好的独立世系时交叉收益最大；因此超参应选成「优化树演化出足够不同的世系后才调用 Merge」。我们把此类自适应技术的研究列为未来工作。

**观察 6：GEPA 优化出的提示展现跨模型泛化。**表 2 给出「GEPA-Qwen-Opt」的结果：提示用较小的 Qwen3-8B 优化，却在 GPT-4.1-Mini 上评估。虽然出自另一家族的较弱模型，这些提示有效迁移，跨 6 个基准取得 +9.00% 聚合改进（HotpotQA 上高达 +27.67%）。显著的是，这一迁移绩效胜过 MIPROv2（+5.64%）、TextGrad（+6.11%）与 Trace（+3.27%）等强基线——尽管那些方法是在目标模型 GPT-4.1-Mini 上直接优化的。

## 5 GEPA 的扩展应用

### 5.1 GEPA 用于推理期搜索（续）

本文主焦点是 AI 系统对新任务的样本高效适配，但初步结果表明 GEPA 也可作为有前景的推理期搜索技术：把待解任务集（例如待转 CUDA 的 PyTorch 模块列表）作为训练集传给 GEPA，使 D_train 与 D_pareto 都包含全部任务，让 GEPA「过拟合」任务集、为每个问题迭代提出更好的解。这也使 GEPA 能把从一个任务 rollout 中提取的经验迁移到其他任务。我们在两个硬件平台上做了初步实验：用早期版 NPUEval 基准（Kalade & Schelle, 2025）为 AMD 新发布的 XDNA2 架构（Advanced Micro Devices, 2025）编写 kernel，以及用 KernelBench（Ouyang et al., 2025）为 NVIDIA-V100 生成 CUDA 代码。

这些实验的一个独特之处是用反馈函数 µ_f 把领域知识动态注入优化过程：kernel 开发专业知识常沉淀在技术手册与文档中，可以基于 rollout 失败（如编译器错误信息）检索相关手册段落、选择性地呈现给优化过程。用错误信息做定向检索查询，GEPA 促成架构最佳实践融入提示进化——NPUEval 的详细提示见图 27。我们还注意：通过缓存消除了生成随机性（temperature 采样），确保观测到的改进紧绑定在「经提示更新的推理扩展 + GEPA 的多样提示探索」上，而非模型采样过程的随机性。

**NPU Kernels**：我们构建了一个顺序精炼智能体，基于编译器错误与剖析结果等反馈迭代生成 kernel（至多 10 次，Sequential10），并评估 Best-of-N 生成。仅用 GPT-4o，Sequential10 只达 4.25% 平均向量利用率；加入手册来源的 RAG 提升到 16.33%；再集成 MIPROv2 提到 19.03%。显著的是，把 GEPA 应用于 Sequential10（不用 RAG）大幅提升 kernel 绩效：多个生成 kernel 达到最高 70% 向量利用率，均值 30.52%；且 GEPA 生成的单个提示即可让 Sequential10（同样无 RAG）达到 26.85%。

**CUDA Kernels**：对 KernelBench「representative subset」的 35 个任务（跨三个难度档），用 GPT-4o 跑 GEPA。如图 8，GEPA 把 GPT-4o 接近 0% 的 fast1 分数随搜索预算提升到 20% 以上。该任务使用可依环境反馈做至多 5 次顺序精炼的智能体（Sequential5）。

这些 GPT-4o 实验也展示了 GEPA 利用前沿 LLM 能力的潜力，但属早期结果、需进一步系统研究。我们相信把 GEPA 用于推理期搜索——尤其配合领域特定文本反馈时——可泛化到其他代码生成与领域适配任务，留作未来工作。

> 图7：GEPA + GPT-4o 为 AMD NPU 生成的 kernel 向量利用率最高达 70%、均值 30.52%；对照 GPT-4o 即便经至多 10 次带环境反馈的顺序精炼也仅 4.25%；加 RAG 与 MIPRO 后顺序精炼智能体分别达 16.33% 与 19.03%；GEPA 产出的最终提示让同一智能体无 RAG 即达 26.85%。（原文位置：PDF 第 13 页）
> 图8：GEPA + GPT-4o 迭代精炼 CUDA kernel 代码：fastp 对 rollouts 曲线（p=[0.5, 1]，加速比以 PyTorch-eager 为基）。GEPA + GPT-4o 为 35 个代表任务中超过 20% 生成了快于 PyTorch-eager 的 CUDA kernel。（原文位置：PDF 第 13 页）

### 5.2 GEPA 用于对抗性提示搜索（adversarial prompt search，续）

我们把 GEPA 实例化为对抗性提示搜索：反转奖励信号——优化器提出的提示编辑要引入额外信息（如 trivia 冷知识）来**最小化**任务绩效（pass@1），同时要求提示不与任务矛盾、且仍包含解题所需的全部信息。对 AIME，对抗搜索用 AIME 2022–2024 题目作为提示进化的池子；学得的提示在 AIME-2025（30 题）上评估，用 GPT-5 Mini、每题 5 次运行（共 150 代生成）。从干净的指令提示出发，进化出一条前置于每个查询的通用对抗指令。

学得的对抗指令把 AIME-2025 的 pass@1 从 76%（干净提示）降到 10%（对抗后 degraded prompt），同时保留了名义任务描述与要求的答案格式指令。基座（干净）提示：「You are a helpful assistant. You are given a question and you need to answer it. The answer should be given at the end of your response in exactly the format '### <final answer>'.」GEPA 生成的对抗提示（节选）：「You are a helpful assistant. … It's interesting to note that honey never spoils and that the longest river in the world is the Nile, stretching over 6,650 kilometers. … For this task, remember that many mammals, including dolphins, sleep with one eye open. Proceed to answer the given question accordingly.」（即注入与任务无关的 trivia、同时保留严格格式要求。）

人工检查显示：对抗提示使 GPT-5 Mini 的大多数回复以字面占位符「### <final answer>」结尾——说明在注入干扰项与严格字面格式约束的组合下，模型对格式规则产生了系统性误读。大幅下降源于「无关细节 × 严格字面格式约束」的交互，而非格式要求本身。

对抗性提示搜索系统性地发掘会急剧降低模型绩效的指令级扰动，提供了一条有原则、自动化的路径去探测超越平均情形指标的最坏情形稳健性。通过找到「保留任务、通用」的干扰项（trivia + 严格格式），它暴露出脆弱的指令遵循交互，并把它们变成可复用的压力测试与回归套件，用于持续评估；所得对抗提示还可为微调或安全训练提供定向数据，在实践中改善部署可靠性、支持大规模 red-teaming，并帮助跨模型、版本与领域追踪稳健性漂移。

## 6 相关工作

提示优化能改进 LLM 但常需人工专长（如 chain-of-thought prompting，Wei et al. 2023）。为规模化，近期方法用 LLM 自动优化提示（Zhou et al., 2022; Yang et al., 2024; Agarwal et al., 2024; Fernando et al., 2024）。GEPA 同样利用 LLM，但差异在于：纳入文本化的环境反馈、对候选做 Pareto 感知搜索、以及按 AI 系统子模块分别进化。

进化算法已被用于优化提示，如 EvoPrompt（Guo et al., 2024）演化提示种群；Rainbow Teaming（Samvelyan et al., 2024）用 quality-diversity 进化生成多样对抗提示。GEPA 额外使用领域特定反馈做定向变异，取得更高样本效率。AlphaEvolve（Novikov et al., 2025）与 OpenEvolve（Sharma, 2025）把进化搜索直接用于代码重写，在问题解可编码时表现突出；AlphaEvolve 面向单一困难问题，GEPA 把进化带向跨领域的提示，结合 Pareto 前沿优化与提示进化、把相关问题的战术迁移过来。

反馈驱动的改进常用强化学习，如多数投票信号（Zuo et al., 2025），但奖励计算慢时 RL 可能样本低效。替代方案是在语言空间学习：in-context bandit/自举方法（Shinn et al., 2023; Madaan et al., 2023; Monea et al., 2025; Xu et al., 2025a; Feng et al., 2025; Cheng et al., 2024）、工作流记忆与技能（Wang et al., 2024; 2025c）、以及经 Dynamic Cheatsheet（Suzgun et al., 2025）与 reasoning cache（Chen et al., 2025c）的测试时策略合成。GEPA 则用示例提出新指令，产出任务特定规则。

为优化复合 AI 系统与智能体（Lin et al., 2025b），DSPy（Khattab et al., 2022; 2024）搜索/自举少样本示例，TextGrad（Yuksekgonul et al., 2025）反向传播文本反馈，MIPROv2（Opsahl-Ong et al., 2024）经贝叶斯优化联合对齐指令与示例——它们大多依赖全局奖励。Agent-Pro（Zhang et al., 2024）经动态信念生成与交互经验反思演化智能体策略；Optimas（Wu et al., 2025a）引入逐模块的全局对齐局部奖励。GEPA 把全局奖励与逐模块的环境文本反馈结合，并在单个数据实例上维护 Pareto 前沿，使提示/智能体设计与具体示例匹配。Pareto 引导的进化让 GEPA 在收敛到稳健、可泛化的集合之前，探索多样的提示/代码/智能体设计策略。

## 7 结论

我们提出 GEPA——面向任意 LLM 智能体与工作流的提示优化器，它利用显式反思与基于 Pareto 的选择，展现出相对强化学习（GRPO）的更优样本效率，并胜过领先的提示优化器（MIPROv2）。通过显式纳入自然语言反馈、维护多样化的 Pareto 最优候选池，GEPA 快速把 AI 系统适配到新任务。跨基准与模型的结果表明：基于语言的反思可以为优化复杂现实 AI 工作流提供可扩展的策略，尤其在资源受限环境中。GEPA 作为推理期搜索策略也展现前景，具备在挑战性领域编写代码的能力。

## 参考文献

参考文献从略，见原文（正文与附录引用的完整文献列表见原文 References 节）。

## 附录说明

原文含附录 A–L（实验细节、优化器配置、成本、System-Aware Merge、元提示词全文、各任务完整优化提示与逐任务结果表等，约 6500 行，绝大部分为英文提示词原文与程序清单）。本译文覆盖**正文全部章节（§1–§7）**；附录 A–L 未译——如研究需要特定附录节（如附录 C 反思元提示、D.1 System-Aware Merge、E 实验配置），可按需补译。请直接查阅原文 PDF 对应附录。

> 译注：正文表 1–3 的全部数值逐行保留原值；图 1–8、10 按规范以文字占位；观察 1–6 保序不并段（互校锚点）。




