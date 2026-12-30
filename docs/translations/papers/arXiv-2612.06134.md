# StageGate-RSI：面向智能体漏洞发现的阶段解耦归因与统计门控递归自改进（StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery）

> 来源：https://arxiv.org/abs/2612.06134
> 原文：docs/papers/arXiv-2612.06134.pdf（v1，2026-12-03）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§7 + Algorithm 1 + 式 (1)–(9) + 表 1–5 全值；参考文献保留原文；无附录）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**续批 P0-②——与 0008 统计门最同族**：预注册多门统计防御协议 + 双零泄漏配对 benchmark + 历史污染两形态列障）；docs/three-angle-research-report-2026-11.md（W6 RSI 线）
> 发表信息：arXiv:2612.06134v1 [cs.AI]；**Google**；作者 Jingyang Lu*、Jingwei Zhang*、Jialin Yu*†（*同等贡献，†通讯 lujingyang/jingweizhang/jlyu@google.com）、Ting Liu、Huang Xia、Ke Huang、Paul Zhou、Shawn Yang、Yang Chen、Huayi Li、Yulong Zhang、Zhixian Yan ｜ 数据治理：**零专有源码/内部路径/commit hash/缺陷 ID 在本稿或外部制品中**；无代码/提示/基准数据随论文外发

> 译注（互校锚点）：①式 (1)(2)(3)(4)(5) 全链（配对实例 X、非对称 Bayes 风险、TPR/TNR/A_orig、**净配对精度−50%=(N₁,₀−N₀,₁)/(2N)**、Scoped 精度与 On-Topic 特异度定义）；②**表 1 全漏斗**（355 Commits(251 组) → 251→203 组(80.9%) / 3,690 Bugs(3,496 组) → 2,526(72.3%) → 1,334(52.8%) → 1,241 Pairs；55.6% 双一致+44.4% Judge 仲裁；310 held-out 对/68 Multi 评估对；93 残余 FP 剪除；0 leaks）；③**式 (6)(7) 两阶段边际化与 Teacher-Forced 全式**；④**表 2 全 18 值**（E2E 74.84% recall→43.12% spec 塌缩；**TFhyp 56.88%→24.52% FPR 降=消除 56.9% 端到端后修假阳**；specificity +32.36 pp→75.48%、Acc +14.25→73.23%、exact (1,0) 25.48%→49.35% 近翻倍）；⑤**式 (8) 三把尺全式**（MDE_emp=1.269·W₉₅%、Δmin、McNemar 临界 (b−c)_crit=⌈1.96√(2N(1−μ_Agr))⌉）+ 式 (9) 对称 Pareto 群下限；⑥**Algorithm 1 七槽六门全流程**（G1 执行完整性 0.00% FAIL、G2 Schema ≥99.5%、G3 token ≤+20%、G4 对称 Pareto、G5 效应下限 Δmin、**G6 强制确认重复**）；⑦**表 3 解码随机性锚**（T=0.0 前后 Agr 86.33% vs 86.00% p=0.652；50.0% 3/3 确定正确 + **29.0% 确定错误** → 2/3 多数投票只 +1.00 pp @300% token）；⑧**表 4 全 9 相消融**（Phase 0b 孤立 FP 反思 recall −16.67；Phase 1 CPR F1 66.5→70.4 但同批过拟合 −1.33；Phase 3 Winner's Curse +4.86→+0.69 实时捕获；Phase 4b 阈值转移被 GroupFloor 拦截）；⑨**表 5 全 6 行**（append-only ext.md 只 +0.10/+0.20；core.md 节界重写 +1.83/+6.67 pp**并解 Prompt 层级冲突**；L1 shell +19.44 spec 但 −13.89 recall/+154.72% token 被门拦截；>98% 轨迹 ≤20 轮）；⑩零温度翻转率不变约 14%–15% 的「确定性错误核 29%」定量（10.96M vs 3.65M tokens）——均在译文落位。

## 摘要

LLM 驱动的自主漏洞发现智能体对审计生产代码库前景可观，但让这些智能体从自身执行轨迹递归自改进（RSI）面临三大障碍：(i) **历史基准污染**——issue 报告内嵌补丁、未钉死的调用图扩展、草稿创建时间戳错位会泄漏 ground-truth 标签或反转 pre/post-fix 极性；(ii) **严重的 post-fix 特异度塌缩**——端到端智能体 pre-fix recall 高（74.84%–76.96%）但 post-fix 特异度跌至近随机（39.22%–43.12%）；(iii) **高方差随机优化**——不可约的 ~14%–15% 逐样本轨迹翻转率使朴素反思进化要么过拟合验证噪声、要么经阈值移动启发式以 pre-fix recall 换 post-fix 特异度。我们提出 **StageGate-RSI**：据**五阶段自动化策展管线**（真实 merge-order 前驱解析、AST 等价格式化过滤、异构双 LLM 策展、完全叙事涂黑）构建**两个零泄漏配对基准**（**PairVuln-Multi 203 提交对 + PairVuln-Single 1,241 提交对；共 2,888 快照**）；用 **Teacher-Forced Hypothesis Cards** 在 revision-jailed 执行内核中**解耦 Stage-1 假设生成与 Stage-2 智能体验证**（两层防御式 schema 归一化：**100% 结构化输出完成、0.00% 评估失败**）；设计**七槽 RSI 外环**（四象限对比对反思、独立 on-topic 范围 judge、**预注册多门统计防御协议**）。**65+ 现场评估战役（~350M tokens）**：阶段解耦归因揭示 **PairVuln-Single 上 56.9% 的端到端 post-fix 假阳（两基准池化 53.1%）源于 Stage-1 post-fix 主题漂移**（pre-fix 假设强制消除之：post-fix 特异度 **+32.36 pp 至 75.48%**、配对精度 **+14.25 pp 至 73.23%**）；通用只给位置的卡片（TFloc）下 **~70% Stage-2 post-fix 误报转向无关次级 code smell（跨模型规模）**。**门控 RSI 外环中和 Winner's Curse 与阈值漂移**：**+2.26 pp 确认 L0 搜索增益**（held-out 验证 +0.83 pp 精度、+2.67 pp 特异度）、**+1.83 pp held-out 增益**（节界受限 base rubric core.md 进化，+6.67 pp 特异度）、**+19.44 pp 特异度增益的探索性 L1 只读 shell 访问**（−13.89 pp recall、+154.72% tokens；**被 token 预算门拦截**）。

