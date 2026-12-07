# 验证–回溯循环：面向长时程语言智能体的结构化前置条件恢复（Verify–Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents）

> 来源：https://arxiv.org/abs/2610.41564
> 原文：docs/papers/arXiv-2610.41564.pdf
> 翻译日期：2026-11-30 ｜ 范围：全文 ｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/three-angle-new-papers-2026-11.md、docs/literature/deepread-long-horizon-2026-11.md

作者：Mingyang Liu¹·*、Qingcan Kang²·*、Shixiong Kai²、Tao Zhong²、Mingxuan Yuan²、Xin Li²、Linqi Song¹·†（¹香港城市大学计算机科学系；²华为诺亚方舟实验室（Huawei Noah's Ark Lab），香港；*同等贡献；†通讯作者）
arXiv:2610.41564v1 [cs.AI] 30 Oct 2026

> 译注：文本提取时公式定界符与个别数学符号出现乱码（如配对大括号、指示函数符号），译文已按上下文复原为常规数学记号；若有出入以原文 PDF 为准。

## 目录

- 摘要
- 1 引言
- 2 相关工作
- 3 方法（3.1 问题形式化 / 3.2 双视野控制状态 / 3.3 验证与结构化恢复 / 3.4 有界执行）
- 4 实验（4.1 实验设置 / 4.2 基线 / 4.3 主要结果 / 4.4 效率与开销 / 4.5 消融研究 / 4.6 恢复操作分析 / 4.7 案例研究）
- 5 结论
- 图 1 与图 2（原文第 10–11 页）
- 参考文献（从略）
- 附录（A 基准详情 / B VBL 完整流程 / C 实现细节 / D 控制模块输出模式 / E 回合缓冲与 Retrieve / F 提示词与 ICL 示例 / G 模型与推理设置 / H 附加案例研究：诊断式回溯 / I 分任务类型增益分析）

## 摘要

语言智能体越来越多地在交互环境中承担长时程任务，其中的动作往往依赖于潜在的前置条件。核心难点不在轨迹长度，而在恢复（recovery）：当前置条件缺失、或早先的分解已经失效时，换一个看似合理的动作通常无济于事。ReAct 及其后的反思（reflection）与自适应规划方法支持局部纠错，但恢复以自由文本表达，没有一个显式的控制状态把终极目标、活动目标与失败来源联系起来。

我们提出 Verify–Backtrack Loop（VBL），一个免训练的 ReAct 扩展，它把前置条件发现与失败诊断转化为对规划状态的结构化更新。VBL 把不断演化的任务分解维护为一个有界目标栈（goal stack）；每当就绪性检查到期时——在目标激活时、执行失败后、以及实质性状态变化后——它联合验证两个视野：活动目标是否仍服务于终极目标（terminal-goal alignment，终极目标对齐），以及它在当前状态下是否可行（active-goal readiness，活动目标就绪性）。这些双视野判断结合类型化的失败归因（typed failure attribution），触发显式的控制操作——PUSH、POP、retry（重试）或 BACKTRACKTO 父节点。

我们在三个公开基准 AppWorld、ALFWorld、ScienceWorld 上，用 Qwen3.5-9B、GPT-4o 与 DeepSeek-V3.2 评估 VBL。VBL 在每一对骨干模型–基准组合上都优于 ReAct 与基于反思的控制。在最具挑战性的 AppWorld 设定下，它相对 ReAct 把任务成功率最多提升 22.07 个百分点，且增益延伸到 ALFWorld 与 ScienceWorld。消融实验显示，去掉验证或诊断中的任何一个都会降低性能——在若干设定下甚至低于 ReAct 基线——因此两个机制互补而非冗余。这些结果表明，可靠的长时程交互受益于修订规划状态，而不仅仅是修订下一个动作。

关键词：语言智能体 · 长时程交互 · 前置条件恢复 · ReAct · goal stack（目标栈）

## 1 引言

语言模型越来越多地通过工具、网页界面、软件环境和具身系统执行动作 [1, 2]。其中许多交互是长时程的：动作会改变外部状态，其效果不断累积，后续决策依赖于先前的结果。因此，可靠执行要求智能体在调整其中间计划的同时保住终极目标。困难不单是轨迹长度：中间目标之间的依赖关系可能没有写进指令，只有在执行过程中才会显现。一旦这样的前置条件被遗漏，后续多个动作都可能失败。换一个看似合理的动作往往不够：智能体必须找出失败的来源，并修订任务分解中相应的那一层。

ReAct [1] 通过交错推理、动作与观察，为交互式智能体提供了一个通用基础。它让下一个决策适应新证据，但没有在目标之上强加显式的层次结构。它的交互历史只记录了发生过什么，并不指明当前活跃的是哪个短视野目标、该目标如何服务于终极目标、或者在反复失败之后应当从哪里恢复规划。自适应与基于搜索的规划器修订计划或探索替代路径 [3–5]；反思方法通过批评与目标条件反馈修订输出或动作 [6–8]。这些方法提升了适应性，但恢复仍然以文本为主：通常没有一个紧凑的规划状态，能同时表示终极目标、活动目标与失败的因果来源。

因此，核心挑战不只是修订下一个动作，而是在恰当的层次上修订规划状态。这种修订需要两个目标视野。终极目标（terminal goal）定义任务完成；活动目标（active goal）定义当前分解下的即时目标。执行之前，活动目标应当既服务于终极目标，又在当前状态下可行。失败之后，智能体必须判断：是补上一个缺失的前置条件、在本地重试，还是回到更早的分解。

基于这一表述，我们提出 Verify–Backtrack Loop（VBL）——一个免训练的 ReAct 扩展，它把前置条件发现与失败诊断转化为对规划状态的结构化更新。VBL 把不断演化的分解表示为一个有界目标栈（goal stack）：栈根是终极任务，栈顶是活动目标。双视野验证器在活动目标被安装时、执行失败后、以及实质性状态变化后，评估终极目标对齐与活动目标就绪性。类型化失败归因随后把重复失败映射为显式的栈操作——用 PUSH 插入缺失的前置条件，或 BACKTRACKTO 回溯到父节点；而验证为已完成的目标用 POP 移除。由于每次栈更新都会重新触发验证，一个恢复后仍不对齐的祖先会触发继续向上回溯。执行器以根任务文本与所选活动目标为条件，因此插入前置条件或回到父节点会直接改变后续的动作选择。回溯改变的是规划状态而非环境状态：已执行的动作不会被撤销，而是移除无效的子目标，并在当前观察下从恢复的祖先重新开始规划。这一区分使 VBL 适用于动作可能不可逆的有状态环境。图 1 将这一控制结构与 ReAct 和 ReflAct 的线性循环进行了对比。

我们在三个公开基准 AppWorld、ALFWorld、ScienceWorld 上，用 Qwen3.5-9B、GPT-4o 与 DeepSeek-V3.2 评估 VBL。在每个设定内保持骨干模型、交互预算与环境接口不变，VBL 在每一对骨干–基准组合上都优于基线。相对 ReAct，它在 AppWorld 上最多把任务成功率提升 22.07 个百分点，在 ScienceWorld 上提升 14.21 个百分点，在 ALFWorld 上提升 10.45 个百分点。组件消融进一步显示，去掉验证或诊断中的任何一个都会降低性能，在若干设定下甚至低于 ReAct 基线，因此两个机制互补而非冗余：只由其中一个驱动的目标栈，可能比完全没有栈更糟。我们的贡献如下：

- 我们把长时程智能体控制表述为一个双视野（dual-horizon）问题，区分终极目标对齐与活动目标就绪性，使不对齐的目标与被阻塞的目标能触发不同的规划决策。
- 我们提出 VBL，一个免训练的 ReAct 扩展，把验证与类型化失败归因映射为对有界目标栈的显式转移。
- 我们在三个公开交互基准与三个骨干模型上评估 VBL。在骨干、预算与环境接口固定的情况下，VBL 在每一对评估组合上的任务成功率都高于基线；消融显示验证与诊断互补而非冗余。

