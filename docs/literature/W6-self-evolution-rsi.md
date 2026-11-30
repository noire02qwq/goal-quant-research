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
| **A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve**（arXiv 2507.21046v4，清华 Gao 等，2026-01 修订） | 自进化 agent 统一形式化：系统 Π=(拓扑 Γ, 模型 ψ, 上下文 C, 工具 W)，自进化策略 = 变换 f(Π,τ,r)=Π′（依轨迹 τ 与内外反馈 r）；按「进化什么（prompt/记忆/工具/权重）×何时（test-time/pre-test）」全谱分类 | 给 IN4 自进化第一版一个可引用的形式化锚：我们的记忆沉淀+目标改写 v2 = 对 C（上下文/记忆）与 Γ 的 L2 级变换 | 摘要+形式化定义级（全文 PDF 已入库） |
| **Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops**（arXiv 2607.07663v2，2026-07） | 1250 篇综述（2024–2026）；两轴分类：改进对象（部署行为/权重/评估器/研究过程本身）×闭环程度（HITL→全闭环）；核心论断——**验证层级**（形式验证器＞执行反馈＞learned judge＞内在信号），已证明的自改进强度沿层级分布；Mirror Loop 实验：无外部反馈十轮自评信息量降 55%，第 3 轮插入一次外部验证即恢复前进 | **方向结论主依据**：我们报告门（机器强制 τ_b/回撤/成本，0006）= 执行反馈档（第二级），高于 learned judge；审批（IN5 人判）对应「研究方向设定留在环外」——设计与文献层级一致 | 核心章精读（§5.2 验证层级 + §3.5 harness 自进化 + 摘要） |
| **The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements**（arXiv 2611.23068，上科大+字节，2026-11-17，三天前） | 1030 次独立进化跑/210 万测试轨迹/1000 万 LLM 调用：**进化瓶颈在可靠识别改进而非提出改进**——候选级选择≈抛硬币（P2），误差逐轮复利（P3）；方法级边际（中位 3.4pp）小于同法两次独立跑之差，已发表排名多半靠运气；大增益审计：单句规则复现中位 90% 增益=评测捷径 | **对 US7 单轮迭代走查的直接校准**：两版对比若真差异低于评测分辨率则选择退化随机——支持「两版同门+同 fixture 对比」（我们 τ_b 多 seed 两档=降 σ² 手段）；结论「提高反馈分辨率与更强的进化算法同等重要」正是报告门存在的文献依据 | §1–§4 精读（PDF 文本层） |
| **Can Coding Agents Sustain Continual Evolution without Forgetting?**（arXiv 2611.03219，清华 THU-Agent，2026-11） | 持续 harness 进化实证：后续数据集进化显著摧毁先前能力——SWE-Bench 94.0% 经 FeatureBench 五轮进化跌至 32.0%（相对 -66%）；灾难性遗忘是 harness 自进化主要风险 | 支持既有纪律：code_version 版本化可回滚 + backtest 既有用例零红 + 应用走审批（得新失旧需人判）——「单轮、走查式、经审批」的保守口径有文献背书 | 摘要级（详摘） |
| **Self-Improvement Memory Enables Continual Recursive Self-Improvement（SIM/CRSI）**（arXiv 2611.18856，2026-11） | 自改进记忆：按「复发问题」分组编辑，记录 rationale+预测结果+观察结果+评估上下文；跨数据集/跨模型续跑平均 +2.36pp（p=0.003）胜 harness-only 续跑 | 与 memory_lifecycle（IN4 记忆蒸馏）同构；**可采纳字段建议**：蒸馏条目补「预测 vs 观察」成对字段，使经验可被后续验证 | 摘要级（详摘） |
| **Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses**（arXiv 2611.22299，2026-11） | 自改进 harness 统一框架：四可编辑组件（上下文/控制/动作接口/验证恢复）×四阶段环（诊断→提案→验证过滤→部署路由）；门控模块化更新优于全量重写；防 prompt 膨胀/基准博弈/**评估器篡改**（评分器只读隔离于沙箱外） | 评估器篡改防御与审批 digest（sha256 规范化）+consume 原子性同族；「模块化更新+验证门」与 static_scan+报告门+单轮迭代架构同构 | 摘要级（详摘） |
| Evaluation-Free RSI for Coding Agents（Elite）（arXiv 2611.21056，2026-11-16） | 免下游评测的自改进：探索后整合互补机制而非择优单一子嗣；SWE-bench Pro 60→85.6（DGM 86.7/HGM 88.3）但零候选任务评估、快 8.8×/3.2× | 仅摘要级：与量化场景远（我们依赖回测=执行反馈，属更高验证层级，不采纳免评估路线） | 仅摘要级 |
| EvoCodeAgent（arXiv 2611.06328） | 架构-代码协同进化+经验引导修复： evolving state + 工具落地验证证据 + 可复用修复经验抽象 | 仅摘要级；「修复经验抽象为可复用知识」与蒸馏同向 | 仅摘要级 |
| Evolver（arXiv 2611.07595） | 探索轨迹转化为进化能力（经验条件化执行，Claude Code 上验证） | 仅摘要级 | 仅摘要级 |
| Beneath the Surface（arXiv 2611.07624） | harness 进化深检：16 个进化 agent 全部「得新失旧」；可靠性升 5.2pp 可能伴随丢 10 个原覆盖任务；多数可靠性增益提高部署成本 | 仅摘要级；与 2611.03219 互证遗忘+成本面 | 仅摘要级 |
| Diving into Reliable Self-Evolving Agents: A Survey（腾讯混元+浙大，project page） | L0–L4 五级自进化分级（输出级→模型级→脚手架级→改进器级→判据级）；**RSI 结构性起点在 L3**（改写自身改进机制），L4 改判据；可靠自进化要求证据在更新边界之外 | 定位锚：我们第一版=L2 脚手架级（记忆/计划/目标改写），**L3+ 不碰**——与 Non-Goals「多轮自主优化留 Phase2」的边界划分一致 | 摘要级（project page 分级框架） |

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

- 2507.21046 与 Diving survey 两篇为**摘要/定义级**，其分类细节未逐章核过——引用时只引形式化定义与 L0–L4 分级框架，不引未核细节（规范 §3）。
- 2611 系列均为近两周新论文，未经时间检验；Resolution Hypothesis 数据量最大（10M 调用）但其「单句复现 90%」审计依赖 GEPA/SkillOpt-Lite 释放产物，泛化性待看社区复现。
- 本笔记检索面偏 agent/harness 侧；RSI 的权重侧（self-reward RL、自蒸馏）与理论侧（Gödel machine 谱系）仅经 2607.07663 转述，未直接精读原始文献——若后续要引用 Gödel machine 形式化需补 Schmidhuber 2003 原文。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

#### 补课：2611.18856 SIM/CRSI
**①形式化（原「薄」）**：设定 σ=(M,X)，X_evo⊥X_eval，只有 evolve 集反馈可用于提案、选择、更新 SIM 与停机（L123）；一轮 C_t=P(H_t,F_t,D_t)、H_{t+1}=S(H_t,F_t,C_t,F_t^C)，无候选被接受则 H_{t+1}=H_t（式(1)，L125-128）；连续设定 cross-dataset（X_S≠X_T、M_S=M_T）与 cross-model（M_S≠M_T、X_S=X_T），改进量=J(终)−J(起)（L130）；SIM 条目 m_i=c_i,[(a_ij,o_ij,p_ij)]_j，a=修改与理由、o=预测与观察结果、p=来源(domain,benchmark,policy,round)，且「Predictions ... are recorded before evaluation and checked afterward」（式(2)，L150-158）；记忆条件化后 C_t=P(…;M_t)、H_{t+1}=S(…;M_t)、M_{t+1}=U(M_t,e_t)（式(3)，L162-165）；四条件 Cold Start(H₀,∅)/Harness Transfer(H_S,∅)/Problem-Only(H_S,M_S^c)/Full SIM(H_S,M_S) 同起点同轮数同候选预算（L165-167、L190）；条目按 root-cause 文本确定性合并、无相似度模型（L730），记录为单 JSON 文件（L747-754）。
**②推导链（原「无」→无推导可补）**：无定理/证明/界；只有记分式——pass@1=(100/n)Σ_iΣ_r y_ir/5（式(4)，L583-589）、文本分类 accuracy=100/(5n_q)ΣΣy_ir（式(5)，L613）、workspace 三基准等权 (1/3)Σ_b S_b（式(6)，L623）；配对检验属 ③（本笔记已「有」）。**缺环**：贪心选择、记忆更新 U 与「根因匹配」均无正确性论证——匹配由 proposer 自判、无独立相似度模型（L730）。
**④benchmark 构造（原「薄」）**：四域迁移 TB2.1→TB4（coding）、3 数据集→8 数据集（text cls，目标八集均「absent from source RSI」）、Harvey LAB→JobBench+GDPval+APEX-Agents（workspace，等权均值）、EngDesign→Frontier-Eng（engineering，冻结 verifier、medal 1.00/0.67/0.33，不使用 LLM judge）（L567-570、L617-631）；切分「split uniformly at random ... without stratification by category, difficulty, or source dataset」为等半、奇数时 evolve 取偶数，切后不删任务（L575）；只有 evolve 分数与轨迹进优化器，held-out 不回传（L577）；规模（表 4）TB2.1 89=44/45、TB4 66=33/33、text cls 412 例与 1,000 例、workspace 160/220/480/merged 765、engineering 67/47，均 5 rollouts/任务（L596-599）；预算 N=10 轮、k=5 候选/轮，coding 一轮约 4h（1.7h 评测+34min 采样）（L647-649）；种子 AHE/Terminus-2、NoMemory/FewShotAll、ReAct+MCP（L188、L655-661）；防泄漏：Frontier-Eng 与 EngDesign 重叠 7 子题记 0 分但留分母（L633）。**缺环**：workspace 统一用 Gemini 3.8 Flash 作 judge（「differs from RRSI's mixed judge configurations」，L617），无人工一致性核验；除 coding 配对外每条件仅一跑（L690）。
**⑤局限（原「薄」）**：自陈「Within our compute budget, independent RSI repetitions focus on coding; the other domains are evaluated with one run per condition」（L385）；只测「compatible harness interfaces」、固定优化器的 planning/search、「evaluate SIM as a complete procedure」（不能归因子部件，L385）；未来「more repeated runs and longer transition sequences」（L387）；伦理声明承认「A self-modifying harness could satisfy an evaluator without solving the intended task」与「Workspace scores may also reflect biases of the LLM judge」（L391）；共享 harness 实验「Each procedure is run once ... small differences do not establish statistical equivalence or a ranking for each model」（L722）。

### G3-9｜The Resolution Hypothesis（2611.23068，W6）｜补②（锚点：W6 §2 该行后）
- **②推导链：薄 → 有**。§3.1 形式化 `Ŷ(A)=Y(A)+ε`、`Y(A)=E[Ŷ|A]`，按全方差定律 `Var(Ŷ)=E_A Var(Ŷ|A)+Var_A E[Ŷ|A]` 分出 σ²（评测噪声）与 τ²（跑间真实质量方差）（L73–77）；推论：单件增益受 σ² 限制，两方法之差受 τ²+σ² 限制（L77）。式(2) 检验力样本量 `N≥2(z_{1−α/2}+z_{1−β})²(τ²+σ²)/Δ²`（α=0.05、power 80%，L101–105），据中位边际 3.4 pp 算出需 5/10/19/23 跑（Terminal-Bench 下四分位边际需 181 跑，L105）。由假设导出三条可检验预测 P1–P3（L62）：P1 提案非瓶颈（Quality@K 49.2%@K=1 → 61.8%@K=100，L148）；P2 选择≈随机（执行分择优 49.7% vs 50%、秩相关 0.054、原生双 rollout 算子 48.6%，L201）；P3 误差复利（终轮噪声修正 τ̂² 达 4.2–24.5 pp²，每轮噪声选择即 τ₀²=0 的随机游走，L215）。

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