## 1 引言

能导航仓库调用图、跨文件推理不变式的 LLM 智能体日益部署于发现工业软件安全漏洞与功能缺陷。智能体软件工程的核心科学目标即 **RSI**：让自主代码审计智能体检视自身历史执行轨迹、诊断系统性验证失败、合成改进的诊断工作流或工具使用策略、在闭环中晋升经确认的升级——无需人工 prompt 工程。但把 RSI 搬到生产漏洞发现暴露出**三个使标准评估与优化管线失效的结构性病理**：

**①历史与语境污染**：提交挖掘的漏洞基准普遍存在时间/语境污染——issue tracker 内嵌修复 diff、栈回溯或显式修复指令；大单体仓库中按 ticket 创建时间戳解 pre-fix 快照（或取算术前驱 c−1）常选到 bug 引入前的工作区、或 bug 修复数月后才提交的长期草稿 changelist——**反转 ground-truth 极性**；即便钉死入口文件，按仓库 HEAD 展开 helper 函数也会把 post-fix 调用者/被调用者泄漏进 pre-fix 上下文。

**②严格涂黑 Detection Mode 下的 post-fix 特异度塌缩**（剥除全部 issue 叙事与 commit 消息）：可靠漏洞检测器必须既识别 pre-fix 缺陷（Recall/TPR）、又确认紧随其后的修复版本中漏洞已中和（Specificity/TNR）。端到端评估中基座智能体 pre-fix recall 74.84%–76.96% 却塌缩到 post-fix 特异度 **39.22%–43.12%**——近 60% 情形误报已修代码。因端到端计分混淆 Stage-1 假设提案与 Stage-2 多轮验证，先前评估无法判定 post-fix 误报是「验证者不懂补丁」还是「提案者在主 bug 修复后把假设转向次级 code smell」。

**③高方差随机优化**：多轮智能体代码审计处于不可约 **~14%–15% 逐样本裁决翻转率**的随机域。反思优化器在小验证批上提候选规则 → 落入两个统计陷阱：**Winner's Curse**（B 分支中最高分候选只是骑上正抽样波动、复评回归）与**隐性操作点漂移**（对孤立假阳轨迹反思 → 提案者合成一刀切驳回启发式，只沿固定判别前沿牺牲 pre-fix recall 换取 post-fix specificity）。

**三大机制严格互依**：配对基准、teacher forcing、语言反思、统计检验各自被研究过——但多轮漏洞验证中它们必须联合：阶段解耦归因隔离验证梯度与 Stage-1 post-fix 主题漂移（**94.2% 类别切换、驱动 56.9%/53.1% 端到端 post-fix 误报**）；假设受限归因+节界受限 rubric 进化解 prompt 层级冲突（**~70% 域外 post-fix 找 bug、12%–15% 幸运域外 pre-fix 真阳**）；四象限对比对反思预防单边阈值漂移（**孤立反思下 −16.7 pp recall 塌缩**）；多门统计防御过滤不可约 T=0.0 多轮执行方差（~14%）与 Winner's Curse。

**贡献四条**：①**零泄漏配对漏洞基准**（§3）——五阶段策展管线（连通 bug 族划分、真 merge-order 前驱解析、AST 等价格式化过滤、盲双模型策展〔Gemini 2.5 Flash + Gemini 2.5 Pro〕+ 八道机械排除门 Judge 仲裁、逐字引文验证）→ PairVuln-Multi（203 对/406 快照）与 PairVuln-Single（1,241 对/2,482 快照）、100% 叙事涂黑；②**Teacher-Forced Hypothesis Cards 阶段解耦归因**（§4.1–4.2）——不可变评估内核（revision 钉死调用图沙箱 + 两层防御 schema 归一化保 100% 结构化输出、0.00% 评估失败）vs 可进化策略包壳；**Pre-Fix Hypothesis Forcing (TFhyp) 证明 56.9%（池化 53.1%；Multi 37.1%）端到端 post-fix 假阳源于 Stage-1 post-fix 主题漂移**，pre-fix 假设跨配对修订固定 → 特异度 **+32.36 pp（43.12%→75.48%）**、配对精度 **+14.25 pp（58.98%→73.23%）**；③**对比对反思 + 预注册统计防御**（§4.3）——七槽 RSI 外环（四象限对比失败簇配同解锚对 + 不交 mining/scoring 切分〔D_mine≠D_score〕+ 重复根基线 Root×k + **对称 Pareto 群下限** + token 预算界 + **强制确认重复**）；④**智能体验证与进化的诊断定律**（§5）——65+ 战役（~350M tokens）、T=0.0 消融、基座模型缩放研究：~14% 翻转率对贪心解码不变；TFloc 下 ~70% Stage-2 post-fix 误报因 prompt 层级冲突转向无关次级 code smell（core.md 直改 +6.67 pp held-out specificity 缓解）；L1 声明式 harness 进化解锁 +19.44 pp 特异度（同时 −13.89 pp recall、+154.72% token 开销、被接收门适当拦截）。

## 2 相关工作（要点）

**漏洞检测与修复基准**：Devign/Big-Vul/PrimeVul/CleanVul——孤立函数片、无交互式仓库导航；提交挖掘数据标签噪声高（tangled 重构提交、格式化重排、跨重复 bug 报告的时间泄漏）。SWE-bench 提供仓库级环境但给人类 issue 描述、评补丁生成 vs fail-to-pass 单测——**不测自主审计者能否发现未宣告漏洞并在无误报下区分漏洞代码与已修复对应物**。**StageGate-RSI 把每个修复提交与其真 merge-order 前驱配对、置于 revision-jailed 调用图沙箱、issue 叙事全涂黑**。Co-RedTeam（多智能体动态 PoC 利用合成 ASAN/TSAN 崩溃）处于静态不可用动态利用 harness 的互补 regime。Shi et al. 2025 在 48 个工业 sanitizer bug 上示 LLM-as-a-Judge 补丁评估需人工逐 bug rubric 精化（κ=0.75）——本框架扩展到**零人在环**多轮验证、**揭示 base 发现指令（core.md）与附加范围规则（ext.md）间的 Prompt 层级冲突**、经统计门控节替换自动化 rubric 进化。

