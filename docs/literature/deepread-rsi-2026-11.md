# 深读笔记：自进化 RSI（14 篇批 · 2026-11）

> 日期：2026-11-30 ｜ 作者：@research（深读执行）｜ 读取方式：read_file PDF 抽取，**行号=抽取文本行**（FGSE 含 Appendix B/D 补块；QuantaAlpha 类 OCR 问题见量化篇首注），每数字附原文短引 ｜ 口径：每篇**两大块并重**——①–⑤ 推理支撑面 ＋ 成果与是否采集，无主副 ｜ 复核：**待 @dev 对拍**（FGSE 已双签，补充值见 [three-angle §5.1](three-angle-new-papers-2026-11.md)）｜ 关联：[three-angle-new-papers-2026-11](three-angle-new-papers-2026-11.md)、[ReMe-adoptables-self-evolution](ReMe-adoptables-self-evolution.md)

## GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance（arXiv-2611.23476）

### ① 问题形式化
Agent A=(π_θ, W_{t,g}, g)：冻结 LLM + 文本 harness；W_{t,g}=E(W_{t−1,g}, H_{t,g}, t)（Eq.1, L73），目标 μ_g(W)=E_{q,τ∼π_θ}[V*(q,τ)]，V*∈[0,100] 全程不可观测（L71/75）。轨迹分 S(τ)=100·mean_c r(τ,c)，r∈{0,1}（Eq.2, L121）。方向性 regret：Priority_t(c)=Δhurt,t(c)+Δgap,t(c)∈[0,2]，Δhurt=max(0, obey(c;W_{t−2})−obey(c;W_{t−1}))，Δgap=1−obey(c;W_{t−1})（Eq.4, L133-136）。门：S̄(W̃_t)−S̄(W_{t−1})>max(Hurt(W̃_t,W_{t−1}), μ_min·𝟙[Q⁻≠∅]) 且 |Q⁻|≤h_max（Eq.13, L225-227）。

### ② 推导链
Thm1(i)(ii) 由门规则 telescoping 与 Eq.11 展开，Appendix A.1 全给（L525-529）；(iii) 条件 σ-次高斯尾界 + 对 n_eval|G| 次评估 union bound，ξ=σ√(2log(2n_eval|G|/α)/(|Q_g|N_rep))（L531-535）。Thm2(i) 几何分布耦合到指数序统计量得 E[T_passive]≥H_J/(−log(1−ε))，ε≤1/2 时 Ω(log J/ε)（L543-551）；(ii) 两阶段停时 + optional stopping（L553-565）。Prop1 为代数恒等式（L569-580）。缺环：作者自陈 Eq.(16) 仅是 "asymptotic sample-complexity scaling law … not a non-vacuous finite-sample certificate at our benchmark task counts"（L271），且 (i)(ii) 只在每轮 gated buffer 内成立、不跨分布漂移外推（L271）；σ-次高斯与 replicate 独立性未检验。

### ③ 统计口径
hosted 43 任务 exact sign-flip：vs W₀ p=0.008、GEPA 0.023、MemToolAgent 0.010、RRSI 0.094、Meta-Harness 0.11（95% bootstrap CI [−0.4,+14.5]pp）（L386）。PAST-Bench 12 family 符号检验 Mech p=0.016、W.Prec p=0.031 vs RRSI，但 "none surviving Holm correction across all 18 comparisons"（L698）。等预算 Propose 消融 p=0.0267 / 0.0029（N=132×3, L945/463）。N_rep=1（主文与 local gym）、N_rep=2（专业套件）（L594）；DG seed 42（L595）。效应量：ACC 80.80%、59,651 tokens/task（−54.5% vs 131,032）（L388）；19/19 执行门控提升 Δtest≥0（15>0、4 ties）（L459）。

### ④ benchmark 构造
三主件 PAST-Bench / EvoHarnessBench / Drift Gauntlet + 两专业套件，统一六臂（W₀、Hermes+/MemToolAgent、RRSI、GEPA、Meta-Harness、GUARD）（L301-304）。防泄漏：剥离 held-out evaluator 字段、残留即 abort、快照初始 sandbox（L304）；"No arm reads held-out sessions, test splits, drift boundaries, or grader files"（L603）。消融：Analyze/Gate leave-one-out（−7.33pp / −10.35pp，L941-943）、签名路由对称控制（L447）。没证明的：w/o Analyze 把 Priority 排序、rule pinning、(τ+,τ−) contrast 三者捆绑删除（L894）；Propose 四臂 "without cross-round ContrastEvolve updates"，ContrastEvolve 未被单独隔离（L945）。