## 2 相关工作

**推理、行动与反思。** 思维链提示（chain-of-thought prompting）为多步问题引出中间推理 [9]；ReAct 把这一原则扩展到交互场景，交错推理、动作与观察 [1]。基于反馈的变体通过批评与反思修订输出或动作：Self-Refine 对模型输出进行迭代 [6]，Reflexion 跨尝试存储言语化的经验教训 [7]，ReflAct 让下一个动作以当前状态与任务目标之间的关系为条件 [8]。这些方法表明反思能改善适应性，但恢复通常仍是自由文本，而不是对显式控制状态的更新。VBL 改造了这一接口：把终极目标对齐与活动目标就绪性分开，并把验证与类型化失败归因映射为目标栈上的规定转移。我们在共享执行器下与 ReAct 和 ReflAct 比较；多次尝试的记忆与多阶段元认知控制器超出了本文单回合协议的范围。

**规划、分解与搜索。** 提示式分解 [10, 11] 与自适应或基于搜索的规划器 [3–5, 12, 13] 修订显式计划，或探索替代的推理与动作路径。VBL 关注一个更窄的回合（episode）内问题：当唯一的活动路径被阻塞时，它的分解应当在哪一层改变？它保留单个有界目标栈而不是搜索树；当活动目标对齐但不可行时插入缺失的前置条件；当当前分解失效时向父节点回溯。重点在于显式的恢复点与针对性的规划状态修订，而不是宽泛的路径探索。

**分层控制与智能体记忆。** 分层智能体围绕子目标组织长轨迹；例如 HiAgent 把子目标当作工作记忆单元，并汇总与已完成子目标绑定的观察 [14]。VBL 的层次结构就是有界目标栈：它表示当前分解及其恢复点，执行器以根任务文本与活动目标为条件，而不是整个栈。完整 VBL 配置（3.4 节）使用的回合内局部摘要只是限制上下文的实现细节，而非独立的记忆贡献；任务结束时即被丢弃。因此，VBL 的独特贡献不是上面任何单个要素，而是它们通过一个共同控制表示形成的耦合：一个把终极对齐、局部可行性、失败归因与后续执行联系起来的目标栈转移。

## 3 方法

VBL 在 ReAct 执行器之上增加了一个显式规划状态。其核心原则是把通常在自由形式轨迹中混在一起的两个决策分开：活动目标是否既相关又可行；以及执行失败时任务分解应当如何改变。有界目标栈把这些判断转化为控制操作。图 1 将这一控制结构与 ReAct 和 ReflAct 的线性循环进行了对比。

### 3.1 问题形式化

我们考虑一个接收自然语言指令并在有状态环境中行动的智能体。任务表示为一个目标条件、部分可观测的序贯决策过程：

M = (S, A, O, T, Ω, I, g⋆, B)

其中 S、A、O 分别表示状态、动作与观察空间。转移函数 T 支配环境的变化，Ω 在每个动作之后产生观察。指令 I 诱导一个终极目标谓词 g⋆ : S → {0, 1}。交互预算为 B。

真实状态 s_t 不可直接观测。设 o_0 表示任何动作之前的初始观察，o_t（t ≥ 1）表示执行 a_t 之后返回的观察。在决策步 t ≥ 1，智能体以交互历史为条件：

h_t = (I, o_0, a_1, o_1, …, a_{t−1}, o_{t−1})

其中 h_1 = (I, o_0)。在选择 a_t 之前，控制器读取最新可用的观察 o_t^curr：当 t > 1 时 o_t^curr := o_{t−1}，且 o_1^curr := o_0。动作后观察可能携带前一动作的执行反馈——例如一条错误消息或一次失败的单元测试——这是智能体收到的唯一失败信号。若终极目标在预算内达成，则回合 τ 成功：

R(τ) = 𝟙[∃ t ≤ B : g⋆(s_t) = 1]

长时程任务包含中间目标，其依赖关系未被指令完全指明。设 Ψ = {ψ_1, …, ψ_m} 表示一个潜在的子目标谓词集合，g⋆ ≡ ψ_m，并设 ≺ 表示一个潜在的先后（precedence）关系。若 ψ_i ≺ ψ_j，则 ψ_i 必须先成立，动作才能完成 ψ_j：

Pr[ψ_j(s_{t+1}) = 1 | s_t, a_t] > 0 ⟹ ψ_i(s_t) = 1

Ψ 与 ≺ 都不会提供给智能体，二者必须从指令、交互历史与环境反馈中推断。谓词 g⋆ 同样对智能体不可用；它仅由环境评估以给回合打分。VBL 在内部做出的每个判断，都以指令文本 I——智能体对终极目标的唯一表示——连同 h_t 与 o_t^curr 为条件。

### 3.2 双视野控制状态

VBL 在两个时间尺度上表示任务。终极目标 g⋆ 定义成功完成；活动目标 g_t 定义当前分解下的即时目标。这两种目标角色不同：终极目标对齐防止局部进度偏离任务，活动目标就绪性防止智能体尝试一个前置条件尚未满足的步骤。

在每个决策点，VBL 估计两个属性：

Align(g_t, g⋆ | h_t)，　Ready(g_t | h_t, o_t^curr)

对齐（alignment）关注 g_t 对 g⋆ 的贡献；就绪性（readiness）关注 g_t 在当前环境中的可行性。二者都是底层任务的属性，VBL 只能估计它们；如上所述，估计来自指令文本而非 g⋆ 本身。把这两个判断分开，使一个目标可以被表示为「对齐但被阻塞」，或「可行但不对齐」：前者要求补一个前置条件，后者要求修订分解。

规划状态是一个有界目标栈 S_t。它的根 g_0 存储诱导终极谓词 g⋆ 的指令文本，栈顶元素是活动目标 g_t。每个节点存储一段描述 d(g)、一个父指针、连续失败计数 nerr(g)、重试计数 n(g)，以及先前已提议前置条件的集合 P(g)；当恢复放弃某条路径时，该路径还可被标记为失败。栈支持三种操作：

- PUSH(p) 把一个缺失的前置条件放到活动目标之上；
- POP() 把活动目标标记为完成，并恢复其父节点为活动目标；
- BACKTRACKTO(g′) 移除祖先 g′ 的全部后代，并从 g′ 恢复分解。在控制器中，每次调用都指向活动目标的父节点；由于每次栈更新都会重新触发验证，一个自身也不对齐的父节点会触发再向上一层，因此上溯持续进行，直到留下一个对齐的祖先或到达根 g_0。后文所有提到回溯之处均默认这一行为。

对齐在根节点处平凡成立，因为 d(g_0) = I 本身就是终极任务描述；根处的 VERIFY 只用于区分已完成与未完成的任务，因此上溯总会在根处终止。根处的回溯——诊断仍可能给出这一处方——会使当前分解失效但保留 g_0。该操作只改变规划状态：不撤销动作，也不恢复先前的环境状态。因此重新规划以当前观察为条件，包括先前动作的全部效果。

每个控制迭代可选地验证活动目标，然后用 ReAct 策略执行它。若目标完成，VBL 将其弹出；若执行反复失败，VBL 诊断原因并在恢复前应用一次栈转移。算法 1 给出这一控制骨架；可行性检查、重试/回溯预算、回合缓冲更新以及实验中使用的完整分支逻辑见附录 B。ReAct 执行器保留其原有的指令与动作格式。在第 t 步，VBL 提供决策上下文：

c_t = (d(g_0), d(g_t), Retrieve(E_t, g_t))，　a_t ∼ π_θ(· | h_t, c_t)

其中 d(g_0) = I 是诱导 g⋆ 的根指令，E_t 是一个轻量回合缓冲（3.4 节）。这样，执行器只看到终极任务文本、所选活动目标以及与该目标相关的记录；栈的其余部分留在控制器内部。

**算法 1 Verify–Backtrack Loop（简化版）**