**反思式提示优化**：Reflexion/Promptbreeder/TextGrad/MIPROv2/GEPA/ReasoningBank——**优化器通常孤立检视失败 episode、用单次运行点估计评候选**；§5.4 示单样本反思于二元代码验证诱发严重假阳抑制偏置（孤立假阳 → 一刀切类别排除 → **pre-fix recall 塌至 −20.8 pp**）。**Contrastive Pair Reflection (CPR)** 联合分组 (x_pre,x_post) 四转移象限、每失败簇锚定于 (1,0) 解对。ReasoningBank 的 test-time 多数投票（vote_k=3）因 **29.0% 确定错误核**只得 +1.00 pp @300% token；无配对失败反思诱发 −16.7~−20.8 pp recall 塌缩——需四象限 CPR（(1,1) 与 (0,0) 对照 (1,0) 锚定）配六门统计假设检验。

**选择性分类、操作点漂移与后选择推断**：改决策阈值沿不变 ROC 以 TPR 换 TNR 而不改进判别容量；B 随机分支选最优引入**Winner's Curse** 上偏（**O(σ√(log B))**）；多轮 LLM 智能体贪心解码（T=0.0）下仍 ~14.7% 逐样本翻转 → 单门精度改进常掩盖单边阈值漂移或抽样尖峰。**StageGate-RSI 把预注册最小可检测效应（MDE）尺、对称 Pareto 群下限与两阶段确认重复直接集成进进化接收算子。**

## 3 配对漏洞基准构建

### 3.1 问题形式化与受限配对指标

N 个历史 bug-修复对；对 i 以修复提交 c_i^post 与修改源文件上的**即时文件历史 merge-order 前驱** c_i^pre 为锚，得 2N 个 revision-jailed 实例：

**X = {(x_i^pre, y_i^pre=1), (x_i^post, y_i^post=0)}_{i=1}^N**　　(1)

每实例 x_i^s=(r_i^s, F_i, C_i)：revision-jailed 仓库文件系统 r_i^s∈{pre,post}、**目标函数掩码 F_i**（pre/post 快照间字节相同）、任务上下文 C_i（Detection Mode 下零 bug 标题或 commit 消息）。策略 π_θ（θ∈Θ 可进化制品包）把无标输入映到多轮工具轨迹→二元裁决 ŷ_i^s 与诊断理由 r_i^s。**非对称 Bayes 风险**：

**R(π_θ) = c_FN·Pr(ŷ^pre=0|y^pre=1) + c_FP·Pr(ŷ^post=1|y^post=0)。**　　(2)

每队列 N 正（pre）+ N 负（post）严格平衡 → **TPR=(1/N)Σ𝕀(ŷ_i^pre=1)、TNR=(1/N)Σ𝕀(ŷ_i^post=0)、A_orig=½[TPR+TNR]**（式 3）。**pairs 四转移象限** (ŷ^pre,ŷ^post)∈{0,1}²：(i) **Exact Discrimination (1,0)**——修复前标记、修复后放行；(ii) **Post-Fix False Positive (1,1)**——两版都标；(iii) **Pre-Fix False Negative (0,0)**——两版都放；(iv) **Inverted Verdict (0,1)**——漏洞版放行却指控补丁版。代数展开：**A_orig(π_θ)−½ = (N_{1,0}−N_{0,1})/(2N)**（式 4）——净配对精度超 50% 随机基线严格等于「精确判别 vs 反转」净边际之半。

**A_orig 的评估漏洞**（§5.3 轨迹取证）：检查 x_i^pre 时智能体可驳回假设 h_i* 却因指控无关次级 code smell 而输出 ŷ^pre=1——A_orig 把这种域外指控奖励为真阳；于是自改进策略压制域外找 bug 时 A_orig 误罚为 recall 回归。**引入贪心解码（T=0.0）LLM Scope Judge J_scope(r_i^pre, h_i*)∈{0,1}** 验证理由是否匹配 h_i* 的缺陷位置与机制（prompt SHA-256: 072d0477；100 校准对 100/100 自一致；forcing=gt_strict 藏去 h_i* 机制文本时，J_scope 量未锚定验证者偏离主 pre-fix 缺陷机制多频繁）→ **Scoped Recall 与 Scoped Paired Accuracy**（A_scoped 保留原始 TNR 作保守下限罚一切 post-fix 报警；对称 On-Topic Scoped Specificity TNR_on-topic=1−(1/N)Σ𝕀(ŷ_i^post=1 ∧ J_scope(r_i^post,h_i*)=1)——只统计「错误再断言已修缺陷 h_i*」的 post-fix 报警、把对 h_i* 的域外次级主张视为未裁决）：

**TPR_scoped=(1/N)Σ𝕀(ŷ_i^pre=1 ∧ J_scope=1)，　A_scoped=½[TPR_scoped+TNR]（式 5）。**

### 3.2 五阶段自动化智能体策展管线（图 1）

三类标签污染：内嵌 unified diff 与修复提示；修订错位（草稿创建早于漏洞引入、算术前驱 c−1 是无关联提交）；非功能提交（语法格式重排、flag 门控变通、纯防御重构）。

**Stage 1（bug 族分组 + merge-order 解析）**：在内部 issue tracker 与自动静态/智能体扫描器挖掘的 issue–commit 二分图上取连通分量=原子 bug 族；**整分量哈希确定性分配至训练/搜索切分或 held-out 评估切分——零跨切分族泄漏**。每候选修复提交 c：沿修改路径查 VCS 提交序文件历史日志，取**提交序紧邻 c 的前一 commit**，弃回滚与非代码配置提交。

**Stage 2（AST 感知定位 + 主张分解）**：以函数名/归一签名/文件路径/5 行上下文窗的复合相似度对齐 (c_pre,c_post) 函数。**防格式格式化提交入基准**：改函数经 AST dump（Python）与注释/空白 token 剥离（C++/Go/Java/Rust）比较——语法等价 hunk 弃。候选函数严格分区：c_pre 既存 vs 修复新引入 helper（**不能选为 pre-fix 漏洞位点**）。同时剥离 issue 内嵌 diff、每报告拆至多 **30 条编号原子主张**。