### ⑤ 局限与不可复现处
代码 "plan to release reference harness code … subject to approval"（L704）。hosted 行是 "the final of five hosted configurations evaluated on this test split (mean 77.09%, range 75.57–80.80%)"（L386），final 相对 initial +4.82pp 出自同一 43 任务测试集上的配置选择（L453）。PAST-Bench critic 同时驱动选择与门，24/24 全准入（L321）。常数 δ_noise=15、h_max=1、μ_min=1.5、L_max∈{12,40}、M=2/4 手调（L586-587），无敏感性分析。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.23476.pdf）；全文级深读完成；@dev 复核：**待对拍**（@dev 已点名优先做 regret 上界数值反解）。
- **采纳**：**改造采纳候选（D2 附证线）**——方向性回归排序候选 + Soft-HURT 净增益门；引用时必须带 ⑤ 的「非有限样本证书 + 手调常数无敏感性」限制。

### 与我方在研件对应关系
GUARD 的三分诊断表 Regressed / Unsolved Gap / Mastered（L147-150）与 Prop1(iii) 的精确钉住集 "no regressed criterion and no criterion failed by incumbent is ever pinned"（L294-296）可引作 ReMe-B「成功才转正」的机制化表述：只有被证成的规则才获 pin，回退项单独排序。Soft-HURT 的「净增益须超过诱发回退」+ 拒绝台账 L_g（"deduplicated active entries … at O(1) prompt cost in T so refused edits are not repeated verbatim"，L254）可引作 ReMe-A 效用账本与打回分类的可引用形式，且拒绝轮 Δhurt 改从 W_{t−1}^{rep} 计算（L145），为 epoch 内打回归因提供口径。两层自评与 [iff] 作用域收窄（L107/229）对应 ReMe-C 三面蒸馏的范围声明与 G 能力边界声明。测试期关闭 pooling/self-review/gate、单遍 pass@1（L54）与 O(1) 部署上下文（L774），加上全文 "We never update the model weights"（L52），可引为决策 0007 L2「不改权重/目标/工具面」的同行先例。

## When Should Agents Remember? Falsification-Gated Self-Evolution（arXiv-2611.14326）

> 本篇已**双签**（@dev 全文对拍 12/12，3 个补充值见 [three-angle §5.1](three-angle-new-papers-2026-11.md)）；本笔记为五面规格版，Appendix B/D 为增量补块。

### ① 问题形式化
持久态 Θ_t=(M_t,π_t)，J_v(Θ,x)=E_{τ∼p_Θ}[v(x,τ)]，v∈[0,1]（Eq.2, L105）。候选更新为结构化假设 h=(c_h,b_h,e_h,v_h)（Eq.3, L121），激活 g_h(z)=𝟙[c_h(z)≥γ_h]，策略为凸组合 π_{Θ⊕h}=(1−λ_h g_h)π_Θ+λ_h g_h·b_h[π_Θ]（Eq.4, L127-130）。探针 P(h)=T(h)∪F(h)∪R(h)（Eq.5, L134）。三统计：Ĝ(h)=mean_T Δ_h(x)、P̂_fail=mean_F 𝟙[Δ_h<−ϵ ∨ E_h=0]、D̂_reg=mean_R [−Δ_h(x)]₊（Eq.7, L144）。门 Commit(h)=𝟙[Ĝ≥η ∧ P̂_fail≤δ ∧ D̂_reg≤β]（Eq.8, L146）。