```
输入: 环境 M、ReAct 策略 π_θ、预算 B、阈值 K
1: S ← [g_0]，d(g_0) ← I；t ← 0
2: while S ≠ ∅ 且 t < B do
3:     g ← top(S)
4:     if g 需要验证 then          ▷ 激活时；失败后；实质性状态变化后
5:         (q, u, p, e) ← VERIFY(d(g_0), g, …)
6:         if q = complete then POP(); continue
7:         else if q = misaligned then BACKTRACKTO parent; continue
8:             ▷ 随后重新验证被恢复的祖先
9:         else if u = blocked 且 p 可采纳 then PUSH(p); continue
10:    end if
11:    end if
12:    a ∼ π_θ(· | h, c)；执行 a；观察 o′；t ← t + 1
13:    if 在 o′ 下 g 完成 then POP(); continue
14:    end if
15:    if o′ 是失败 then
16:        nerr(g) ← nerr(g) + 1
17:        if nerr(g) ≥ K then
18:            (z, p, e) ← DIAGNOSE(d(g_0), g, o′, …); nerr(g) ← 0
19:            按 z 应用 PUSH / retry / BACKTRACKTO(parent) 之一
20:        end if
21:    end if
22: end while
```

**表 1：DIAGNOSE 返回的失败归因及其各自规定的唯一目标栈转移**

| 归因 z_t | 含义 | 状态转移 |
|---|---|---|
| MISSING_PRECOND | 前置条件 p_t 缺失 | PUSH(p_t) |
| WRONG_DECOMP | 当前分解不适用 | BACKTRACKTO parent |
| TRANSIENT | 暂时性执行失败 | 在 N_max 内重试 |
| UNRECOVERABLE | 当前路径无法推进 | 标记失败；BACKTRACKTO parent |

### 3.3 验证与结构化恢复

验证由一个 due 标志（到期标志）门控：在目标激活时（包括 PUSH、POP 或 BACKTRACKTO 之后）、失败后以及实质性状态变化后置位，VERIFY 运行一次后清除。在就绪性未受影响的动作之间，控制器不重复验证。每次验证调用使用同一个底层模型并遵循固定输出模式（schema），其 token 与执行器调用一样计入成本。提示词用 d(g_0) = I 代替 g⋆。验证器返回：

VERIFY(d(g_0), g_t, o_t^curr, h_t, E_t) → (q_t, u_t, p_t, e_t)

其中对齐 q_t ∈ {aligned, misaligned, complete}，就绪性 u_t ∈ {ready, blocked, unknown}，可选的缺失前置条件 p_t，以及证据 e_t。

由此得到三条规则。已完成的目标被弹出。不对齐的目标触发 BACKTRACKTO 其父节点并重新置位 due，使被恢复的祖先在下一个动作之前重新接受验证。对齐但被阻塞的目标在 p_t 可采纳（admissible）时压入 p_t——可采纳指具体、可执行、不在 P(g_t) 与栈中，且未超出深度与压栈限制。如果就绪性不确定，或目标被阻塞但不存在可采纳的 p_t，控制器不会凭空发明子目标：它照常执行活动目标，把恢复推迟到失败后诊断。当提出可采纳的 p_t 时，验证会拦下被阻塞的动作，先插入前置条件（4.5 节消融该模块）。

单次失败可能是暂时的，因此 VBL 允许在同一目标上最多本地重试 K−1 次。同一目标连续失败 K 次后，一次受输出模式约束的诊断调用返回：

DIAGNOSE(d(g_0), g_t, o_t, h_t, E_t) → (z_t, p_t, e_t)

其中 o_t 是失败的动作后观察，z_t 是归因的原因，p_t 是可选前置条件，e_t 是证据。每次调用规定一次栈转移（表 1）。

如果提议的前置条件不可采纳，或暂时性错误超过 N_max，该路径被视为不正确或不可恢复，控制器回溯到父节点。因此，VERIFY 在证据已支持栈更新时，于下一个动作之前修订活动目标；而 DIAGNOSE 在本地重试仍然失败之后恢复规划。

### 3.4 有界执行

该流程使用最大栈深 D_max、每目标重试上限 N_max 与全局交互预算 B。每目标的压栈限制 L_push 与回溯限制 L_bt 防止不产生新状态的重复分解。这些界限也保证终止：动作消耗 B，重试消耗每目标配额，栈变化消耗有限的压栈与回溯配额。

在实验报告的完整 VBL 配置中，已完成与失败的轨迹片段被汇总进一个简短的回合内缓冲：

e_i = ⟨d(g_i), context, action, outcome, attribution, recovery⟩

每个字段都锚定于一个环境观察或一次记录的状态转移。执行之前，Retrieve(E_t, g_t) 在存在相关记录时，把与活动目标或其当前失败类型关联的记录附到 c_t。任务结束即清空缓冲；本文不考虑跨任务存储。缓冲是限制上下文的实现细节，而非独立的记忆贡献（第 2 节）。

**退化到 ReAct（Reduction to ReAct）。** 如果关闭验证与诊断，栈保持为 [g_0]，回合缓冲不被使用（Retrieve 返回空），c_t 退化为原始指令 d(g_0) = I。此时每个动作都由基础 ReAct 执行器从相同的交互历史与动作格式生成。在这一配置下，我们的 ReAct 基线等价于没有栈条件控制的执行器，使比较只变化 VBL 的附加控制机制。4.5 节的消融介于两个极端之间：每个消融恰好关闭验证与诊断之一，同时保留目标栈。算法 1 是控制骨架；完整流程见附录 B。
## 4 实验

我们评估结构化的前置条件处理，能否让长时程交互智能体相对线性行动与目标条件反思取得改进。除非另有说明，每个设定内所有方法共享相同的骨干模型、交互预算与环境接口；方法之间只在控制层不同——对 VBL 而言，控制层包括目标栈、验证与诊断模块以及回合内缓冲（3.4 节）。

### 4.1 实验设置

**基准。** 我们在三个互补的交互环境上评估，它们都在潜在前置条件下考验长时程规划：AppWorld [15]（交互式编码）、ALFWorld [16]（文本具身家务）与 ScienceWorld [17]（科学流程）。我们使用 AppWorld 的 Normal（168 任务）与 Challenge（417 任务）测试切分、ALFWorld 的 valid_unseen（134）以及 ScienceWorld 的 test（211 回合 / 24 类型）；环境的详细描述见附录 A。

**智能体模型。** 为了评估跨模型族的稳健性，每个方法都用三个覆盖不同规模与获取方式的骨干实例化：Qwen3.5-9B（开放权重、较小规模）、GPT-4o（闭源、前沿规模）与 DeepSeek-V3.2（开放权重、大规模）。固定智能体框架、只变骨干，可以把 VBL 控制层的贡献与原始模型能力隔离开。

**指标。** 主要指标是任务成功率（%），即在交互预算内终极目标谓词 g⋆ 得以满足的回合比例（对 AppWorld，只有全部单元测试通过才算成功）。为刻画成本，我们报告每回合平均 token 数（kTok）与每解出任务的 token 数（kTok/S）。token 计数统一包括每一个 LLM 调用——在完整 VBL 配置中包括执行器、VERIFY、DIAGNOSE 与 SUMMARIZE——因此成本比较从不遗漏控制器开销。

**实现细节。** 在每骨干之内，所有方法共享相同的环境适配器、ReAct 动作格式与解码配置。ScienceWorld 上执行上限为 50 个环境步，ALFWorld 为 50，AppWorld Normal/Challenge 为 40/60。每个基准上每回合的 LLM 调用预算为 2B。对 VBL，我们使用最大栈深 D_max、每目标重试上限 N_max、每目标限制 L_push 与 L_bt 以及诊断阈值 K。¹ 每当 due 置位即运行验证（3.3 节）。回合内缓冲在任务结束时清空。VBL 免训练；控制界限跨基准共享，而步数预算 B 随各环境的时程（horizon）而定。

> 脚注 1：它们的取值连同解码配置一并列于附录 C。

### 4.2 基线