**Stage 3（独立双异构智能体策展）**：每候选包由两异构模型族独立审计——**Curator A（Gemini 2.5 Flash）+ Curator B（Gemini 2.5 Pro）**在只读快照检视循环内、互不可见对方轨迹。机械提交验证器强制五条硬不变式：(1) 所选 pre/post 提交属于候选集；(2) 每个所选漏洞函数须存在于 pre-fix 快照；(3) 每条分解主张须分类为 fixed in code / unfixed / collateral refactoring / non-defect context；(4) fixed 裁决须给出 pre-fix 与 post-fix 文件的**逐字非空代码引文**；(5) 缺陷归类为 Memory/Boundary Safety（历史 CWE/sanitizer 边界违规）或 Concurrency/Functional Robustness（崩溃、竞态、死锁、数据损坏或泄漏）。

**Stage 4（一致检查 + Judge 仲裁 + 排除门）**：比对 A/B 七结构字段（缺陷类、主提交、post 提交、修复状态、flag 门控、位点拓扑、非空漏洞函数交集）。全一致直接接受。**严格单提交协议下修复状态的极性分裂（一 FIXED 另一 NOT-FIXED/PARTIAL）立即排除无否决**。非极性范围分歧由独立 Gemini 2.5 Pro Judge 仲裁（证据=两策展者理由+原始快照）。**八道确定性排除门**拒：非 bug 重构、feature-flag 门控、仅防御加固、c_pre 无缺陷、修复不完整、引文缺失。

**Stage 5（逐字引文验证 + Detection-Mode 涂黑）**：逐引文对钉死仓库文件系统机械核验；单提交队列对照独立盲验证pass（**1,617 候选组、剪 93 残余模糊修复**）。Detection-Mode 队列：涂黑全标题/描述/commit 标识、只留钉死快照修订与相同目标函数掩码。

**表 1：策展漏斗产量与结构分层（PairVuln-Multi 203 对/406 快照；PairVuln-Single 1,241 对/2,482 快照；Held-Out 单提交评估切分 310 对/620 快照）。**

| 管线阶段/分层维度 | Multi | Single | Held-Out | 保证/定义 |
|---|---|---|---|---|
| 1 原始历史 issue 池 | 355 提交（251 组） | 3,690 bug（3,496 组） | — | 历史已修 sanitizer & 稳健性问题 |
| 2 Stage 1–2 结构与 AST 过滤 | 251 组（100.0%） | 2,526 组（72.3%） | — | 去多提交链(970)、回滚与重排 |
| 3 Stage 3–4 双策展 + 8 门 | 203 组（80.9%） | 1,334 组（52.8%） | — | **55.6% 双一致 + 44.4% Pro Judge 仲裁** |
| 4 Stage 5 盲审计与终产 | 203 对（406 快照） | 1,241 对（2,482 快照） | 310 对（620 快照） | 剪 93 残余 FP；**100% 叙事涂黑** |
| 切分：训练/搜索 vs held-out 评估 | 135/68 | 931/310 | 0/310 | 连通分量族隔离（**0 泄漏**） |
| 缺陷分类 M/B vs C/F | 183 (90.1%)/20 (9.9%) | 1,016 (81.9%)/225 (18.1%) | 253 (81.6%)/57 (18.4%) | 已修内存/边界 vs 并发/稳健 |
| 拓扑 单点 vs 多点 | 127 (62.6%)/76 (37.4%) | 870 (70.1%)/371 (29.9%) | 221 (71.3%)/89 (28.7%) | 1 个 vs ≥2 修改漏洞函数 |

## 4 方法：阶段解耦递归自改进

### 4.1 经 Teacher-Forced 假设卡的两阶段归因

生产漏洞发现的两阶段马尔可夫过程：(1) **Hypothesis Proposer π_H** 检视目标函数及其 depth-2 调用图邻域提结构化假设 h∼Pr_H(h|x)（疑似 CWE 类、受影响行、失败机制）；(2) **Agentic Verifier π_V** 至多 T_max=25 工具轮交互式查调用者/被调用者实现、输出二元裁决 ŷ∼Pr_V(ŷ|x,h)。**边际化**：

**Pr_E2E(ŷ=1|x) = Σ_{h∈H} Pr_V(ŷ=1|x,h)·Pr_H(h|x)。**　　(6)

两混杂效应：**①**内部 CoT token 占 Stage-1 输出量 63.7%、h 的措辞微变下泄到 Stage 2 驱动 **74.4%（29/39）run 间裁决翻转**；**②更根本：Stage-1 诱发 Post-Fix Topic Shift**——x^pre 上真缺陷在场、π_H 在 96.55%–98.18% 对中引用被修的确切标识符；**x^post 上主漏洞已修，因 π_H 被提示为「为目标函数提议漏洞假设」，它不报告「早先 bug 已修」、而是在未触碰行上发明新的次级嫌疑**（Stage 1–4 已滤 970 多提交链并双策展验证零 unfixed 主张——x^post 上任何未锚定次级嫌疑把补丁验证与对未触碰行的开放式扫描混为一谈）。定量：h^pre 与 h^post 标识符 Jaccard 塌到 **16.25%–17.98%**、**94.2% 对在 x^post 上切换到不同缺陷类别**——端到端评估实为在同一提交对两半上测 π_V 对两套完全不同假设。

**解耦**：Teacher-Forced Hypothesis Cards——x^pre 与 x^post 收字节相同的假设卡 h_i*（严格由 pre-fix 信息构建、零 post-fix 或 diff 泄漏）：

**Pr_TF(ŷ_i^s=1|x_i^s) = Pr_V(ŷ_i^s=1|x_i^s, h_i*)，　s∈{pre, post}。**　　(7)

两无泄漏 forcing regime：**(i) Location-Oracle Forcing（TF_loc）**——最小卡、只给 pre-fix 漏洞函数标识符与宽缺陷类（Security vs Robustness）——测 π_V 能否独立定位并验证缺陷机制；**(ii) Pre-Fix Hypothesis Forcing（TF_hyp）**——冻结 π_H 只在 x_i^pre 上执行得具体假设 h_i^pre、**剥去行号锚**（防行偏移泄漏编辑位置）、同卡供 π_V 于 x^pre 与 x^post。