### ② 推导链（含 Appendix B 补块）
主文 Thm1（L170-182）与 Corollary 1（L182-184）只给结论与 proof sketch。Appendix B 给全式：设 α_T+α_F+α_R=α（Eq.52, L861），对数因子 L_T=log(2|H_t|/α_T)、L_R=log(2|H_t|/α_R)、L_F=log((n_F+1)|H_t|/α_F)（Eq.53, L863）；empirical-Bernstein 松弛 ε_T(h)=√(2V̂_T(h)L_T/n_T)+14L_T/[3(n_T−1)]、ε_R 同式（b=2 与 b=1 代入）（Eq.54, L865），LCB_T=Ĝ−ε_T、UCB_R=D̂_reg+ε_R（Eq.55, L869）；Falsification 用 Bernoulli-KL：UCB_F(h)=sup{q∈[P̂_fail,1] : kl(P̂_fail‖q)≤L_F/n_F}（Eq.57, L877），kl(p‖q)=p log(p/q)+(1−p)log((1−p)/(1−q))（Eq.56, L873）。工具：Lemma 1 单侧 empirical Bernstein "µ−b̂ ≤ √(2V̂b log(2/ρ)/n)+7b log(2/ρ)/(3(n−1))"（L881-890）；Lemma 2 Bernoulli-KL 由 type-counting 得 P(kl(p̂‖p)≥u)≤(n+1)e^{−nu}（L892-911）。Lemma 3 对 |H_t| union bound 得 1−α 联合事件（L913-981），代入即 Thm1（L983-1003）。精确样本量 Corollary 2：n_T≥1+max(8L_T/ζ_T², 28L_T/(3ζ_T))、n_R≥1+max(2L_R/ζ_R², 14L_R/(3ζ_R))、n_F≥L_F/kl(δ₋‖δ)（Eq.96-98, L1007-1011），证明在 L1013-1053。缺环：须 final probes 不复用于构造（sample splitting 或把 |H_t| 换成扩张集，L1057）；若部署分布与探针分布差 TV 距离 ρ，须额外加 ρ 项（L1059）；正文未代入任何 |H_t|、α 分配与 ζ 的实际取值，故未给出可执行的 n_T/n_F/n_R 数字。

### ③ 统计口径
随机设置 "three random seeds, and we report mean performance with bootstrap confidence intervals"（L411）。默认 η=0.03、δ=0.05、β=0.01、ϵ=0、γ_h=0.5、λ_h=0.8、|T|=8、|F|=16、|R|=16、B=3、检索 k=5、violation 阈值 0.10（L411, L1121-1132）。主结果：WebArena SR 39.8、AppWorld Avg 78.8、τ-Retail/Airline 0.724/0.487，falsification 5.0%、regression 1.3%、harmful committed 3.6%（L9-11，DeepSeek-V3.1 行 L299，±1.2/±1.7/±0.010/±0.008）。消融：去掉 falsification probes 使 P̂_fail 5.0%→18.6%、harmful 3.6%→10.6%；去掉 regression archive 使 D̂_reg 5.2%→1.3%（L421, L1283）。未报告：主表无逐任务显著性检验、无效应量 CI。

### ④ benchmark 构造
WebArena/BrowserGym、AppWorld（Normal+Challenge）、τ-bench、AgentDojo、LongMemEval、LoCoMo、HumanEval/MBPP/SWE-bench Verified、GSM8K/MATH（L190）。公平协议六条，含 "No test leakage: … Test tasks are used only for final evaluation" 与同 backbone/同工具/同 memory budget/同 update budget（L1095-1102）。基线三组：非进化（ReAct 等）、自更新（Self-Refine/Reflexion/Voyager/naive memory）、自进化（Symbolic Learning/A-Mem/ACE/AFlow/ADAS…）（L303-309, L1105-1115）。消融单因子 7 项（L1140-1148）+ 探针预算扫描 + LLM-judge gate + random probes。证明了什么：结构化假设、falsification 探针、regression archive 各自必要（L421）。没证明的：targeted 探针优势只在 K≈8 预算区间以曲线对比呈现（L1336），无跨 seed 显著性；refinement 只允许一次（L753）。

### ⑤ 局限与不可复现处
token/延迟开销未报告（Cost 指标定义含 "token usage per committed update"（L1092）但正文只给 LLM/verifier 调用与墙钟）；provider-side serving compute "is not observable to us"（L1153）。探针质量决定分布覆盖，门只统计泛化到 D_T/D_F/D_R（L1059）。hindsight safe subset 是 oracle 上界、部署不可用（L703）。代码/数据未在正文给出可复现链接。

### Appendix B 有限样本置信界（补块）
关键式与常数：α_T+α_F+α_R=α（L861）；L_T=log(2|H_t|/α_T)、L_R=log(2|H_t|/α_R)、L_F=log((n_F+1)|H_t|/α_F)（L863）；ε_T(h)=√(2V̂_T L_T/n_T)+14L_T/[3(n_T−1)]，V̂_T≤1（因 X_T∈[−1,1]，L827/1015），ε_R 同式且 V̂_R≤1/4（L1019-1021）；UCB_F=sup{q≥P̂_fail: kl(P̂_fail‖q)≤L_F/n_F}（L877）；Lemma 1 系数 2 与 7/3（L886），Lemma 2 系数 (n+1)（L892）。Corollary 2 常数 8、28、3、2、14、3（L1007-1011）。实际代入的 |H_t|、α_T:α_F:α_R 分配与 ζ_T/ζ_R 未给 → 缺环：无法复算所需探针数。

