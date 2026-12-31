# HarnessWeaver：经任务条件化 Harness 组合与模型路由的持续自改进（HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing）

> 来源：https://arxiv.org/abs/2612.16328
> 原文：docs/papers/arXiv-2612.16328.pdf（v1，2026-12-10）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§5 + 式 (1)–(9) + 表 1–6 全值；附录 A 全录 + B–I 诚实声明；参考文献保留原文）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**上批 P1-⑤——轨 A**：execution-based validation 准入持续更新——与 Beneath/CoEvo-RSI 对照位）；docs/three-angle-research-report-2026-11.md（W6 RSI 线——**首次遭遇转移 vs 批内进化的二指标分离**）
> 发表信息：arXiv:2612.16328v1 [cs.AI]；作者 Xiaoqian Zhang、Jiacheng Yao、Pujun Zheng、Chenyang Gu、Yufeng Duan、Guoxiu He†（通讯）（华东师范大学经济与管理学院）

> 译注（互校锚点）：①**双时间尺度框架**：任务时 Weaver 从 typed Living Pool 选执行器+兼容组件（式 (1) hi=(mi,Compile(hbase,Ai),ρi,pi)）、轮间 Evolve(E_t^beh)→Validate→Gate 三候选面（式 (5) model-only/harness-only/**joint**）；②**式 (2) 初始合格资产 At(x)（ACTIVE/PROBATION+compat）与式 (3) 权重 ωt 全式**（生命周期因子×平滑可靠性×clip(1+vt,0.5,1.5)×(1+ht/4000)⁻¹）；③**式 (4) 证据三分（succ/beh/quar 含 y<θ∧valid∧repro）+ 式 (6) 源恢复 RS 与同族原生同伴 RP + 式 (7) 分层门（ACTIVE/PROBATION/SHADOW/REJECT、默认 nmin=1、δmin=0）+ 式 (8) 词典序 Ψ(c)**（**验证证据先于资源平分**；缺失同伴记零不作正证据）；④**持续评估协议式 (9)**（**∆FE 首次遭遇转移 ≠ ∆WB 批内恢复**；B1 折叠 frozen 轨迹成就 ∆FE=0 by design；D 固定开发集只诊断不入主指标）；⑤**表 1 协议**（ALFWorld 70=20/20/20/10×R5、Omni-MATH 100=5×20×R5；开发 20；同伴 44/458）；⑥**表 2 全值**（**Full 首遇 56.8（+25.3 vs 31.5）vs ACE 39.1 超 17.7 pp**；终轮 73.2（+16.4）；分基准 58.6→81.4、55.0→65.0）；⑦**图 5/表 3 单面控制**（ALFWorld Harness-only 54.3/62.9/36.2M vs Model-only 48.6/75.7/24.6M vs **Full 58.6/81.4/33.3M**；Omni Harness 11.0/9.0/45.6M vs Model 47.0/56.0/20.2M vs **Full 55.0/65.0/15.8M**——**token −65.5%/−21.9%**；**互补需求：具身交互靠 harness、数学推理靠 executor 选择**）；⑧**表 4 配置复用**（9B 光下检查 30 次 24 成 80.0%；Flash 组合 140 次 109 成 77.9%）+ **表 5 交叉重放**（27B 17/25→18/25 +4pts；Flash 13/25→15/25 +8pts）；⑨**表 6 头对头**（Round 20：Harness-only 1/4、Model-only 2/4、**Joint 3/4 0.59×/0.81× PROBATION**；Round 18 反例 harness-only 按词典序胜=0 API 费+0.82× tokens）；⑩缓解/成本：四变体减 token 14.4/10.5/34.0%、Source-Only 55→45、Unconditional 67.1——均在译文落位。

## 摘要

持续自改进要求智能体将累积经验用于后续任务，**但失败可能源于执行器能力不足、也可能源于 harness 中规划、工具使用与执行控制的不足**。我们提出 **HarnessWeaver**——经任务条件化模型路由与 harness 组合实现持续自改进的双时间尺度框架、**不训练模型参数**。任务时 Weaver 用累积证据从 typed Living Pool 选执行器与兼容组件；轮间依失败机制提 model-only/harness-only/joint 修订、**用基于执行的验证准入持久更新**。ALFWorld 与 Omni-MATH 上：**预适应冻结点参照区分「新批次首次遭遇转移」与「重复任务的批内进化」**。HarnessWeaver 把**等权宏观平均首次遭遇成功率从 31.5% 提到 56.8（+25.3 点）**、超默认 9B 执行器的 ACE（39.1%）**17.7 点**。协议匹配单面控制中 Full 在两基准首遇与终轮均胜 Harness-only 与 Model-only（ALFWorld 58.6/81.4、Omni-MATH 55.0/65.0），**Omni-MATH 总 token 还降 65.5%/21.9%**。**可复用的模型–harness 组合可作适配单元，把累积经验、选择性修订与后续执行连成持续自改进过程。**

## 1 引言

Agent 执行产生轨迹与反馈；自改进要求把这些交互变为改进后续任务的经验。先前工作：任务内自我反馈迭代（Madaan 2023）；跨任务累积——参数更新（STaR/自奖励 LM）或非参数经验（技能/语境 playbook/推理策略）；execution trace 改 harness（Chen 2026）。**但执行反馈只揭示任务失败、不识别该改模型还是改 harness**：失败可反映执行器能力不足、或 harness 的规划/工具/执行控制不足。harness 适配可缩小强弱模型差、但依赖模型底层能力（Yang 2026）；按进度与成本路由模型减少运营成本（Li 2026）但不决定 harness 怎么改。**任务持续到达 → 系统必须决定：该换执行器、该改 harness、还是两者都改。**修订范围也重要：**反复对单一全局 harness 做密集更新可使其在异质任务流上变脆**（Liu 2026）。

HarnessWeaver 把**模型–harness 配置当作任务级选择与持续适配的对象**——面向「已有执行器的用户」的部署时适配：**经验更新可复用组件与配置、无需参数训练管线**。任务到达 → 用任务特征与历史证据选执行器+组装兼容组件（**偏好低成本配置**）；每轮后按机制归组失败、提 model-only/harness-only/joint 修订；成功执行贡献可复用装配与绩效证据；**失败驱动修订须过基于执行的验证、才能在适当范围内被保留复用**——**不必把每次局部修复施加到全部任务、也不必假定每次失败都要更强模型**。

**跨任务自改进不能只从重复任务的多次尝试判定**：既有工作指出「在同一任务集上搜索并报告最终性能会高估对 held-out 的泛化」（Wang 2026）；持续学习评估还须检视经验是否跨任务迁移、无关经验是否干扰（Shu 2026）；后期观察到的增益应检查是否沿「保存→检索→更新」预期通路（Xue 2026）。**ALFWorld/Omni-MATH 上用冻结预适应基线区分①后续任务首次遭遇性能 与 ②重复尝试恢复**，并跟踪资源成本、在候选验证中核查**源恢复与原生同伴成功**。

**贡献三条**：①把持续适配框定为**任务条件化模型–harness 组合**（改进失败执行须决定改哪部分、保哪部分）——成功配对与其任务适用性成为经验的一部分；②双时间尺度框架（任务时选执行器+组装兼容组件；轮间提三面修订；候选执行提供决定「哪些修订被保留复用」的绩效与资源证据）；③**持续评估协议**（冻结预适应基线 + 首遇转移 vs 重复恢复分离 + 资源成本 + 候选验证中的源恢复与原生同伴成功）。

## 2 相关工作（要点）

**经验型自改进**：STaR 参数更新/自奖励 LM；非参数（Reflexion 反思/ExpeL 可迁移洞见/**Dynamic Cheatsheet** 策略与代码片段/ACE 增量语境 playbook/ReasoningBank 蒸馏推理策略）——**主要研究经验如何生成组织复用；HarnessWeaver 还经案例与绩效证据选执行器与 harness 组件、并保留真正成功过的确切装配供后续复用**。**Harness 适配与模型选择**：SICA 改 agent 实现/DGM 自改自测/Hyperagents 元层可编辑的修改程序；**Self-Harness**（小规模 trace 引导编辑+回归测试）/**HarnessX**（typed harness 原语+AEGIS 从 trace 适配）/AutoSaddler（失败诊断+结构化补丁+验证式选择、离线）/**JIT-Agent**（训练专用模型生成与修复任务自适应 harness）/**Adaptive Auto-Harness**（持久 harness 树+解时路由、开放式任务流）；模型选择线（**Better Harnesses, Smaller Models** 缩差但受能力限/ProgRouter 按进度与时间成本预算路由）——**HarnessWeaver 把执行器选择与 harness 组合当耦合决策、对已识别失败机制显式比较三面修订**。**验证与持续评估**：修复源任务失败不等于修订改进后期任务（Self-Harness/AutoSaddler 已含回归或验证选择）；**Wang 2026 指出同任务集搜索与报告风险** → 匹配反馈与推理预算、held-out 评估；**AgentCL**（受控任务流检经验复用与干扰）；**PAST-Bench**（后期增益+预期保存/检索/更新通路证据）——**HarnessWeaver 在准入时把源失败与「生成候选时排除的同族原生任务」分开**；持续评估分别报「新批首遇」与「重复恢复」、对冻结预适应参照；**不训练参数——权重固定、执行证据更新 harness 组件/路由规则/受限配置**。

## 3 方法

**3.1 问题设定。**有序任务流 X=(x₁..x_N)、执行器池 M、连续批次 B₁,B₂..（每批 R 轮）。t 轮适配后，状态 H_t 用于批次 j(t)=⌊t/R⌋+1 的第 t+1 轮；**冻结快照 H̄_t 保证当前结果只影响更晚轮次**。对 x_i∈B_j(t)，Weaver 选 (m_i,A_i,ρ_i,p_i)=W(x_i,φ(x_i),H̄_t)：

**h_i:=(m_i, Compile(h_base,A_i), ρ_i, p_i)，τ_i∼π(h_i,x_i,ξ_i)，y_i=V(x_i,τ_i)**　　(1)

m_i 执行器、A_i 兼容组件集、ρ_i/p_i 可选匹配路由规则与 playbook 记录；**特征 φ(x_i) 执行前可观测、不能唯一标识任务**；ξ_i 种子、V 验证器。轮 t+1 审计证据 E_t 与其可复现行为失败 E_t^beh → **∆_t=Gate(Validate(Evolve(E_t^beh)))** → H_{t+1}=Commit(H̄_t, Learn(E_t), ∆_t)。**Learn(E_t) 更新执行案例与成功/资源统计、并从成功执行导出确切装配 playbook**。（图 1 双时间尺度：任务级 Steps 1–5：新任务→Weaver 选择→组装→执行→答案检查/证据审计；轮级 Steps 6–11：归因→聚类→Evolver 提案→Validator→Gate〔ACTIVE/PROBATION/SHADOW〕。）

**3.2 任务条件化组合与 Living Pool。**Living Pool 存 typed 提示/技能/处理器/工具控制；playbook 存「执行器–组件配置」。选择用适用性与聚合结果、**持久范围限非标识性的执行前特征**。状态 H_t=(C_t,R_t,P_t,Q_t,S_t,E_t)（组件/路由/playbook/候选与验证记录/使用统计/执行案例）。ℓ_t(a)=资产生命周期状态、compat(a,x)=适用条件匹配执行前特征。初始合格集：

**A_t(x) = {a∈C_t∪R_t∪P_t : ℓ_t(a)∈{ACTIVE, PROBATION}, compat(a,x)=1}**　　(2)

组装还查模型可用性/依赖/冲突：m_i∈M_t⊆M、A_i⊆A_t(xi)∩C_t、|A_i|≤K。**权重式 (3)**：

**ω_t(a) = At(a)·R_t(a)·clip(1+v_t(a), 0.5, 1.5) · (1 + h_t(a)/4000)⁻¹**

At/Rt/vt/ht=生命周期因子、平滑可靠性、验证边际价值、边际 token 开销；ω_t 作选择证据。

**3.3 证据驱动适配。**执行审计分离行为失败与基础设施/协议故障；**归因给行为失败指派机制、但不选择干预**（如「反复搜索」可反映程序指引、执行器规划、或其交互）。证据分三：

**E_t=E_t^succ ⊍ E_t^beh ⊍ E_t^quar，E_t^beh={e∈E_t : y(e)<θ, valid(e)=1, repro(e)=1}**　　(4)

**仅可复现行为失败进入适配**；隔离故障待诊断。归因赋机制 z_i、按「阶段–机制」键 κ 聚类：G_k={e_i∈E_t^beh : κ(z_i)=k}。**每簇 G_k 每个启用面提一候选（式 5）**：model-only (δ_M,∅) ∈ D_M(G_k)、harness-only (∅,δ_H) ∈ D_H(G_k)、**joint (δ_M,δ_H) ∈ D_MH(G_k)**——候选须引簇证据、覆盖其声明范围内全部簇任务、过同一验证协议。

**3.4 反事实验证与持久更新。**Validator 在**被引、范围内源失败 S(c)**（可重放在位记录）与**同族原生同伴 P(c)（生成提案时被扣留）**上评候选：V(c)=S(c)∪P(c)。y_i⁰=不可变源结果、y_i^c=候选结果：

**RS(c)=(1/|S(c)|)Σ_{i∈S(c)}𝕀[y_i⁰<θ ∧ y_i^c≥θ]，RP(c)=(1/|P(c)|)Σ_{j∈P(c)}𝕀[y_j^c≥θ]**　　(6)

**RP 是「非空同伴集上的成功」——缺同伴对排名贡献零、非正证据**；源比较用「按验证器/任务/在位装配/种子/rollout 匹配」的缓存轨迹。**Gate 式 (7)**：先查完整验证无基础设施错与类型/安全/资源限（F(c)）；N_S(c)=恢复源任务数、∆_S(c)=均值差：

**g(c)= ACTIVE** 若 RS=RP=1 ∧ |P|>0 ∧ F；**PROBATION** 若 NS≥nmin ∧ ∆S>δmin ∧ F；**SHADOW** 若 schema 有效未准入；**REJECT** 其余（默认 nmin=1、δmin=0；探索候选可入 PROBATION）。**同证据范围内词典序选择式 (8)**：Ψ(c)=(radm, revid, −RS, −RP, −Rall, −∆S, C$, C_GPU, L, T, K_int(c))——**验证证据（准入层级/证据级/恢复率/同伴成功）先于资源平分（金额/GPU/时延/token/干预复杂度）**；后续使用更新资产统计与状态。

**3.5 持续评估协议。**批 j 首执行于 H_{(j−1)R}、末执行于 H_{jR−1}；**H_{jR} 在末次执行后才产生**。**先冻结 H₀、在任何适配前执行每个未来批得 S(H₀,B_j)**；**B₁ 的冻结轨迹直接晋升为第 1 轮证据（避免冗余执行的随机差）**、进化在 B₁ 上续 5 轮；**第 6 轮 = B₂ 在进化系统下的首遇**。因第 1 轮复用冻结轨迹，**∆FE^(1)=S(H₀,B₁)−S(H₀,B₁)=0 by design**——**跨批转移证据从批次 2 才开始**；各批后续轮测量批内恢复（图 2 时间表：H0→H16、D0…D… 每两轮只读开发评估 R1..R15）。**批 j 首遇转移增益式 (9)**：

**∆_FE^(j) = S(H_{(j−1)R}, B_j) − S(H₀, B_j)**

**批内增益 ∆_WB=S(H_{jR−1},B_j)−S(H_{(j−1)R},B_j)**。**总体 prequential 指标只计每任务首次遭遇、重复单列为学习曲线不与泛化混淆**。固定开发集 D（与流和同伴银行均不交）**只诊断持久更新是否越批转移与回归——不入主指标、不驱动提案/验证/Gate/检查点选择/超参、永不写回案例/KPI/路由/组件/同伴检索**。

## 4 实验

**4.1 设置**：ALFWorld valid-unseen（环境目标完成分）；Omni-MATH legacy 478/100 切分（**pin 定 Omni-Judge checkpoint**）。**表 1：ALFWorld 进化 70 任务=20/20/20/10×5 轮/批、开发 20、同伴 44；Omni-MATH 100=5×20×5、开发 20、同伴 458**。默认任务执行器 **Qwen3.5-9B**、Weaver 用 **Qwen3.8-27B**；可选执行器池另含 GLM-5.3-Flash/Qwen3.8-Flash/DeepSeek-V4-Flash 等。基线：冻结参照（Qwen3.5-9B+Initial Weaver）、**DC**（Dynamic Cheatsheet）、**ACE**（默认 9B 执行器）。

**4.2 主结果（表 2 全值）。**

| 方法 | ALFWorld First | ∆FE | Final | ∆WB | Omni-MATH First | ∆FE | Final | ∆WB | Macro First | ∆FE | Final | ∆WB |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 冻结参照 Qwen3.5-9B+Initial Weaver | 50.0 | 0.0 | 50.0 | 0.0 | 13.0 | 0.0 | 13.0 | 0.0 | 31.5 | 0.0 | 31.5 | 0.0 |
| DC（Dynamic Cheatsheet） | 55.7 | +5.7 | 55.7 | 0.0 | 7.0 | −6.0 | 7.0 | 0.0 | 31.4 | −0.1 | 31.4 | 0.0 |
| ACE（默认 9B 执行器） | 67.1 | +17.1 | 67.1 | 0.0 | 11.0 | −2.0 | 11.0 | 0.0 | 39.1 | +7.6 | 39.1 | 0.0 |
| **Full HarnessWeaver** | **58.6** | **+8.6** | **81.4** | **+22.9** | **55.0** | **+42.0** | **65.0** | **+10.0** | **56.8** | **+25.3** | **73.2** | **+16.4** |

**ALFWorld**：首遇 50.0→**58.6（+8.6）**、任务加权终轮 **81.4（+22.9）**；图 4 批次 2–4 首遇各比冻结参照 +5/+15/+20 点、终轮 75%/90%/70%。**Omni-MATH**：首遇 13.0→**55.0（+42.0）**、终轮 **65.0**（附录图 8 批 2–5 首遇 +60/+75/+30/+45 点）；**适配耦合「学到的模型路由」与「任务条件化组件组合」：Qwen3.7-Flash 处理 500 次在线执行中的 446 次、Weaver 按题动态组合四个数学种子组件**。**图 3 固定开发集**：ALFWorld D0=70% 终 75%；Omni-MATH 40% 起、多数检查点近 80%、**第 24 轮达 90%**——**持久更新跨批转移**。

**4.3 适配对象消融（单面控制，图 5/表 3）。**Harness-only 固定执行器只许 harness 更新；Model-only 冻结初始组件集只许路由更新。**ALFWorld**：首遇 **Harness-only 54.3 / Model-only 48.6 / Full 58.6**（差 4.3 vs 10.0）；终轮 **62.9 / 75.7 / 81.4**——Full 双指标领先。**Omni-MATH**：**Full 55/65 vs Model-only 47/56 vs Harness-only 11/9**——**Model-only 大幅胜过 Harness-only → 该环境执行器选择角色突出**。**互补需求：具身交互靠 harness 适配、数学推理靠 executor 选择；Full 两基准双胜单面控制**。

**4.4 成本与效率（表 3 协议匹配 5 轮/批全值）。**

| 方法 | ALFWorld First | Final | Tokens(M) | Omni-MATH First | Final | Tokens(M) |
|---|---|---|---|---|---|---|
| Harness-only | 54.3 | 62.9 | 36.2 | 11.0 | 9.0 | 45.6 |
| Model-only | 48.6 | 75.7 | 24.6 | 47.0 | 56.0 | 20.2 |
| **Full HarnessWeaver** | **58.6** | **81.4** | 33.3 | **55.0** | **65.0** | **15.8** |

ALFWorld：Full 最高精度且 token 比 Harness-only 少 **8.1%**；Omni-MATH：**Full 比两单面都省 token——vs Harness-only −65.5%、vs Model-only −21.9%**。四成本变体（去原生同伴/去生命周期/去 KPI 反馈/去反事实 Gate）：ALFWorld 总在线 token 分别 −14.4%/−10.5%/−34.0%；**Source-Only Verification 55→45（Omni 首遇）**、**Outcome-Agnostic Selection 宏观 52.4/68.4 vs Full 56.8/73.2**、**Unconditional Admission ALFWorld 终 67.1 vs Full 81.4**；图 6 在线 token 构成（执行 vs 进化重放）。

**4.5 选模型、harness 还是联合修订。**harness 改动针对程序性失败（ALFWorld：反复搜索/漏子目标/未验证即终止；Omni：过早提交/畸形答案/漏答案检查）；模型改动针对「程序支持足够仍持续的能力瓶颈」（多步动作规划/关键数学推导的复发失败）→ **该试更合适执行器而非再加程序约束**；**联合改动**：程序与推理困难交互时（harness 供搜索/子目标/答案检查支持、executor 做对应规划推导）——当单面修订无法充分恢复、联合候选在同源任务与同伴上提供更强证据且满足资源约束时选两者。**已记录的 ALFWorld 试选：13 路由 + 7 harness + 3 联合——三面在实际中都用到**。

**4.6 配置复用与跨任务转移。****表 4**：ALFWorld「灯下检查物体」配置（9B）**30 次用 24 成 80.0%**；Omni-MATH 组合数学配置（Flash）**140 次 109 成 77.9%**（含重复任务轮、示保留配置持续复用）。**表 5 交叉重放（25 个原 run 未历任务、online 更新关闭）**：Qwen3.8-27B 原版 17/25(68%)→修订 18/25(72%)**+4 点**；Qwen3.7-Flash 13/25(52%)→15/25(60%)**+8 点**——**保留修订在生成与准入所用任务之外的转移证据**。

**4.7 案例研究。①从失败动作序列到可复用配置（图 7，ALFWorld 盐罐任务）**：9B 把物体放进错误抽屉后 30 步内重复 21 个动作、终奖励零 → 行为失败入适配；归因把「错目标选择」与「重复恢复」归同机制 → 三候选面比较 → **验证发现 9B→27B、保留两组件：源任务+同族同伴均解、token 24.5%、时延 21.8% → 选 model-only、存 ACTIVE 路由规则+确切装配 playbook**。**②联合 vs harness-only 头对头（表 6，Round 20 pick-two 簇：2 源+2 同伴）**：**Harness-only 源 1/2 同伴 0/2=1/4 0.91×/0.80× 未选；Model-only 1/2/1/2=2/4 0.55×/0.79× 未选；Joint 1/2/2/2=3/4 0.59×/0.81× 选入 PROBATION**（词典序规则）。**反例 Round 18（CD-Safe）**：harness-only 与 joint 均解 1/1+1/1 → **harness-only 按预定义词典序胜出（无 API 金额、每尝试 token 更少 0.82× vs 0.97×；联合时延更低 0.35×/0.43×）**。

## 5 结论

HarnessWeaver 把「任务范围化的模型–harness 组合」当作持续适配与经验复用的单元：经执行评估执行器/harness/联合三类改动决定改或保当前配置的哪部分、保留验证过的组合供后续任务。**ALFWorld 首遇 +8.6、终轮 81.4%；Omni-MATH 13.0→55.0、终轮 65.0%；Full 双指标胜两单面控制且 Omni-MATH 总 token 更少**——**支持「在证据约束的选择下同时保留模型路由与 harness 适配两种能力」的价值**。

**局限**：只在 ALFWorld+Omni-MATH（环境交互+数学推理）；**在线适配需候选验证与多轮任务评估 → 扩大任务流/执行器组合/独立重复会带来实算推理与环境交互成本**；更长 run 才能检验组件持续累积下的选择效率、维护成本与稳定性；未来：拓任务/执行器范围、多独立 run 评长期行为。

## 参考文献

约 25 条保留原文未译。关键锚：Chen 2026 **HarnessX**（2606.14249）、Park 2026 **AutoSaddler**（2608.23041）、Zhang 2026a **JIT-Agent**（2608.25593）、2026b **Self-Harness**（2606.09498）、2026c DGM、2026d Hyperagents、2025 ACE（2510.04618）、Ouyang 2025 **ReasoningBank**（2509.25140）、Suzgun 2026 **Dynamic Cheatsheet**（EACL）、Zhao 2024 ExpeL、Shinn 2023 Reflexion、Robeyns 2025 SICA（2504.15228）、**Yang 2026 Better Harnesses, Smaller Models**（2607.08938）、**Li 2026 ProgRouter**（EMNLP Findings）、**Liu 2026 Adaptive Auto-Harness**（2606.01770）、**Wang 2026 Rethinking the evaluation of harness evolution**（2607.12227——diving/RSIBench 同引）、**Shu 2026 AgentCL**（2606.02461）、**Xue 2026 PAST-Bench**（2608.04003——diving 表 10 同件）、Gao 2026 EvoAgentBench（2607.05202）、Omni-MATH 2505.10747、ALFWorld 2010.03768。全文见原文 PDF。

## 附录（A 全译 / B–I 诚实声明）

**A 持续改进全流程（Algorithm 1 全译）**：①冻结 H₀ 评全批与 D；②保存 B₁ 冻结装配/轨迹/结果；③对 j=1..J：对 r=1..R：t=(j−1)R+r−1、快照 H̄_t；j=1∧r=1 时复用 B₁ 冻结证据、否则 Weaver 选择+并行编译执行；持久化版本化轨迹—审计—重试瞬时—隔离工程故障；更新实际使用资产、成功确切装配写 ACTIVE playbook；归因合格失败+按归一机制聚类；生成+schema 检查三面候选；哈希去重；在全部被引源+匹配原生同伴上验证；分配证据层、每证据范围选最高排名合格候选；提交更新+生命周期变化成 H_{t+1}；每两轮记录 D_{t+1}=S(H_{t+1},D)（不更新适配状态）。**B 实现契约**（B.1 模型池与元模型角色含表 8；B.2 轮隔离与持久化；B.3 typed 执行与路由约束；B.4 证据合格性与 playbook 溯源；B.5 资产排名与候选约束；B.6 配对验证/资源限/生命周期含默认 nmin=1、δmin=0、K 限）；**C 初始池与代表案例**（C.1 ALFWorld、C.2 Omni-MATH 补充恢复轨迹、C.3 学到的 playbook）；**D 评估细节**（D.1 逐基准档案、D.2 完成态与学习曲线、D.3 资产增长与生命周期构图、D.4 路由与资产复诊、D.5 精确在线 token 账）；**E 指标定义**；**F 有效性与排除规则**；**G 基线/控制/消融矩阵**（G.2 单面控制可变状态、G.3 替代控制政策含表 18 全值）；**H 术语**；**I 提示词与运行时接口**（保英文）。逐格数值请回 PDF。使用请以原文为准。