### 4.2 不可变执行内核 vs 可进化策略壳（图 2）

**防火墙**：递归自改进只许改诊断策略、不许 gaming 评估 harness 或逃逸修订沙箱。

**不可变执行内核**（外环不可写、代码+SHA-256 指纹、三不变式）：①**Revision-Pinned 调用图沙箱**——文件读、符号查、确定性排序的 depth-2 调用者/被调用者查询全禁闭于精确快照修订 r_i^s、阻断 HEAD 与 VCS 日志访问；②**两层防御 Schema 归一化（结构化输出恢复）**——历史补丁中安全邻近标识符在批量自动审计触发保守假阳安全过滤时（Tier 1）配置标准防御性代码审计 API 设定；输出契约围绕**软件质量不变式验证**而非攻击可利用性归一化（Tier 2）——保全部 2,888 快照 **100% 结构化 schema 完成、0.00% 评估失败**；③**瞬态故障恢复**（逐轮指数退避 + 批末自动重排）。

**可进化策略壳（L0–L2 层级）**：θ 打包为内容寻址制品包。**L0（Prompt 规范）**——append-only 程序性验证规则（ext.md、强制 provenance 标签）+ 对 base rubric（core.md）的**节界受限编辑**；**L1（声明式 harness 与技能）**——领域 checklist 与有界执行参数（回合预算 T_max∈[5,40]、工具环境范围∈{triage-only, read-only}）；**L2（受限代码插件）**——类型化 Python 检索/解析/渲染 hook、对静态 AST import 白名单核验。

### 4.3 对比对反思与多门统计接收

七槽 RSI 外环（图 3）：**Contrastive Four-Quadrant Pair Mining**——PairMiner 把每对 i 的 pre/post 轨迹合并映射到转移象限 (ŷ^pre,ŷ^post)；失败对按 (错误方向, 缺陷类, 语言) 分层、**最低支持配额 m≥3 对**（提案者永不优化单一异常）；**每失败簇配同层的对比 (1,0) 精确成功参考对**、反思前涂黑全部 commit ID/路径/项目标识；候选分支槽 B 在 FP 簇与 FN 簇间确定性交替；反思提案者被约束输出**逐步程序性验证工作流**（fail-closed 静态检查器、<1,500 字符）。

**预注册统计尺与六门接收**。父策略 θ_0 在严格不交评分队列 D_score（D_mine∩D_score=∅）2N 样本上 K 独立基线重复：μ_Agr=成对样本一致率均值、W_95%=95% 配对 bootstrap ΔF1（B=2,000；另 Newcombe 配对精度）CI 半宽均值。**实证最小可检测效应（MDE，80% 功效、单侧 α=0.05 z=1.645；或 1.429·W_95% 双侧 z=1.96）、探索下限 Δ_min、McNemar 临界不一致净胜 (b−c)_crit**：

**MDE_emp = [(z₀.₉₅+z₀.₈₀)/z₀.₉₇₅]·W₉₅% ≈ 1.269·W₉₅%，　Δ_min = max(W₉₅%/1.96, 0.5·MDE_emp)，　(b−c)_crit = ⌈1.96√(2N(1−μ_Agr))⌉。**　　(8)

候选 θ′ 对样本级重复均值 s_{j,K}(θ_0) 计分（基线方差降 1/K），须过**对称 Pareto 群下限**（pre-fix recall 与 post-fix specificity 双 delta 均须 ≥τ_floor≤0）：

**Δ_pre(θ′,θ_0)=TPR(θ′)−TPR_K(θ_0)≥τ_floor ∧ Δ_post=TNR(θ′)−TNR_K(θ_0)≥τ_floor。**　　(9)

过初筛者须在 D_score 上过独立确认重复方可晋升。

**Algorithm 1（七槽外环全流程）**：输入 θ_0、不交队列 D_mine/D_score、根重复 K、分支因子 B、阈值（Δ_min、τ_floor、τ_tok=+20%）。1 **基线校准 Root×K**（θ_0 在 D_score K 独立 run：样本均值、TPR_K、TNR_K、总 tokens T(θ_0)）；2 **四象限对比挖掘**（θ_0 评 D_mine、分四象限、失败对按 (d_err∈{FP,FN}, bug-kind, lang) 支持 ≥3 分组、配 (1,0) 锚、涂黑标识）；3 **平衡程序性提案**（b=1..B 交替 FP/FN 簇、ReflectiveProposer 合成程序工作流补丁 δ_b、PatchValidator 验静态不变式 → θ_b=θ_0⊕δ_b）；4 **多门筛查于 D_score**：**G1 执行完整性 FAILrate==0.00%、G2 Schema 有效性 parse rate≥99.5%、G3 Token 预算 [T(θ_b)−T(θ_0)]/T(θ_0)≤+20.0%、G4 对称 Pareto 下限 Δ_pre/Δ_post≥τ_floor、G5 效应下限 ΔA≥Δ_min**；5 **强制确认重复 Gate G6**——top 存活候选 θ* 在 D_score 独立重复上重跑、确认均值满足 G4/G5 才晋升 θ_0←θ*，否则 δ* 入跨 run 避免台账。

## 5 实验与实证分析

### 5.1 设置与不交队列架构

65+ 现场评估战役（~350M tokens）于 PairVulnBench。**防跨迭代自适应过拟合**：把 Single 的 931 对训练池划为严格不交 mini-batch 队列——挖掘 D_mine（144 对/288 快照）、评分 D_score（144 对/288 快照 + 合并 288 对/576 快照高分辨队列）、held-out 验证 Val-100（100 对/200 快照；另具体假设分区 Train-H1/H2 各 164 对与 Val-H100 100 对）。**310 对 held-out 评估切分（620 快照）与 Multi 的 68 对评估切分（136 快照）严格只用于基线归因与噪声底校准、外环优化期间永不查询。**