### Appendix D 成本/可扩展性（补块）
Table 4（L1159-1174）报告总量 ≈5.55×10⁵ LLM calls、≈8.41×10⁵ verifier calls、≈175h 墙钟、≈4.94×10³ 客户端 CPU 小时；分域墙钟 web 39h / app 32h / τ 28h / AgentDojo 12h / memory 16h / code-math 21h / ablation 27h（L1167-1173）。全项目另含探索性算力约 1.6×，合计 ≈8.9×10⁵ LLM calls、1.35×10⁶ verifier calls、7.9×10³ CPU-h（L1180）。算力规格：8 vCPU/32GB worker、SWE 用 16 vCPU/64GB、最多 32 并发（L1155）。可扩展性：Pareto 前沿配置 "roughly 9%–12% update gain … harmful update rate within 2.5%–4.5%, typically with only 20–40 verifier calls per candidate update"（L1198）；memory-growth 扫 B∈{0,…,320}（L1482），FGSE 在 120–150 条目达 70%–72% success、violation 4%–5%（L1490），再增条目边际收益趋零而检索成本持续上升（L1492）。token 与 per-update 延迟：未报告。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.14326.pdf）；全文级深读完成（含 Appendix B/D 补块）；@dev 复核：**已双签（12/12 + 3 补充值并入 §5.1）**。
- **采纳**：**改造采纳候选（D2 附证线，本批最强）**——ReMe-B 从「一次成功证实」扩成 η/δ/β 三联门的统计化版本；探针预算与「一次收窄」作工程常数。

### 与我方在研件对应关系
FGSE 的 commit/refine/reject 三分与 Eq.(8) 三条件可引作 ReMe-B「成功才转正」的统计化版本：Ĝ≥η ∧ P̂_fail≤δ ∧ D̂_reg≤β，且 refinement 只允许一次、失败即 reject（L749-753），为我方打回分类中「可修复回退 vs 永久拒绝」提供先例。audit record Record(h) 存探针、Δ_h、三项统计与 post-commit violation（Eq.40, L799）对应 ReMe-A 效用账本的字段设计；违反计分 u_{t+1}=ρ_u u_t+(1−ρ_u)V_t、超 u_max 移出检索但保留审计（L793）对应 ReMe-G 能力边界声明与 F Memory as File 的可回滚性。补块给出的 n_T/n_F/n_R 约束可引作按 epoch 设定最小验证样本的依据。运行期只叠加策略凸组合、不更新权重（L130），与决策 0007 L2 不改权重一致。

## Self-Evolving Agent Harness（arXiv-2610.18813）

### ① 问题形式化
harness H 是支配模型 M 在环境 E 中执行的软件与配置，τ∼Run(M,H,E)、y=J(τ)（Eq.1, L48-50），且 "Candidates may revise internal critics or provisional checks within H, but cannot modify J"（L52）。第 k 轮 B_k={τ_{k,i}}、H_k=Update(H_{k−1},B_k)（Eq.2-3, L75-82），无准入则 H_k=H_{k−1}（L82）。演化态 X_k=A_k(X_{k−1},D_k;U_k)、H_k=Deploy(X_k)（L180）；风险 R_s(H)=E_{z∼D_s}ℓ(H,z)、R̂_s(H)=n_s⁻¹Σℓ，ℓ∈[0,1]（Eq.4, L182）。

