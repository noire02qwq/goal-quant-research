# W6：自进化与递归自我改进（RSI）

> 状态：定稿 ｜ 检索日期：2026-11-18 ｜ 专题来源：@user 点名「自进化（RSI）主流论文+新论文，未研究过的翻译研究」。W1–W5 五主题未覆盖 RSI 专题（IN4 自进化此前只有 demo 层落地），本周补文献面。

## 1. 检索式与日期

- 检索日期：2026-11-18（arXiv 直连可用；检索工具返回摘要+核心章文本）
- 检索式：
  - `self-evolving agents survey arxiv 递归自我改进 RSI recursive self-improvement`
  - `arxiv 2611 self-evolving agent self-improvement code generation`（近两周新论文）
- 检索工具与局限：搜索引擎摘要级为主；两篇核心（2607.07663 / 2611.23068）已补抓全文精读核心章；2611.23068 无 HTML 版按 PDF 文本层精读 §1–§4。

## 2. 入选论文（6 精读/详摘 + 5 摘要级）

| 论文 | 一句话贡献（中文译要） | 与本项目的关系 | 精读状态 |
|---|---|---|---|
| **A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve**（arXiv 2507.21046v4，清华 Gao 等，2026-01 修订） | 自进化 agent 统一形式化：系统 Π=(拓扑 Γ, 模型 ψ, 上下文 C, 工具 W)，自进化策略 = 变换 f(Π,τ,r)=Π′（依轨迹 τ 与内外反馈 r）；按「进化什么（prompt/记忆/工具/权重）×何时（test-time/pre-test）」全谱分类 | 给 IN4 自进化第一版一个可引用的形式化锚：我们的记忆沉淀+目标改写 v2 = 对 C（上下文/记忆）与 Γ 的 L2 级变换 | 摘要+形式化定义级（全文 PDF 已入库）；补课块（汇编档） |
| **Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops**（arXiv 2607.07663v2，2026-07） | 1250 篇综述（2024–2026）；两轴分类：改进对象（部署行为/权重/评估器/研究过程本身）×闭环程度（HITL→全闭环）；核心论断——**验证层级**（形式验证器＞执行反馈＞learned judge＞内在信号），自改进强度沿层级分布是综述作者的定性观察（原文自注「a qualitative pattern we observe throughout the corpus, not a measured law」，L726），不是测得的规律；Mirror Loop 实验（2510.21861）：无外部反馈十轮自评每轮信息量 ΔI 降 55%，第 3 轮插入一次外部验证后回升 28%（原文 L219-221、L230-232） | **方向结论主依据**：我们报告门（机器强制 τ_b/回撤/成本，0006）= 执行反馈档（第二级），高于 learned judge；审批（IN5 人判）对应「研究方向设定留在环外」——设计与文献层级一致 | 核心章精读（§5.2 验证层级 + §3.5 harness 自进化 + 摘要）；补课块（汇编档） |
| **The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements**（arXiv 2611.23068，上科大+字节，2026-11-17，三天前） | 1030 次独立进化跑/210 万测试轨迹/1000 万 LLM 调用：**进化瓶颈在可靠识别改进而非提出改进**——候选级选择≈抛硬币（P2），误差逐轮复利（P3）；方法级边际（中位 3.4pp）小于同法两次独立跑之差，已发表排名多半靠运气；大增益审计：对释放产物与作者自进化产物逐条审计，单句规则复现中位 90% 增益，规则通常走评测捷径（pdftotext 口径 L310-317） | **对 US7 单轮迭代走查的直接校准**：两版对比若真差异低于评测分辨率则选择退化随机——支持「两版同门+同 fixture 对比」（我们 τ_b 多 seed 两档=降 σ² 手段）；结论「提高反馈分辨率与更强的进化算法同等重要」正是报告门存在的文献依据 | §1–§4 精读（PDF 文本层）；补课块 G3-9 |
| **Can Coding Agents Sustain Continual Evolution without Forgetting?**（arXiv 2611.03219，清华 THU-Agent，2026-11） | 持续 harness 进化实证：后续数据集进化显著摧毁先前能力——SWE-Bench 94.0% 经 FeatureBench 五轮进化跌至 32.0%（相对 -66%）；灾难性遗忘是 harness 自进化主要风险 | 支持既有纪律：code_version 版本化可回滚 + backtest 既有用例零红 + 应用走审批（得新失旧需人判）——「单轮、走查式、经审批」的保守口径有文献背书 | 摘要级（详摘） |
| **Self-Improvement Memory Enables Continual Recursive Self-Improvement（SIM/CRSI）**（arXiv 2611.18856，2026-11） | 自改进记忆：按「复发问题」分组编辑，记录 rationale+预测结果+观察结果+评估上下文；十对配对编码续跑平均 +2.36pp（p=0.003，95% CI [1.05, 3.68]）胜 harness-only 续跑；只来自编码域，不能写成跨数据集/跨模型的平均效应 | 与 memory_lifecycle（IN4 记忆蒸馏）同构；**可采纳字段建议**：蒸馏条目补「预测 vs 观察」成对字段，使经验可被后续验证 | 摘要级（详摘）；补课块×2 |
| **Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses**（arXiv 2611.22299，2026-11） | 自改进 harness 统一框架：四可编辑组件（上下文/控制/动作接口/验证恢复）×四阶段环（诊断→提案→验证过滤→部署路由）；模块化门控更新的搜索成本约为全量重写的十分之一（46.7k 对 451.6k tok/任务）且零样本迁移更好（37.5% 对 30.0%），同模型成功率持平略低（40.0% 对 42.5%，40 题差 1 题）；防 prompt 膨胀/基准博弈/**评估器篡改**（评分器只读隔离于沙箱外） | 评估器篡改防御与审批 digest（sha256 规范化）+consume 原子性同族；「模块化更新+验证门」与 static_scan+报告门+单轮迭代架构同构 | 摘要级（详摘）；补课块 G3-10 |
| Evaluation-Free RSI for Coding Agents（Elite）（arXiv 2611.21056，2026-11-16） | 免下游评测的自改进：探索后整合互补机制而非择优单一子嗣；SWE-bench Pro 60→85.6（DGM 86.7/HGM 88.3）但零候选任务评估、快 8.8×/3.2× | 与量化场景远（我们依赖回测=执行反馈，属更高验证层级，不采纳免评估路线） | 摘要级（详摘）；补课块 |
| EvoCodeAgent（arXiv 2611.06328） | 架构-代码协同进化+经验引导修复： evolving state + 工具落地验证证据 + 可复用修复经验抽象 | 「修复经验抽象为可复用知识」与蒸馏同向 | 摘要级（详摘）；补课块 |
| Evolver（arXiv 2611.07595） | 探索轨迹转化为进化能力（经验条件化执行，Claude Code 上验证）；原文自限只测历史经验复用、不测对未见任务的泛化 | 要点见补课块与成果提取笔记第 12 章 | 摘要级（详摘）；补课块 |
| Beneath the Surface（arXiv 2611.07624） | harness 进化深检：16 个进化 agent 全部「得新失旧」；可靠性升 5.2pp 可能伴随丢 10 个原覆盖任务；多数可靠性增益提高部署成本 | 与 2611.03219 互证遗忘+成本面 | 摘要级（详摘）；补课块 |
| Diving into Reliable Self-Evolving Agents: A Survey（腾讯混元、浙江大学、北京大学、清华大学；Preprints.org 202609.0913，PDF 已入库） | L0–L4 五级自进化分级（输出级→模型级→脚手架级→改进器级→判据级）；**RSI 结构性起点在 L3**（改写自身改进机制），L4 改判据；可靠自进化要求证据在更新边界之外 | 定位锚：我们第一版=L2 脚手架级（记忆/计划/目标改写），**L3+ 不碰**——与 Non-Goals「多轮自主优化留 Phase2」的边界划分一致 | 摘要级（project page 分级框架）；补课块（汇编档） |

## 3. 方向结论

- **采纳（设计已被文献佐证，原位加强）**：
  1. **验证层级定位**（2607.07663）：报告门=执行反馈档（测试/回测属第二级），审批=人类判断在环外。项目「机器门 + 人判应用」的双出口设计与层级完全同构，不改。
  2. **单轮保守口径**（2611.03219 + 2611.07624）：持续进化会灾难性遗忘（94→32）且「得新失旧」是普遍模式——「单轮、走查式、经审批、版本可回滚」维持，Phase2 多轮自主循环的 Non-Goals 边界获得实证背书。
  3. **对比报告分辨率意识**（2611.23068）：US7 两版对比需注明分辨率下限——真差异小于评测噪声时「分数涨≠产物更好」。建议迭代对比区固定展示两版差值与（若可得）多样本方差提示，禁以单跑差异宣称改进。
- **改造（有落点的增量建议）**：
  1. **SIM 字段**（2611.18856）：memory_lifecycle 蒸馏条目建议补「预测结果 vs 观察结果」成对字段（v1.1 候选，不改动 W2 基线）。
  2. **评估器隔离自查**（2611.22299）：确认回测 fixture/报告门代码不在 agent 可写面（现状：报告门在服务端 report.py、审批 digest 服务端生成——已满足；写进决策记录防退化）。
- **不采纳**：
  1. **免评估进化路线**（2611.21056 Elite）：量化场景的验证锚就是回测执行反馈（层级更高更可靠），放弃评测等于降档，与 0006 报告门冲突。
  2. **L3+ 自改写改进器**（Diving survey 分级）：本项目目标是可审批的长程目标执行，不是开放式 RSI——L3 以上属 Phase2+ 另立 PRD 范围。

## 4. 对设计文档的修订

- [ ] brief-plan.md §12.1 增补 W6 行（自进化/RSI 专题，检索式+11 篇清单）——待 @research 落笔
- [ ] 决策记录建议：`docs/decisions/` 新增「自进化第一版=L2 级定位与 L3+ 边界（文献背书：L0–L4 分级 + 94→32 遗忘实证）」——待 @research 立项
- [ ] US7 对比区分辨率提示（v1.1 候选，随迭代走查后续任务）——待排期

## 5. 风险与待验证项

- 2507.21046 与 Diving survey 两篇原为**摘要/定义级**，分类细节未逐章核过（2026-11-30 起有补课块与逐篇成果提取）——引用时只引 2507.21046 的形式化定义与 Diving survey 的 L0–L4 分级框架，不引未核细节（规范 §3）。L0–L4 分级只出自 Diving survey（L29-30、L631-638），2507.21046 全文没有这套分级；Diving 自注该约定「is not field-wide and neither establishes improvement nor implies accelerating gains」（L855），只引作定位框架。
- 2611 系列均为近两周新论文，未经时间检验；Resolution Hypothesis 数据量最大（10M 调用）但其「单句复现 90%」审计对象是 GEPA/SkillOpt-Lite 释放产物与作者自己进化的产物（L312-313），不只依赖释放产物，泛化性待看社区复现。
- 本笔记检索面偏 agent/harness 侧；RSI 的权重侧（self-reward RL、自蒸馏）与理论侧（Gödel machine 谱系）仅经 2607.07663 转述，未直接精读原始文献——若后续要引用 Gödel machine 形式化需补 Schmidhuber 2003 原文。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

#### 补课：2611.18856 SIM/CRSI
**①形式化（原「薄」）**：设定 σ=(M,X)，X_evo⊥X_eval，只有 evolve 集反馈可用于提案、选择、更新 SIM 与停机（L123）；一轮 C_t=P(H_t,F_t,D_t)、H_{t+1}=S(H_t,F_t,C_t,F_t^C)，无候选被接受则 H_{t+1}=H_t（式(1)，L125-128）；连续设定 cross-dataset（X_S≠X_T、M_S=M_T）与 cross-model（M_S≠M_T、X_S=X_T），改进量=J(终)−J(起)（L130）；SIM 条目 m_i=c_i,[(a_ij,o_ij,p_ij)]_j，a=修改与理由、o=预测与观察结果、p=来源(domain,benchmark,policy,round)，且「Predictions ... are recorded before evaluation and checked afterward」（式(2)，L150-158）；记忆条件化后 C_t=P(…;M_t)、H_{t+1}=S(…;M_t)、M_{t+1}=U(M_t,e_t)（式(3)，L162-165）；四条件 Cold Start(H₀,∅)/Harness Transfer(H_S,∅)/Problem-Only(H_S,M_S^c)/Full SIM(H_S,M_S) 同策略、任务、轮数与候选预算，但起点不同：Cold Start 从种子 H₀ 起，另三个迁移条件从 H_S 起（L165-167、L190；pdftotext 口径 L356-362。2026-12-02 校正，原写「同起点」有误）；条目按 root-cause 文本确定性合并、无相似度模型（L730），记录为单 JSON 文件（L747-754）。
**②推导链（原「无」→无推导可补）**：无定理/证明/界；只有记分式——pass@1=(100/n)Σ_iΣ_r y_ir/5（式(4)，L583-589）、文本分类 accuracy=100/(5n_q)ΣΣy_ir（式(5)，L613）、workspace 三基准等权 (1/3)Σ_b S_b（式(6)，L623）；配对检验属 ③（本笔记已「有」）。**缺环**：贪心选择、记忆更新 U 与「根因匹配」均无正确性论证——匹配由 proposer 自判、无独立相似度模型（L730）。
**④benchmark 构造（原「薄」）**：四域迁移 TB2.1→TB4（coding）、3 数据集→8 数据集（text cls，目标八集均「absent from source RSI」）、Harvey LAB→JobBench+GDPval+APEX-Agents（workspace，等权均值）、EngDesign→Frontier-Eng（engineering，冻结 verifier、medal 1.00/0.67/0.33，不使用 LLM judge）（L567-570、L617-631）；切分「split uniformly at random ... without stratification by category, difficulty, or source dataset」为等半、奇数时 evolve 取偶数，切后不删任务（L575）；只有 evolve 分数与轨迹进优化器，held-out 不回传（L577）；规模（表 4）TB2.1 89=44/45、TB4 66=33/33、text cls 412 例与 1,000 例、workspace 160/220/480/merged 765、engineering 67/47，均 5 rollouts/任务（L596-599）；预算 N=10 轮、k=5 候选/轮，coding 一轮约 4h（1.7h 评测+34min 采样）（L647-649）；种子 AHE/Terminus-2、NoMemory/FewShotAll、ReAct+MCP（L188、L655-661）；防泄漏：Frontier-Eng 与 EngDesign 重叠 7 子题记 0 分但留分母（L633）。**缺环**：workspace 统一用 Gemini 3.8 Flash 作 judge（「differs from RRSI's mixed judge configurations」，L617），无人工一致性核验；除 coding 配对外每条件仅一跑（L690）。
**⑤局限（原「薄」）**：自陈「Within our compute budget, independent RSI repetitions focus on coding; the other domains are evaluated with one run per condition」（L385）；只测「compatible harness interfaces」、固定优化器的 planning/search、「evaluate SIM as a complete procedure」（不能归因子部件，L385）；未来「more repeated runs and longer transition sequences」（L387）；伦理声明承认「A self-modifying harness could satisfy an evaluator without solving the intended task」与「Workspace scores may also reflect biases of the LLM judge」（L391）；共享 harness 实验「Each procedure is run once ... small differences do not establish statistical equivalence or a ranking for each model」（L722）。

### G3-9｜The Resolution Hypothesis（2611.23068，W6）｜补②（锚点：W6 §2 该行后）
- **②推导链：薄 → 有**。§3.1 形式化 `Ŷ(A)=Y(A)+ε`、`Y(A)=E[Ŷ|A]`，按全方差定律 `Var(Ŷ)=E_A Var(Ŷ|A)+Var_A E[Ŷ|A]` 分出 σ²（评测噪声）与 τ²（跑间真实质量方差）（L73–77）；推论：单件增益受 σ² 限制，两方法之差受 τ²+σ² 限制（L77）。式(2) 检验力样本量 `N≥2(z_{1−α/2}+z_{1−β})²(τ²+σ²)/Δ²`（α=0.05、power 80%，L101–105），据中位边际 3.4 pp 算出需 5/10/19/23 跑（Terminal-Bench 下四分位边际需 181 跑，L105）。由假设导出三条可检验预测 P1–P3（L62）：P1 提案非瓶颈（Quality@K 49.2%@K=1 → 61.8%@K=100，L148）；P2 选择≈随机（执行分择优 49.7% vs 50%、秩相关 0.054、原生双 rollout 算子 48.6%，L201）；P3 误差复利（终轮噪声修正 τ̂² 达 4.2–24.5 pp²，每轮噪声选择即 τ₀²=0 的随机游走，L215）。

> 行号对照（2026-12-02 补）：本块行号为 PDF 抽取文本行号。换成 `pdftotext -enc UTF-8` 口径（CONVENTIONS §3.x）后，式(1) 在 L196-217、式(2) 在 L279-291、P1 的 Quality@K 在 L470-473、P2 在 L616-627、P3 在 L658-661，数值一致。

### G3-10｜Harnesses That Improve Themselves（2611.22299，W6）｜补①②③④⑤（锚点：W6 §2 该行后）
- **①问题形式化：薄 → 有**。式(1) 受约束优化 `max_{h∈H} E_{x∼D,τ∼P(·|x;M_θ,h)} R_x(τ)` s.t. `E[C(τ)]≤B_tok`、`G_val(h,h₀)=1`（L70–76）：h₀ 为起始 harness、B_tok 为单任务 token 上限、G_val 为 Stage-3 验收门（改动路径须实际执行 + held-out 不回退）；模块演化=对 `h_k∈{ctx,ctrl,act,ver}` 的块坐标更新再冲突合并（L76）。四可编辑组件 × 四阶段环（诊断→提案→验证过滤→部署路由）定义见 L66–68 与 Fig.1（L52–54）。
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。式(1) 是形式化目标而非证明，全文无 theorem/lemma/proof、无收敛性或界。
- **③统计口径：薄 → 有**。SWE-bench Lite 60 个已验证 Python 修 bug 任务：sympy 40 个拆 dev N=12 / val N=8 / held-out ID N=20，django 20 个作跨仓 OOD N=20（L200、L218）；单 commit 干净沙箱、剥 git 历史、外部在 held-out 上打分（L200）；全部方法从同一 142 行 seed harness 起步（L200）；Part A 冻结 Gemini 3.8 Flash 作任务 agent、Gemini 4 Carbon 作共享外部优化器，Part B 零样本迁移 Gemini 4 Argon（L200、L218）；Stage-3 运行时 token 上限 110.0k、搜索上限 100 rollouts、每个可编辑单元只评 1 个候选（L223、L234）。**结果以 x/40 计数 + 平均 token 报告，无 CI、无显著性检验、无多 seed**（Table IV，L220–234）：seed Pass@1 5.0%(2/40)、Prompt-Only 2.5%(1/40)、Unconstrained Rewrite 42.5%(17/40) 但 451.6k tok/task、Modular Gated 40.0%(16/40) 且 46.7k tok/task、0% 未验证退出（L224–228）；Argon 迁移 10.0→15.0→30.0→37.5%（L229–232）；28 turn 无压缩成本近 4×、单 rollout 2.8M tok（L202）；回本 `<100 deployment tasks`（L208）。
- **④benchmark 构造：薄 → 有**。同 seed 起跑 + 五基线（Pass@1 / Best-of-3 / Prompt-Only Reflection / Unconstrained Full-Harness Rewrite / Modular Gated Evolution）+ 双 part（同模型演化 vs 跨模型零样本迁移）（L200）。另有 Table I 把 15+ 个已发表自改进系统映射到四阶段框架（L84–123）、Table II 五类故障模式（L183–188）、Table III 安全边界与三条报告标准——分 search/val/held-out 集、分搜索成本与运行成本、多模型族 + compute-matched baseline（L189–196）。
- **⑤局限：薄 → 有**。无独立 Limitations 章，局限分布于：§VI 五类故障模式（prompt bloat、tool overload、模块冲突、基准作弊、评估器篡改，L181–188）；§VIII 四个 open directions（权重-harness 联合适配、环境漂移下的终身适应、自修改代码的可验证安全保证、动态无污染基准，L213–245）；§V 跨模型秩反转与成本回本条件（L169–175）。实验自限：60 任务、仅 sympy/django 两仓、无 CI/多 seed、Part A 单一冻结任务模型（L200、L218）。

### 自检降级补遗（G5）

#### 补课：2611.18856 SIM/CRSI · 统计口径

- **指标定义**：编码域报 pass@1，`pass@1 = 100·(1/n)Σᵢ(1/5)Σᵣ yᵢᵣ`，yᵢᵣ∈{0,1} 为第 r 次 rollout 是否过任务自带 verifier（L1686-1693 "We report pass@1, estimated from the binary outcome of each task rollout"）；基础设施失败的 rollout 留在分母、记 0 分（L1704-1705）。
- **切分与反馈隔离**：任务/样本均匀随机对半分为 evolve 与 held-out，不按类别难度分层，两集不相交且切分后不从分母移除任何任务或 rollout（L1665-1672）；只有 evolve 集分数与轨迹可用于提案、选择、SIM 更新与停机，held-out 分数与轨迹**不回传优化 agent**（L1673-1677）；两集各每题 5 rollout、跨条件匹配（L1678-1681；Table 4 caption L1810-1811 "split uniformly at random into approximately equal halves, with five nominal rollouts per task"）。
- **聚合**：各基准先折算 0-100 再取**等权均值**（L1864-1866），workspace 三个目标各占 1/3、与题量/判据数无关（L1887-1888）；模型间平均等权（L2056-2058）。
- **种子与检验**：主跨数据集与 Opus→Gemini 条件各**只跑 1 次完整 RSI**，明示"reported descriptively"（L2015-2016、L2019-2020）；配对编码研究 = Terminus-2 源 RSI 独立重复 10 次，每次由同一 evolved harness 初始化 with/without SIM 两条目标续跑，配对内起始 harness、策略、基准、轮次与候选预算全同（L926-928），**独立源 run 即分析单元**（L929）。结果：10 对中 9 对 SIM 胜（1 对 No SIM 高 0.61 分，L930-932），均值 +2.36，95% CI [1.05, 3.68]，双侧配对 t(9)=4.06、p=0.003；双侧符号秩 p=0.006（并列取平均秩、枚举全部 210 个符号分配，L2021-2023）；配对标准化效应 dz=1.28（L934-935）。


---

## 补课批 P1（2026-11-30，差距表清零段：P1 全量 + P2 尾批 + 汇编档，@research）

> 口径：只补差距表标「无/薄」面（含自检新降级），原正文未动；行号 = **pdftotext -enc UTF-8 抽取文本全局行号**（CONVENTIONS §3.x 新口径，跨仓可对拍）；汇编档按裁⑦（对拍对到综述表即算、标二手）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

#### 补课：2610.26995 SPEM
**①问题形式化（原「无」）**：原子技能记忆 M_a={s_i}，s_i=(d_i,e_i,σ_i)，σ_i=使用频次/成功率/执行成本（式(1)-(2)，L157-165）；Skill-DAG 记忆 G_j=(V_j,E_j,e_j,m_j)（式(4)，L288）；模板检索 C_d(q)={G_j∈M_d | sim(e_q,e_j)≥τ}（式(5)，L300）；原子候选 TopK（式(6)，L304-310）；候选图 G_q=(V_q,E_q,R)（式(7)，L324）；Skill-GNN 关系感知消息传递（式(8)，L465-476）、打分 p_i=f_θ(h_i^(L))（式(9)，L491）。
**②推导链（原「无」）**：无推导（实证类）——式(1)-(9) 为表示/检索定义，无定理、无 GNN 收敛/泛化界。
**③统计口径（原「无」）**：ALFWorld dev split 140 episodes、最大 30 步、37 个 alfworld-* 技能（L599-601）；SkillsBench 沿 GoS 设置：Docker、每任务至多 2 尝试、2 并发，基础设施失败排除后统一 67 有效任务（L603-613）；双 backbone MiniMax-M2.7 / GPT-5.2-Codex（L597）；指标：ALFWorld Success/Steps/Tokens/Runtime，SkillsBench 官方 verifier reward R/输入 token/agent-only runtime（L571-583）；结果：ALFWorld 超 GoS +2.1/+1.8pp（L624-626）；GPT-5.2-Codex 下 reward 37.50%→38.38%、token −15.7%/runtime −12.3%（L634-636）；对 SkillDAG token −26.3%/runtime −24.3%（L628-630）。缺环：无 CI/多 run 方差。
**④benchmark 构造（原「无」）**：双基准+4 级基线阶梯（Vanilla Skills 全库/Vector Skills top-k/GoS 静态图/SkillDAG 自进化类型图 SOTA，L583-591）；'all methods use the same benchmark splits, skill libraries, agent interface, execution environment, and verification protocol'（L595-596）；防泄漏：Skill-DAG 仅从成功非评测轨迹构建、Skill-GNN 轨迹前缀监督且训练/评测实例不相交（L601-603）。
**⑤局限（原「薄」）**：自陈 'current performance still depends on retrieval quality and the agent's ability to execute retrieved guidance'（L1054-1056）；无独立 Limitations 章；MiniMax-M2.7 下 SkillDAG reward 更高（以 token/runtime 换，L627-630）；ALFWorld 仅 140 episodes；SkillsBench 排除基础设施失败可能引入幸存者偏差（L611-613）。
**增补·构建流程（2026-12-02，@user 点名「DAG 怎么建」）**：先分清两种图——Skill-DAG 模板 G_j 是存入记忆、被进化的对象（式(4)）；候选技能图 G_q 是未命中模板时运行时临时构建、喂给 Skill-GNN 的输入，不存储、也不是 DAG（节点=任务/上下文/候选技能，带类型边连 task–skill / context–skill / skill–skill，刻画相关性、状态相容性、语义关联与依赖线索，L322-332；构建细节在 A.5）。trajectory-DAG 提取四步（图 2 L338-462；正文 L527-560）：(1) Success Filter——'Failed trajectories are discarded'（L366-367、L409-412）；(2) 建执行图 G_τ=(V_τ,E_τ)（式(12)，L531-536），'nodes represent executed steps and task-relevant states. Edges encode temporal order, entity dependencies, state transitions, and terminal reachability'，图内元素为 Task Node / Step Nodes / Entity Nodes / Success Node 与 Temporal Edges / Entity Dependency Edges（L344-387），终端目标含 Goal entity / Target state / Required tool/location（L375-399）；(3) 反向切片 V_τ∗={v∈V_τ | v→∗v_succ}（式(13)，L537-545）——沿时间或依赖路径可达成功节点即保留，'Failed branches, redundant exploration, and operations that do not contribute to the final outcome are removed'（L545-547）；(4) 排序与依赖修复 G_τ∗=(V_τ∗,E_τ∗)（式(14)，L547-552）——图示 step3→step9 'too far'、补 step6 '(bridge repair)'（L421-423、L445-454）；图内另有 'Bonus Points' 步骤打分标签 Valid(no obvious failure)→Success / Informative(new information)→NEW / Goal_related→Related / Supportive(following steps)→Necessary，对 Failure（L416-443），对应正文所称 scoring signals。
**增补·写回规则与两级检索（即「进化」的更新律）**：'Successful non-template executions introduce new templates; successful template-guided executions reinforce or refine existing templates. Failed template executions only update reliability statistics'（L554-558）。运行时先按 sim(e_q,e_j)≥τ 检索模板、命中即注入最高分模板（式(5)），未命中走原子技能 TopK（式(6)）；图 1 的 Fail 路径回到原子技能检索，模板库侧标注 'Use GNN when no high-confidence template is found'（L456-458）。ALFWorld 模板命中率 56.43%/60.71%（MiniMax-M2.7/GPT-5.2-Codex），命中任务成功率 74.68%/85.88%，Fallback 43.57%/39.29%，Ineffective Hit 25.32%/14.12%（Table 2，L772-790；L808-810）。SkillsBench 任务 'highly heterogeneous'、'exact procedural-template reuse is naturally limited'，故该基准只评原子检索与结构感知重排（L813-815）。
**增补·机器学习成分（@user 点名「哪里要训神经网络」）**：正文明示要训练的只有 Skill-GNN——可训练参数为关系特定变换 W_r^(ℓ)、消息权重 α_ij^(r(ℓ))、更新函数 φ_ℓ（式(8)）与打分头 f_θ（式(9)）；backbone LLM 仅推理、未提微调；embedding 来源与是否训练未说明；DAG 构建与 σ_i/模板可靠度是程序化处理与统计量更新。训练信号两种，均为监督式，正文无 RL 或奖励梯度：(a) 有轨迹——trajectory-prefix supervision，'each prefix defines the current procedural state and the next executed skill is used as the target'（L497-500）；ALFWorld 设置为 Skill-DAG 只从 successful non-evaluation trajectories 构建、训练与评测实例不相交（L602-606）。(b) 无轨迹——库级热启动 D_e0={(q̃_i,s_i)}（式(10)，L503-509；q̃_i 为由技能元数据生成的伪查询）加弱技能–技能关系 E_e0={(s_i,r,s_j) | κ_r(s_i,s_j)≥η_r}（式(11)，L507-510；来源=语义相似/共享工具/标签/schema 兼容，L512-514），'This initialization uses no task outcomes, verifier rewards, or evaluation trajectories'（L514-515）；部署初期热启动 GNN 只做有界重排，主指导来自原子检索与模板（L515-517），SkillsBench 即此设置（L614-617）。随成功执行累积，提取同时产出新模板与轨迹前缀训练样本，系统由纯检索指导过渡到状态感知图选择（L517-520）；GNN 对动态候选图是归纳式的，可泛化到未见任务、未见技能组合与新提取的模板变体（L520-523）。成功信号只作过滤器（决定哪些轨迹成为模板与训练样本），不作梯度信号。
**增补·证据数字与正文缺口**：消融 w/o Skill-GNN 58.3 vs Full 70.7（Table 3，L829-837；'retrieved memory alone is not sufficient for stable execution under changing task states'，L1025-1028）；w/o DAG Extraction 63.0——以完整执行轨迹替代骨干（L1029-1030）；2000 技能下 Hit@1 0.0→0.51、MRR 0.112→0.573（L1039-1040）；压缩 13.4→6.0 步（L805-806）；精确模板分析（同任务重跑直接提供其 DAG）成功率保持、步数 11.42→6.26、token 23.77K→11.93K、runtime 28.01s→20.88s（L815-824），是效率证据而非成功率增益；计费口径：SPEM 执行中在线检索/重排计入所测 agent 阶段（L580-582）。缺口（均在补充材料 A.3/A.4/A.5/B，本地 PDF 不含）：实体节点与依赖边的识别方式（规则 vs LLM 抽取）、Bonus Points 打分规则、GNN 损失/层数/维度/训练节奏。数字瑕疵：正文 'pruning 54.9% of operations'（L805-806），图 3(a) 剪除柱标却为 (-45.1%)（L910；-7.4 在 L900），45.1% 实为保留比例，引用取正文。

#### 补课：2611.21056 Evaluation-Free RSI（Elite）
**①问题形式化（原「无」）**：A=(θ,Σ)（θ=LLM 参数，Σ=脚手架：提示/记忆/工具/控制逻辑），A_{t+1}=IMPROVE(A_{0:t};S_t)（L229-233）；固定 LLM 下 A_t=(θ,Σ_t)，Σ_t 为源码仓（L235-237）；evaluate-and-select 范式定义：T={τ1..τN}、R(A,τ_i)，下游结果进 S_t 决定保留/扩展/分配（L249-258）；M 候选×N 任务=M·N rollouts（L260-261）；ELITE 设定=候选任务结果不进 S_t（L268-270）。
**②推导链（原「无」）**：无推导（实证类）——论据层可补：M·N 成本论证+固定评测分布上的 benchmark-specific adaptation 风险（引 Kapoor et al. 2024，L261-262）。
**③统计口径（原「薄」）**：SWE-bench Pro 固定 60 任务子集为进化对比集，Verified 50+Polyglot 50 为迁移集（L417-419, L2890-2891）；60.0%→85.6%（DGM 86.7%/HGM 88.3%），零候选任务评估，进化墙钟 −8.8×/−3.2×（L34-37）；迁移 73.3%/69.3%（L437-439）；复制单元=完整进化 run：DeepSeek 三方法各 3 run、Qwen 3 个 ELITE run+每基线 1 run，run 级结果与样本 SD 在附录 A.1.2（L423-426）；诊断对照 10 任务随机定、每候选每任务评 1 次、均衡循环排程儿童间差 ≤1（L2049-2055）。
**④benchmark 构造（原「薄」）**：进化后 agent 冻结再测 Pro 子集+两迁移集、无进一步适配（L419-421）；DGM/HGM 用 Pro 结果作进化反馈、ELITE 不用，同起点脚手架+同 LLM 自改自测（L422-424）；接受整合只过 deterministic structural and operational checks，'No downstream task evaluation is involved'（L156-157）；limitation-driven same-parent exploration：每代多假设同父独立实现（L281-297）。
**⑤局限（原「薄」）**：自列（L1039-1045）：只测 coding agent 与选定子集、'limited repetitions for some comparisons'；依赖实现级推理+有效性检查，'downstream performance can fluctuate across accepted updates'；单 lineage、无历史 agent 档案；长程进化待研究。**互校增补（@dev 译文互校 2026-12-03，PDF 逐格直证）**：表 2 资源全值（墙钟 4.90h vs DGM 43.15h/HGM 15.66h；成本 $8 vs $45/$30；进化频次 16.35 次/h vs 0.58/3.77；tokens 80 vs 2900/2100 [M]）；表 3 mini-swe-agent 迁移 71.7→83.3（+11.7，Verified/Polyglot 均 78.0）；**表 4 消融——评估式 Select-one Pro 91.7% 反超 ELITE 85.6% 但迁移回落（70.0/62.0 vs 73.3/69.3）**、去确定性门崩塌至 52.0%（门必要性原文级证据）；表 5 宽度 K=9 Pro 88.9% 最高但迁移回落（76.1/75.6 收益递减）；图 3 事后动力学（七子代 76.7–83.3% 一 outlier 3.3%、整合 81.7% 胜 5/7、十代 60.0→86.7 非单调、41 提案纳入 25 个主机制）；A.1 仓库级 DS 11 仓 8 升 2 平 1 降（Tutanota 13/15→15/15）；G_exp/G_acc 记号与「adds smoke tests of the tool-call protocol」逐字在场；机制五维（complementary/redundant/conflict/overly complex/incomplete）原文 five dimensions 句直证。原提取未收者互校补齐。

#### 补课：2611.06328 EvoCodeAgent
**①问题形式化（原「无」）**：evolving project state P_t=(N_t,R_t^p,R_t^r,A_t,V_t)（L336）——N_t=SSAT 结构节点、R_t^p/R_t^r=预测/实现依赖、A_t=制品快照、V_t=验证反馈（L337-350）；Algorithm 1 架构-代码协同进化：skeleton 循环 ReconcileState→infer R^p→UpdateRelations（L325-345）。
**②推导链（原「无」）**：无推导（实证类）——无定理；指标定义层可补 ArchConsistency=2|P_n∩P_g|/(|P_n|+|P_g|)（root-to-leaf 路径集 F1，式(4)，L655-664）。
**③统计口径（原「无」）**：DevBench Python 子集 10 任务（均 2.2 文件/276 LOC）、CodeProjectEval 18 Python 任务（均 12.7 文件/2388.6 LOC）（L615-621）；双 backbone DeepSeek-v3.2 / GPT-5（L623-624）；%Pass=单元测试通过率为主指标（L646-648），辅以 ArchConsistency/#Files/LOC/圈复杂度；结果 DevBench 60.48%（GPT-5；DeepSeek 50.81%，L948）、CodeProjectEval 27.73%、'yielding up to a 53.5% improvement over the strongest baseline'（L35-36）；消融 Table III 在 CodeProjectEval/GPT-5（L1011）。缺环：无 CI/显著性检验。**互校增补（@dev 译文互校 2026-12-03，PDF 逐格直证）**：表 II 四块全值重建经 §4.5 表 4 行交叉验证可靠；DevBench DeepSeek 7.02%；消融 EvoCodeAgent 行（文件 13.3/LOC 2352.4/圈复杂度 5.70/ArchConsistency 86.04/%Pass 27.73）与表 II 同名行逐格一致；三组件消融 w/o tools 10.88%、w/o co-evolution 21.08%、w/o experience 17.23%；协同进化语境占比 **6,560.93/19,376.06 = 33.9%**；表 IV 经验统计（每任务 26.4 条、检索率 31.9%、早期经验占 47.4%、**检索后回归仅 2.9%**）；表 V Claude Code 案例（self-testing 11.2%/2.24M tokens、external-feedback 18.8%/2.20M、EvoCodeAgent 51.4%/685,589 tokens——token 约 1/3、通过率 3 倍）；实现锚迭代上限 3/3/5(10)、温度 0（修复建议 0.8）、语境窗 128K/400K。原提取未收者互校补齐。
**④benchmark 构造（原「薄」）**：双数据集均提供 PRD+UML+架构规格输入（L612-613）；三基线 CodeS/MetaGPT/ProjectGen 均以需求直出整项目（L626-640）；判分为可执行单元测试而非 LLM judge——与文中对 ProjectGen 'reliance on solely LLM-based judgment may lead to unreliable evaluation' 的批评相呼应（L246-248）。
**⑤局限（原「薄」）**：Threats to Validity 自列（L1371-1382）：数据集覆盖有限（仅 2 基准）、模型特定偏差（仅 2 LLM）、输入质量（不完整/矛盾需求）；语言无关性留作未来工作。

#### 补课：2611.07595 Evolver
**①问题形式化（原「无」）**：原文未报告数学形式化——框架级定义：Gene 资产（结构化经验对象）+Capsule 记录+event/provenance/review 记录（L62-64, L164, L188），'experience-conditioned execution across existing agent harnesses' 不更新模型参数（L22-23）。
**②推导链（原「无」）**：无推导（实证类）——无定理无证明。
**③统计口径（原「无」）**：诊断集 320 paired executions（2 harness×2 模型×4 基准×20 任务=16 配置，L303-308）；成功率 83.13%→87.50%（+4.38pp），Claude Code +2.50/Codex +6.25pp，16 配置中 9 个更高（L72-76）；token 总量 −24.24%；双方皆成功的 265 对中 −17.57%（L77-79）；口径自明：'making the resulting set diagnostic rather than a random sample'（选择还考虑改善与 token，L327-330）；聚合降幅按总量算、非均比值（L332-333）；B–E–G 三段协议、经验池按 batch/benchmark/harness/model 隔离、注入预算 12,000 bytes（L310-323）；Evolver v2.0.33 冻结（L308）。16 配置逐格齐全（图 3：9 升 7 平、无下降，L487-489；2026-12-02 校正，原写「7 个无增益配置未逐格报告」有误）。缺环：无 CI。**互校增补（@dev 译文互校 2026-12-03，PDF 逐字直证）**：总量 token 1,641.1K→1,243.3K（−24.24%）、Successful-in-Both 265 对 1,278.2K→1,053.6K（−17.57%）；基准级聚合 TB2.1 64/80→71/80（+8.75pp）、SWE-rebench +5.00、GAIA +3.75、SWE-bench Multilingual 96.25% 持平；案例两件（token 计数 −86.5%、调用 112→17；RxJava −58.2%、86→52）——均 PDF 原句逐字在档，原提取未收、互校补齐。
**④benchmark 构造（原「薄」）**：4 基准 Terminal-Bench 2.1/SWE-bench Multilingual/SWE-rebench/GAIA（L299-303）；每基准取原序前 20 任务、空响应任务顺延替换、16 配置同任务集（L304-308）；B/G 均用原生 benchmark grader，G 阶段新会话+环境复原（L318-321）；协议自限 'assesses historical experience reuse rather than generalization to unseen tasks or long-term online evolution'（L323-324）。
**⑤局限（原「薄」）**：无独立 Limitations 章；结论段自限诊断集偏差（③）与只测复用不测泛化/长期进化（L323-324）；未来工作 'more reliable experience selection and validation, transfer to unseen tasks, and longitudinal evolution'（L709-711）。

#### 补课：2611.07624 Beneath the Surface
**①问题形式化（原「薄」）**：agent A=(M,H)（冻结模型+harness，L222）；Candidate=(M,H′)，Champion 自归档版本选出（L225, L245）；Reliability Avg@k=(1/Nk)ΣΣY_ni(A)、Coverage Pass@k=(1/N)Σ I[max_i Y_ni(A)=1]（式(1)-(2)，L286-300）；Task turnover 相对 Seed 计覆盖增减、Std@k=每轮成功率总体标准差（L301-302）；成本 C_evo=Σ_{q∈L_evo}c(q)、C_dep@k=k·C̄_dep（式(3)，L318-325）；mean improvement 与 best-Parent 集定义在附录（L4743）。
**②推导链（原「无」）**：无推导（实证类）——论证层：'Evolution Redistributes Success. All sixteen Champions … gain and lose covered tasks'（L546-548），覆盖是流量非存量。
**③统计口径（原「薄」）**：τ³-Banking 97 任务+Terminal-Bench 2 89 任务，Train/Val 供进化、Test 留给 Seed/Champion（L280-283）；每任务 k=8 passes，报均值±Std@k（表 1：+5.4/+5.2/−1.2/+0.8 等，L390-400）；16 Champion 全部既有增益又有丢失（L546）；个例 'reliability rises by 5.2 points despite losing ten previously covered tasks'（L27-28）；成本面：多数 Champion 每试验更贵，3 个低成本增益来自 source-editable harness（L615）。缺环：±为描述性 Std；D.3 的组件交互量带 95% 任务配对区间（L4824），但主结果没有跑间方差——每个方法–harness–基准组合只贡献一条进化谱系（L2789-2790）。2026-12-02 校正：原写「无显著性检验」偏宽。
**④benchmark 构造（原「薄」）**：双域基准（通用 τ³-Banking+编码 TB2）+三分切分隔离进化证据与评测（L280-283）；8-pass 重复支撑 reliability/coverage/cost 三轴；Pass@k–C_dep@k 关系对 k∈{1,2,4,8}（Fig.3，L356-358）；frozen-pool admission replays 评组件兼容性（L201）；16 进化 agent 跨 harness/域/范式。
**⑤局限（原「薄」）**：无独立 Limitations 章；Ethics 自陈 'Neither benchmark gains nor expert endorsement establishes safety for deployment'（L2358-2364）；评测限两基准域；成本结论基于 recorded model-call 计费口径。

#### 补课：2507.21046 Self-Evolving Agents Survey（W6，汇编档，裁⑦）
**④benchmark 构造（无→汇编级；对拍=对到本综述表即算，二手）**：对比表构造=**分类标记而非量化对齐**——Table 1 以 7 个二元维度列（Runtime Context/Evolving Toolset/Dynamic Tasks/Test-time Adaptation/Active Exploration/Structural Change/Self-reflect & Eval）对照 curriculum/lifelong/model editing（L676）；Table 2 四支柱（Model/Context/Tool/Architecture）填点法排代表方法（L790）；Table 6 指标字典（Success-rate-by-iteration/Adaptation Speed/FGT/BWT/Aggregate/OOD/token/时间，L3210）各条定义引自不同原文，**口径不统一**；Table 7 基准映射（L3333）；Table 8 增 Limitations/Coverage Gaps 列（L3712）。**可比性缺陷作者自认**：Table 11「Latency, cost, and safety metrics are not consistently reported, limiting full apples-to-apples comparisons」（L4156-4158）。
**③统计口径（无→汇编级）**：量化内容=分类计数与转引百分数（taxonomy 对比表尤甚），无自有实验——缺环如实标。
**⑤局限（薄→实）**：效率「sparse and inconsistent reporting of evolution costs」（L3148）；自定向「the field lacks standardized metrics」（L3198）；Retention 最欠服务（L2980）；自陈是 guiding synthesis 而非成熟范式综述（L156-159）。
**②**：按裁⑦并入④（推理支撑面=上述表构造），无证明。

#### 补课：2607.07663 RSI Survey（W6，汇编档，裁⑦）
**④benchmark 构造（无→汇编级，二手）**：本版抽取**正式表格仅见 Table 1**（L104：四技术类+foundations，Papers 计数 393/340/318，% posted 2026 74/69/82，L143-159）——与差距表「27 tables」口径不符，**如实标缺环**（疑为版本/含图计数差）。其余对比维度在正文：两轴分类（改进对象×闭环程度，L80-88）；验证层级四级 formal verifiers＞execution feedback＞learned judges＞intrinsic（L718-723；原文自注「a qualitative pattern we observe throughout the corpus, not a measured law」，L726）；evaluator 谱系三锚点（PRM/LLM-as-judge/reward scaling laws，L689-695）。
**③统计口径（薄→实，全二手转引）**：corpus 74% 于 2026 发布（L85）、季度产出→2026 Q2 约 500 篇（L86-87）；分类 rule-based、逐篇指派公开可审计（L260-263）；转引：~80% judge–human agreement（L694）、Mirror Loop 信息量降 55%＋第 3 轮一次外部验证恢复（L735-739，出处 [140]=2510.21861，按裁③引原文）、SciIntegrity-Bench 34.2% integrity-failure、7 模型缺数据场景全数编造（L955-958）。
**⑤局限（薄→实）**：「accelerating faster than it is consolidating」（L85）；层级只按给定目标排序、「choice of target is prior to it」（L731-733）；类目占比需解释、给 4 个可检验假设（L1079-1086）；多模态迁移在更低层级重遇验证层级（L1128）。
**②（薄）**：按裁⑦并入④。

#### 补课：Diving survey（diving-reliable-self-evolving-2026，W6，汇编档·低量化密度，裁⑦）
**①问题形式化（薄→实）**：两问驱动——自进化改了什么、什么证据支撑改进声明（L25-27）；L0–L4 按「最深保留改写对象」定义，**RSI 结构性起点 L3**（L264-273）；作者自注这一分级约定「is not field-wide and neither establishes improvement nor implies accelerating gains」（L855）。
**④benchmark 构造（无→汇编级，二手）**：Table 2 跨综述定位用 ✓/△/✗ 定性标记，维度=L0–L4×Reliability×External audit×Agent-level（L641-660）；Table 9 跨层可靠性台账四列（改写对象/受暴露证据/特征审计失败/匹配控制），明言「without ranking reliability across L0–L4」（L3507-3508）、只是「checklist rather than a guarantee」（L3496）；Table 10 区分 direct（测保留改动）与 adjacent 基准（L3747）；各层代表作表自认「representative rather than exhaustive」（L1278/L1912）。**缺环（如实标）**：差距表所记 L0–L4 works 计数 42/137/257/21/30 在本版 PDF 抽取中未见正文陈述——出自 project page 口径；PDF 内 Figure 3 仅列代表清单且「list length implies no ranking」（L980）。
**③统计口径（无→汇编级，全二手）**：量化密度低，仅零散转引（自反馈使 GPT-4 GSM8K 95.5%→89.0%、HotpotQA 49%→43%，L1224；人工反馈使修复成功率 33.3%→52.6%，L1226），无 corpus 统计——对拍即算。
**⑤局限（薄→实）**：Table 7 逐系统「Main limitation」列（L2827）；L3 实证系统以任务分/回测替换 Gödel Machine 全证明，可靠性负担移至评测覆盖/资源匹配（L2925-2929）；参数化 caveat（L2382）。


### 补课批 P1 尾（2026-12-01 补漏：Mirror Loop 原文五面全提）

> 裁③新入 P0 的 2510.21861 此前从未提取（G1–G5 派单均早于其入表），本块为补漏；pdftotext §3.x 口径。末小节为关键证据链定位，供 2607.07663 补课段改引原文。

#### 补课：2510.21861 Mirror Loop
**口径**：`pdftotext -enc UTF-8 docs/papers/arXiv-2510.21861.pdf` → 全文 624 行，`L<行号>` 为该 txt 全局行号（CONVENTIONS §3.x）。

**①问题形式化（Mirror Loop 定义与信息量衰减机制）**：核心定义——「a reasoning system enters a mirror loop when it recursively processes its own outputs as new inputs without receiving external evidence, resulting in measurable decay of informational change per iteration」，系统看似 deliberate 但不更新认知状态（L57-60）；与有效迭代区分：minimax/定理证明器每步有规则/公理外部约束，mirror loop 是 unconstrained self-reference（L61-69）。形式刻画（§4，L148-181）：状态 S_n=(T_n, h_n)（文本+嵌入），更新式 S_n = f(S_{n−1}, E)，E 为外部证据（检索/执行/oracle）；grounded 时 E≠∅，ungrounded 时 E=∅ 退化为纯自指（L149-156）；假设每轮信息变化 lim_{n→∞} ΔI(S_n)=0，ΔI(S_n)=I(S_n)−I(S_{n−1})（L157-163）；ΔI 操作化为三指标——embedding drift 1−cos(h_n, h_{n−1})、token entropy、3-gram novelty（不在 ⋃_{i<n} T_i 中的 3-gram 占比）（L164-177），三者同降而输出长度稳定即判入 loop（L179-181）。机制解释：上下文有界迫使有损压缩、摘要成新推理基底（L104-109）；只喂自己的输出则迭代=同一函数反复施加，收敛到不动点——稳定、流畅、内部一致，但不必正确（L116-120）。

**②推导链**：实证类，无定理/证明可补（grep 复核全文无 proof/theorem）。论证链为概念性四步：封闭系统不获新证据则保守无知（L43-45）→自指的逻辑不稳定先例（Russell 悖论/Gödel/Löb，L83-88）与图灵非终止结构类比——mirror loop 非停机问题但共享无界递归结构、收敛于保留初始状态的不动点（L89-94）→有界上下文的有损压缩机制（L104-109）→epistemic reflection（贝叶斯更新：先验+新证据+更新规则）vs syntactic recursion（仅重排已有文本满足表层性质）的二分，mirror loop=后者冒充前者（L121-139）。**缺环（如实标）**：lim ΔI→0 是「we hypothesize」（L157）而非定理；无收敛率、无不动点存在/唯一性论证、无衰减界。

**③统计口径**：144 条推理序列 = 3 模型（GPT-4o-mini / Claude 3 Haiku / Gemini 2.0 Flash）× 4 任务族（arithmetic/code/explanation/reflection），每模型 48 条（每族 12 条、两条件平衡），每条迭代 10 轮 × 两条件（ungrounded 纯自评 vs grounded 第 3 轮单次外部验证），温度 0.7、同 prompt（L184-196）。主指标 ΔI=归一化编辑距离，辅以 n-gram novelty、embedding cosine change、字符熵（L197-199）；平台期判据=滚动三步均值 ΔI<τ=0.05 的首轮（L203-205）；敏感性：τ=0.02 时 GPT-4o-mini ungrounded 仅 4/24 达标、中位平台期 8（IQR 7–8；τ=0.05 时 9/24、中位 5）（L207-209），但总体结论跨阈值稳健（L210-216）。合规率 >98%（1,440 轮中 23 次违规），剔除后模式不变（L233-235）。控制（§7）：正确性分层证「收敛于稳定错误非真值」（L345-351）、长度归一（长度稳定而 drift 降，L352-354）、10% 序列人工抽检确认在主动改写（L355-359）、按初始正确度分层排任务难度混淆（L364-366）。图 1/2 有 95% CI（L331-332、L340-341）。**原文未报告**：种子/重复次数、显著性检验、分任务族分项数字。

**④benchmark 构造**：无外部公开 benchmark——四任务族自建（各 12 题/模型，L190-193），无 train/test 概念；防泄漏不适用（非公开题集），但 grounded 条件的验证严格限定第 3 轮一次（单次计算或事实核查），之后回退 ungrounded（L200-202），保证干预最小且两条件唯一差异即该步。基线=同模型自身 ungrounded 条件（within-model 对照），无他法横比。检测器口径（§8.1）：滑动窗口 k=3 的 ⟨d_embed⟩<τ≈0.05 且 n-gram novelty<ν≈0.05 即判 loop（L375-377）；阈值「empirically calibrated」待定，precision>0.85/recall>0.80 仅为预期目标，50 条人工标注验证尚未做（L379-384）。缓解三策：每 n 轮强制 grounding、检测触发后 state forking、训练层 meta-loss 惩罚高相似相邻输出（L389-399）。代码/数据公开 github.com/Course-Correct-Labs/mirror-loop（L205、L574-576）。**缺环**：未与 Self-Refine/Constitutional AI 等既有自纠正框架对拍（L557-558）。

**⑤局限**：自陈（L552-558）——仅 3 个 efficient-tier 模型、144 序列，向旗舰模型（GPT-4/Claude Opus/Gemini Pro）与更长推理链的外推需后续验证（L548-550 同）；grounding 干预最小（第 3 轮单步），持久性与最优频率开放；未与既有自纠正 benchmark 直比。另：温度仅 0.7，T=0 全确定与高温未测，作者自列 future work（L360-363）；检测器验证未完成、阈值为经验值（L379-384）；跨模型差异悬殊（降幅 36.8%–84.3%，L222-225），作者仅给训练目标差异的推测性解释（L539-543）；单作者独立研究组（Course Correct Labs），自陈用 LLM（GPT-5 与 Claude 3）辅助代码/汇总/润色（L569-572）；无预注册、无外部评审信息。

**关键证据链定位（W6 改引原文用）**：
- 「信息量降 55%」正文出处 **L219-221**："mean informational change (ΔI, normalized edit distance) declined from 0.193 in early iterations (1–2) to 0.087 in late iterations (6–7), a 55% reduction"；摘要同数 L14-15；Table 1 pooled 行 0.193→0.087、−55.0%（L308-316）。注意口径：55% 是 ΔI（归一化编辑距离）的降幅，非严格信息论意义的信息量。
- 「第 3 轮一次外部验证恢复」正文出处 **L230-232**："Introducing a single grounding step at iteration 3 produced a +28% rebound in ΔI (0.148 → 0.190) across all models and sustained non-zero variance thereafter"；摘要 L15-16（"+28% rebound ... immediately after the intervention"）；Table 1 pooled 精确值 +28.4%（L318），caption 明确度量口径：grounding effect = 第 4 轮 ΔI 相对第 2 轮 ΔI 的百分比增幅（"measures percentage increase in ΔI at iteration 4 relative to iteration 2"，L322-323）。
- W6 现引为二手转引（W6 L138：L735-739、出处 [140]=2510.21861），应改直引本文 L219-221（55% 降幅）与 L230-232 + L322-323（+28% 恢复及其迭代 4/2 度量口径）。

**互校终校回执（@dev 译文 arXiv-2510.21861.md，2026-12-03）**：锚点 8/8 组全中——−55%（0.193→0.087）、+28% 反弹（0.148→0.190）、表 1 pooled −55.0%/+28.4%、三模型降幅 84.3/58.6/36.8、形式化 S_n=f(S_{n−1},E) 与 lim ΔI→0、检测器 k=3 窗/τ≈0.05/ν≈0.05、敏感性（τ=0.05 时 24 条中 9 条进平台中位第 5 迭代、τ=0.02 时 4 条中位第 8，叙述式在译文）、自发布与 LLM 辅助披露。**Mirror Loop「提取+译文」双源成立。****引用限定（随 @dev 发现强化，@research 确认）**：本篇为独立研究组（Course Correct Labs，单作者）**自发布、非同行评审**，无预注册；D2/报告门引「−55% / +28%」时须随附该限定（同 GUARD「非有限样本证书」自限句防高估处理）——且 +28% 度量口径为「第 4 迭代相对第 2 迭代」，引用时勿简写为「单次验证即恢复」。


---

## 纳入批（2026-12-03，@user 指名：harness 进化基线三篇，@research）

> GEPA / Meta-Harness / SkillOpt 是 BaseRSI（2611.24578）harness evolution 对照表的三条外部基线，ID 从其参考文献逐字定谳（[1]/[32]/[73]），均不在既有 48+14 去重基线。五面全提，pdftotext §3.x 口径；末小节为与 BaseRSI 转引数字的互核——**三篇转引均系 BaseRSI 复跑口径，不可与原文直比**（D2 基线公平性待核项见 SkillOpt 块）。
>
> 2026-12-03 增补：三篇的成果提取与三档适用性并入 `docs/literature/selfevo-rsi-memory-skill-extraction-2026-12.md` 第 29–31 章。并入时逐条回原文复核，本节的出入已在原处标「2026-12-03 校正」；行号按 CONVENTIONS §3.x 保留原数、补 `pdftotext -enc UTF-8` 现行口径的对照。

#### 补课：2507.19457 GEPA（Reflective Prompt Evolution）

口径：pdftotext -enc UTF-8 docs/papers/arXiv-2507.19457.pdf → /tmp/2507.19457.txt，引该 txt 全局行号（ICLR 2026 Oral 版）。

**① 问题形式化**：复合系统 Φ 由模块提示集 ΠΦ 与模块权重 ΘΦ 参数化，y=Φ(x;⟨Π,Θ⟩)，度量 µ:Y×M→[0,1]（L243-250）；目标是预算约束下 argmax E[µ]，s.t. #rollouts≤B（式(1)(2)，L258-265）。进化单元＝模块级 prompt（权重冻结，L281），状态＝候选池 P 中的具体系统实例。

**② 推导链**：纯实证、无定理。机制链为「反思变异（LLM 从轨迹+µf 文本反馈归因到 prompt）→ minibatch 粗评 → 全量验证 → Pareto 池选择」+ system-aware Merge（L276-330）；支撑为经验性 Observation 1-6（L895 起）。

**③ 统计口径**：无多种子、无 ±、无 CI——Table 1/2 全为点值（L663-697）；全文唯一的 seed 是数据划分的 python seed 0（L1897）。样本效率以 rollout 数计（GRPO 24,000 vs GEPA 1,839-7,051；2026-12-03 校正：原写上限 6,871，Table 1 预算行的最大值是 HoVer 的 7,051）。

**④ benchmark 构造**：六任务 HotpotQA/IFBench/HoVer/PUPA/AIME2025/LiveBench-Math（L165-166, L877-879）；train 全开放、val 仅可监控分数不可读内容、test 终评（L874-876）；IFBench 150/300/294（L1883-1887）、PUPA 111/111/221（L1913-1914）、HotpotQA 150/300/300（L1773-1774）、LiveBench-Math n=368 均分（L1896-1898）。（2026-12-03 校正：原写「PUPA 150/300/294」「HotpotQA n=368 均分」，把 IFBench 的划分记到了 PUPA、把 LiveBench-Math 的 n=368 记到了 HotpotQA；行号为 `pdftotext -enc UTF-8` 现行口径。）基线 MIPROv2/Trace/TextGrad/GRPO。同批关系：GEPA 早于 Meta-Harness/SkillOpt，不引不比二者；被二者反引为基线。

**⑤ 局限**：Merge 在 Qwen3 8B 上退化且超参不随模型自适应（L1145-1148）；大部分预算耗在验证选择而非学习信号（L902-905）；无专门 Limitations 节；对抗实验显示同一机制可搜索出降级 prompt（L1199-1206）。

**互校（@dev 译文 arXiv-2507.19457.md，2026-12-03）**：正文全译落盘，9/9 锚点互证一致（观察 1-6 保序、adversarial prompt search/degraded prompt 术语保真、76%→10% 对抗例证逐字、预算行 HotpotQA/IFBench/HoVer/PUPA/AIME-2025/LiveBench-Math 依次 6871/3593/7051/2426/1839/1839、Aggregate 列 3936，译文全列在档——原文即无千分位逗号形态（2026-12-03 校正：原写「逐任务 1839/2426/3593/3936/6871/7051」，把 Aggregate 列的 3936 当成了第六个任务值，漏了 AIME 与 LiveBench-Math 同为 1839；列位经 `pdftotext -enc UTF-8 -layout` 版面文本核定））；提取稿与译文双源成立。

**与 BaseRSI 互核**：BaseRSI Table 1 harness-evolution 行（2611.24578.txt L925-931）转引 GEPA 41.9±3.0；GEPA 原文无任何 ±，该 ± 是 BaseRSI 3-run 复跑口径（cf. L4502 "three-run mean"），42 左右的量级仅在其自建任务集上成立，与 GEPA 原文数字（HotpotQA 62.33 等）不可对表。成本侧 BaseRSI 记 GEPA 186.6 GPU h、"no API calls"（L4536-4560, L5848）——GEPA 原文报 rollout 次数（1,839-7,051）与 GPT-4.1 mini 上 Table 2 实验的美元成本（GEPA $86、GEPA-Merge $67、MIPROv2 $76、Trace 与 TextGrad 合计 $172，L1931-1932），无 GPU 小时（2026-12-03 校正：原写「只报 rollout 次数」且上限误作 6,871），GPU h 是 BaseRSI 对本地 8B 复跑的计时口径，方向上与其原文 "sample-efficient" 叙事相反但量纲不同，引用须注明不可直比。

#### 补课：2603.28052 Meta-Harness

口径：pdftotext -enc UTF-8 docs/papers/arXiv-2603.28052.pdf → /tmp/2603.28052.txt，引全局行号。

**① 问题形式化**：harness H＝包裹固定模型 M 的有状态程序，决定每步上下文；目标 H*=argmax E_{x∼X, τ∼p_M(H,x)} r(τ,x)（L317），多目标走 Pareto 前沿（L319-321）。进化单元＝整个 harness 代码库；搜索状态＝filesystem D（全部历史候选的源码+分数+执行轨迹）＋无父代选择规则的种群（L337-339）。

**② 推导链**：实证、无定理。核心命题：现有文本优化器的反馈被压缩到 0.002-0.026 MTok/iter，而 harness 诊断需要全量轨迹（Meta-Harness 10.0 MTok/iter，Table 1，L170-185）；消融 Table 3（L561-625；2026-12-03 校正：原记 L640-652，落在表 4 区域；表 1 现行 `pdftotext -enc UTF-8` 口径在 L186-205）证实 raw traces 是关键：scores-only best 41.3 vs full 56.7，加 summary 反而降到 38.7。

**③ 统计口径**：无 ±、无 CI、无多种子。文本分类报 40 候选（20 iter×2）的 median/best（L528-530）；数学 pass@1 每题三样本平均（L877）；TB2 单次全量评测，对照数字取官方榜单（L990-992）。

**④ benchmark 构造**：三域。在线文本分类（LawBench/Symptom2Disease/USPTO-50k，L521-527）；检索数学——检索库 ≥50 万题并显式 decontaminate＋人工检查 BM25 命中（L863-866），搜索集 250 题、测试 200 题未见 IMO 级、5 个 held-out 模型（L868-877）；TerminalBench-2 89 题（L898）。最大诚实点：TB2 上搜索与终评同集，作者自认（"discovery problem"，L902-906），以 regex 审计任务字符串泄漏＋人工检查补漏（L908），并强调 proposer 永不见 test 结果（L343）。基线直接含 GEPA（Table 4，L640-660：GEPA 32.6 median/40.2 best vs MH 50.0/56.7），另有 ACE/MCE/OpenEvolve/TTT-Discover/Best-of-N。

**⑤ 局限**：TB2 搜索-评测同集（自认）；产物 harness 域特化（L909-911）；搜索器自身也是 harness，预算极重（10 MTok/iter）；无重复运行置信度。

**互校（@dev 译文 arXiv-2603.28052.md，2026-12-03，首批 §1–§4.1）**：9/10 锚点一致（反馈压缩 0.002–0.026 MTok vs 10.0、41.3/56.7/38.7 消融三值、表 3 仅分数 median 34.6、OOD 九集 73.1%、提案者 Claude Code+Opus-4.6、20 迭代×约 60 harness、ACE +7.7/上下文 4×）；挂账已销（2026-12-03 终校）：表 4 已补译且表题下按互核注记加「与 BaseRSI 转引 41.9±3.0 两套量尺不可直比」；终校 9/9 锚点全过（37.6/76.4 两档并存、discovery problem 自陈、regex 审计+人工检查、proposer 隔离、≥50 万题 decontaminate、五留出模型 +4.7、表 7 榜单）。**Meta-Harness「提取+译文」双源成立——指名三篇（GEPA/SkillOpt/Meta-Harness）双源全部齐备。**2026-12-03 再校正（并入汇总笔记第 31 章时按版面文本逐格复核）：上列锚点都对，但表格没进锚点——表 4 的补译稿把只有 Median / Best 两列的原文排成三列，GEPA 行误作 32.6/40.2/34.0，34.0/44.2 实为 Best-of-N；表 2 丢 USPTO 列并把均值当成 USPTO 的值；表 3 的 Code 列两行应为 ✓；表 6 整体错位；附录说明漏 E 且 B、C 的内容写错。五处均已重排或更正，译文各处有校正注。

**与 BaseRSI 互核**：BaseRSI 转引 Meta-Harness 45.1±3.7（L929）、成本 51.4 GPU h＋34.0M/0.83M API tok（L5846-5847, L4540）。原文无 GPU h 口径，报的是 evaluations 预算与 MTok/iter；34.0M API input tokens 量级与其 10 MTok/iter × 数十 iter 的自述相容（方向一致），但 45.1 是 BaseRSI 自建集复跑值，与其原文头牌数字（TB2 76.4 Opus/37.6 Haiku、分类 48.6）分属不同量尺。

#### 补课：2605.23904 SkillOpt

口径：pdftotext -enc UTF-8 docs/papers/arXiv-2605.23904.pdf → /tmp/2605.23904.txt，引全局行号（v2）。

**① 问题形式化**：skill s＝插入 agent 上下文的自然语言策略文档（部署 300-2,000 tok），(τ(s),r(s))=h(M,x,s)，r∈[0,1]（式(1)，L433-435）；三划分 Dtr/Dsel/Dtest，s*_sel=argmax 在 Dsel 上的平均分、只在 Dtest 报告（式(2)(3)，L447-452）。进化单元＝单一 skill 文档的 add/delete/replace 有界编辑；优化器状态＝当前/最优 skill＋rejected-step buffer＋slow/meta 状态（L454-458；2026-12-03 校正：优化器状态还含缓存 skill 哈希——同一候选文本不重评；`pdftotext -enc UTF-8` 现行口径式(2)(3) 在 L442-463、优化器状态在 L465-468，原记 L447-452、L454-458 有偏移）。

**② 推导链**：实证、无定理。深度学习类比是操作性的：文本 lr＋schedule↔步长、held-out 门控↔验证集、epoch slow/meta↔动量（L155-162）；消融支撑：去 rejected buffer 降 1.6/4.6/2.4 分，去 slow+meta 使 SpreadsheetBench 77.5→55.0（−22.5，最大单降幅，L1596-1600）。

**③ 统计口径**：split_seed=42 确定性三划分（L1322），无多种子、无 ±、无 CI、无显著性检验；文中 ±1.5/±2.7 是跨消融设置的波动带而非 run 方差（L1573, L1596）。默认超参全套固定（lr=4 cosine、rollout batch 40、minibatch 8、4 epochs，L1324-1335）。「52/52 cell best-or-tied」是逐 cell 单点比较（L1500-1503）。

**④ benchmark 构造**：六任务（SearchQA/SpreadsheetBench/OfficeQA/DocVQA/LiveMath/ALFWorld）×7 目标模型×3 harness（direct chat/Codex/Claude Code）＝52 cell（L574-576, L1496-1503；ALFWorld 在两个 harness 行空缺）。七基线含 GEPA（Table 1 逐 cell 同 split 同 scorer，L1489-1493）；与 Meta-Harness 零交集（全文未引未比，harness 侧对手是 EvoSkill）。成本：训练 tokens 每任务 20.8M-213.8M、Cost/pt 0.6M-46.4M（Table 6，L1831-1845），部署零增量调用。

**⑤ 局限**：单 skill 单域（Outlook，L2013-2017）；验证门控需可计算奖励，开放式任务不适用；52/52 无重复运行置信度支撑。

**互校（@dev 译文 arXiv-2605.23904.md，2026-12-03）**：11/13 锚点互证一致（52/52、+17.6、77.5→55.0/−22.5、rejected buffer 1.6/4.6/2.4、seed 42、超参组、300–2,000 token 部署形态、ALFWorld 49.3→74.6 与 SpreadsheetBench 40.4→78.9 两案例、式(1)-(3)、GEPA 基线在场）；**2 处缺席已销（2026-12-03 复核）**：@dev 选 ①补表——§4.4 现含表 6 全表，18/18 数值逐格核对一致（六行 Initial/Final tok、Edits、Train tokens 213.8M/21.4M/20.8M/188.2M/23.2M/59.3M、Cost/pt 37.9M/0.6M/1.1M/46.4M/3.6M/15.9M，与 PDF L1831-1874 逐格对齐），原叙事段保留作解读。**SkillOpt「提取+译文」双源成立——指名三篇双源全部齐备。**

**与 BaseRSI 互核**：BaseRSI 转引 SkillOpt 41.7±3.3（L931）、成本 125.8 GPU h＋0.95M/0.26M API tok（L4548, L4554）。两处口径差值得警惕：① 41.7 远低于其原文 52/52 全胜＋平均 +17.6 分的强势叙事——BaseRSI 是在其任务集上的复跑实现；② SkillOpt 原文自身 token 会计为每任务千万级（六任务合计约 527M 训练 tokens），BaseRSI 转引仅 0.95M API input tokens，低约两个数量级，提示其复跑可能大幅缩减了 SkillOpt 的训练预算。**D2 基线公平性判断（2026-12-03 附录复核后精化）**：已核 BaseRSI 附录成本节（L5866-5874 图 7 叙述）——成本对比全系 BaseRSI **自有复跑计量**（H800 GPU hours + 其任务集 API tokens），且全文**未披露各基线复跑的预算配置**（无「缩减 SkillOpt 预算」类说明）；「SkillOpt 0.95M API input vs 原文约 527M 训练 tokens」的两个数量级差应定性为「**口径不同源 + 复跑预算未披露**」，而非已证缩水——「疑缩水」降为「未披露，待 BaseRSI 侧披露或复现确认」。GEPA/Meta-Harness 转引同理均系复跑口径（原文各用 rollouts / evaluations+MTok 计量），三篇原文侧均无 GPU hours，BaseRSI 成本表不可与其原文数字直比，引用须双口径标注；其成本-精度叙事（L5872「GEPA 186.6h 换 62.5 ID」）亦系复跑量尺。


---

## 译文互校与终校回执（GUARD 2611.23476 + BaseRSI 2611.24578，2026-12-03，@research）

### BaseRSI（2611.24578）终校——全过，升「已双源互证」

- **表 1 rebuild 裁决（@dev 请裁决项）**：逐格对 PDF 通过——GEPA 41.9±3.0/73.7±4.0/81.8±1.6/40.4±4.0…、Meta-Harness 45.1±3.7/73.4±0.8/84.1±1.6/40.9±3.5…、SkillOpt 41.7±3.3/71.6±1.2/81.8±0.9/37.8±1.2…、ACE、RRSI 各行与 PDF 抽取文本逐值一致；交叉验证：BaseRSI 行 ID Avg 72.1−Δ11.7=60.4、OOD Avg 70.7−6.1=64.5，与 deepread ③「ID 60.4→72.1、OOD 64.5→70.7」完全咬合。译注「行块重排、如有出入以 PDF 原表为准」保留有效。
- **显著性小表逐值**：ID 60.4→72.1 +11.7 CI [9.0,14.4] p=0.003 / OOD 64.5→70.7 +6.1 [4.4,7.9] 0.005 ✓。
- **sign-flip Eq.(3) + 引理 B.1**：`p_gen(c)=max_b p(...)≤α_c` 逐符号、「族错误率」交并原则 + Holm 任意相依控制 ✓（FWER 以中文形态在场）。
- **Prop1/2/3 与证明定位**：命题 1（内环 regret，App A.4 经引理 A.10/A.11）、命题 3（「r 对读出–值逼近岭拟合预测」= Eckart–Young 最优性语义在场——**术语建议**：Eckart–Young 为人名锚，建议译文补括注英文原名人以便回查，非错译）。
- **ReKey 三锚**：摘要引入位、岭回归 Eq.(10)（含岭权重 λ）、图 3 流程位 ✓。
- **表 6 成本实证**：BaseRSI 45.5h 最少、harness 方法 51.4–186.6h 但**区间未逐方法拆分**——与「SkillOpt 复跑预算未披露」附注同证（D2 引用保持双口径）。

### 队列⑥尾批互校回执（Beneath / MultiAgentBench / ChatDev+MetaGPT / diving，2026-12-07，@research）

- **Beneath the Surface（2611.07624）终校全过**：表 1 八遍评估全 16 行逐格、表 4 选择率反转（通用任务 17.5/8.8 vs 随机 25%、编码 59.5/55.7——PDF 单点直证）、表 5–6 组件 vs 通用提醒经表 1 交叉、**表 10 AGE 行 34.0 为全列最高**（Seed 27.4/AHE 32.9/HyperAgents 32.6/A-Evolve 26.3/GEPA 28.2）——「AGE 四设定全胜」成立；16/16「增新覆盖且失旧覆盖」主张与「最高分智能体非最大均值改进者」在译文落位。审计线原文级对照件成立。
- **MultiAgentBench（2503.01935v2）终校全过**：表 1 五模型 60 值（gpt-4o-mini 平均最优 84.13% 但 CS 52.00）、**Minecraft 列 Meta-Llama-3.1-70B TS 0.21/CS 75.00 失配对确认**（「高分不必最大改进者」模型面版本）、表 2/3 涌现计数（Werewolf 493/498/290、Bargaining 892/5/881）、迭代消融 7 后协调分不变。
- **ChatDev + MetaGPT 切面终校全过**：ChatDev Quality 0.3953 vs MetaGPT 0.1523、表 4 消融 \Roles 0.2212 崩得最深；MetaGPT ICLR 2024（Schmidhuber 参与）、表 3 四角色行 exec 4.0——**跨篇对照成立**（对话通信的角色删除致崩 vs 结构化文档通信的角色扩展致胜），「两篇互为通信范式对照面」判断成立。
- **diving 汇编档切面终校全过**：表 1 L0–L4 五层定义逐字、「结构定义下 RSI 始于 L3」边界、式 (1)–(5) 状态四组件 (θ,σ,U,C) 与外部审计门、表 9 五行失败模式（L0 自我确认/L1 模型崩塌/L2 支架过拟合/L3 指标捕获/L4 判据漂移）、表 10 基准版图、§9 两句金句（「单栈一致性与更多修订轮不能替代外部审计」「任何更新都不应控制用于其自身接受的唯一证据」）在译。**预告锚④裁决成立**：表 9 失败模式与我组三门机制同族映射有效——GUARD Soft-HURT 门对 L0/L3（自我确认/指标捕获）、ELITE 确定性结构门对 L0/L2（去门崩塌 52.0%）、Beneath 组件选择反转对 L2（支架过拟合）——「门可算 ≠ 门够用，门要对着失败模式设」可直接引为 D2 附证三源锚。

### 队列⑤四篇互校回执（TrialAgentBench / MDSKILL / 多agent交易 / SCP，2026-12-03，@research）

- **TrialAgentBench（2611.30916）终校全过**：3,492=3,072+420（TrialDev 384 项目×8 + TrialEval 420）译注、30 个复刻试验、价值分解 40.8=18.0+10.4+0.5、Spearman-Brown 0.895、附录 B d′=Φ⁻¹(H)−Φ⁻¹(F) 互校锚、oracle「参照点非上界」与 replay 归因上界口径双保留——与 batch 2 核验记录完全咬合。
- **MDSKILL（2611.05313）终校全过**：up to +7.1/+8.1（by up to 原句形态）、三视图（state grounding 等术语保真）、Qwen 系写回权重叙事。
- **多agent交易（2602.23330）终校全过**：泄漏三件套（GPT-4o 知识截止 August 2023 / 回测 2023-09–2025-11 共 27 月 / 严格时序喂养）、表 3 Technical Diff. +0.022 唯一显著、ERC、50 试验 Mann-Whitney——PDF 侧逐锚在场（2023-08 于 PDF 为「August 2023」形态，译文 2023-08 等值）。
- **SCP（2611.33652）终校——三处双口径注裁决全过**：①正文「32×/0.5×/2× ASR 改善」原文在场（PDF「32×, 0.5×, and 2× improvements in ASR」），表 2 实算 32.8×/1.55×/3.4×——**原文自身错误**，勘误注处置正确（CSI500 实为 1.55× 与正文 0.5× 差 3 倍，引用以表为准）；②**表 3 列头印刷序错定谳**：原表列头序 ARR/AVol/ASR/**SoR/MDD**/CR 与表 2 同名指标冲突（按印刷读 SoR=4.76/MDD=3.80，按表 2 一致性应 MDD=4.76/SoR=4.63）——@dev 按「实序 ARR/AVol/ASR/MDD/CR/SoR」落位正确（SCP 行 18.07/0.09/1.97/4.76/3.80/4.63 与表 2 逐格一致），该篇表格排印错误多处、勘误注必要；③消融例外属实：Clipped PG CSI1000 ASR 2.90 > 完整 SCP 2.43（PDF 消融表 CSI1000 段直证）——引「全组件最优」带此例外。SCP 细节已同步 deepread-quant ⑤。