**RQ1** 端到端性能与阶段归因；**RQ2** 随机性与模型缩放（~14% 翻转率能否以 T=0.0 消除？Flash→Pro 缩放能否解 post-fix 误报？）；**RQ3** 外环 RSI 与统计防御（CPR 与多门协议防阈值漂移与 Winner's Curse 多有效？）；**RQ4** 进化层级与 prompt 冲突（L0 提示突变 vs L1 声明式 harness 进化；什么结构因素界住纯文本自改进？）。

### 5.2 RQ1：端到端基线与阶段误差归因

**表 2：Detection-Mode 端到端基线与两阶段 teacher-forced 归因（Multi N=68 对；Single N=310 对；两层防御 schema 归一化保 100% 结构化输出/0.00% 失败；E2E 与 TF_loc：K=3；†TF_hyp：K=1 单遍 T=0.0；**K=3 银行确认 83.66%±0.40% Acc / 92.15% Spec / 96.02% Agr**）。**

| 基准与归因制度 | 配对精度 (F1,%) | Pre-Fix Recall (TPR,%) | Post-Fix Spec (TNR,%) | 配对转移 (1,0)/(1,1)/(0,0)/(0,1) & 一致 |
|---|---|---|---|---|
| Multi 68p：E2E 基线 | 58.09±5.30 (64.72) | 76.96±6.12 | 39.22±4.50 | 24.0%/52.9%/15.2%/7.8%（0.0% FAIL） |
| Multi 68p：TF_loc (Locus+Cat) | 61.52±2.25 (68.58) | 80.39±4.25 | 42.65±6.41 | 27.9%/52.5%/14.7%/4.9%（Agr 89.22%） |
| Multi 68p：TF_hyp (Pre-Fix Card)† | **67.65 (+9.56)** (69.44) | 73.53 (−3.43) | **61.76 (+22.54)** | 39.7%/33.8%/22.1%/4.4%（+15.7% Exact） |
| Single 310p：E2E 基线 | 58.98±0.37 (64.59) | 74.84±1.29 | 43.12±1.97 | 25.5%/49.4%/17.6%/7.5%（Agr 79.25%） |
| Single 310p：TF_loc (Locus+Cat) | 63.92±0.43 (67.88) | 76.24±0.98 | 51.61±0.56 | 35.2%/41.1%/16.5%/7.3%（Agr 85.27%） |
| Single 310p：TF_hyp (Pre-Fix Card)† | **73.23 (+14.25)** (72.61) | 70.97 (−3.87) | **75.48 (+32.36)** | **49.4%/21.6%/26.1%/2.9%（+23.9% Exact）** |

**发现三条**：①**两基准同构瓶颈**——~半提交对落 (1,1) post-fix 假阳象限（52.94%/49.35%），仅 24.02%–25.48% 达 (1,0) 精确判别；**非对称认知搜索成本**：确认 x_pre 真漏洞均耗 13.8k tokens（~3.1 工具调用），x_post 修复函数 **20.4k tokens（+47.8%、~5.4 调用）**——「穷尽多轮搜索后才屈服于假阳」。②**样本缩放**：68 对 → 310 对使 run 间配对精度 SD 压 **14×（±5.30→±0.37 pp）** → **实证单侧 MDE 3.39 pp、探索下限 Δ_min 1.70 pp**（W₉₅%=2.68 pp；双侧 1.429 乘子 3.83/Δ_min 1.92；Newcombe 3.80 pp；**McNemar 临界净胜 ≥19 样本**）。③**归因解根因**：TF_loc 抬一致率 79.25%→85.27%、Specificity +8.49 pp（43.12→51.61）；**TF_hyp 固定具体 pre-fix 假设 → specificity +32.36 pp（43.12→75.48）、Acc +14.25 pp（58.98→73.23）、F1 +8.02 pp（64.59→72.61）、exact (1,0) 25.48%→49.35% 近翻倍**。**量化：固定 h^pre 消除 56.9% 全部 E2E post-fix 假阳**（Single FPR 56.88%→24.52%；378 对池化 53.1%；Multi 37.1%）——**半数以上端到端假阳是 Stage-1 post-fix 主题漂移的制品**；剩余 43.1%（池化 46.9%；初 K=1 探针 52.4%/47.6%）系 Stage-2 补丁识别与范围遵循失败（K=3 对称验证银行确认 83.66%±0.40% / 92.15% 特异度）。

### 5.3 RQ2：解码随机性与骨干模型缩放

**表 3：解码温度消融（T=0.0 vs 默认，Val-100 K=3）与骨干缩放（Flash vs Pro 在 Val-H100，标准与 On-Topic Scoped 评估；‡ forcing=gt_strict）。**

| 制度与骨干 | 配对精度 (%) | Pre-Fix Recall | Post-Fix Spec | 一致/微稳定性与域外诊断 |
|---|---|---|---|---|
| Val-100 (TF_loc) 默认温度（Flash K=3） | 61.00±0.50 | 73.67±0.58 | 48.33±1.53 | Agr 86.00%；50.0%(3/3) / 21.0%(翻转) / **29.0%(0/3 确定错)** |
| Val-100 (TF_loc) 贪心 T=0.0（Flash K=3） | 60.33±1.04 | 74.67±3.06 | 46.00±1.00 | **Agr 86.33%（p=0.652）**；50.0% / 20.5% / 29.5% |
| Val-H100 (TF_loc‡) Flash 标准 | 66.17±1.26 | 82.00±2.00 | 50.33±2.52 | 12.19% @pre 真阳是域外幸运指控 |
| Val-H100 (TF_loc‡) Pro 标准 | 66.25±2.47 | 87.00±1.41 | 45.50±6.36 | 15.53% @pre 域外；3.0× 慢（59.2s） |
| Val-H100 (TF_loc‡) Flash On-Topic | 61.17±0.76 | 72.00±1.73 | 50.33±2.52 | **68.97±4.71% @post 域外**；On-Topic Spec **84.67±1.53%** |
| Val-H100 (TF_loc‡) Pro On-Topic | 59.50±2.12 | 73.50±2.12 | 45.50±6.36 | **72.98±7.05% @post 域外**；On-Topic Spec **85.50±2.12%** |