### ② 推导链
稳定性：replace-one 下 β_{s,k}=n_s⁻¹Σ E[ℓ(H_k,z_{s,i})−ℓ(H_k^{(s,i)},z_{s,i})]，交换性给 E[R_s(H_k)−R̂_s(H_k)]≤β_{s,k}（Eq.5, L184）。保留界：F_{s,k}=R_s(H_k)−R_s(H_s)，若每步满足 R_s(H_u)−R_s(H_{u−1})≤ε_{s,u}，telescoping 得 E[R_s(H_k)]≤E[R̂_s(H_s)]+β_{s,s}+Σ_{u=s+1}^{k}ε_{s,u}（Eq.6, L188-190）。准入：R̄_k(H)=k⁻¹Σ_{s≤k}R_s(H)，每轮至多 K 候选、取新鲜 V_k（m 个独立任务），配对差 ∈[−1,1]（宽 2），Hoeffding + 对 ≤KT 次比较 union bound 得 Δ_k(H′)≤Δ̂_k(H′)+√(2ln(KT/δ)/m)（Eq.8, L194-198），只收上界为负者；评估器与目标风险差 ≤η 时充分条件为 Δ̂_k+√(2ln(KT/δ)/m)+2η<0（Eq.9, L200）。缺环（2026-12-01 精读定谳，PDF 复核 L574-660）：**β/ε 可计算性分三档如实落**——①β_{s,k} 有显式定义（L581-582：n_s⁻¹Σ E[ℓ(H_k,z_{s,i})−ℓ(H_k^{(s,i)},z_{s,i})]，replace-one 期望泛化差），但全文**无估计量、未从数据估出**（L587-588 自陈界只控期望、非单次运行，小编辑不蕴含更新过程稳定）；②ε_{s,u} 是**假设的逐转移回归预算**（L590 "suppose"），非待估量，L605-608 自陈检查它们需要论文未实施的 groupwise uncertainty control；③Eq.(8) 半径 √(2ln(KT/δ)/m) 的 K/T/δ/m 均为运行参数、**显式可算**（L610-634），唯论文无自评实验故无数值代入——原「β/ε 不可计算」表述对 ε 成立、对 β 与 Eq.(8) 过宽。另：界只控期望、非单次运行（L186）；Eq.(8) 无高概率保留版本；search-time 检查（HarnessBank/Self-Harness 复用数据）缺独立性假设，L635-639 自陈需 fresh samples 或 adaptive-valid inference。

### ③ 统计口径
未报告：本文无自评实验，无 p 值/CI/种子/任务数。引用的数字均转自他文并被作者标注来源与口径问题：Spreadsheet-Bench "converted from proportions in Table 3 of Shen et al. (2026a)"（L99-103）；EIP 成本来自知乎回答（L337），且 "The first-task totals imply increases of 6,453 tokens and 8.51 s, whereas cumulative row 1 reports 4,895 tokens and 6.74 s. This unresolved difference prevents treating the two reports as a single cost trajectory"（L106）。

### ④ benchmark 构造
无自有 benchmark；按 update target 分类（interpreted-state vs executable：组件实现、仓库级控制逻辑、插件组合，L90-96）并用 Table 1 列 harness 七项运行时功能（L56-74）。消融无。基线选择是文献综述式（SICA、Self-Harness、MCE、SkillOpt、HarnessBank、DGM 等，Figure 2 L139-153），作者自陈 "a correspondence does not imply equivalence to the full canonical algorithm"（L167）。防泄漏：以假设形式提出（fresh independent validation，L198），无实证检验。

### ⑤ 局限与不可复现处
无实验、无可复现产物（仅给 GitHub 链接 L44 与 companion report 目录 L421-473）。Eq.(5)-(6) 依赖 exogenous D_k 内外独立与 ℓ∈[0,1] 的可平均性（L180-182），相关 session 须分组（L200）。β_{s,k} 的估计法、ε_{s,u} 的组级不确定度控制均未给出（L192）。η 的独立校准依赖可执行检查或人工评估（L200, L228）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2610.18813.pdf，18 页短版）；全文级深读完成（本节行号对应 18 页 PDF 的抽取；2026-12-02 校正：原记「66 页理论章为主」有误——66 页是论文自述的 companion technical report「Harness Self-Evolution: Theory, Algorithms, Evaluation, Applications」，在 GitHub、不在仓内）；@dev 复核：**待对拍**。
- **采纳**：**改造采纳候选（D2 附证线）**——高概率准入式作 ReMe-B 统计口径模板；「新鲜验证轮」语义支撑 epoch 计数；其 β/ε 不可计算缺口是我们账本要自补的环。

### 与我方在研件对应关系
其高概率准入式 Eq.(8) 与 Eq.(9) 可引作 ReMe-B「成功才转正」的统计口径模板：每 epoch 固定 ≤K 候选、用与候选构造条件独立的新鲜 V_k、只收上界为负者；"Edits or merges informed by V_k need fresh validation"（L198）可直接引为打回后重测必须换样本的依据，也是 epoch 计数按「新鲜验证轮」而非「尝试次数」计的支撑。Eq.(6) 把历史回退预算 ε_{s,u} 明确为独立假设且会累加（L192），可引作 ReMe-A 效用账本须显式记账、不能指望稳定性默认吸收回退。J 不可被候选修改（L52）与 interpreted/executable 更新目标分层（L90-94）对应决策 0007 L2 边界与 ReMe-G 能力边界声明的分层。其 β_{s,k}/ε_{s,u} 不可计算的缺口，是我方账本需要自行补的环。