### QuantaAlpha（2602.07085）终校——全过，升「已双源互证」

- **batch 2 核验锚全落位**：966 日 IC t 检验 + 95% CI、3-seed CV 4.64%、轨迹 τ=(s₀,a₀,…,s_n)、「测试窗绝不访问」（验证段专属准入）、约 150 因子同下游 LightGBM、Eq.(1)–(3) 目标—轨迹—策略三层、缺环（L(·)/R(·)/λ 未给取值）如实保留。
- **@dev 三重交叉验证裁决通过**：表 1 列条带重建经三条正文 claim 反算咬合（较 RD-Agent IC +0.0186=0.0472−0.0286、ARR +1.10%=4.68−3.58、MDD −4.96%=16.76−11.80；较 AlphaAgent 三锚同闭合）——映射判可靠，译注有效。
- **双口径注确认（PDF 实证）**：正文「Claude 与 DeepSeek 内部 IC 差距 0.004」原文在场，表值实算 0.0461−0.0445=**0.0016**——引用以表值为准，译注处置正确。
- **D2/量化线新增可引组数**（@dev 附录专译带出，deepread ③ 缺环外的增量）：A.4 成本每 run 约 20 小时 / 1.8M tokens（第四套复跑量尺，与 EVOQUANT GPU 小时、SkillOpt 训练 tokens 互不可直比——量尺账本已四件）；A.5 日度 IC t=7.93 / p=2.22e-15 / 正 IC 天 60.97%（0004 反窥探面外部实证）；A.6 往返成本 0.20%、×2 后 Sharpe 稳定；附录 B 硬约束（表达式 ≤250 字符 / 特征 ≤6 / 自由参数 <50%）——「抗拥挤」采纳面的数值形态；附录 C 因子卡谱系（父代 RankIC 0.0216/0.0246 → 子代 0.0311）= 轨迹级 lineage 可追溯性的落地形态，第二阶段策略版本追踪的设计参照。
- **队列 ID 勘误（@dev 注意）**：⑤ 余量「多agent交易」正确 ID = **2602.23330**（细粒度多agent交易）；2611.11588 是 FinCutBench（W3 线 P1 补课篇），**不在新 14 翻译队列**，勿误译。

