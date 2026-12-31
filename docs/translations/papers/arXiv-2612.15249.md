# HarnessWorld：前瞻学习——面向智能体 Harness 递归自改进的高效化（HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses）

> 来源：https://arxiv.org/abs/2612.15249
> 原文：docs/papers/arXiv-2612.15249.pdf（v1，2026-12-09）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§5 + 式 (1)–(17) + 表 1–3 全值；附录 A–E 关键件【表 4/5、评估协议公式】+ 诚实声明；参考文献保留原文）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**上批 P1-④——轨 A 热门、评估成本面**：world model 预测替代真实评估〔少评 60%+、GPU −44%〕——「评估成本」这条 0008 之外的新设计轴）；docs/three-angle-research-report-2026-11.md（W6 RSI 线）
> 发表信息：arXiv:2612.15249v1 [cs.AI]；作者 Jiakang Yu¹²*（*在 SUSTech 访学期间完成）、Yun Chen³、Jian Yang⁴、Pinyan Lu³、Guanhua Chen¹（¹南方科技大学、²江汉大学、³上海财经大学、⁴北京航空航天大学）

> 译注（互校锚点）：①**世界模型 = 把 harness 编辑建模为状态转移**（式 1–5：E_t 候选编辑集→Apply 确定性应用→(S_t,ΔH_t^k)→S_{t+1}^k 潜在转移→式 (4) (B̂^k,Ô^k)=W_θt(CX,S_t,ΔH_t^k) 联合预测行为+绩效）；②**多步 lookahead 路径评分式 (9)-(12)**（沿预测后继态续提编辑、**V_t^k=Σw̄·ᨿᚤ 加权平均**、**只评最高分路径第一步**）；③**双分片不回归准入式 (14)**（held-in 与 held-out 双 ≥ 且一严格——**与 RSIBench 门同构的双分片门**）；④**在线学习式 (15)-(17)**（accepted+rejected 转移全入经验集教训、LoRA 在线更新）；⑤**表 1 全 11 行×2 基准**（HarnessWorld **63.6% vs Full Eval 61.9%**/**49.5 vs 48.6**；3,234 exec = **−62.5%** vs 8,634；GPU **90.7 vs 162.6 = −44.2%**；SW 48.1 vs 84.2 = −42.9%；**Online WM (Single-Step) 55.8 vs HarnessWorld 63.6 同 exec 数**）；⑥**表 2 选择质量（Regret 3.78 最低/Hit@1 60% 最高/ρ=0.22 最高/MAE 8.39 最低）**；⑦**表 3 行为建模消融**（w/o Input 54.4 < w/o Output 56.8 < 全 63.6——**输入态比输出目标更关键**）；⑧**表 5 lookahead 深度敏感性**（D=4 默认最优 63.6/90.7h；D=5 反降 59.5/92.4h——**深度非单调**）；⑨图 4 在线适应曲线（9 转移后 paired regret 降 0.33 pp=表 2 差）；⑩设定（Qwen3.8-27B 全四角色/LoRA r=8 α=16 仅 World Model 可训；T=10、K=4、R_eval=2、AppWorld 90/57、ScienceWorld 120/60、ctx 262,144）——均在译文落位。

## 摘要

递归自改进允许智能体修改治理其行动的软件（harness）以使 harness 设计部分自动化。**跨任务测试候选编辑需反复模型调用与环境交互。**世界模型可经在真实执行前预测编辑效果来降低该成本。但**单步分可低估「使能后期增益的编辑」，而固定模型会随状态与编辑分布漂移失去准确性**。我们提出 **HarnessWorld**——把 harness 编辑建模为状态转移、联合预测智能体行为与任务绩效。多步前瞻中 HarnessWorld 从预测后继态提后续编辑、按预测任务分加权平均排路径；**只对最高分路径的第一步编辑做真实评估**，并使用来自采纳与拒绝编辑的观察转移在线更新世界模型。对比穷尽评估：**AppWorld 更高总 Task Goal Completion、ScienceWorld 更高总 Mean Final Score；每基准减少 >60% 计分任务执行；端到端 GPU 小时 AppWorld −44.2%、ScienceWorld −42.9%。**

## 1 引言

RSI 中 AI 系统用经验与反馈修订自己、每次修订为后续改进起点。Agent harness=管理提示/记忆/技能/工具并编排工作流（Wei et al. 2026）的软件层；手工适配每模型行为需反复工程投入 → 智能体可用 RSI 在**固定底层模型权重**下修订自己 harness 使适配自动化（Zhang et al. 2026a）。执行驱动方法（Lee et al. 2026; Zhang et al. 2026a）**对每个候选编辑在评估任务上跑修改后 harness**——交互环境里**连最终被弃的编辑也要模型调用与环境交互**→成本跨候选×任务×优化轮累积。

受「语言世界模型模拟行动后果」（Zuo/Li/Yang/Fang 2026）启发：**如何用「行为与任务绩效的预测」指导选哪个 harness 编辑去真实评估？**两挑战：①**编辑可能只带来即时小幅增益、却揭示后续编辑能处理的失败**（单步分低估）；②**随 harness 演化、状态与编辑分布在轮间漂移 → 固定世界模型预测后期编辑后果时可靠性下降**。

HarnessWorld（图 1）：**把每候选编辑建模为「harness+行为+任务绩效」定义的状态间的潜在转移**；给定当前态与提案编辑，WM 预测结果行为与绩效。lookahead 时为每候选建一条假设路径：沿路 WM 预测后继态、Proposer 以之为条件生成后续编辑；**按预测任务分沿路加权平均给路径打分**、**只对最高分路径第一步做真实评估**；在线学习用**采纳与拒绝编辑**的观察转移更新 WM；计划从保留 harness 带更新 WM 继续。

**贡献三条**：①把 harness 编辑动力学形式化为条件状态转移、联合建模「给定当前态+候选编辑」下的行为与绩效；②HarnessWorld——多步 lookahead 选候选并在线更新 WM；③两基准最终总分高于全评估且每基准少 >60% 计分执行；**AppWorld 固定执行数下胜 Online WM (Single-Step) 7.8 pp**。

## 2 相关工作（要点）

**2.1 Agent harness 的 RSI**：哥德尔机（证益可改自身代码）；组件级（Reflexion 情景记忆/Voyager 技能库）；系统级（ADAS 元智能体编程/DGM 档案进化/**HyperAgents 任务求解+自改进单程序**）；**权重固定改 harness 线**：Meta-Harness、**AHE/Self-Harness/HarnessCompass**、Harness2（当前任务精化+经验向导后续）、**RHO**（回溯轨迹分析+自验证/自一致/成对自偏好、免外部评分）、RRSI（提案正则化+候选选择）、**HarnessPro**（性能-成本权衡、LLM 测试+Pareto 选择）、ParetoSaddler（质量成本 Pareto 筛选、推迟部署选择）。**HarnessWorld 沿假设编辑路径预测行为与绩效选下一编辑。** **2.2 语言智能体的世界模型**：视觉 WM（Ha–Schmidhuber 2018 RNN 潜在空间预测/Genie 无标注视频生成交互环境）；LLM 文本 WM（「From Word to World」/Qwen-AgentWorld 大规模交互轨迹训练/WebEvolver 共进化 WM 预测下一网页观察/CoMAP 共进化文本 WM+策略/WorldEvolver 用预测误差规则在线改上下文）；行动干预后果（EvoBelief 可证伪规则/Memento 3 规则书编译为可执行状态转移程序/RSI-Anything JEPA/WEVA 过滤违反前置条件序列）；**研究 WM**（预测候选研究干预增益/LM2LM 冻结研究 WM 打分+观察结果校准）；**智能体自修改**（BCO 信念文档记录 scaffold 编辑效果、评后修订/**可编辑改进动力学模型**预测草稿代码改动的任务级后果）。**HarnessWorld：预测后继态指导下一编辑提案、跨步预测绩效决定路径分。**

## 3 方法

**3.1 总览（图 2）**：Task Agent 在当前 harness 下执行；Proposer 生成候选编辑；Behavior Descriptor 从 held-in 轨迹出自然语言行为摘要；WM 预测每候选编辑下 Task Agent 的行为与绩效。**演化期间 Task Agent/Proposer/Behavior Descriptor 参数固定，唯 WM 在线更新。**H_t=第 t 轮保留 harness；held-in 评估给执行轨迹+绩效；行为态 B_t（聚合全部 held-in 轨迹的自然语言、抓定期模式）；结果态 O_t（held-in 绩效测量）。给定任务域描述 CX 与当前态 **S_t=(H_t,B_t,O_t)**，Proposer 提候选编辑。多步 lookahead：每候选开一条假设路径（Proposer 可按 WM 预测后继态续提编辑）；选**预测价值最高路径的第一步**、只在 held-in 与 held-out 上真评所得 harness；**双分片不回归准则**决定保留与否；评估后果供在线 WM 监督。

**3.2 问题形式化（式 1–5）**：第 t 轮 Proposer 至多生成 K 候选编辑（去无效去重）→ **E_t={ΔH_t¹..ΔH_t^{K_t}}, K_t≤K**（式 1）；**H_{t+1}^k=Apply(H_t,ΔH_t^k)**（式 2，确定性应用）；每候选诱导潜在转移 **(S_t,ΔH_t^k)→S_{t+1}^k=(H_{t+1}^k,B_{t+1}^k,O_{t+1}^k)**（式 3，B/O 为「若在 H_{t+1}^k 下评 held-in 会观察到的」行为与结果态）；**代码变换确定性、但行为与绩效后果在执行前未知** → WM 预测 **(B̂_{t+1}^k,Ô_{t+1}^k)=W_θt(CX,S_t,ΔH_t^k)**（式 4）→ 组合成预测后继态 **Ŝ_{t+1}^k=(H_{t+1}^k,B̂_{t+1}^k,Ô_{t+1}^k)**（式 5）。q_in(O)=held-in 结果态的主指标值（越高越好）。**目标：经行为与绩效预测改进编辑选择、把真实评估限于所选编辑产出的 harness。**

**3.3 世界模型引导的 lookahead 规划**：**路径构建**（式 6–9）——每有效候选建一假设路径；最大深度 D（初候选计第 1 步）；T−t 轮剩余 → 有效深度 **D_t=min(D,T−t)**；初始 Ŝ_{t,0}^k=S_t、H_{t,0}^k=H_t、ΔH_{t,1}^k=ΔH_t^k；每深度 d：**H_{t,d}^k=Apply(H_{t,d−1}^k, ΔH_{t,d}^k)**、**(B̂_{t,d}^k,Ô_{t,d}^k)=W_θ(CX,Ŝ_{t,d−1}^k,ΔH_{t,d}^k)**（式 7）、Ŝ_{t,d}^k 组成；d<D_t 时 Proposer 以 CX 与预测后继态采样续编辑 **ΔH_{t,d+1}^k∼P_ψ(·|CX,Ŝ_{t,d}^k)**（式 9，ψ=固定 Proposer 策略）；**预测行为态通过描述「可为下一编辑提供信息的执行模式」补全预测结果态**。**终止与评分**（式 10–12）：达 D_t / 无有效续编辑 / 路径内 harness 重复 / 后续预测无效 → 终止；L_t^k=有效预测步数；**早终止路径的最后有效预测 held-in 分沿深度 D_t 前推 ᨿᚤ_{t,d}^k=q_in(Ô_{t,min(d,L_t^k)}^k)**（式 10）；**路径值 = 沿路预测 held-in 分加权平均 V_t^k=Σ_{d=1}^{D_t} w̄_{t,d}ᨿᚤ_{t,d}^k、w̄_{t,d}=w_d/Σ_j w_j**（式 11、权重在有效视野上归一）；**候选选择 k*=arg max_{k∈I_t} V_t^k**（式 12、平局按提案序）；**只评所选路径第一步 ΔH_t^{k*} 应用于 H_t 的 harness**；无合格候选则保留当前 harness 与 WM 参数、空过本轮。**附录 C 图 5 初始 AppWorld harness**（DeepAgents 默认系统提示「You are an autonomous AppWorld assistant…execute_appworld_python」+ 全空配置位）。

**3.4 在线 WM 学习**：**真评与保留**——所选候选在 held-in 与 held-out 双评得观察态 S_{t+1}^{k*}（式 13）；**采纳 ⇔ q_in(O_{t+1}^{k*})≥q_in(O_t) 且 q_out(H_{t+1}^{k*})≥q_out(H_t)、至少一严格**（式 14 含 at 二元）；**被拒编辑不触发下一排名候选的评估**（与 Full Evaluation 的差异）。**训练**：每被评编辑的 WM 输入 u_t=(CX,S_t,ΔH_t^{k*})、目标 v_t=(B_{t+1}^{k*},O_{t+1}^{k*})（式 15、held-in 上观察）；观察转移入累积经验集 D_{t+1}=D_t∪{(u_t,v_t)}（式 16、**采纳与拒绝全含**）；更新=最小化自回归预测损失 **L_{t+1}(θ)=−E_{(u,v)∼D_{t+1}}[Σ_{j=1}^{|v|} log p_θ(v_j|u,v_{<j})]**（式 17）；θ_t→θ_{t+1}；**新真实反馈可用且还有下一轮时才更新**；WM 学单步转移、HarnessWorld 经预测后继态多步规划。

## 4 实验

**4.1 设置**。**基准**：AppWorld（可执行 API 交互编码；held-in **90** 任务/TGC；held-out **57**）与 ScienceWorld（文本科学推理；**120/60** 实例、Mean Final Score 原生刻度）。**实现**：Task Agent/Proposer/Behavior Descriptor 参数全程固定（Proposer 与 Descriptor 共享模型、不同提示）；**在线更新只训 WM 的 LoRA 适配器**、预训练骨干冻结；环境不变。**T=10 轮、K=4 候选/轮；lookahead D=4（AppWorld）/D=3（ScienceWorld）**。**九基线**：Full Evaluation（全评、选当轮 held-in 最高）、Random/Direct/Self-Reflection Selection（无显式 WM）、**Frozen WM（Pointwise/Listwise/Multi-Step）**、**In-Context Memory WM**（经验入上下文、参数不动）、**Online WM (Single-Step)**（在线更新但只按第一步预测排）。**评估协议**：同切分同候选上限；Full Eval 每轮全评、选择类至多评 1 个；**双分片门槛准同式 (14)**；TGC（AppWorld 主指标）/Mean Final Score（ScienceWorld）；Overall=两分片按任务数加权（式 19）；**选择质量**在 Full Evaluation 生成的同一 **10 个 AppWorld 候选池**（≥2 有效非等同候选）上比 Regret/Hit@1/ρ（Spearman 候选决策分 vs 观察 held-in 分）/MAE（式 20–23）；**成本**=计分执行数 + 端到端 GPU 小时（含初评/行为摘要/提案与选择/WM 推理含 lookahead/在线更新；附录 B：**Qwen3.8-27B 全四角色、BF16、ctx 262,144、关 thinking；双 NVIDIA L40；LoRA r=8/α=16/dropout 0/q_proj,v_proj/AdamW lr 2e-5/3 epochs/seq 16,384/批 16；R_eval=2；温度：Task Agent 0.0、Proposer 0.7（输出上限 16,384）、Descriptor 与 WM 0.0**）。**防时间泄漏**：WM 只能看更早轮反馈、在线更新只用观察 held-in 转移；共享池评估的选择指标只在选择后用；**held-out 轨迹与分数排除出行为态/结果态/WM 输入与训练目标**。

**表 1 两基准最终性能与计算成本。**

| 方法 | AppWorld TGC in | out | Overall | Exec | GPU(h) | ScienceWorld in | out | Overall | Exec | GPU(h) |
|---|---|---|---|---|---|---|---|---|---|---|
| Initial Harness (H₀) | 29.4 | 38.6 | 33.0 | — | — | 39.8 | 34.5 | 38.0 | — | — |
| Full Evaluation | 55.6 | 71.9 | 61.9 | 8,634 | 162.6 | 49.4 | 46.9 | 48.6 | 10,440 | 84.2 |
| Random Selection | 33.3 | 41.2 | 36.4 | 3,234 | 56.5 | 41.8 | 34.5 | 39.4 | 3,960 | 30.7 |
| Direct Selection | 38.9 | 46.5 | 41.8 | 3,234 | 62.3 | 41.8 | 35.4 | 39.7 | 3,960 | 31.2 |
| Self-Reflection Selection | 35.0 | 46.5 | 39.5 | 3,234 | 63.6 | 41.9 | 38.5 | 40.8 | 3,960 | 31.6 |
| Frozen WM (Pointwise) | 41.1 | 46.5 | 43.2 | 3,234 | 61.5 | 43.4 | 36.3 | 41.1 | 3,960 | 37.2 |
| Frozen WM (Listwise) | 42.8 | 50.0 | 45.6 | 3,234 | 65.3 | 43.6 | 36.2 | 41.1 | 3,960 | 37.1 |
| Frozen WM (Multi-Step) | 48.9 | 54.4 | 51.0 | 3,234 | 68.9 | 45.2 | 41.9 | 44.1 | 3,960 | 41.4 |
| In-Context Memory WM | 42.8 | 61.4 | 50.0 | 3,234 | 74.1 | 43.6 | 38.8 | 42.0 | 3,960 | 42.9 |
| Online WM (Single-Step) | 55.0 | 57.0 | 55.8 | 3,234 | 77.3 | 43.3 | 40.2 | 42.3 | 3,960 | 43.5 |
| **HarnessWorld** | **58.9** | **71.1** | **63.6** | 3,234 | 90.7 | **51.8** | **45.1** | **49.5** | 3,960 | 48.1 |

**4.2 性能与效率。**AppWorld：**总 TGC 33.0→63.6%（vs Full Eval 61.9）**——held-in 更高（58.9 vs 55.6）、held-out 略低（71.1 vs 71.9）；每轮 ≤1 评估的基线中 Online WM (Single-Step) 最高 55.8%，HarnessWorld **held-out 71.1 vs 57.0 领先**（held-in 差距小：58.9 vs 55.0）。ScienceWorld：**Overall 49.5 最高**（vs Full 48.6；held-in 51.8>49.4、held-out 45.1<46.9）；双分片胜 Online WM（51.8/45.1 vs 43.3/40.2）。**成本：AppWorld 计分执行 8,634→3,234（−62.5%）、端到端 162.6→90.7 GPU h（−44.2%）；ScienceWorld 10,440→3,960、84.2→48.1 h（−42.9%）。同 exec 数下 HarnessWorld 多 13.4 GPU h、总 TGC 高 7.8 pp。**

**4.3 选择质量与在线适应。****表 2（10 共享池）**：HarnessWorld **Regret 3.78 最低**（Frozen WM Multi-Step 4.11；Random 7.11）、**Hit@1 60% 最高**（6/10 池选中最优；Multi-Step 50%）、**ρ=0.22 最高**、**MAE 8.39 最低**。**在线适应（图 4）**：独立 run 的 10 检查点（观察转移 0–9 个）对 Frozen WM (Multi-Step) 的配对 regret 降——**首次更新前=0、1 转移后略负、此后全部检查点低于冻结、6 转移后短暂回、9 转移后达 0.33 pp**（与表 2 差吻合）。**逐轮性能（图 3）**：AppWorld——HarnessWorld 第 9 轮首达终值 63.6%（Full 第 5 轮首达 61.9%）、两法维持到第 10 轮（累计 90.7 vs 162.6 h）；ScienceWorld——HW 从第 2–6 轮持 43.1、**第 7 轮单轮最大增益至 49.5**、维持到第 10 轮（Full 第 10 轮才首达 48.6）。

**4.4 消融（表 3，行为状态作 WM 输入 vs 预测目标）。**全配 63.6 → **w/o Output Behavior（去后继行为预测目标）56.8** → **w/o Input Behavior（去当前行为输入）54.4** → **w/o Behavior State（双去）49.7 最低**（held-in −15.6 pp、held-out −11.4 pp）——**「以当前行为态为条件」与「用预测后继行为态引导后续编辑提案」两角色都成立，且输入侧更关键**（与 §5 展望「把行为态放回输入或输出会掉最终总 TGC」）。

**表 5 lookahead 深度敏感性（AppWorld）**：D=2→56.8/81.8h；D=3→61.9/84.8h；**D=4→63.6/90.7h（默认，最优）**；**D=5→59.5/92.4h（反降）**。

## 5 结论

HarnessWorld 降低候选编辑评估成本：多步 lookahead 用预测后继态提案、按路径预测绩效评分；**采纳与拒绝编辑的观察转移全作在线学习数据**；两基准最终总分胜 Full Evaluation 且更少计分执行与 GPU 小时；AppWorld 行为态消融证输入/输出两角色必要；消除输入或输出的行为态会掉最终总 TGC。**下一步：测「更深 lookahead 多常改变所选第一步」及其后续绩效改进是否值得额外 GPU 成本。**

## 参考文献

约 40 条保留原文未译。关键锚：Schmidhuber 2007 哥德尔机、Shinn 2023 Reflexion、Wang 2024 Voyager、Hu 2025 ADAS、Zhang 2026b DGM、2026c HyperAgents、2026a Self-Harness、Lee 2026 Meta-Harness、Lin 2026a AHE、Zhang 2026d HarnessCompass、Wei 2026「Self-evolving agent harness」（2610.18813——**在库旧件，印证其引用链**）、Xu 2026 Harness2、Pan 2026a RHO、Xia 2026 RRSI、Pan 2026b HarnessPro、Qian 2026 ParetoSaddler、Xu/Zhao/Cui/EvoBelief/Memento3/RSI-Anything/WEVA/LM2LM/BCO/Xie 2026 改进动力学、Qwen-AgentWorld、WebEvolver、Ha–Schmidhuber 2018、Genie、Trivedi 2024 AppWorld、Wang 2022 ScienceWorld。全文见原文 PDF。

## 附录（A–E，关键件全译要点 + 诚实声明）

**A 基准与评估协议（全译要点）**：AppWorld 官方 train/dev 作 in/out；ScienceWorld 30 任务类型各取 train 4 变体（in）/dev 2（out）；每任务 R_eval=2 独立 rollout→任务内均→分片均（式 18）→Overall 样本加权（式 19）；**Exec=一切产生有效分的任务执行（含初评），GPU(h)=各分配区间 GPU 数×时长（含执行评分/行为摘要/提案选择/WM 推理含 lookahead/在线更新）**；Regret(式 20)/Hit@1(式 21)/逐池 Spearman ρ(式 22)/MAE(式 23) 全式在译；**防时间泄漏与数据隔离**（WM 只见更早轮反馈、在线更新只用观察 held-in 转移；共享池观察分只在选择后用于算指标；**held-out 分数只用于采纳与报告、其轨迹与分数排除出行为/结果态、WM 输入与训练目标**）。**B 实现与敏感性**（双 L40、Qwen3.8-27B 四角色、262,144 ctx、关 thinking、表 4 全超参：LoRA r8/α16/0 dropout/q_proj,v_proj/AdamW 2e-5/0.01/1.0/3ep/16,384/16 批；T=10/K=4/R_eval=2/D 默认 4/3；路径权重 (0.7,0.2,0.1,0.05)；每路径扩展续编辑 1；交互限 50/步限 100；三消融变体语义；附录 D 跨骨干与 test_normal 未见表 5 深度敏感性）。**C 初始 harness 与编辑钩子（图 5）**。**E Algorithm 1 完整演化流程。** 逐格数值请回 PDF。使用请以原文为准。