## MDSKILL: Multi-View Distillation for Skill Memory Internalization（arXiv-2611.05313）

### ① 问题形式化
双分支共享参数 θ：a_t∼π_θ(·|x,h_t)（skill-free）与 a_t∼π_θ(·|x,h_t,m_t)（skill-view）（Eq.1, L63）；J_RL(θ)=E_{τ∼π_θ}[R(τ)]（Eq.2, L65）。OPSD 蒸馏 L_OPSD=E_{τ∼π_θ(·|x,m)}[mean_t D_KL(π_θ̄(·|x,h_t,m_t)‖π_θ(·|x,h_t))]，θ̄ stop-gradient（Eq.3, L72）。动态技能价值：z_rel=y、z_adv=(1+y−ȳ_free)/2，Beta 后验带时间衰减 w_{t,i}=2^{−(t−t_i)/H}（Eq.4, L169-171）；Thompson 采样打分 S_t(m)=q̃_rel+q̃_adv（Eq.5, L177）。knowledge-gain gate γ_strict=𝟙[n⁺_a>n⁰_a ∧ n⁰_a=0]、γ_relaxed=𝟙[n⁺_a>n⁰_a]（Eq.6-7, L211-219）。总损失 L=L_RL+λ_MD·L_MD+β_KL·L_KL（Eq.10, L236）。

### ② 推导链
无定理。Appendix E 给一个理想化参考模型下的方差分解：p_mix(G|x,Y=1)=Σ_v α_v p(G|·,V=v)（Eq.11, L566），σ²_within 与 σ²_between 分解（Eq.13, L572），分层估计量方差差 =σ²_between/B ≥0（Eq.15, L578），再接 L-smooth 下降界（Eq.16, L584）。缺环/自陈限定："This approximation … does not model interactions among skills presented together in a actual mixed-skill prompt"（L568）；"Equations 14–16 are not exact variance identities for every training update"；"These distributional measures do not directly estimate gradient variance"（L587）。故只能作为机制解释，非性能保证。

### ③ 统计口径
主表无种子数、无 CI、无显著性检验（Table 1 仅单值，L247-349），亦未报告方差 → 未报告。可复现配置：150 步、rollout group 8、batch 16、val 128、lr 1e-6、8×A100、分支配比 4:1:1:1:1（L484-485）；K_tok=32、每方向至多 2 对、λ_MD=0.2、置信门系数 5.0、动作 token 权重 2.0，Qwen3-1.7B 用 strict gate、2.5-3B/7B 用 relaxed gate（L493）；检索 all-MiniLM-L6-v2 top-10、阈值 0.4、每支取 3、Beta(1,1)、半衰期 20 步（L494-496）。效应量：ALFWorld 86.7→93.8（+7.1），WebShop 74.7→82.8（+8.1），Qwen3-1.7B（L9, L271, L353）——原文摘要口径为「by **up to** 7.1% and 8.1%」（最佳配置值），引用带 up to。

### ④ benchmark 构造
ALFWorld（Pick/Look/Clean/Heat/Cool/Pick2 六族）、WebShop（128 任务评测切分）、Search-QA（3 单跳 + 4 多跳）（L242-243）。backbone Qwen2.5-7B/3B-Instruct、Qwen3-1.7B。基线三组：skill-free RL（GRPO/GiGPO）、skill-augmented（SkillRL/D2Skill/SkillC/SAPO/Skill1）、self-distillation（OPSD/RLSD/Skill-SD/SDAR/StepOPSD/UCOB）（L244-245）。防泄漏：未报告（仅 "follows the same experimental settings as the corresponding baselines"，L245）。消融：λ_MD∈{0.0,0.1,0.2,0.5} 与 joint/separate（L520-522；2026-12-02 校正：原记 0.08，表 2 为 λ_MD = 0.0 / 0.1 / 0.2 / 0.5）、检索五变体（L532）、蒸馏四变体（L358-381）。证明了什么：去蒸馏退化最大、去 multi-view rollouts 在保留蒸馏的变体中退化最大（L381）；λ=0.2 最优。没证明的：全部消融只在 Qwen3-1.7B 单 backbone 上做（数值 93.8/82.8 对应该 backbone）；无跨 seed 重复；无与「只改上下文不改权重」的对照臂。