我们在共享 ReAct 执行器与单回合协议下（第 2 节）将 VBL 与三个代表性策略比较：NoThinking 直接从观察与指令发出动作（行动下界）；ReAct [1] 在线性的「思考–行动–观察」循环中交错自由形式的思考与动作（VBL 包裹的模板——关闭验证与诊断后，执行器与该基线一致；第 3 节）；ReflAct [8] 用目标条件反思取代下一动作预测，通过自由文本修订而非结构化栈操作来恢复。没有任何基线维护可比的回合缓冲，因此 ReAct–VBL 比较隔离了 VBL 的控制层；我们不评估树搜索规划器或多次尝试的记忆智能体。

### 4.3 主要结果

表 2 报告各基准与骨干上的任务成功率（%）。VBL 在每一对骨干–基准组合上都是最好的方法。

**相对行动基线的增益。** 相对 ReAct，最大改进出现在潜在前置条件占主导的地方。在 AppWorld Challenge 上，VBL 最多提升 +22.07 个百分点（Qwen3.5-9B，8.63 → 30.70），Normal 切分增益为 +18.45 个百分点；这一效应对更强骨干依然存在（DeepSeek-V3.2 为 +3.83 与 +5.95）。该模式延伸到具身与科学设定：ALFWorld 上最多 +10.45（DeepSeek-V3.2），ScienceWorld 上 +14.21 / +13.74（Qwen3.5-9B / DeepSeek-V3.2）。显式的 PUSH/BACKTRACKTO 控制，比线性的「思考–行动–观察」循环更可靠地从未满足的前置条件中恢复。

**表 2：主要结果：AppWorld、ALFWorld 与 ScienceWorld 上的任务成功率（%）。Chall.：AppWorld Challenge 切分；ALFW.：ALFWorld；SciW.：ScienceWorld。VBL 在每一对骨干–基准组合上都是最好的方法。**

| 模型 | 方法 | Normal | Chall. | ALFW. | SciW. |
|---|---|---|---|---|---|
| Qwen3.5-9B | NoThinking | 14.29 | 7.43 | 69.40 | 21.80 |
| Qwen3.5-9B | ReAct | 17.26 | 8.63 | 81.34 | 33.18 |
| Qwen3.5-9B | ReflAct | 22.62 | 13.19 | 86.57 | 36.97 |
| Qwen3.5-9B | VBL | 35.71 | 30.70 | 87.31 | 47.39 |
| GPT-4o | NoThinking | 17.86 | 10.55 | 67.16 | 35.55 |
| GPT-4o | ReAct | 48.81 | 30.22 | 85.07 | 50.71 |
| GPT-4o | ReflAct | 47.62 | 28.54 | 93.28 | 51.66 |
| GPT-4o | VBL | 50.00 | 31.65 | 94.78 | 57.35 |
| DeepSeek-V3.2 | NoThinking | 47.02 | 32.13 | 71.64 | 55.92 |
| DeepSeek-V3.2 | ReAct | 60.12 | 56.12 | 84.33 | 57.82 |
| DeepSeek-V3.2 | ReflAct | 61.31 | 48.68 | 86.57 | 66.35 |
| DeepSeek-V3.2 | VBL | 66.07 | 59.95 | 94.78 | 71.56 |

**表 3：Qwen3.5-9B 上的 token 成本。AW-N/AW-C：AppWorld Normal/Challenge；ALFW.：ALFWorld；SciW.：ScienceWorld。SR：成功率（%）；kTok：每回合平均 token 千数（包括 VBL 的验证、诊断与汇总）；kTok/S：100× kTok/SR。原文粗体标注更高的 SR 或更低的 kTok/S（提取件未保留粗体）。**

| 基准 | 方法 | SR | kTok | kTok/S |
|---|---|---|---|---|
| AW-N | ReAct | 17.26 | 138.9 | 804.8 |
| AW-N | VBL | 35.71 | 221.5 | 620.2 |
| AW-C | ReAct | 8.63 | 223.3 | 2587.5 |
| AW-C | VBL | 30.70 | 448.5 | 1460.9 |
| ALFW. | ReAct | 81.34 | 63.1 | 77.6 |
| ALFW. | VBL | 87.31 | 67.1 | 76.9 |
| SciW. | ReAct | 33.18 | 66.6 | 200.7 |
| SciW. | VBL | 47.39 | 162.5 | 342.9 |

**相对反思与一致性的增益。** 相对 ReflAct，当失败根源位于数步之前时，结构化栈操作仍然更有效。ReflAct 并非处处优于 ReAct——在某些组合上它反而回退（例如 GPT-4o 的 AppWorld），这与「不受约束的反思会认可流畅但颠倒目标的动作」相一致。NoThinking 在每个骨干上都最弱，这证实 VBL 的优势不在于「有任何推理文本」，而在于验证–诊断耦合回路。token 成本在 4.4 节分析；分类型增益见附录 I。

### 4.4 效率与开销

VBL 增加了验证与诊断调用，自然的顾虑是开销。由于这些模块本身就是 LLM 调用，我们在统一计入所有调用的前提下比较 token 用量（4.1 节）。表 3 报告 Qwen3.5-9B 上每回合平均 token（kTok）与每解出任务 token（kTok/S = 100× kTok/SR）。按回合计，VBL 在每个基准上都消耗更多 token。按解出任务计，成本–收益情况依环境而异：在更难的 AppWorld 切分上，成功率提升使 kTok/S 相对 ReAct 下降；在较容易的 ALFWorld 上，两种方法基本打平；在 ScienceWorld 上，尽管 SR 提升很大，kTok/S 却上升，因为控制器开销超过了成功率的改善。

### 4.5 消融研究

为了评估每个控制模块，我们把完整 VBL 与两个「逐出一模块」的变体比较——它们在保留目标栈与另一模块的同时，恰好关闭一个模块：w/o VERIFY 移除激活与反馈触发的检查；w/o DIAGNOSE 移除失败后归因，连同它规定的栈转移与重试预算。² 表 4 汇总结果。

> 脚注 2：由于 N_max 只通过 DIAGNOSE 的 TRANSIENT 分支消耗，移除 DIAGNOSE 也一并移除了有界的重试–回滚纪律。这一下降应解读为失去「结构化失败后恢复」整体的代价，而不仅是归因标签；无类型的有界回退留作未来工作。

完整 VBL 在每一对骨干–基准组合上都优于两个变体。此外，某些单模块变体的性能甚至低于 ReAct 基线。因此，目标栈本身并不是一个安全的附加物；只有当两个模块共同治理它时才有收益。

两个变体以各自特征性的方式失败。没有验证时，缺失的前置条件或不对齐的目标，只能等 DIAGNOSE 在连续 K 次失败后触发才被处理。没有诊断时，验证器仍会插入前置条件并在检测到不对齐时回溯，但验证未能解决的失败永远不会被归因，于是一个被判为对齐且就绪的目标，会继续在错误的分解层次上消耗动作。

**表 4：VBL 两个控制模块在三个骨干模型（Qwen3.5-9B、GPT-4o、DeepSeek-V3.2）上的逐出一模块消融。成功率（%）。每个变体保留目标栈与另一模块。**

| 变体 | Normal | Chall. | ALFW. | SciW. |
|---|---|---|---|---|
| **Qwen3.5-9B** | | | | |
| VBL（完整） | 35.71 | 30.70 | 87.31 | 47.39 |
| w/o VERIFY | 35.12 | 28.06 | 76.12 | 40.28 |
| w/o DIAGNOSE | 34.52 | 28.54 | 79.85 | 41.23 |
| **GPT-4o** | | | | |
| VBL（完整） | 50.00 | 31.65 | 94.78 | 57.35 |
| w/o VERIFY | 44.05 | 29.50 | 93.28 | 53.08 |
| w/o DIAGNOSE | 39.29 | 26.62 | 82.84 | 48.34 |
| **DeepSeek-V3.2** | | | | |
| VBL（完整） | 66.07 | 59.95 | 94.78 | 71.56 |
| w/o VERIFY | 61.90 | 52.52 | 87.31 | 62.56 |
| w/o DIAGNOSE | 64.88 | 51.56 | 81.34 | 69.19 |