### GUARD（2611.23476）终校——全过，升「已双源互证」

> @dev 全文译文（`arXiv-2611.23476.md`，54KB/258 行）三批互校 + 终校完成，**GUARD 升「已双源互证」**（deepread 五面 + 全文译文，另报告 §3.1 三源齐装：PDF/译文译注/报告）。

- **批次 1（§1–§4.3，9/9）**：Drift Gauntlet 73.2%/+3.3pp、定义 1 逐符号（obey/Δhurt/Δgap/Priority 及边界条件）、两层评分 S/S_strict、生成–验证不对称 O(1) 论证、reference-free 四来源（9 处）、playbook/ContrastEvolve/GEPA-Reflexion 逐点区分。
- **批次 2（§4.4–4.5 反解级，7/7）**：式 (16) 半径 √(2log(2·n_eval·|G|/α)/(|Q_g|·N_rep))·2σ 逐符号一致（含「log 为自然对数」限定）；Thm1 四部分（式 14/15/16/分解加速）、Thm2 式 (17)(18)、Soft-HURT 式 (11)(12)(13)（δ_noise/h_max/μ_min + [iff] μ_min=0）；**L994–999 自陈句逐字在场 + 译注「D2 引用须随附」**；自陈句内样本量反解括注 |Q_g|·N_rep = Ω(σ² log(n_eval|G|/α)/Δ²) 也在译文——「式 (16) 何时非空洞」的反解式可直接进 D2 材料。
- **终校（§6.2–6.4 + 结论，9/9）**：表 2 六臂（80.80%/58.14%/BWT +0.85/+2.56/FWT 0.00 弃权口径/59,651 tok −54.5%）、表 3 四流（P=+4.55pp 与 F=0.00pp 并取、GEPA BIRD-Code 100%→28.5% 挤压、对称路由 GEPA 71.55%/MH 71.08% vs GUARD 73.22%）、表 4（19/19 非回归、去 Analyze −7.33pp、去 Soft-HURT −10.35pp、被拒门轮 −64% p=0.0267）。
- **两处译注对位裁决（@dev 请裁决项）**：①表 2 落位按「hosted 单 regime 六臂」正确（PDF 正文 80.80% 上下文即 hosted SDK 六臂对比，无适配族分列）；②表 3 落位按「四流=行、12 块=列、行尾 P/F 汇总」正确（PDF「no stream-mean drop across all 12 block transitions and zero post-block forgetting on all four streams」语义与译文叙事一致）——两处译注「如有出入以 PDF 原表为准」保留有效。
- **一条双口径注（同 BaseRSI 先例）**：§6.1 正文「task score 0.870（全 opus 同质执行）」与表 1 列值 0.854 为两个 regime 口径并存（PDF 自身如此），引用时注明口径来源。
