# W2：长程上下文管理、记忆蒸馏、经验→技能

> 状态：定稿 ｜ 检索日期：2026-11-01 ｜ 对应 brief-plan.md §12.1 第 W2 行、§12.2 W2 群组记忆模型子题

## 1. 检索式与日期

- 检索日期：2026-11-01（arXiv API，按 submittedDate 降序，重点覆盖 2026-09/10）
- 检索式：
  - `all:"memory distillation" OR all:"procedural memory" AND all:agent`
  - `all:agent AND all:skills AND all:"long-horizon"`
- 检索工具与局限：命中大量 2026-10 新工作（过程记忆/技能库方向当月集中爆发）。既有候选 AWM（2409.07429）/ExpeL（2308.10144）为 2024–25 基线，本轮 4 篇新文献全部更近且直接覆盖"晋升判据+生命周期治理"两个 AWM/ExpeL 未回答的问题。4 篇均下载 PDF 精读（[docs/papers/](../papers/README.md)）。

## 2. 入选论文（4 篇，全部 2026-10）

| 论文 | 一句话贡献 | 与本项目的关系 | 精读状态 |
|---|---|---|---|
| [SEPM](https://arxiv.org/abs/2610.14515)（arXiv 2610.14515，2026-10-10） | 以 task dependency graph 作多智能体记忆与协作的统一接口：显式 DAG 边=前置依赖、五道 gate 晋升、CAS 版本更新；六设置全第一，显式图换文本 SOP 掉 17pp | goal_plan_task DAG 边语义、技能晋升 gate、版本冻结的**完整工程模板**；§12.2 群组 scope 字段语义来源 | 已精读 |
| [HaMo](https://arxiv.org/abs/2610.34724)（arXiv 2610.34724，2026-10-26） | harness 经验卡（goal/初始条件/策略大纲三元组）+ retrieval-coverage 统计判据筛选值得参数化的经验 + LoRA 双时间尺度内化 | 经验→技能的**沉淀输出格式**与**晋升判据**；"训练/推理同构注入"启示 skill 存储格式=注入格式 | 已精读 |
| [CALM](https://arxiv.org/abs/2610.38573)（arXiv 2610.38573，2026-10-28） | 记忆生命周期状态机（CANDIDATE→ACTIVE→STABLE→SUPERSEDED/STALE→ARCHIVED）+ supersede 不删除 + 查询时准入 gate 先于 token 装箱；LongMemEval-S 最优 | goal_memory_digest 的**更新与读取语义基准**：过时记忆归档不删除；16KB 预算"挤出≠拒绝" | 已精读 |
| [SPEM](https://arxiv.org/abs/2610.26995)（arXiv 2610.26995，2026-10-19） | 结构感知过程记忆：技能库规模化后高效准确调用（全文已归档，本轮未深读） | 备选：W2 demo 若技能库检索慢可再评估 | 仅摘要级 |

## 3. 方向结论

- **采纳（记忆更新语义=生命周期+supersede 不删）**：goal_memory_digest 增加 lifecycle 状态（沿 CALM 状态机裁剪为 CANDIDATE/ACTIVE/STABLE/SUPERSEDED/ARCHIVED），过时记忆 validity 封顶+指针指向替代者，**不物理删除**——历史回放（W10 可复现）需要旧记忆重构当时决策。改造点：金融域"时间流逝不致 stale"不适用行情/持仓类事实，增加显式 validity interval（TTL）作为第二触发通道；状态迁移用确定性规则维护，digest 更新不必每次 LLM 重写全文（省 token 且可审计）。依据：CALM 消融——去 Stage II（lifecycle 治理）掉 4.0pp，污染注入 50% 时对照掉 16.8–18.8pp 而 CALM 只掉 7.0pp。
- **采纳（16KB 预算协议=gate 先于 packing）**：turn_context 组装顺序固定为"硬过滤（排除 CANDIDATE/ARCHIVED/SUPERSEDED）→ 准入打分 → 按分贪心装入 token 预算 → 挤出者留持久层可再检索"。挤出≠拒绝，是与 §5.1 有界摘要协议的关键差异点。依据：CALM 512-token 预算下 39.2 vs 基线 29.6（2026-12-02 补注：39.2 是带学习门的 CALM，29.6 是外部基线 EverMemOS，非匹配对照；免训练的 CALM-ZS 为 38.00，在候选相同的匹配对照里低于「硬过滤 + Validity-Rerank」的 78.00。这组数字支持「过滤有价值」，不支持「CALM 的门优于简单重排」）。
- **采纳（技能晋升必须有可计算判据）**：经验→技能的晋升不能 LLM 拍板，采用三判据组合——SEPM 的 reproduction gate（≥1 次复现 trial+平均效用≥0+因果一致性≥0.65）作主 gate，HaMo 的 retrieval-coverage（被多任务检索支持且互补才值得沉淀）作前置过滤（属本项目的再用途化：HaMo 原文只用它挑选训练子集、所有经验卡都入池，pdftotext 口径 L336-338）。依据：SEPM 消融中 OfficeBench 上 memory 单独几乎无效（+0.33），有 alignment/晋升才有兑现。
- **采纳（显式结构胜过散文摘要）**：DAG/生命周期等显式结构优于自由文本——SEPM 显式图换文本 SOP 掉 17.16pp，CALM 显式 lifecycle 消融掉 4.0–9.8pp。支持 goal_plan_task 显式边与 digest 结构化字段（不存纯散文）。
- **改造采纳（群组记忆分层）**：§12.2 的 scope 字段语义取 SEPM 的程序元数据模板（applicability/context conditions/exclusions 三元组作 eligible 判据）+ CALM 的 scope 准入；共享 blackboard 存 verified state、成员私有推理留本地（SEPM 原文的设计声明「Private reasoning remains local」，pdftotext 口径 L461；论文没有做对应消融，「不减收益」无实证——2026-12-02 校正）。群组 turn_context 组装=共享摘要全量注入+成员私有摘要按角色选择性注入（与 §12.2 W2 落点一致，16KB 上限不放宽）。
- **改造采纳（经验卡格式）**：HaMo 三元组经验卡（goal, 初始观测, strategy-level outline）作为 memory fact→skill 蒸馏的输出模板，策略级大纲适配 16KB 注入；"存一套用一套"（训练/推理同构接口）→ skill 沉淀格式与注入格式统一。依据：HaMo 跨域终局 52.43 vs model-only 崩塌至 24.57。
- **不采纳**：HaMo 的持续 LoRA 训练路径（金融合规+基础设施成本；我们只做 harness 层记忆）；SEPM 的纯协商裁决（无外部真值时 LLM 互相对齐）——金融场景以行情/回测结果为权威源裁决（SEPM 自己的权威层级：环境>工具观测>验证产物>agent 推理，可直接移植）。
- **对 AWM/ExpeL 的升降级**：候选主推荐由 AWM/ExpeL 升级为 **SEPM（结构+晋升+版本）+ CALM（生命周期治理）并列主候选**，HaMo 补格式与判据，AWM 降为"workflow 归纳"机制参考（其网页导航场景迁移性仍需 W2 demo 用 T1 轨迹实测——§12.1 既有风险项不变）。

## 4. 对设计文档的修订

- [x] brief-plan.md §12.1 W2 行：候选论文增补 4 篇 2026-10 新工作（已同步更新）。
- [ ] §5.4 记忆蒸馏：主候选升级为 SEPM+CALM 双主线（待 W2 记忆蒸馏 demo 后走 PR 修订）。
- [ ] §12.2 W2 群组记忆 scope 字段语义定稿（三元组+准入 gate），随 §5.4 一起修订。
- [x] W2 demo 决策记录：晋升判据 + 生命周期 + gate 先于 packing 已落 [decisions/0003](../decisions/0003-w2-memory-distillation.md)（@research 复核后转已采纳，2026-11-01）；**AWM workflow 归纳迁移性未入本 demo**（需真实 T1 轨迹，拆为 W3+ 独立 spike，风险项见 §5）。

## 5. 风险与待验证项

- SEPM/CALM 均在 ALFWorld/WebArena/LongMemEval 等文本环境验证，**金融代码任务迁移性未知**（与 §12.1 对 AWM 的既有风险同款）——W2 demo 必须实测，不得以论文结论代替。
- CALM 的 learned gate 需 dev 集监督，泛化未证；第一版用 CALM-ZS 免训练均值门起步。
- CALM 原文正文与表 13 的污染鲁棒性数字不一致（正文 11.6 vs 表 −18.8/−16.8pp），本笔记采用表内数值，引用时注意。
- SPEM 仅摘要级，若 W2 demo 出现技能库检索效率问题再深读补档。
- **FactorMiner 补检 7 条采纳建议（2026-11-12，§6）**：正负知识对、检索键改状态诊断、propose 全局视角、Stage2.5 判据作 gate 输入（动作仍走人批）、A8 评估管线+准入双判据、公平比较协议、轨迹 τ 并 W6 账本——全部**文献级未落决策**，待 demo 证据后按 0003/0006 模式处理。

## 6. 补检：FactorMiner（2026-11-12 @user 点名加入）

- **触发与归档**：@user 2026-11-12 指令「[2602.14670v2#A2](https://arxiv.org/html/2602.14670v2#A2) 这篇论文加入研究和翻译」（非检索式命中）。`id_list` 回核题名一致；PDF 归档 [docs/papers/arXiv-2602.14670.pdf](../papers/README.md)（1,431,239 B / 12 页，pdfinfo+%%EOF 过闸，v2=2026-08-19 q-fin.TR）；**KDD '26 会议论文**（[DOI 10.1145/3770855.3818978](https://doi.org/10.1145/3770855.3818978)），非 preprint，但**全部实验数字为作者自报、无第三方复现**。
- **一句话贡献**：[FactorMiner](https://arxiv.org/abs/2602.14670)——把公式化因子挖掘封装为可调用 Agent Skill（60+ 类型化算子 + check_ic→check_correlation→admit 确定性验证管线）+ 结构化经验记忆（Psucc/Pfail 双份、F/E/R 三算子）+ Ralph Loop（retrieve→generate→evaluate→distill）的自演化 agent，评估走确定性代码防 LLM 指标幻觉。
- **关键数字（本机独立回抽 12/12 命中，行号=提取件 2602.14670.txt）**：默认准入 τ_IC=0.04、θ=0.5（L7555）；替换判据 IC≥0.10 且 ≥1.3×被替换者且唯一冲突（L7560）；消融有记忆 96 个高质量候选 60.0% yield vs 无记忆 32 个 20.0%（L7333/L7281）、拒绝率 55.2% vs 43.8%（L7287）；主结果 CSI500 IC 8.25%/ICIR 0.77 vs RF 2.68（L7188/L7182）；全库 110 因子平均非对角 |ρ|=0.203（L7131）；1,000 候选评估约 6 分钟 vs Pandas 约 70 分钟（L7417）；VWAP_Deviation 变体相关 0.82 被重分类 Pfail（L321）。
- **用户锚定 #A2 解析**：arXiv HTML 附录 id 编号为 A1–A4，**#A2 实为 Appendix B: End-to-End Signal Correlations**（非附录 A 的 A.2 小节）——检验 PatchTST/Chronos-2/LightGBM 三个端到端信号与 110 因子库的冗余：Avg|ρ| 分别 0.0365/0.0399/0.0146、单因子 max ≤0.23、三者两两 0.043/0.171/0.224（L7529/L7538）→ **互补非重复**。对本项目的用处：这是「因子库 vs ML/端到端信号」的**冗余性防御检查范式**——§8 A8 沉淀库与 §6.1 测评若引入 ML 选择器/端到端信号，可用同口径（Avg|ρ|/Max|ρ|/最近邻表）证明互补而非重复。
- **与本笔记主线的关系**：①W2 方向②「经验技能四环节」逐环节对应——获取（Formation 蒸馏）/表示（Mining State S+Structural P+Strategic I 三层 NL 模板）/调用（按「库诊断+最近拒绝原因」检索）/精炼（Evolution 合并丢弃）；**缺口**：其 skill 是人工构建算子库、不自演化，「获取→技能沉淀+版本哈希」这一跳没有，我方 §5.4 第 5 条原设计不被替代。②**金融域实证旁证**：AWM/ExpeL/SEPM/CALM 全在文本/导航环境，FactorMiner 是本候选池唯一量化场景实证，部分缓解 §5 风险项「金融迁移性」；但其记忆无生命周期状态机、无晋升 gate、无 TTL——CALM/SEPM 那套独有价值仍在。
- **方向结论（采纳 7 条，均文献级、待 demo 证据后按 0003/0006 模式落决策或随 W6+ 修订）**：① §5.4 经验蒸馏升级为**正负知识对**（每期同写 Psucc 与 Pfail+冲突证据，重分类不物理删除）；② §5.4/§5.1 记忆检索键从时间近因改为「当前状态诊断+最近否决原因」匹配；③ §6.2 propose 输入加全局库饱和度/拥挤度视角（Mining State S）；④ §6.2/§8 A5 采纳 Stage2.5 替换**判据**作 gate 输入——**替换动作仍走 §5.5 人批门，不照搬其自动生效**；⑤ §8 A8 采纳四段评估管线（fast IC→相关性→批内去重→全量验证）+ 准入双判据 + 禁止方向表（Table 10）作沉淀库 schema；⑥ §6.1 采纳公平比较协议（同准入规则/同评估引擎/等规模集合）；⑦ 轨迹 τ 结构化字段（formula/IC/ICIR/max ρ/准入-拒绝-替换结果）并入 W6 试验账本最小记录集，不另起炉灶。
- **不采纳**：自动替换不经审批（与 0005「批准方必须是人」冲突）；LLM=闭源 Gemini 3.0 Flash 且不披露 prompt（我方 goal_experiment 必须可复现）；无反方评审/版本回退/终态判定的循环终点；消融口径（|IC|>0.02、θ=0.85 与默认不一致）的 60%/20% 效应量不外推；「Correlation Red Sea」「概率测度收缩」等叙事概念不作结论引用。
- **存疑**：其 IC 为 |E[IC]| 绝对值口径，与我方带符号 IC **不可横向比**；无显著性检验/多种子方差/交易成本（作者自认留 future work）；表 4 稳健性只到 2026-03；Alpha101 基线被适配成每公式 10 变体取最优，引用基线数字须带此限定。
- **W7 交叉引用（不占 W7 主条目）**：Ralph Loop≈RDLoop 骨架、因子库准入/替换≈程序数据库 archive 的两条思想性佐证；W7 主候选仍为 RD-Agent(Q)/QuantAgent/AlphaEvolve。
- **归档与中译**：本补检节为主档（不单开笔记）；全文中译入 `docs/translations/papers/arXiv-2602.14670.md`（引用于本笔记），索引与终检随收尾提交。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

#### 补课：2610.14515 SEPM
**②推导链（原「无」→无证明，补判定链）**：grep 复核无定理/引理/证明；可补的是一条可执行判定链——检索 R(q)=TopK（BM25+向量，K=5，wb+wv=1，L130-147）；Dg=β(1−sim)+(1−β)(1−J_goal)，β=0.55、Dg>0.35 触发（L206、L465）；Dp=(节点动作失配+边对称差)/max(1,|V|+|E|)、Dp>0.40 触发（L210-213、L465）；状态冲突 Cs=存在异值合格证据，c≥0.70 才合格、按权威层级取最高（L217-224、L467-474）；晋升 Accept=G_safety∧G_state∧G_causal∧G_reproduction∧[u(S′)≥0]（L241-246），u_t=r_cand−r_base−λc、λ=1.0、含失败 trial 的均值、无 trial 记 −∞（L489-493），阈值 safety 0.50/causal 0.65/最少复现 1 次（L495）；版本摘要 min(1,0.4c+0.3·nq/max(m,nq)+0.3(1−r_safety))（L499-501）。**缺环：全是阈值与定义式，无证明、无阈值选取依据。**
**③统计口径（原「薄」）**：单跑单种子——「Each task condition pair is evaluated once with base seed 0」（L537），无重复/CI/显著性；规模 ALFWorld 134（≤30 actions）/WebArena 812/OfficeBench 300（93+95+112）/MultiAgentBench 每环境 100、≤3 iterations（L521、L533）；聚合=三基准无权算术均值、MAB 的 TS/CS 不入均值（L537-539）；主结果 89.55/38.30/54.67（AutoGen）与 68.66/29.80/47.33（DyLAN），对无记忆 +29.85/+25.86/+13.00（L263-276）；对最强对手 +3.73/+8.00/+4.67 与 +2.99/+4.31/+4.66（L287）；均值 37.94→60.84、33.99→48.60（L288）；消融 blackboard +9.70/+15.27/+3.33、再加 memory +17.17/+6.28/+0.33、再加 alignment 的 OfficeBench +9.34（L317-318）；textual SOP 对照 −17.16/−8.13/−12.34（L321、L344）；交互项 I=sBMA−sBM−sBA+sB=−9.71/−2.46/+3.34（L551-564），自陈「descriptive ... one run per condition」（L566）；成本 5.2M token/134 任务、token +18.2% 换 +29.85pp、比 Generative/G-Memory 省 7.1%/8.8%（L348），五法 4.4/5.6/4.8/5.7/5.2M（L540）；12 端点敏感性极差 35.82/28.70/22.00pp（L296）。
**⑤局限（原「薄」）**：自陈仅一段——DAG 只适用 workflow-oriented collaboration，开放式/迭代协调不覆盖，「richer temporal and dependency representations is a natural extension」（L353）；伦理声明承认「may inherit biases, unsafe behavior, and factual errors」且记忆与对齐「should not be interpreted as guarantees of safety or correctness」（L363）；实现发布仍为将来时「will publicly release」（L367）。**关键缺环**：状态解析「does not implement global temporal reasoning or a time-to-live policy」（L476）——W2 已采纳的 TTL 第二触发通道论文自身不提供；单跑无方差（L537）；goal-consistency judge 与主执行同为 gpt-5-mini（L276），无替代 judge 对照；模型敏感性 35.82pp（L296）说明收益强依赖 backbone。

#### 补课：2610.34724 HaMo
**①形式化（原「薄」）**：经验卡 c_i=(g_i,o_i^0,z_i)（式(1)，L58）；阶段记忆 M_t=M_{t−1}∪C_t（式(2)，L74）；retrieval-coverage 选择=leave-one-out top-3 N₃(i)（L78）→反查 R_j={i|j∈N₃(i)}、n_hits(j)=|R_j|（式(3)(4)，L78-80）→覆盖集 F(S)=∪R_j、边际 Δ(j|S)=R_j\∪_{s∈S}R_s（式(5)(6)，L84），贪心取最大边际至 0，coverage-saturation 曲线拐点定阶段预算 N_t*（L84-86、L276）；训练集 B_t=A_t∪B_t^old（式(7)，L89）；体验条件化行为克隆 L_t(θ)=−(1/|B_t|)ΣΣlog π_θ(a_{i,k}|g_i,o_i^0,h_{i,k},E_i)（式(8)，L91）；θ_t=θ_{t−1}、W_t=W_0+ΔW(θ_t)（式(9)(10)，L95）；推理 E=Retrieve((g,o⁰),M_t)、a_k∼π_θ(·|g,o⁰,h_k,E)（式(11)(12)，L99-101）。
**②推导链（原「无」→无推导可补）**：无定理/引理/证明；贪心只给「lazy priority-queue updates to avoid recomputing the marginal coverage」（L84），无近似比或最优性说明；KneePoint(q) 仅作子程序名出现、无判据定义（L276）——属缺环，不是可补的推导。
**③统计口径（原「薄」）**：口径=原生分 0–100（ScienceWorld 记 task-progress、ALFWorld 记成功率、WebShop 记 reward 保留部分分），每 episode 50 turns、推理温度 0.7、3 epochs、lr 2×10⁻⁴、LoRA r=16/α=32、backbone 冻结（L113、L286-292）；within-domain 8B 38.13→60.49（四阶段均值 52.22）、14B 38.61→61.15（均值 53.09），比 Base+Harness 高 13.88/12.44，终局比 Base 高 22.94/21.20（L135）；跨域 S→A→W 终局 52.43/66.79/59.64，比 Base +14.88/+22.26/+13.96、比最强非 HaMo 基线 +13.02/+19.71/+5.16（L137）；遗忘对照 AgentTuning 26.24→3.13、ETO 20.16→3.20（L138-139）；消融 Model only 首段 53.98/73.72 后跌至 24.57（−29.41），HaMo 终局 52.43 高 27.86，但 Model only 终局 ALFWorld 69.34>HaMo 66.79（L152）；顺序消融总分 178.86/188.41/181.94、W→S→A 首域 55.19→47.42（L172-173、L213）。**原文未报告**：种子、重复次数、CI/显著性——作者自陈「Repeated runs and longer task streams could assess variability and persistent forgetting」（L234）。
**④benchmark 构造（原「薄」）**：三纯文本文本基准 ScienceWorld/ALFWorld/WebShop（L109）；within-domain=ScienceWorld 训练集切 4 个样本互斥且覆盖全部任务类型的等分子集，每阶段进一个、每阶段后评全测试集（L109、L123）；cross-domain 主序 S→A→W，顺序消融另加 A→W→S、W→S→A（L109）；基线 Base / Base+Harness / AgentTuning / ETO / Harness only / Model only，Qwen3-8B、14B（within），1.7B/4B/8B（scale）（L110-111、L215）；每阶段训练 anchor+replay，首阶段 replay 为空（L296）。**缺环**：未给各数据集任务数与训练样本量，无防泄漏/污染说明；replay、anchor selection、experience conditioning 三者「does not separately identify the contributions」（L170）；温度未消融（L294、L300）；memory release 选项「This option is disabled in all reported experiments」（L99）。
**⑤局限（原「薄」）**：自陈「does not fully prevent catastrophic forgetting ... the degree of retention depends on the domain sequence」（L228）；Future Work 承认缺 replay/anchor/条件化/温度的受控消融、缺重复跑与更长流、缺端到端成本测量、仅文本基准（L234）；另两处不可归因自陈：Model only 对比「does not separately identify the contributions of anchor selection, replay, and experience conditioning」（L170）、案例「without isolating the contributions of retrieved guidance and parameter adaptation」（L220），且「We do not attribute the reported gains specifically to temperature, since a temperature ablation is not included」（L294、L300）。

#### 补课：2610.38573 CALM
**②推导链（原「无」→无推导可补）**：无定理/证明；可补判定链——细胞 m_i=(c,E,a,ρ,s)、a=(κ,τ,π,U,Ω)（式(1)，L76-79）；信号 S_i=min(1,0.55·min(1,n_i/3)+0.45·ī_c)（式(12)，L467）、C_i=0/1/max conf（式(13)，L469）、D_i=min(1,D_i+0.4d_ji)（式(14)，L471）；状态机 CANDIDATE→ACTIVE（用户直述或 conf≥0.60）→STABLE（≥2 条证据或 conf≥0.80），强冲突 f_conf≥0.75 触发 SUPERSEDED 且有效性封顶 0.15（L473、L488、L492-494）；D_i≥0.70 转验证、d_ji≥0.80 使依赖方 STALE（L471）；归档需无访问+utility<0.45+freshness≤0.35（L488）；gating x=[ζ,V,ψ,1−R]（式(4)，L133），F_zs=四特征均值、θ_zs=0.50（式(18)(19)，L512-514），F_learn=σ(f_φ(x))、θ=0.50（式(20)(21)，L518-523），g=h·I[F≥θ]（式(6)，L142）。**缺环：全部为规则与阈值，无证明、无阈值来源；作者自陈「no calibrated probability or learned pairwise relation model is assumed」（L494）。**
**③统计口径（原「薄」）**：固定种子 42 用于候选采样、污染注入与门训练（L588）；检索固定 top-48 且候选集缓存、全方法共用（L572-574）；LongMemEval-S 500 题（70/30/56/78/133/133）、LoCoMo 1,986 题只报非对抗 1,540（841/282/96/321），446 对抗题剔除（L550、L558、L533-534）；ACC=100·ΣI_q/|Q|（式(25)，L598），EMB/UMR/CL 为语料级 micro 平均（式(26)-(28)，L601-605），Hit/FullHit/AvgRecall 为题级 macro 平均（式(29)-(31)，L615），三阶段覆盖 100/94.80/97.99→100/94.60/97.84→100/93.00/97.18、PHA 79.6（L590-596）；门=单隐层 MLP+GELU+加权 BCE、θ=0.50、训练对来自与评测按 user/question 不相交的 dev 集（L630、L536）；注入 0→50%：CALM 79.8→72.8（−7.0）、Relevance-Only 75.4→56.6、w/o Stage III 74.0→57.2（L691-693）。**正文与表 13 算术不符（W2 已记前一处，后一处亦不符）**：正文写「11.6 and 16.8 points」（L682）与「widens ... to 9.0 and 15.6」（L695），按表算应为 18.8/16.8 与 16.2/15.6；成本 CALM 79.60%/3971 token/总时延 12.84s 对 CALM-ZS 76.60%/12.00s、EverMemOS 66.40%/61.65s（L293-295、L337）；预算 512/1024/2048/Full 下 CALM 39.20/60.20/74.60/79.60 对 CALM-ZS 38.00/58.40/69.80/76.60（L711-715）。**原文未报告**：重复次数、方差、CI/显著性（单种子单跑）。
**④benchmark 构造（原标「有」实为「薄」→补）**：数据集 LongMemEval-S（500 题六类）+ LoCoMo（10 段长对话 1,986 题，报 1,540 非对抗）（L156-158、L550、L558）；三答案模型 Qwen3-30B-A3B-Instruct-2507 / GPT-4.1-mini / GPT-4o-mini，Qwen 输出由 qwen-turbo 判分、GPT 由对应模型判分，且「the evaluator is not given the identity of the evaluated method」（L162-164、L584）；基线 Mem0/MemOS/EverMemOS/LightMem，用官方实现并保留各自原生记忆与检索管线，「We do not replace baseline retrievers with the CALM retriever」（L158-159、L562）；消融协议=同缓存候选/同提示/同解码/同记忆 token 预算（L634、L576），另有严格匹配对照 Hard Filter+Relevance 76.00 / +Validity-Rerank 78.00 / +Learned Rerank 78.40 对 CALM 79.60（表 12，L650-656），用于分离硬过滤/排序/阈值准入三效应（L666-674）；简单基线 Temporal-Filter 74.40、Recency-Rerank 75.60、Validity-Rerank 77.20（L236-239）；历史重构=同链 current/historical 配对双问型、四策略 Keep-All/Latest-Only/Relevance-Only/CALM，CALM 领先最强基线 3.71/9.26pp（L705、L323）；预算档 512/1024/2048/Full 且 gate 先于 packing（L709、L721）。**缺环**：剔除 446 对抗题后 LoCoMo 口径与公开榜不可比；判分用 LLM 而无人工一致率；未报门训练集规模与 dev 集题量。

#### 补课：2602.14670 FactorMiner
**②推导链（原「无」→无推导可补）**：grep 复核全文无 theorem/lemma/proof，**无可补的证明或界**；可核的只有定义式与规则链——α:D→s_t（式(1)，L136）、IC_t(α)=Corr(rank s_t, rank r_{t+1})、ICIR=μ(IC_t)/σ(IC_t)（L141-143）、ρ(α,β)=|T|⁻¹Σ_t Corr(rank s_t(α), s_t(β))（式(3)，L145）、库目标 L*=arg max ΣΦ(α) s.t. |ρ(α_i,α_j)|<θ（式(4)，L145-147）、状态 S_t=(L_t,M_t) 与 α∼π(α|m_t)、m_t=R(M_t,L_t)（式(5)，L150-152）、M_{t+1}=Ψ(M_t,τ_t)（式(6)，L156）、Formation/Evolution/Retrieval 三算子 F/E/R（式(7)(8)(9)，L173-175）；Algorithm 1 的 Stage 2.5 替换判据 |ρ(α,g★)|≥θ ∧ max_{g≠g★}|ρ(α,g)|<θ ∧ Φ(α)≥Φ(g★)+Δ（L200），Stage 1 |IC|≥τ_IC、Stage 2 max_{g∈L}|ρ|<θ、Stage 3 批内 ρ<θ、Stage 4 全量验证（L196-200）。**缺环（如实标）**：L154 称记忆「induce a probability measure contraction over the program space P」属无证明主张；θ、τ_IC、Δ 等阈值无推导依据——阈值数值与统计面本笔记 §6 已记，此处不重复。

### 自检降级补遗（G5）

#### 补课：2610.14515 SEPM · benchmark 构造

- **数据集（四套件）**：ALFWorld 134 题、每题至多 30 动作（L1493 "We evaluate 134 tasks ... maximum of 30 actions per task"）；WebArena 812 题，走 BrowserGym 动作接口 + accessibility-tree 观测（L1496）；OfficeBench 全部 300 题 = 93 单应用 / 95 双应用 / 112 三应用（L1500）；补充 MultiAgentBench 的 coding/research/database 各 100 题（L1574）。
- **任务构造与切分**：**无 train/test 切分**——任务按 adapter 选定顺序全量顺序执行，环境题间重置而记忆跨题保留（L1494-1495 "resets between tasks, while the memory mechanism retains experience across the evaluated sequence"）；ALFWorld 案种子 `si = sbase × 1000003 + i`（L1487）；每次条件跑从空过程池起步、同条件共享 SQLite 库、条件间库路径隔离（L1477-1479），检索取 K=5 条兼容过程（L1483）。
- **基线集**：5 条件（no added memory / Generative Agents / MetaGPT / G-Memory / SEPM）× 2 宿主（AutoGen、DyLAN）= 六设置（L1463-1464），规划-执行-记忆模型与 goal-consistency judge 统一 gpt-5-mini（L1465）；六设置 SEPM 全第一（L877 "highest observed task score in all six benchmark settings"）；文本 SOP 对照保留全部其余机制、仅把显式图对象换成文本引用（L1469-1472）。
- **聚合与重复**：每题-条件只评一次、base seed 0（L1585），主图取三基准分数**无权算术平均**，MultiAgentBench TS/CS 单列不入该均值（L1588、L1590-1591）——单 seed 单跑、无方差与显著性，补强时只能引其点估计。