### 4.6 恢复操作分析

除了总体成功率，我们还问 VBL 在 AppWorld 上实际使用哪些栈操作——多应用控制流使潜在前置条件在那里最严重。表 5 报告 PUSH 与 BACKTRACKTO 频率。

PUSH 是主要补救手段，在 33.9–93.5% 的回合中触发：大多数未满足的前置条件通过插入一个使能子目标来解决，而不是丢弃计划。BACKTRACKTO 频率较低，但其比率追踪「错误子目标风险」——在每个骨干上，Challenge 回合都比 Normal 回合更常触发回溯（Qwen3.5-9B：13.7% → 27.3%；GPT-4o：4.8% → 8.2%；DeepSeek-V3.2：4.0% → 16.8%）。PUSH 不必同步上升：对 DeepSeek-V3.2，它在 Challenge 上反而略低（65.2% 对 69.0%），与此同时回溯翻了四倍，这与「更难的回合更多因错误的分解、而非可命名的前置条件缺失而失败」相一致。结合消融结果，这支持一种耦合设计：高频的前置条件插入器，配对一个对难度敏感的栈修复。

**表 5：VBL 在 AppWorld 上的控制操作使用情况。AW-N/AW-C：AppWorld Normal/Challenge。「mean」是每回合平均操作数；「%ep」是至少出现一次该操作的回合比例。PUSH 仍是主要补救；BACKTRACKTO 次之，但在更难的 Challenge 切分上一致更高。**

| 基准 | 模型 | Push mean | Push %ep | Backtrack mean | Backtrack %ep |
|---|---|---|---|---|---|
| AW-N | Qwen3.5-9B | 1.10 | 63.1 | 0.22 | 13.7 |
| AW-N | GPT-4o | 0.42 | 33.9 | 0.05 | 4.8 |
| AW-N | DeepSeek-V3.2 | 0.77 | 69.0 | 0.04 | 4.0 |
| AW-C | Qwen3.5-9B | 1.55 | 93.5 | 0.47 | 27.3 |
| AW-C | GPT-4o | 0.89 | 71.2 | 0.12 | 8.2 |
| AW-C | DeepSeek-V3.2 | 0.77 | 65.2 | 0.18 | 16.8 |

### 4.7 案例研究

为了说明 VBL 如何把未满足的前置条件转化为成功轨迹，我们考察一个使用 Qwen3.5-9B 的 AppWorld 回合。该回合中 ReAct 与 ReflAct 都失败，而 VBL 通过一次验证触发的 PUSH 成功。一个涉及诊断与回溯的互补示例见附录 H。任务要求通过 Venmo 结算共享晚餐费用：找出室友们、为打车费发送付款请求、并为食物付款给 Nancy。³

> 脚注 3：任务 2d9f728_1。VBL 用一次 PUSH 通过 10/10 项测试，ReAct 为 1/10，ReflAct 为 4/10。

受保护的手机与 Venmo 端点在没有访问令牌（access token）时返回 HTTP 401。ReAct 只在一次调用失败后才发现这一要求，随后在未授权请求、格式错误的登录尝试与无用的 API 文档查询之间来回震荡，直至达到步数上限。ReflAct 保住了总体目标，但仍反复发出未授权调用或格式错误的搜索请求，无法可靠建立身份验证。

相比之下，VBL 把身份验证当作目标栈上的一个显式前置条件。第一个 401 响应置位 due，使 VERIFY 在下一次受保护调用之前运行。VERIFY 判定当前目标仍与任务对齐，但被缺失的身份验证阻塞，并把该前置条件作为使能子目标交由 PUSH 插入。关键是，这一干预无需等待触发 DIAGNOSE 所需的连续 K 次失败。前置条件满足后，智能体在调用支付 API 之前就取得了所需令牌，其余调用顺利完成（图 2）。

底层 ReAct 循环保持不变；改进来自把缺失的使能目标插入栈中，从而把一连串 401 错误变成一条简短的已认证轨迹。该回合展示了第 3 节所述验证的反馈触发分支。

## 5 结论

我们提出了 Verify–Backtrack Loop（VBL），一个免训练的 ReAct 扩展：它把任务分解维护为有界目标栈，并把验证与类型化失败归因转化为结构化控制操作（PUSH、POP、BACKTRACKTO）。在三个交互基准与三个骨干上，VBL 的任务成功率高于线性行动与基于反思的控制，增益在潜在前置条件占主导之处最大；消融显示去掉验证或诊断中任何一个都会降低性能，在若干设定下甚至低于 ReAct 基线，因此两个模块互补而非冗余。

若干局限仍然存在。两个控制模块都依赖骨干自身的判断，错误的就绪性或归因决策可能污染栈。由于回溯只修订规划状态而不撤销已执行的动作，VBL 无法撤销不可逆的副作用。控制层还消耗额外 token。自然的下一步是：更强的验证与诊断、动作可逆时的真正回滚，以及以更低开销保持同等栈纪律的更精简控制。

> 图1：控制结构对比。(1) ReAct 在线性循环中交错思考、动作与观察。(2) ReflAct 把思考换成对当前状态相对任务目标的反思，但循环仍是线性的。(3) VBL 维护显式目标栈：当 due 置位（激活时、失败后或实质性状态变化后），VERIFY 检查对齐与就绪性；已完成的目标用 POP 移除；失败经 DIAGNOSE 路由到 PUSH（插入前置条件）、本地重试或 BACKTRACKTO（从父节点恢复）之一。执行器接收根任务文本与活动目标——此处为 g_2——而非整个栈。（原文位置：PDF 第 10 页）

> 图2：案例研究（任务 2d9f728_1）。基线在认证错误上反复震荡；VBL 经 PUSH 插入登录并完成结算。（原文位置：PDF 第 11 页）
>
> 图 2 框内文字（译文）：任务：在 Venmo 上结算共享晚餐（打车付款请求 + 付 Nancy）。ReAct / ReflAct（失败）：search_contacts/search_users → 401（无令牌）→ 重试未授权/格式错误的调用 → 达到步数上限或结算不完整，ReAct 1/10、ReflAct 4/10。VBL（成功）：1. phone.search_contacts(“Nancy”) → 401（缺令牌）；2. VERIFY→PUSH(login)：phone.login/venmo.login → 发放令牌；3. create_payment_request(“Taxi”)、create_transaction(“Food”) → 已发送，10/10。

## 参考文献

参考文献从略，见原文。
## 附录

### A 基准详情

本节扩展 4.1 节实验设置中介绍的三个环境。

**AppWorld。** AppWorld [15] 是一个高保真交互式编码基准：智能体通过针对一组模拟应用与 API 编写可执行代码，来完成日常数字任务。任务通常需要多应用控制流、身份验证、标识符解析与 API 故障恢复，使未满足的前置条件成为主导失败模式。我们在 Normal（168 任务）与 Challenge（417 任务）测试切分上评估。

**ALFWorld。** ALFWorld [16] 把文本形式的家务目标与具身的 ALFRED 风格任务对齐。智能体通过文本动作在房间中导航、操作物体并满足组合式指令，因此成功取决于在终末动作之前排好使能子目标（例如先找到、清洗或加热某物体）。我们在 valid_unseen 切分（134 回合）上评估。

**ScienceWorld。** ScienceWorld [17] 是一个面向初等科学实验的文本环境。智能体必须操作仪器、追踪不断变化的世界状态并完成多步流程，这同样暴露出「先建立实验前置条件，而不是直接跳到最终测量或结论」的需要。我们在 test 切分（211 回合，覆盖 24 个任务类型）上评估。

三个基准合计覆盖交互式编码、家务具身与科学流程推理，为结构化前置条件恢复提供了广泛的试验台。

### B VBL 完整流程

第 3 节给出了 VBL 的控制骨架。算法 B.1 展开所有实验使用的流程，包括 due 门、可采纳性约束、回合缓冲更新以及有界的压栈/回溯配额。该流程的超参数列于附录 C。前置条件 p 对 g 可采纳，当且仅当：p 具体且可执行；p ∉ P(g) 且 p ∉ S；结果深度不超过 D_max；且 g 的压栈次数少于 L_push。每次 BACKTRACKTO 消耗其目标的一次 L_bt 回溯配额，配额用尽后该操作被跳过。

