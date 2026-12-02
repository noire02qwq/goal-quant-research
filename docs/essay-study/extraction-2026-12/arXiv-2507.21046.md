# A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve（arXiv 2507.21046）——成果提取与三档适用性

> 日期：2026-12-02 ｜ 作者：Claude Code 会话子代理提取，主代理核验结构与数字锚点（逐条依据行号未复核）｜ 来源：[arXiv 2507.21046](https://arxiv.org/abs/2507.21046) ｜ 本地：docs/papers/arXiv-2507.21046.pdf ｜ 译文：有，docs/translations/papers/arXiv-2507.21046.md
>
> 阅读范围：正文全读（L1–L4715，TMLR 01/2026 v4，正文 52 页，含 12 张表与 9 张图的题注；表 2、表 3 的单元格另以第 10、20 页页图核对）；参考文献 L4716–L5804 略过；PDF 内无附录、无补充材料。行号为 `pdftotext -enc UTF-8` 全局行号（CONVENTIONS §3.x）。按 BRIEF §7 综述变通：§2 写分类框架，§3 写框架要点与实证汇编，§4 逐条归档。
> 修订联动（2026-12-02）：§5、§6 指出的既有笔记与决策记录的出入，已直接修入对应文件；逐条处理见汇总笔记 §4.4。

## 1. 一句话定位

第一篇把「自进化 agent」当作一等范式系统编目的综述（L154-155、L4705）：给出 POMDP 环境加四元组 agent 系统的形式化 Π=(Γ,{ψ},{C},{W}) 与自进化变换 f(Π,τ,r)=Π′，沿 what / when / how / where 四轴整理文献，再附五目标评测框架、短程与长程标准化评测协议（表 10）和部署合规清单（表 12）。它没有自有实验，全部数字为转引。

## 2. 方法（详细）：分类框架与各维度定义

### 2.1 要解决的问题

既有综述把 agent 进化当作大分类里的子项，只覆盖孤立组件（L135-152）；「改什么、何时改、怎么改」三个问题没人系统回答（L152-153）。作者自陈这是 guiding synthesis 而非成熟范式综述，概念边界仍在协商（L155-159）。

### 2.2 框架与流程

#### 形式化（§2.1，L519-608）

- 环境：POMDP E=(G,S,A,T,R,Ω,O,γ)，反馈 R 以目标 g 为条件，取标量或文本（L523-545）。
- Agent 系统 Π=(Γ,{ψ_i},{C_i},{W_i})：Γ 是拓扑（节点按图或代码组织）；每节点有模型 ψ_i、上下文 C_i（提示 P_i 加记忆 M_i）、工具集 W_i；节点策略 π_θ(·|o)，θ=(ψ,C)；动作空间是自然语言空间与工具空间的并（L546-554）。
- 操作性定义（L593-602）：基于自身轨迹或反馈改内部参数、上下文、工具集或拓扑，以提升未来表现为显式目标。三条纳入判据：(i) 更新经验依赖，针对策略局限而非通用数据合成；(ii) 产生持久的策略改变，而非一次性指令跟随；(iii) 有自主探索或自发起学习机制。被动（仅由外部数据或日程触发）与主动对立，标准蒸馏被排除（L599-602）。谱系从 proto-evolution 到 strong self-evolution，不设硬性排除阈值（L603-608）。

#### 与相邻范式（§2.2，表 1，L609-765）

表 1 用 7 个二元维度（Runtime Context / Evolving Toolset / Dynamic Tasks / Test-time Adaptation / Active Exploration / Structural Change / Self-reflect & Eval）对照 curriculum learning、lifelong learning、model editing：三者全 ✗，自进化全 ✓（L676-744）。实质差异在正文：curriculum 只在静态数据集上改参数（L630-633）；lifelong learning 的记忆是训练时回放，自进化的记忆是测试时状态适应，且前者被动后者主动（L642-650）；model editing 不改非参数组件且依赖预设流水线（L667-669）。双透镜：前两者是问题设定视角，后两者是解法范式视角（L670-765）。

#### What to Evolve（§3，L769-1383，图 2、表 2）

四支柱九子维度。表 2（L790-1070）24 个方法的填点位置以第 10 页页图为准：

| 支柱 | 子维度 | 含义与代表 | 表 2 中标 • 的方法 |
| --- | --- | --- | --- |
| Model | Policy | 自生成任务或交互反馈改权重（SCA、SELF、TextGrad、AutoRule；L1083-1102） | SCA、RAGEN |
| Model | Experience | 构造环境、把经验变学习信号（AgentGen、Reflexion、AdaPlanner、RAGEN、DYSTIL；L1103-1122） | SCA、RAGEN、AgentGen、Expel |
| Context | Prompt | 提示优化：APE、ProTeGi、PromptAgent、PromptBreeder、SPO、ACE、DSPy、Trace、MASS（L1181-1213） | Promptbreeder、MAS-Zero、MASS、SPO、TextGrad、ADAS、AFlow |
| Context | Memory | 记忆进化：SAGE 遗忘曲线、A-mem、Mem0 的 ADD/MERGE/DELETE、Memory-R1、ReasoningBank、AWM、MUSE（L1138-1176） | AWM、Mem0 |
| Tool | Creation / Mastery / Selection | 创建（Voyager、Alita、CREATOR、SkillWeaver、CRAFT）、迭代精通（LearnAct、DRAFT）、规模化管理（ToolGen、TOOLMEM；L1214-1283） | 创建 7、精通 9、选择 10 个方法 |
| Architecture | Single / Multi | 节点优化（TextGrad 文本梯度）、架构搜索（AgentSquare）、自改代码（DGM、AlphaEvolve）；工作流优化（ADAS、AFlow、MaAS）、多 agent RL（ReMA、GiGPO；L1284-1383） | Single：DGM、AlphaEvolve、ADAS、AFlow、Voyager；Multi：MAS-Zero、MASS、ADAS、AFlow、ReMA |

两个界定值得记：提示优化与记忆进化「多数情况下可互换，都指上下文窗口里有什么」，前者问怎么措辞，后者问存什么忘什么取什么（L1128-1133）；工具精通要解决 credit assignment（哪一行代码、哪个参数导致失败），反馈包括编译错误、API 返回值、环境状态变化，且要同时修代码与修文档（L1250-1255）。

#### When to Evolve（§4，L1387-1546，图 5）

两个时间模式 × 三种学习范式（ICL / SFT / RL）：

- Intra-test-time：任务执行中，在线，数据在执行中产生，目标是当前实例（L1393-1397、L1441-1444）。ICL 路线有 Reflexion、Self-Refine、AdaPlanner（区分 in-plan 与 out-of-plan 反馈，out-of-plan 时从中间点改计划而不是重来）、TrustAgent；SFT 有 self-edits、TT-SI；RL 有 LADDER（L1460-1497）。
- Inter-test-time：任务完成后，回溯式，用历史数据，目标是任务分布（L1398-1402、L1445-1450）。ICL 有 AWM（从动作史归纳 workflow）、ICRL；SFT 有 SELF、STaR、Quiet-STaR、SiriuS；RL 有 RAGEN、DYSTIL、WebRL、DigiRL（L1510-1546）。
- 表 3 的 Update Timing 列另用三档：pre-training / pre-test time / test-time（L1582-1583）。两套术语并存。

#### How to Evolve（§5，L1550-2658，图 6、7，表 3、4）

表 3（L1576-1993）63 个方法 × 5 列（反馈类型、反馈来源、学习范式、更新对象、更新时机）：

- Reward-based（45 个）：文本反馈（Reflexion 的 verbal RL）、内部奖励（置信度：CISC、Self-Ensemble、Self-Certainty）、外部奖励（多数投票、环境反馈、规则奖励）、隐式奖励（Reward Is Enough、Endogenous reward）（L2033-2096）。
- Imitation & Demonstration（9 个）：自生成（STaR、V-STaR、AdaSTaR）、跨 agent（SiriuS 经验库）、混合（RISE、IoE）（L2097-2198）。
- Population-based（9 个）：单 agent（DGM 归档式进化、GENOME；self-play：Absolute Zero、SPIN、SPC、STL）、多 agent（EvoMAC 文本反传、Puppeteer、Agent0；知识进化：MDTeamGPT 的 CorrectKB/ChainKB 双库、MedAgentSim）（L2199-2347）。

三个交叉维度（图 7，§5.4，L2348-2634）：Online / Offline（L2364-2539）；On-policy / Off-policy（on 策略一致但样本效率低；off 有分布偏移与 reward hacking 风险，L2548-2580）；Reward Granularity 分 outcome / process / hybrid（PRM 比 ORM 可靠、Math-Shepherd、GiGPO 双层奖励、SPA-RL 奖励分解，L2590-2634）。表 4（L2436-2505）把三族沿 8 维对比：模仿学习样本效率最高但对示范质量敏感；种群方法样本效率最低、资源最重但可扩展性高。

#### Where to Evolve（§6，L2660-2845，图 8）

通用域三机制：记忆（Mobile-Agent-E 的 Tips/Shortcuts、Generative Agents）、模型-agent 协同进化（UI-Genie、WebEvolver、Absolute Zero）、课程驱动训练（WebRL、Voyager）（L2704-2739）。专用域：Coding（SICA、EvoMAC、AgentCoder）、GUI、Financial（QuantAgent 两层框架用模拟与真实环境反馈增量领域知识库；TradingAgents）、Medical、Education、Others（L2740-2845）。

#### 评测框架（§7，L2847-4404，图 9，表 5–11）

五目标 16 指标（表 6，L3210-3305）：Adaptivity（Success Rate by Iteration Steps、Adaptation Speed）；Retention（FGT、BWT）；Generalization（Aggregate、OOD）；Efficiency（Token、Time、Steps、Tool Productivity，加表 5 六维成本：token、步数/延迟、墙钟、工具调用、记忆增长、人工监督）；Safety（Safety Score、Harm Score、CuP、Risk Ratio、Refusal Rate、Leakage Rate）。

三范式（L3307-4111）：Static（外部任务求解 + 内部组件）；Short-horizon（增强传统基准：ADAS 在 ARC 上按迭代数画 held-out 准确率、AWM 在 WebArena 上画累积成功率；内置动态：MemoryAgentBench 的 TTL）；Long-horizon（LTMBenchmark、LifelongAgentBench 的 DB/OS/KG 依赖任务序列、AutoEnv-36、TRACE 的 validate-by-reproducing）。表 9（L3821-3859）对照短程/长程在焦点、挑战、时间跨度的差异。

表 10 标准化协议（L3940-4111）10 个方面 × 短程/长程。短程：无跨任务持久化；每任务预算 K_short；逐迭代记录 seed、提示、模型/工具版本、完整推理与动作轨迹、成本分解；报 success-by-iteration 曲线与 AULC；tokens-per-success、延迟。长程：模型/提示/记忆/工具全持久；流式非平稳任务序列、版本化任务、显式 OOD 簇；阶段预算 K_stage 加累计预算 K_total 加记忆/工具增长策略；追加持久检查点、可回放轨迹、定期 retention 探针、进化决策日志；BWT/FGT 遗忘曲线、累计 CPG、token-drift、记忆增长率、安全漂移追踪、干预成功率。

自定向（§7.1.6，L3184-3205）：建议透明报告三项——进化策略与任务序列是预设/程序采样/自主生成；反馈来源是人工标注/规则评估器/自生成反思；外部干预频率。

#### 安全与部署（§8.3，表 12，L4518-4678）

三类涌现风险：模型进化的行为漂移与 misevolution（自训练遗忘安全对齐）；记忆进化的部署时 reward hacking 与 Alignment Tipping Process；自建与外部工具的安全（L4538-4565）。四类护栏：沙箱与自动化验证；审计轨迹与回滚；持续监控与红队；审批门与隐私保护（L4575-4596）。表 12 合规清单 5 类 20 项：Tool & Code Safety 5、Self-Modification Control 4、Behavioral & Alignment Safety 4、Data Privacy & Memory Integrity 4、Operational Controls & Governance 4。

### 2.3 关键公式与算法

- 式(1)：f(Π,τ,r)=Π′=(Γ′,{ψ′},{C′},{W′})（L564）。式(2)：Π_{j+1}=f(Π_j,τ_j,r_j)（L574）。式(3)：max_f Σ_j U(Π_j,T_j)（L581-591）。
- FGT_t = (1/(t−1)) Σ_{i=1}^{t−1} [max_{j∈{i..t}} J_{i,j} − J_{i,t}]；BWT_t = (1/(t−1)) Σ_{i=1}^{t−1} [J_{i,t} − J_{i,i}]，J_{i,t} 是完成 t 个任务后在任务 i 上的表现；BWT 为正表示新学习有益于旧任务（L2960-2979）。
- TP = Δscore / Σ_i cost(tool_i)（L3127-3132）；CPG_t = Total Cost_t / (Performance Gain_t + ε)，越低越高效（L3138-3147）。
- 预算：短程每任务上限 K_short；长程阶段上限 K_stage 加累计上限 K_total，并显式规定记忆/工具增长策略（L3987-3994）。

综述无算法伪代码；以上是全篇仅有的公式。

### 2.4 是否涉及训练模型

综述本身无实验、无训练。它编目的方法中，表 3 的 63 个里 Updated Components 为 context、codebase、team composition、knowledge base 的 15 个不训练，且全部走 ICL、全部在 test-time（第 20 页页图核对）：奖励类 11 个（Reflexion、AdaPlanner、AgentS2、SELF-REFINE、TextGrad、SWE-Dev、SICA、Feedback Friction、USEagent、Voyager、SwiftSage），种群类 4 个（DGM、EvoMAC、MedAgentSim、MDTeamGPT）。其余 48 个更新 full/partial params 或专用模块（critic、planner、value model），都要训练。表 2 的 24 个方法里只有 SCA 与 RAGEN 触碰 Model 支柱，其余 22 个的进化面全在 Context / Tool / Architecture（第 10 页页图核对）。

## 3. 成果（详细）：框架要点与关键实证汇编

### 3.1 实验设置

无自有实验，全部数字为转引。作者明言 true apples-to-apples comparison remains infeasible（L4142-4143），表 11 is presented as an illustrative snapshot rather than a definitive comparison（L4148-4149）。统计口径：综述层面无重复次数、无置信区间；它反过来把「评测实践缺统计口径」当作自己的发现（§7.3）。

### 3.2 主要结果（转引数字汇编）

- 效率（表 5）：SWE-bench 上 SWE-Agent + Qwen3-32B 用 440K token、35 次调用、28% 成功率，GPT-4o-mini 用 8.1M token、181 次调用、10% 成功率，差 18×（L3022-3024、L3045-3046）；简单与复杂 bug 12 vs 200+ 轮（L3071）；AutoCodeRover 15 vs 38 次调用（L3084）；失败尝试成本是成功的 4×（L3111）。
- 自定向增益与风险（§7.1.6）：WebRL 4.8% → 42.4%（L3193-3194）；SEAgent 11.3% → 34.5%，23.2 个百分点（L3194-3195）；alignment faking 12% → 78%（L3196）。
- 专用域（§6.2）：Navi 在 150 个 Windows 挑战上任务完成率翻倍（L2762-2763）；WebVoyager 未见站点 30% → 59%（L2764-2765）；ReAP 在先前失败查询上再恢复 29 个百分点（L2765-2766）。
- 长程协议示例（表 10，EvoAgent）：67 个 Minecraft 任务五层，Overall SR 21.80% → 30.29%，墙钟约 2.7 天 vs 7 天（单 A100），无效步数少 6× 以上（L3982-3998、L4043、L4087-4089）。
- 表 11 同设置对比（L4156-4404）：按 code / web / math 三域列 Reflexion、Learn-by-Interact、DigiRL、WebRL、ADAS、AFlow、ScoreFlow、Mass 的 what / when / how 与 18 个性能数。pdftotext 列向散排，数与方法的对应本次未用页图核对，不逐个引用。作者的定性结论：what 结构更重（架构级搜索）且 when 为 inter-test 的方法在多步优化可行的域更强，轻量 intra-test 反思成本更低但增益更小（L4150-4152、L4400）。

### 3.3 消融与关键发现（综述的批判性发现）

- Retention remains the most underserved dimension（L2980）：现有基准绝大多数采用 episodic 评测、任务间重置状态，从根上排除对知识累积或退化的测量（L2984-2986）。
- Efficiency suffers from sparse and inconsistent reporting of evolution costs（L3148）：很少把成本拆到自反思 token、架构搜索墙钟、自主探索触发的工具调用（L3149-3150）；标准协议允许无约束优化，不施加真实部署的 token 预算、迭代上限、延迟约束（L3156-3158）。
- Safety 没有基准追踪长程进化中的安全轨迹（L3181-3183）；自定向 the field lacks standardized metrics（L3198）。
- 公平比较的四障碍：报告口径、评测流水线、backbone、架构设计（L4143-4147）；Latency, cost, and safety metrics are not consistently reported（L4157-4158）。
- 四个欠服务的交叉点（§7.3.1，L4122-4135）：长程保持 × 隐私约束、运行约束下的架构适应、工具生态进化、协同进化下的多 agent 安全。
- 表 8（L3712-3790）逐目标列基准、局限、覆盖缺口；表 7（L3333-3693）列 34 个基准的域、目标、指标、时间范围与任务数。

### 3.4 局限与不可复现处

- 论文自陈：guiding synthesis（L155-159）；表 11 不可比（L4142-4149）。
- 表 1 是自服务式对照：被比较的三个范式全 ✗、自进化全 ✓；unlearning 在正文讨论却不在表中（L663-669 对 L698-744）。
- 全篇自有数字仅公式与协议定义；所有百分数为二手，综述未做任何复核。
- 数字不一致：EvoAgent SR 21.80% → 30.29% 标注 relative gain ≈ 105.9%（L4089），按这两个数算相对增益是 38.9%。
- 章节编号错位：引言 L166-170 说 §6 评测、§7 应用、§8 挑战，实际 §6 Where、§7 Evaluation、§8 Future Direction、§9 Conclusion；图 3 题注（L502-506）与实际标题一致，引言未更新。
- 分类标签不统一：图 2 用 Lesson（L196），表 2 用 Experience（L831）；Expel 在图 2 与 §3.2.1 归记忆（L205、L1163-1165），表 2 归经验；图 2 标签拼写 Finalicial（L326）。
- 表 7 任务数列（12,087 / 812 / 680 … 共 34 个值）与基准名的对应在 pdftotext 下无法可靠对齐，本次未用页图核对。

## 4. 三档适用性

| # | 成果点 | 档位 | 说明 | 依据 |
| --- | --- | --- | --- | --- |
| 1 | 形式化锚 Π=(Γ,{ψ},{C},{W}) 与 f(Π,τ,r)=Π′，加三条纳入判据（经验依赖、持久改变、自主发起） | A | 作为设计文档与 PRD 的引用口径：本项目的可进化面写成「只对 C（上下文/记忆）与 Γ（计划/目标改写）做 L2 级变换，不动 ψ、不改判据」。判据 (ii)「持久改变而非一次性指令跟随」直接落成审计字段：每次进化事件记录改了哪个分量、是否持久 | 式(1)，L546-566；L593-602 |
| 2 | 表 10 短程评测协议的日志与预算：逐迭代记录 seed、提示、模型/工具版本、完整轨迹、成本分解；每任务预算 K_short；报 learning curve 与 AULC | A | 全部是 harness 事件流与统计账本能直接落地的字段。对齐 0007 第 5 条「禁以单跑差异宣称改进」：两版对比固定输出曲线与 AULC。预算上限对应 brief-plan §5.5 的预算字段 | L3987-3996、L4019-4021、L4036、L4074 |
| 3 | 效率口径：表 5 六维成本（token、步数/延迟、墙钟、工具调用、记忆增长、人工监督）与 CPG、TP 公式 | A | 评测报表的固定成本列。记忆增长对应 16KB 有界上下文的挤出统计；人工监督对应审批门的干预计数。CPG 要配合第 2 项的日志才能算 | 表 5，L3025-3119；L3127-3147 |
| 4 | 自定向三项透明报告：策略与任务序列来源（预设/程序采样/自主生成）、反馈来源（人工/规则/自反思）、外部干预频率 | A | 纯审计字段，落在既有审计事件与审批记录上。与 0007「锚是程序算的，不是模型说的」同向：反馈来源字段把每次进化的锚类型显式登记 | L3198-3203 |
| 5 | FGT/BWT 作为多期进化后的保持性指标，配长程协议的「定期 retention 探针」与「学习/遗忘矩阵」 | A | 公式只依赖 J_{i,t}，是统计账本。落地形式：每期进化后对既有用例集重跑一次，按期次排成矩阵。这是对 2611.03219「94→32」遗忘实证的直接度量口径，与 0007 的「既有用例零红」互补：零红是门，FGT 是连续量 | L2960-2979；L4010、L4023-4025、L4076 |
| 6 | 表 12 的 Self-Modification Control 四项（不可变审计轨迹、安全态版本标记、经测试的回滚、更新前安全验证）与 Operational 四项（关键动作人审、事件响应、集中看板、可解释可追溯） | A | 与现有设计一一对应：版本链对应版本标记与回滚；审批门对应人审；审计事件流对应不可变轨迹。清单可直接当 design review 的 check list，逐项打勾或标不适用 | L4629-4638、L4665-4678 |
| 7 | 进化事件的 what 分量标签：按 Model-Policy / Model-Experience / Prompt / Memory / Tool-Creation / Tool-Mastery / Tool-Selection / Arch-Single / Arch-Multi 九维登记每次改了什么 | A | 表 2 的填点法反过来用：给每条记忆/技能/计划的变更记录打九维标签，审计查询「本项目是否只动了 Context 与 Γ」就能程序化回答，是 0007 L2 定位的可检验形式 | 表 2，L790-1070；图 2，L189-370 |
| 8 | When 两模式分开计费：Run 内的 intra-test（反思重试、计划修订）与 Run 间的 inter-test（收尾蒸馏）各自记成本、各设上限 | A | 既有反思重试上限与 Run 收尾蒸馏两个机制已在，综述给的只是把它们显式标成两种时间模式并分开核算。属口径整理 | L1389-1450；图 5，L1413-1437 |
| 9 | 工具 Mastery 的反馈信号清单：编译错误、API 返回值、环境状态变化、用户后续动作，并区分修代码与修文档 | A | 沉淀技能的验收清单：新技能入库前至少过编译与一次执行返回值检查；docstring 与参数描述随代码一起修订。沙箱执行与程序化校验器是 harness 默认能力 | L1242-1262 |
| 10 | 长程评测协议全量：跨任务全持久、流式非平稳任务序列、版本化任务、显式 OOD 簇、K_stage/K_total、记忆/工具增长策略、安全漂移追踪、干预成功率 | B | 不训练，但落地前缺：(a) 多期任务流与版本化任务集，需真实回测轨迹与期次设计；(b) OOD 簇划分标准，需先定「域」；(c) 记忆/工具增长上限的产品决策；(d) 安全漂移探针判据。可先按第 2 项短程协议起步，长程字段占位 | L3957-3994、L4023-4066 |
| 11 | Adaptivity 指标：Success Rate by Iteration Steps、Adaptation Speed、Learning Curve、AULC | B | 公式免训练，但要先有同类任务的重复执行序列与固定评测集才能画曲线。缺进化集/评测集切分与噪声基线（0007 第 5 条）。与 SPEM 提取第 4 项的「同类任务重复执行案例」是同一前置 | L2936-2938、L3885-3890、L4019-4021 |
| 12 | 记忆进化的结构化操作：Mem0 的 ADD/MERGE/UPDATE/DELETE；MDTeamGPT 的 CorrectKB/ChainKB 双库；Mobile-Agent-E 的 Tips/Shortcuts 两层 | B | 操作集与分层不训练，但何时 MERGE 而非 ADD、失败反思何时入 ChainKB 要先定规则并用数据标定。0003 的状态机已覆盖 ADD/UPDATE/SUPERSEDE，缺 DELETE 条件与「失败教训被后续成功证实才入库」的证据链设计 | L1148-1150；L2340-2343；L2714-2715 |
| 13 | AWM 式 workflow 归纳（inter-test ICL 从动作史归纳子任务序列）与 ReasoningBank 从成败两端蒸馏策略 | B | 与 0003 后续动作「AWM 迁移性 spike」同一条：需真实 T1 轨迹，要先切进化/评测集防泄漏。综述 L1511-1513 只做描述，无迁移性证据 | L1165-1168；L1510-1513 |
| 14 | 工具 Creation 三路线（Voyager 试错、Alita/ATLASS 按需 RAG 生成、SkillWeaver 从成功轨迹合成 API）与 embedding 检索选工具 | B | 不训练，但要先有技能元数据字段（用途、输入输出 schema）与成功轨迹语料；embedding 阈值需数据标定。0003 已定「经验技能隐式沉淀为目标私有技能」，缺创建触发条件与质量门 | L1223-1241；L1263-1272 |
| 15 | AdaPlanner 的 in-plan / out-of-plan 反馈区分与从中间点恢复 | B | 控制流不训练，但「预测环境反馈」需要为量化研究流程定义每步的预期观察（回测指标区间、数据可用性），是场景定义工作。可先在回测链路小规模试点 | L1465-1471；L2050-2052 |
| 16 | 人机协同进化：ARIA 的知识缺口主动求助、LearnAct 的人审修正、§8.1 的个性化偏好学习 | B | 不训练，但要先定交互、权限与生命周期：谁来答、答了怎么入库、过期怎么处理。平台通用 agent 侧再评估 | L1256-1260；L1535-1537；L4415-4472 |
| 17 | 表 12 的 Behavioral & Alignment Safety 四项与 Data Privacy 四项（reward hacking 检测、自动红队、目标护栏、PII 脱敏、数据最小化） | B | 机制是流程与规则，但落地前要定：哪些指标算异常突变（需基线）、红队场景集（需构建）、目标改写禁区清单（需设计）。目标护栏项与 0007「L3+ 不做」一致，可直接落成「判据文件只读」 | L4640-4663 |
| 18 | Model 支柱全部：Policy（SCA、SELF、TextGrad、AutoRule 的权重更新）与 SFT/RL 路线（STaR 系、RAGEN、DYSTIL、WebRL、DigiRL） | C | 训练对象是 backbone 权重，数据是自生成轨迹或环境奖励。本项目不改模型权重，全部不做。注意 TextGrad 的文本梯度既可改提示也可改参数（L1093-1094），改提示那半边归 A/B | L1074-1122；L1520-1546 |
| 19 | 学习型组件：Memory-R1 的 Memory Manager（RL 训练）、MemGen 的记忆触发器、Agentic Predictor（训练工作流性能预测器）、ScoreFlow/FlowReasoner（训练拓扑生成器）、过程奖励模型 PRM、ReMA/GiGPO 的多 agent RL | C | 每一个都是需要训练的神经网络部件（奖励模型、生成器、策略）。与 0003「CALM learned gate 不采纳」同口径 | L1151-1152；L1158-1160；L1362-1364；L1369-1374；L2606-2624；L1375-1383 |
| 20 | DGM / AlphaEvolve / Gödel Agent 式自改代码与架构搜索（ADAS、AFlow、MaAS、AgentSquare） | C | 改自身改进器或核心代码即 L3，0007 明确不做；架构搜索是搜索加评估的循环，评估要大量 rollout，FlowReasoner/ScoreFlow 还要训练生成器。L2 定位下整体不采纳，引用时只作 L3 边界反例 | L1277-1280；L1321-1330；L1348-1374 |

计数：A 类 9 条（1–9），B 类 8 条（10–17），C 类 3 条（18–20）。

## 5. 与项目既有设计/结论的关系

- **W6 笔记 §2 表行**：本提取与「形式化锚」用法一致，补两处校正。其一，笔记写「何时（test-time/pre-test）」——§4 正文的两模式是 intra-test-time / inter-test-time（L1392），pre-training / pre-test / test-time 是表 3 Update Timing 列的三档（L1582-1583）；两套术语并存，引用时要指明出处。其二，笔记 §5 与 0007 第 19 行都写「只引形式化定义与 L0–L4 分级框架」并挂在两篇综述名下——本篇全文没有 L0–L4 分级（grep 零命中），该框架属于 Diving survey；本篇自己的谱系是 proto-evolution → strong self-evolution（L606）加三条纳入判据。建议 W6 §5 与 0007 的措辞把两篇分开引。
- **W6 补课块**：所记表 1 七维、表 2 四支柱、表 6 指标字典、表 7/8/11 位置与引文（L4156-4158、L3148、L3198、L2980、L156-159）全部核对无误。本提取补上了表 2 的逐方法填点、表 3 的 15 个非参数方法、表 5/9/10/12 四张此前未提的表。
- **five-face-coverage-gap 表**：记「47 处 table」——那是词频不是表数，本版 PDF 共 12 张编号表；引用时注意。
- **与 0003（记忆蒸馏）**：第 12 条指出 0003 的状态机缺 DELETE 条件与失败教训入库的证据链；第 13 条与「AWM spike」同一前置；第 3 条的记忆增长列直接对应 16KB 挤出统计。
- **与 0007（L2 定位）**：第 1 条给 0007 第 1 条一个可检验形式（九维标签加审计查询）；第 5 条 FGT/BWT 给「既有用例零红」配一个连续量；第 20 条把 DGM 谱系明确划为 L3 反例。0007 第 4 条「单轮、走查式、经审批、可回滚」在表 12 的 Self-Modification Control 四项里有逐项对应。
- **与 brief-plan §5.1/§5.4**：表 5 的 Memory growth 与 §5.1 的「挤出≠拒绝」是同一件事的两种记账；§5.4 的「晋升必须可计算判据」与综述的「反馈来源三项报告」互补——前者管入库门，后者管进化事件的溯源标签。
- **需注意的落差**：综述把「测试时上下文适应」视为自进化区别于 lifelong learning 的合法性来源（L646-648），但它编目的 15 个非参数方法全在 test-time，而 L3148 指出成本报告稀疏、L2980 指出 Retention 最欠服务——本项目要做的 L2 路线在文献里恰恰是评测最薄的一块，这既是 0007 的风险也是贡献点。

## 6. 存疑与缺口

- 阅读范围：正文全读；参考文献略过；PDF 无附录与补充材料。表 2、表 3 用第 10、20 页页图核对单元格；表 7 任务数列与表 11 性能数未用页图核对，不逐个引用。
- 数字不一致：L4089「21.80% → 30.29%（relative gain ≈ 105.9%）」按给定数算为 38.9%；L3194 SEAgent「23.2 percentage point」与 11.3→34.5 一致。
- 内部编号错位：引言 L166-170 的 §6/§7/§8 与实际标题不符。
- 分类标签不一致：Lesson（图 2）与 Experience（表 2）；Expel 在图 2 与 §3.2.1 归记忆、表 2 归经验。
- 二手数字全部未复核：本提取只核对了它们在综述中的位置与算术，未回溯原始论文。
- 与既有笔记不一致三处：(1)「L0–L4 分级框架」不属于本篇；(2)「何时（test-time/pre-test）」术语出自表 3 而非 §4 正文；(3)「47 处 table」是词频不是表数。