### ⑤ 局限与不可复现处
代码在 anonymous.4open.science 匿名仓（L9）。strict/relaxed gate 随规模反向切换本身是超参（L560）。Search-QA 增益 "depends more on retrieval quality … less on recurring environment states"（L353）。技能的因果归因未建立：Appendix E 明言 "success alone does not establish that the skill caused the outcome"（L564）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.05313.pdf）；全文级深读完成；@dev 复核：**待对拍**。
- **采纳**：**部分参考**——三视图结构与功能归属校验作 ReMe-C 对照；**写回权重部分不采纳**（0007 L2），仅作外侧对照。

### 与我方在研件对应关系
MDSKILL 是本组唯一把技能记忆写回权重的（OPSD KL，Eq.3 L72；总损失 Eq.10 L236），其结论可引为决策 0007 L2「不改权重」边界的外侧对照：增益依赖反向蒸馏方向（"Reverse-only distillation provides the most effective path"，L86-88）与 gate 可靠性，且 strict gate 只在小模型（skill-view 监督不可靠）时更优（L560）——说明内化本身有监督质量前提，不是免费能力。三视图 grounding/planning/control（L182-183）加功能归属校验后才入库（"admitted to its intended bank only when the predicted category matches"，L593）可引作 ReMe-C 三面蒸馏的结构先例；跨视图蒸馏仅在 knowledge-gain gate 下进行（Eq.7/8, L219/223）对应「成功才转正」。Beta+时间衰减的 Reliability/Advantage（Eq.4, L171）与 Thompson 检索（Eq.5, L177）对应 ReMe-A 效用账本的滚动打分与 E 召回注入的排序依据。用 skill-view 与 skill-free 双分支同时上升判定「已内化而非依赖外部记忆」（L52, L353）可引作 ReMe-G 能力边界声明中区分记忆增益与能力增益的判定思路。

## BaseRSI: Recursive Self-Improvement of a Base VLM via Training-Free Harness Internalization（arXiv-2611.24578）

### ① 问题形式化
harness H={c₁,…,c_m}，条目 c=(κ_c,a_c)，scope κ_c(q)∈{0,1} 由基模型当 router 判定（L76）。目标 max_{e₀,…,e_{N−1}∈E} E_{(q,y*)∼T}[𝟙[f_{θ_N}(q)=y*]]，θ_{n+1}=θ_n⊕e_n，只有权重进入部署目标（Eq.2, L82-84）。外环接受集 A_n={c : p_gen(c)=max_{b'≠b}p({d_{b'}(c)})≤α_c}，p 为 one-sided sign-flip、α_c 为 Holm 阈值（Eq.3, L94）。内环 e_n=arg min_e E_{q∼Q,y∼π_e} KL(π_{θ_0}^c‖π_{θ_0⊕e})（Eq.4, L98-103）。ReGap 信号 g_l=F_l(s^c_{l−1},z^c_{l−1})−F_l(s_{l−1},z_{l−1})（Eq.5, L120）；低维更新 E_l(x)=γ Σ_{i=0}^{r} ω_β(k_l^T x)(u_{l,i}^T x)v_{l,i}（Eq.7, L126）。ReKey：site η(c)=1−KL(π_θ^{lin←c}‖π_θ^c)/KL(π_θ^c‖π_θ)（Eq.8, L132）、ridge 写入 Ŵ_l=argmin E_D‖g−b−W^TPx‖²+λ‖W‖²_F（Eq.10, L140）、强度线搜索 γ=argmin_γ δ_j(γ)（Eq.11, L144）。

### ② 推导链
Prop1（内环轮次 regret）证明在 Appendix A.4，经 Lemmas A.10/A.11（follow-the-leader + 强凸 + 自身响应漂移项 O(ln N/N)）（L616-667）；Prop2（各块 gap 相加后输出与 teacher 恒等）经 Lemma A.2 归纳（L126, L529）；Prop3（rank-r 读出达到 Eckart–Young 最优）经 Lemmas A.5–A.7（L149, L563-570）。Lemma A.7 给 SwiGLU 单神经元等价与 sup|ω_β(z)−max(z,0)|<0.2785/β（L576-580）。Lemma A.4 误差传播 Σ_l Λ_{l+1}…Λ_L‖r_l‖（L535-537）。缺环：Prop1 的常数（M_x、M_g、λ）未代入数值，无法判定该 regret 项在实际轮次下是否可忽略；Lemma B.1 的 FWER 只在「每个 leave-one-out p 值各自有效」前提下成立（L703-705），sign-flip 的可交换性假设未论证。