**算法 B.1 Verify–Backtrack Loop（完整流程）**

```
输入: 环境 M、ReAct 策略 π_θ、界限 D_max、N_max、L_push、L_bt、B、阈值 K
1: S ← [g_0]，d(g_0) ← I；E ← ∅；t ← 0；due ← true
2: 从 (I, o_0) 初始化历史 h
3: while S ≠ ∅ 且 t < B do
4:     g ← top(S)；o ← 当前观察
5:     if due then
6:         due ← false
7:         (q, u, p, e) ← VERIFY(d(g_0), g, o, h, E)      ▷ 仅 d(g_0) = I
8:         if q = complete then
9:             E ← SUMMARIZE(E, g, h); POP(); due ← true; continue
10:        else if q = misaligned then
11:            E ← SUMMARIZE(E, g, h); BACKTRACKTO parent; due ← true; continue
12:        else if u = blocked 且 p 可采纳 then
13:            P(g) ← P(g) ∪ {p}; PUSH(p); due ← true; continue
14:        end if
15:    end if
16:    c ← (d(g_0), d(g), Retrieve(E, g))
17:    a ∼ π_θ(· | h, c)；执行 a；观察 o′；把 (a, o′) 追加到 h；t ← t + 1
18:    if 在 o′ 下 g 完成 then
19:        E ← SUMMARIZE(E, g, h); POP(); due ← true; continue
20:    end if
21:    if o′ 指示失败 then
22:        nerr(g) ← nerr(g) + 1; due ← true              ▷ 下一个动作之前重新验证
23:        if nerr(g) ≥ K then
24:            (z, p, e) ← DIAGNOSE(d(g_0), g, o′, h, E)
25:            E ← UPDATE(E, g, a, o′, z, p, e); nerr(g) ← 0
26:            if z = MISSING_PRECOND 且 p 可采纳 then
27:                P(g) ← P(g) ∪ {p}; PUSH(p); due ← true
28:            else if z = TRANSIENT 且 n(g) < N_max then
29:                n(g) ← n(g) + 1
30:            else
31:                标记路径失败; BACKTRACKTO parent; due ← true
32:            end if
33:        end if
34:    else if o′ 指示实质性状态变化 then
35:        due ← true
36:    end if
37: end while
38: return 成功与否与交互次数 t；丢弃 E
```

### C 实现细节

表 C.1 列出算法 B.1 中完整 VBL 使用的单一共享控制配置，连同 4.1 节给出的交互预算。控制界限（D_max、N_max、L_push、L_bt、K）跨基准保持不变；只有环境步预算 B 随各基准的时程而定。所有 LLM 调用——执行器、VERIFY、DIAGNOSE 与 SUMMARIZE——都使用贪心解码（温度 0，无核截断），因此在排除服务端非确定性的意义上，一次运行是确定的；且在同一骨干之内，所有方法共享这一解码配置。报告的 token 成本在所有基准上以同一方式统计每个此类调用；没有任何控制器调用被排除在 kTok 之外。

**表 C.1：完整 VBL 的超参数。控制界限跨基准共享；B 与 4.1 节的实验设定一致。a：Normal / Challenge。**

| 参数 | AppWorld | ALFWorld | ScienceWorld |
|---|---|---|---|
| 栈深 D_max | 6 | 6 | 6 |
| 重试上限 N_max | 8 | 8 | 8 |
| 压栈限制 L_push | 4 | 4 | 4 |
| 　——其中在根目标处 | 1 | 1 | 1 |
| 回溯限制 L_bt | 3 | 3 | 3 |
| 诊断阈值 K | 2 | 2 | 2 |
| 环境步预算 B | 40 / 60^a | 50 | 50 |
| LLM 调用预算 | 2B | 2B | 2B |
| 温度 | 0 | 0 | 0 |

### D 控制模块输出模式

VERIFY 与 DIAGNOSE 是受模式约束的旁路调用（side-channel calls）。它们从不作为自由形式的思考追加进执行器的「思考–动作」对话。下面给出算法 B.1 使用的论文级字段，以及实验中使用的具体 JSON 形状。JSON 字段名可能因环境措辞略有差异，但语义与 3.3 节一致。

**Verify。** 一次调用返回：

VERIFY(d(g_0), g_t, o_t^curr, h_t, E_t) → (q_t, u_t, p_t, e_t)

其中对齐 q_t ∈ {aligned, misaligned, complete}，就绪性 u_t ∈ {ready, blocked, unknown}，可选前置条件 p_t，以及简短证据 e_t。实验用 JSON 为：

```json
{"alignment":     "aligned" | "misaligned" | "complete",
 "readiness":     "ready" | "blocked" | "unknown",
 "prerequisite":  "<若 blocked 给出一个具体子目标，否则为空>",
 "evidence":      "<简短>"}
```

当就绪性为 blocked 且 p_t 可采纳时，控制器发出 PUSH(p_t)；当对齐为 misaligned 时，发出 BACKTRACKTO 父节点；当对齐为 complete 时，发出 POP。如果就绪性为 unknown，或目标被阻塞但不存在可采纳的 p_t，控制器照常执行活动目标，把恢复推迟到失败后诊断——与 3.3 节一致。

在已发布的控制器中，同一决策常以紧凑形式发出，由路由器展开为 (q_t, u_t, p_t, e_t)：

```json
{"ready":                 1 或 0,
 "missing_precondition":  "<若 ready=0 给出子目标，否则为空>",
 "reason":                "<简短>"}
```

这里 ready=1 映射到 u_t = ready；ready=0 且给出具体前置条件，映射到 u_t = blocked 与 p_t；完成与不对齐由控制器在观察或栈状态支持 POP / BACKTRACKTO 时路由。

**Diagnose。** 同一目标连续失败 K 次后，诊断返回：

DIAGNOSE(d(g_0), g_t, o_t, h_t, E_t) → (z_t, p_t, e_t)

其中 z_t 是表 1 四种归因之一（MISSING_PRECOND、WRONG_DECOMP、TRANSIENT、UNRECOVERABLE）。实验用 JSON 为：

```json
{"type":          "MISSING_PRECOND" | "WRONG_DECOMPOSITION"
                 | "TRANSIENT" | "UNRECOVERABLE",
 "precondition":  "<若 MISSING_PRECOND 给出子目标，否则为空>",
 "reason":        "<简短>"}
```

到栈转移的映射与归因表（表 1）完全一致：MISSING_PRECOND → PUSH；WRONG_DECOMP / UNRECOVERABLE → BACKTRACKTO 父节点；TRANSIENT → 在 N_max 内本地重试。含糊的提议（如「探索」「读文档」）会被拒绝；该调用按 TRANSIENT 处理，使执行器能在现有动作格式下重试。

### E 回合缓冲与 Retrieve

完整 VBL 维护一个回合内缓冲 E_t，存储已完成或失败轨迹片段的简短、有锚定的记录。如 3.4 节所述，每条记录形如：

e_i = ⟨d(g_i), context, action, outcome, attribution, recovery⟩

实现中使用的具体字段见表 E.1。每个字段都锚定于一个环境观察或一次记录的栈转移；缓冲不存储跨任务记忆。

**表 E.1：回合缓冲记录字段。记录由 SUMMARIZE/UPDATE 在目标被弹出、路径被标记失败或诊断指定恢复转移时写入。**

| 字段 | 内容 |
|---|---|
| d(g_i) | 片段发生时的活动目标描述 |
| context | 简短的局部上下文（最近的观察 / 栈焦点） |
| action | 结束该片段的动作（或代码块） |
| outcome | 动作后观察或成功/失败信号 |
| attribution | 片段以失败告终时的 Diagnose 标签 z；干净 POP 时为空 |
| recovery | 应用的栈操作（PUSH / POP / BACKTRACKTO / 重试） |