**诊断定律两条**：①**T=0.0 不降翻转率**（Agr 86.33% vs 86.00%、p=0.652、跨制度一致率 86.44%）——25 轮循环中服务级微小数值非确定（动态批/并行归约序）在 ~21% 决策边界样本上复合为早期工具参数分歧；同时 **50.0% 样本确定正确（3/3）、29.0%（58/200，含 38 post-fix 快照）确定错误（0/3）** → **test-time 2/3 多数投票只 +1.00 pp（61.00→62.00%）@300% token（10.96M vs 3.65M）**——克服 29% 确定错误核需策略进化、非集成投票。②**未锚定 post-fix 特异度平台 ~50% 之因**：forcing=gt_strict 剥去 hypothesis.mechanism 后，**68.97%（Flash）/72.98%（Pro）假阳转向指控函数内无关次级 code smell**（恢复机制交付即 Table 2 的 51.61→75.48）；Pro 相对 Flash On-Topic Recall 73.50% vs 72.00%（+1.50 pp 几乎相同）、Scoped 精度略低 59.50% vs 61.17% @3× 延迟——**未锚定 post-fix 找 bug（~70%）是跨模型不变式、由假设交付与任务-rubric 对齐治理、而非推理容量**。**J_scope 分解**：仅 **15.33%±1.53%（Flash）/14.50%±2.12%（Pro）** post-fix 快照错误再断言已修缺陷 h_i* → **On-Topic Scoped Specificity 84.67%±1.53%（Flash）/85.50%±2.12%（Pro）**（对称 scoped 精度 78.33%/79.50%）。剩余 ~34–40% 域外报警（issue 图 0/100 有后续修复提交 + 90 例工程师裁决假阳队列中 76/90 的反驳不变式在种子函数外）多因缺跨文件调用者/被调用者上下文——但任何未裁决次级发现都可能暴露真 code smell → **TF_hyp 对「严格对着目标假设评估与优化验证」必要**。

### 5.4 RQ3：闭环 prompt 进化与统计门消融

**表 4：RSI 外环机制递进消融（D_score 评分队列 + held-out Val-100 K=3），续 576 样本高分辨 Pareto 审计。**

| 外环配置与消融相 | 启用的统计防御 | D_score ΔAcc（ΔTPR/ΔTNR pp） | Held-Out Val-100 ΔAcc | 关键实证与诊断 |
|---|---|---|---|---|
| Phase 0a：单样本挖掘（200p） | 仅 McNemar 门 | +0.25（−2.50/+3.00） | **—（被拒）** | 3 子代全在噪声底内 p=0.91 |
| Phase 0b：单样本挖掘（48p） | 贪心点估计 | −4.17（−16.67/+8.33） | —（被拒） | **孤立 FP 反思致 −16.7 pp recall 塌缩** |
| Phase 1：CPR | CPR + TokenGate（D_mine=D_score） | +5.56（+2.08/+9.03） | −1.33（−3.67/+1.00） | 治 FP 偏置（F1 66.5→70.4%）；**同批过拟合** |
| Phase 2：CPR + 不交切分 | + D_mine≠D_score（144p→144p） | +5.90（+0.69/+11.11） | **0.00（−2.33/+2.34）** | 消除 Val-100 精度回归（+2.34 pp spec） |
| Phase 3：CPR + 重复根 + 确认 | + Root×2 均值 + 确认重复 | +2.26（−1.39/+5.90） | **+0.83（−1.00/+2.67）** | **实时捕获 +4.86→+0.69 pp Winner's Curse** |
| Phase 4a：Phase 3 的 576 样本复审 | 评于 288p/576 快照 | +2.20（−2.66/+7.06） | +0.83（−1.00/+2.67） | 暴露 N=288 尺度的 −2.66 pp recall 权衡 |
| Phase 4b：阈值移动子代（288p） | **被 GroupFloor（τ=0.0）拦截** | +4.63（−7.18/+16.44） | —（阻断） | 拦下隐性操作点转移 |
| Phase 4c：CPR + 全六门协议（288p） | G1–G6 全启用（1,152 评估） | +1.59（+0.29/+2.89） | −2.17（−1.33/−3.00） | TPR 与 TNR 双向严格为正 ×2 run |

**为何每道防线不可缺**：Phase 0b 孤立 FP 反思 → 提案者发四条一刀切驳回启发式（如弃缺失错误码检查与整数截断）→ **recall −14.59~−20.84 pp**。Phase 1 CPR 即治：3/4 候选项提整体精度、晋升策略同时升 pre-fix recall（+2.08 pp）与 post-fix specificity（+9.03 pp）、F1 66.47→70.40%，**TokenBudgetGate（≤+20%）拦截两条冗长 Round-2 规则（+39.02%/+27.72%）**；但同 144 对挖掘又评分 → held-out Val-100 上 −1.33 pp 回归。Phase 2 不交切分：D_score 两轮累计 +5.90 pp（+17 净样本、specificity +11.11 pp）、Val-100 精度回归清零（净 0.00、specificity +2.34 pp）。Phase 3 重复根+强制确认**实时抓教科书级 Winner's Curse 尖峰**：Round-2 候选初筛 +4.86 pp（67.36%）→ 确认重复回归 +0.69 pp（63.19%）→ 自动拒绝；确认赢家（+2.08 初/+2.43 确认/+2.26 均值）正泛化 Val-100：+0.83 pp（61.00→61.83）、specificity +2.67 pp（48.33→51.00）。Phase 4 576 样本对称 Pareto 下限拦截 +4.63 pp 阈值移动候选（−7.18 recall/+16.44 spec）并晋升双向正策略（+1.59 pp、1,152 评估确认）。

### 5.5 RQ4：进化层级消融与 Prompt 层级取证

四 append-only prompt 战役池化于 Val-100 **均值验证迁移近零（−0.67 pp，95% CI [−3.25,+1.92]）**——即便在 Scoped Judge 下对具体假设进化显式范围强制规则，ext.md 附加规则对 post-fix specificity 至多动 +0.81 pp。→ 对 L0 饱和原因做轨迹取证 + L0/L1 系统消融。

**表 5：进化层级对比——L0（append-only ext.md 扩展 vs 节界受限 core.md base rubric 重写）与 L1（声明式 harness.yaml 突变，D_score 144 对/288 快照）。**