### ③ 统计口径
接受检验：one-sided sign-flip p 值（按 image cluster 翻符号），"A candidate is rejected when some scored benchmark is significantly negative at a level divided by the number of scored benchmarks"，Holm 程序控 FWER（L701, L705）；测试水平 α=0.10（Table 4, L741；pdftotext -enc UTF-8 口径在设置表 L2954-2963）。结果检验：三 run（sampling seeds 0,1,2）配对 t 检验，ID +11.7pp、95% CI [9.0,14.4]、p=0.003；OOD +6.1pp、CI [4.4,7.9]、p=0.005（Table 5, L753, L759-760）。每 benchmark128 题 ×3 runs，std 1.2–2.7pp（L199-201, L932, L944）。效应量：ID 60.4→72.1、OOD 64.5→70.7（L759-760）。消融均报三 run 均值（L232）。

### ④ benchmark 构造
5 个 ID（BabyVision、BLINK、CharXiv、VisuLogic、VLMs Are Biased）供 640 道开发题，按图像切成 270 fitting / 370 validation；ID test 640 题用不相交图像；5 个 OOD（ChartQAPro、HallusionBench、PerceptionBench、SpatialViz、VisualPuzzles）各 128 题、"held out from the proposer, the acceptance test, and every fit"（L737-739）。数据路由见 Table 3（L697-699）。基线：prompting/sampling、zoom-in、harness evolution（GEPA/ACE/Meta-Harness/SkillOpt/VideoHarness-RSI/RRSI）、fine-tuning（SFT/GRPO/PixelProof/LBS-27B）（L164-183）。消融：三组件各替换一选项 + null edits（random readouts/values）、preset site/strength、rank 与 step 扫描（L232-234, L1086-1200）。证明了什么：site preset（view 放 MLP）掉到 62.6 ID、random readouts/values 与全量相当但低于 fitted、strength preset 低 4.3pp（L225-229, L1193-1198；2026-12-02 复核：pdftotext 抽取下表 2 列交错，「62.6」的行归属未能复核，该值见于 L1160；表 11 的 scope 内 +11.8 / scope 外 −0.6 可佐证方向，引用时以「方向成立、数值待对 PDF 原表」为准）。没证明的：只有 2 个条目被接受（269 候选中，L203/L695），样本极小；OOD只测 5 个数据集且全部来自同一视觉推理族。

### ⑤ 局限与不可复现处
改权重，直接越出我方 L2 边界；仅 VLM 视觉推理域；接受检验 α=0.10 偏宽且 benchmark 数 ≤5。Prop1 常数未量化（见②）。三 run 配对 t 的 n=3、正态性不可检验。成本口径为 H800 小时与 API token（Table 6, L784-796），无每题延迟分布。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.24578.pdf）；全文级深读完成；@dev 复核：**待对拍**。
- **采纳**：**不采纳**（0007 L2 三不改：改权重越界）——仅取其统计工具（sign-flip+Holm 负向否决条款、3-seed 配对 t 报告格式）与代价对照；同时作 **ReMe-G 能力边界声明的业界对照引用素材**。

### 与我方在研件对应关系
BaseRSI 明确走「把 harness 增益写回权重」的相反路径，其动机段指出 harness-bound gains "costs context again on every request"（L34）——可引为决策 0007 L2 不改权重所付代价的量化对照（其自身反向基线：45.5 H800 小时、0 API token、无反向传播、改 0.23% 权重 + patch embedding，L786）。其外环接受检验 Eq.(3)（one-sided sign-flip + Holm 阈值 + leave-one-benchmark-out，L94/L701）与 Lemma B.1 的 FWER 控制（L703-705）可引作 ReMe-A 效用账本与 B「成功才转正」的严格统计模板，尤其「某一个被计分 benchmark 显著为负即否决」的负向否决条款，以及「编辑还要额外对 null edit 检验」（L701）。内环把编辑限制在每块 r=64 神经元、其余权重 bit-identical（L126, L313）且 "each can be removed alone"（L111）对应 ReMe-F Memory as File 的可撤销性要求。3-seed 配对 t 与 CI 报告口径（L753, L759-760）可作我方 epoch 级显著性的参照格式。因 L2 禁改权重，该篇仅取统计工具与代价对照，不取其机制。