**写入规则。** 当一个目标完成并被弹出、或一条路径被放弃时，SUMMARIZE 追加一条记录。当 DIAGNOSE 触发时，UPDATE 追加或刷新一条记录，存储失败的动作、观察、归因 z_t、可选前置条件 p_t 与规定的恢复。回合结束时清空缓冲。

**读取规则（Retrieve）。** 在执行器采样 a_t 之前，控制器构造：

c_t = (d(g_0), d(g_t), Retrieve(E_t, g_t))

Retrieve(E_t, g_t) 至多返回少数匹配以下之一的记录：(i) 活动目标描述 d(g_t)（相同或密切相关的子目标文本）；(ii) 当 g_t 上最新片段带有归因时的当前失败类型。其他栈节点的记录被扣留。若不存在匹配记录，Retrieve 返回空字符串，c_t 退化为 (d(g_0), d(g_t))。关闭验证与诊断会使栈停在 [g_0]，Retrieve 变为空操作，恢复第 3 节所述的 ReAct 基线。

### F 提示词与 ICL 示例

在每个基准之内，所有方法共享相同的环境适配器与动作接口，差异只在展示给模型的控制文本：回合格式、可选的单示例 ICL（in-context learning，上下文学习），以及——对 VBL——附录 D 的旁路模式。VBL 的执行器使用 ReAct 格式；栈更新只改变 d(g_t)（与读取的缓冲记录），不改写 ReAct 指令。

#### F.1 共享回合格式

- NoThinking：只发出环境动作（无 Thought / Reflection）。
- ReAct / VBL 执行器：先 `Thought: …` 再一个动作。
- ReflAct：`Reflection:` 一句话描述当前状态相对任务目标的关系，然后一个动作。

#### F.2 AppWorld

智能体每回合编写一个围栏 Python 代码块，调用 apis.<app_name>.<api_name>(...)。共享协议提示涵盖 API 发现（show_app_descriptions / show_api_descriptions / show_api_doc）、监督者凭据（supervisor credentials）、通过 access_token 的身份验证，以及以 apis.supervisor.complete_task(...) 结束。各方法特有的回合格式与基线使用的紧凑单示例 ICL 如下。

**NoThinking 格式 + ICL（节选）。** NoThinking 输出格式：只写一个围栏 Python 代码块（无 Thought / Reflection）。示例任务：在 Venmo 上为上周的日用品付给室友 20 美元。

~~~text
passwords = apis.supervisor.show_account_passwords()
print(passwords)
print(apis.api_docs.show_api_descriptions(
    app_name='venmo'))
```
Observation: {...passwords...} {...venmo API list...}
```python
profile = apis.supervisor.show_profile()
result = apis.venmo.login(
    username=profile["email"],
    password=passwords["venmo"])
print(result)
~~~

**ReAct 格式 + ICL（节选）。** 格式：`Thought: <推理>` 加一个代码动作。示例（同一 Venmo 付款任务）：

~~~text
Thought: 我需要监督者凭据与 Venmo API 文档，然后才能登录。
```python
passwords = apis.supervisor.show_account_passwords()
print(passwords)
print(apis.api_docs.show_api_descriptions(
    app_name='venmo'))
```
Observation: {...}
Thought: 我有凭据了。接下来登录 Venmo 以获取 access_token。
```python
profile = apis.supervisor.show_profile()
result = apis.venmo.login(
    username=profile["email"],
    password=passwords["venmo"])
print(result)
~~~

**ReflAct 格式 + ICL（节选）。** 格式：`Reflection: <一句话，状态相对任务目标>` 加一个代码动作。示例（同一 Venmo 付款任务）：

~~~text
Reflection: 我尚未完成 Venmo 身份验证，也还没有确认室友是谁，所以仍在完成 20 美元付款的起点。
```python
passwords = apis.supervisor.show_account_passwords()
print(passwords)
print(apis.api_docs.show_api_descriptions(
    app_name='venmo'))
```
Observation: {...}
Reflection: 我现在有凭据，但还没有 Venmo 的 access_token，发送付款前需要它。
```python
profile = apis.supervisor.show_profile()
result = apis.venmo.login(...)
print(result)
~~~

**VBL 旁路提示（AppWorld）。** 执行器提示即上述 ReAct 协议。VERIFY / DIAGNOSE 接收根任务文本、目标栈视图（栈顶 = 当前焦点）、一段简短的近期执行窗口，以及附录 D 的模式指令。代表性指令文本：

~~~text
Verify（非根目标）：在执行 TOP 目标之前，判断它现在能否尝试。
ready=0 仅用于一个具体的缺失前置条件（例如必须登录、必须获取某个 id）。
绝不提出含糊的 explore / read-docs 步骤。
missing_precondition 必须具体，且不同于 TOP 目标。

Verify（根目标）：只检查缺失的登录/认证步骤；不要把根目标分解成其他子目标。

Diagnose：TOP 目标已连续失败两次。
归类为 MISSING_PRECOND / WRONG_DECOMPOSITION / TRANSIENT / UNRECOVERABLE。
precondition 必须是一个待达成的具体状态；含糊的 API 探索类提议按 TRANSIENT 处理。
~~~

#### F.3 ALFWorld

指令遵循 ReflAct 附录 K.1 的家务模板。智能体从可采纳命令集（go to、take、put、open/close、use、clean/heat/cool）中发出 `Thought:`/`Reflection:` 加 `Action:`。每个方法使用按任务类型（pick_and_place、pick_clean_then_place、pick_heat_then_place、pick_cool_then_place、pick_two_obj、look_at_obj）选取的单示例 ICL。NoThinking 复用去掉 Thought 行的 ReAct ICL；ReflAct 使用以 Reflection 改写的轨迹；VBL 的执行器共享 ReAct 指令与 ICL 库。

**ReAct 指令（节选）。** 与一个家庭环境交互以解决任务。……每一回合，思考当前状况并规划后续动作，然后输出「Thought: … / Action: …」（每回合一个动作）。可用动作：go to recep；take obj from recep；put obj in/on recep；open/close recep；use obj；clean/heat/cool obj with recep。

**单示例 ICL 节选（pick_and_place；ReAct）：**

~~~text
Task: put some spraybottle on toilet.
Thought: 要完成该任务，我需要找到并拿起一个喷壶，然后把它放到马桶上。……从 cabinet 1 开始。
Action: go to cabinet 1
Observation: On the cabinet 1, you see a cloth 1, a soapbar 1, ...
Action: go to cabinet 2
Observation: The cabinet 2 is closed.
Action: open cabinet 2
Observation: ... spraybottle 2.
Thought: 现在我找到了喷壶（2）。接下来需要拿起它。
Action: take spraybottle 2 from cabinet 2
...
Action: put spraybottle 2 in/on toilet 1
~~~

**ReflAct 回合格式。** 相同的可采纳动作；每回合为 `Reflection:`（相对目标的状态）然后 `Action:`（一个命令）。对应的 ICL 用锚定状态的反思改写上述轨迹（例如「当前我在 cabinet 2，并且已经找到了 spraybottle 2……」）。

**VBL 旁路。** VERIFY/DIAGNOSE 使用与附录 D 相同的 JSON 模式，附加家务特有规则：前置条件必须是具体可采纳的命令（如 go to desk 1、open fridge 1）；含糊的「到处搜索」提议被拒绝。当活动的是非根目标时，执行器观察会附加一行简短焦点提示，形如「Current subgoal focus: d(g_t)」。

#### F.4 ScienceWorld

指令遵循 ReflAct 附录 K.2 的实验室模板（房间、teleport、focus、mix 等）。单示例 ICL 采用该附录中的调绿漆轨迹；ReflAct 使用 Reflection 改写版；NoThinking 去掉 Thought/Reflection 行；VBL 共享 ReAct 指令与 ICL。

**ReAct 指令（节选）。** 你是一个帮忙做科学实验的助手。……输出格式：「Thought: … / Action: …」（每回合一个动作）。可用动作包括：open/close、activate/deactivate、connect、use、look around、examine、pour、mix、teleport to LOC、focus on OBJ、wait。