| 进化层与候选突变 | 配对精度 (ΔAcc) | Pre-Fix Recall | Post-Fix Spec | Token 与机制/门诊断 |
|---|---|---|---|---|
| L0 Prompt：Append-Only 范围规则（Train-H2） | 61.28（+0.10 pp） | 73.17（0.00） | 49.39（+0.20 pp） | +3.1% Tok；**被 Prompt 层级冲突阻挡** |
| L0 Prompt：Base Rubric 重写（core.md, Val-H100） | **68.00（+1.83 vs 66.2）** | 79.00（−3.00） | **57.00（+6.67）** | +4.07 pp Train-H2（+11.18 Spec）；63.50% Scoped Acc |
| L1 Harness：回合预算扩张（T_max=40） | 62.50（0.00） | 78.47（+1.39） | 46.53（−1.39） | +1.87% Tok；**>98% 轨迹 ≤20 轮结束** |
| L1 Harness 基线：T_max=25, triage-only（D_score） | 62.50±0.49（Ref） | 77.08（Ref） | 47.92（Ref） | 5.50M Tok（0%）；86.11% 样本一致 |
| L1 Harness：严厉回合截断（T_max=10） | 60.07（−2.43） | 74.31（−2.78） | 45.83（−2.08） | −0.63% Tok（5.46M）；过早掐断验证 |
| L1 Harness：交互 shell（read-only） | 65.28（+2.78） | 63.19（−13.89） | **67.36（+19.44）** | **+154.72% Tok（14.01M vs 5.50M）**；gated by TokenBudget |

**三条建筑学洞见**：①**Prompt 层级冲突**（取证发现）：core.md 顶层指示「目标代码中任何内存安全或稳健性缺陷**必须**判为 True Positive (T)」；外环把学到的规则追加到 ext.md 底部（指示只对假设卡机制验证、已修即 F）→ 模型面对两条矛盾指令、**优先 base 指令**。**允许外环对 core.md 节界受限替换解此冲突**：TF_loc 下替换 Verification Strategy 节 D_score 确认 +4.17 pp（Val-100 −0.67）；Val-H100 上替换 Core Guidelines & Triage Criteria 节（**移除「任何缺陷须判 T」的攻击性全局指令**）→ Train-H2 确认 +4.07 pp（specificity +11.18 pp）、held-out Val-H100 泛化 **+1.83 pp（66.17→68.00 Orig Acc；61.67→63.50±1.32 Scoped Acc，相对 Table 3 的 61.17 为 +2.33 pp）**、由 **+6.67 pp specificity 增益驱动（50.33→57.00 TNR，换 −3.00 pp TPR）**。②**L1 回合预算**：>98% 轨迹 ≤20 轮 → T_max 40 净精度不变（0.00；+1.39 TPR/−1.39 TNR、+1.87% token）、T_max 10 降 −2.43 pp。③**只读交互 shell**：特异性 **+19.44 pp（47.92→67.36%）**、净精度 +2.78 pp（62.50→65.28）——跨文件不变式检视能证伪 post-fix 假嫌疑——但同时 recall **−13.89 pp（77.08→63.19）**、token **+154.72%** → **接收门适当拦截**、动机化有界 L2 检索。

## 6 讨论与局限

**加性 prompt 工程 vs 更深结构进化的边界**：①解 prompt 层级冲突须允许外环**直接对主任务 rubric（core.md）做手术式节替换**而非仅 append-only（ext.md）；core.md 节界进化 +6.67 pp held-out specificity（+1.83 净精度），**消除残余 −3.00 pp recall 权衡需配具体机制交付（forcing=gt_wide）**。②**对齐 rubric 后，把整个函数实现放进单上下文窗仍鼓励 LLM 合理化次级 code smell**——L2 有界代码插件 + L1 shell 的 +19.44 pp 特异性洞见指向两步 **Locate-then-Verify 架构**：受限 Locator 先只抽与假设失败机制对应的 AST 切片、Verifier 再以至多 3 次定向符号查检 remediation guard 是否在场（尊重 +20% token 预算门）。③当前只优化 Stage 2（Stage-1 假设冻结）——**在 Stage-1 假设生成（最大化 on-topic recall 与位点精度）与 Stage-2 验证（最大化配对判别）之间交替外环进化**是通向完整端到端共进化的有原则路径。

## 7 结论

StageGate-RSI 为递归自改进漏洞发现智能体提供严格基准、归因架构与统计门控外环框架——五阶段自动化配对策展（**1,444 零泄漏提交对/2,888 快照**）、Teacher-Forced 假设卡阶段解耦引擎（两层防御 schema 归一化、100% 输出完成/0.00% 失败）、七槽 RSI 外环（CPR + 六门统计接收）把含噪的智能体自改进变成可复现科学。实验证明：**56.9%（池化 53.1%）端到端 post-fix 假阳来自 Stage-1 post-fix 主题漂移**（pre-fix 假设强制治愈，+32.36 pp 特异度）；未锚定位置卡下 **~70% Stage-2 误报因 prompt 层级冲突转向无关次级 code smell**（core.md 节界进化 +6.67 pp held-out 特异度缓解）；确认的外环泛化 + L1 shell 探索性 +19.44 pp 特异度增益（换 −13.89 pp recall、+154.72% token、被接收门适当拦截）。

## 参考文献

16 条保留原文未译。关键锚：Agrawal 2025 GEPA（已译）、Andrews–Kitagawa–McCloskey 2019「Inference on Winners」（Winner's Curse O(σ√log B)）、El-Yaniv & Wiener 2010 / Geifman & El-Yaniv 2017 选择性分类、Fernando 2023 Promptbreeder、Opsahl-Ong 2024 MIPROv2、Shinn 2023 Reflexion、Yuksekgonul 2024 TextGrad、Ding 2024 PrimeVul、Fan 2020 Big-Vul、Li 2024 CleanVul、Zhou 2019 Devign、Shi 2025 LLM-as-a-Judge 补丁评估（arXiv:2511.10865）、Ouyang 2026 ReasoningBank（ICLR）、He 2026 Co-RedTeam（arXiv:2602.02164）、Jimenez 2024 SWE-bench。全文见原文 PDF。

> 使用请以原文为准。