**单示例 ICL 节选（create green paint；ReAct）：**

~~~text
Task: use chemistry to create green paint. When done, focus on the green paint.
Thought: 材料大概率在美术室。
Action: look around
Observation: This room is called the bedroom. ...
Thought: 卧室里没有材料。去美术室。
Action: teleport to art studio
...
Action: pour cup containing blue paint ... in cup containing nothing
Action: pour cup containing yellow paint ... in cup containing blue paint
Action: mix cup containing blue paint and yellow paint
Observation: Blue and yellow paint mix to produce green paint.
Action: focus on green paint
~~~

**ReflAct / NoThinking。** ReflAct 把 Thought 换成相对状态的 Reflection（位置、物品栏、focus 的对象）。NoThinking 只发出 `Action: …`。VBL 旁路提示复用附录 D 的 JSON 模式，外加 ScienceWorld 特有的可采纳动作约束。

### G 模型与推理设置

**骨干模型。** 每个方法都在三个骨干下评估，比较内保持固定：

- Qwen3.5-9B——开放权重；经 OpenAI 兼容的 vLLM 端点本地服务（–served-model-name Qwen3.5-9B）。
- GPT-4o——闭源 Chat Completions API。
- DeepSeek-V3.2——开放权重大模型，经 API（或 served 名为 deepseek-v3.2 的 OpenAI 兼容端点）访问。

**解码与预算。** 所有调用使用温度 0（贪心）；核采样（nucleus/top-p）关闭。在同一骨干之内，NoThinking、ReAct、ReflAct 与 VBL 共享相同的客户端配置。每回合环境步使用表 C.1 的 B 值；LLM 调用预算为 2B，统一统计执行器与控制器调用。控制器使用的近似补全 token 上限：执行器 512–1536（依环境而定）、VERIFY 200、DIAGNOSE 300，以及简短的 SUMMARIZE/UPDATE 写入。当序列化历史超过固定字符预算（AppWorld 默认 20,000 字符）时截断轨迹，与共享的 ReAct harness 一致。

**token 计账。** 报告的 kTok 汇总回合内每次 LLM 调用的提示与补全 token，包括 VBL 的 VERIFY、DIAGNOSE 与 SUMMARIZE。表 3 的成本表不遗漏任何控制器调用。

### H 附加案例研究：诊断式回溯

4.7 节展示了验证时机的 PUSH。这里用另一个 AppWorld Normal 切分回合（Qwen3.5-9B）的诊断式恢复补充该示例：自由形式反思在这一回合中投向了一个颠倒目标的操作符，而 VBL 通过 BACKTRACKTO 修复了计划。

一个任务要求智能体在 Venmo 上以备注「For yesterday's meal」（为昨天的饭）公开向 Stacy 请求 13 美元。⁴ 关键区别在操作符选择：create_payment_request 与 create_transaction。ReflAct 在一些认证噪声之后正确找到了 Stacy，但随后把自己「反思」成了打钱（create_transaction）——一个连贯却颠倒目标的动作，它改动的是 venmo.Transaction 而不是创建付款请求，因此几乎所有单元测试都失败。ReAct 发出了正确的请求 API 但仍未通过答案检查，说明线性恢复可以在没有可靠的目标–操作符对齐的情况下接近成功。

> 脚注 4：任务 024c982_1。VBL 通过 7/7 项测试（1 次 push、1 次 backtrack）；ReAct 6/7；ReflAct 1/7。

VBL 把「向 Stacy 请求付款」保持为栈上的活动目标。验证供应该回合唯一的一次 PUSH——Venmo 登录前置条件；在由此产生的查找子目标上连续 K 次搜索参数错误之后，DIAGNOSE 把失败归因为错误的分解，并规定该归因所对应的唯一转移——BACKTRACKTO 父节点（在本回合中恢复了「请求付款」目标）——而不是只修订下一条自由形式思考（图 H.1）。回到该祖先之后，智能体读取付款请求的 schema，并以所需的金额、备注与隐私设置执行 create_payment_request。我们不主张 DIAGNOSE 本身检测到了 ReflAct 中出现的操作符颠倒；被归因的失败是查找参数错误。这一对比仍然有信息量：ReflAct 的自由形式反思可能认可一个流畅但错误的操作符，而 VBL 把中程失败路由到一个带类型的栈修复，然后从未完成的请求目标恢复执行。

> 图H.1：附加案例（任务 024c982_1）。ReflAct 用 create_transaction 颠倒了目标；VBL 在栈上修复失败的查找并保留请求操作符。（原文位置：PDF 第 19 页）
>
> 图 H.1 框内文字（译文）：任务：在 Venmo 上向 Stacy 请求 13 美元（备注「For yesterday's meal」，隐私：public）。ReflAct（失败）：login → 找到 Stacy；Action: create_transaction（打钱）；Obs: 「Sent money.」改动了 Transaction；结果：1/7 项测试。VBL（成功）：VERIFY→PUSH(login) → 令牌；search_friends → 参数错误；DIAGNOSE→BACKTRACKTO(parent)；Action: create_payment_request（13 美元，公开备注）；结果：7/7 项测试。

### I 分任务类型增益分析

除了总体成功率与控制操作使用情况，我们还考察 VBL 的增益在任务类型层面集中在哪里。

**增益集中在前置条件密集的任务类型上。** 表 I.1 按任务类型拆解 ALFWorld。AppWorld 没有可比的类型标签，而 ScienceWorld 的 24 个类型平均每个少于九个测试回合——太少，无法得到稳定的分类型估计——因此我们定量报告 ALFWorld，并定性总结 ScienceWorld 的趋势。VBL 的增益主要落在那些必须在终末放置之前建立使能状态的组合式类型上：pick_heat_then_place（Qwen3.5-9B +13.0 个百分点，DeepSeek-V3.2 +8.7）与 pick_clean_then_place（+6.5 / +12.9），其中 DeepSeek-V3.2 在 pick_two_obj_and_place 上的单点增益最大（+35.3）。本已容易的 pick_and_place_simple 类型对两种方法都已饱和。有两点限定值得明确指出。第一，该模式并非跨骨干一致：对 Qwen3.5-9B，pick_two_obj_and_place 回退了 5.8 个百分点，pick_cool_then_place 持平，尽管两者都需要一个使能步骤——较小的骨干未能把额外控制均匀转化为增益。第二，Qwen3.5-9B 最大的单点增益在 look_at_obj_in_light（77.8 → 100.0），该类型的难点在于找到光源而非组合式状态变化；这仍与 VBL 补上缺失前置条件相一致，只是该前置条件是「发现物体」。

在 ScienceWorld 上，最大增益同样落在流程密集的类型上，如 boil、melt、chemistry-mix 与 find-living-thing；而没有可靠流程的开放类型（如 grow-fruit）对所有方法仍然困难。总体上，增益是集中的而非均匀的，这与「VBL 靠补上缺失前置条件而起作用」相一致，尽管仅凭 ALFWorld 的类型标签并不能隔离该机制。

**表 I.1：ALFWorld 分任务类型成功率（%）。增益常落在需要在终末动作前建立使能状态（如清洗或加热）的组合式类型上，但该模式并非跨骨干一致。Qwen 列为 Qwen3.5-9B，DeepSeek 列为 DeepSeek-V3.2。**

| ALFWorld 任务类型 | Qwen ReAct | Qwen VBL | DeepSeek ReAct | DeepSeek VBL |
|---|---|---|---|---|
| look_at_obj_in_light | 77.8 | 100.0 | 100.0 | 100.0 |
| pick_and_place_simple | 100.0 | 100.0 | 95.8 | 100.0 |
| pick_clean_then_place | 77.4 | 83.9 | 87.1 | 100.0 |
| pick_cool_then_place | 95.2 | 95.2 | 90.5 | 95.2 |
| pick_heat_then_place | 52.2 | 65.2 | 69.6 | 78.3 |
| pick_two_obj_and_place | 88.2 | 82.4 | 58.8 | 94.1 |
