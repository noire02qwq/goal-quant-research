# RSIBench：AI 智能体能改进自己的 harness 吗？（RSIBench: Can AI Agents Improve Their Own Harnesses?）

> 来源：https://arxiv.org/abs/2612.41450
> 原文：docs/papers/arXiv-2612.41450.pdf（v1，2026-12-24）
> 翻译日期：2026-12-16 ｜ 范围：**全文全译**（正文 §1–§6 含式 (1)–(5)、表 1–3 全值；附录 A 任务清单全译；附录 B–G 诚实声明；参考文献保留原文）｜ 方式：机器翻译初稿，未经人工校对
> 引用于：docs/literature/new-batch-selfjudge-2026-12.md（**续批 P0-①——轨 B 主件**：held-out 测 RSI lift——**GPT-5.5 训练升泛化跌（held-out −8.33pp）**、训练选出的改进≠未见泛化）；docs/three-angle-research-report-2026-11.md（W6 RSI 线——与 RSI-Compass/`Waiting for Gödel` 同族的测量学组）
> 发表信息：arXiv:2612.41450v1 [cs.CL]；作者 Yuxuan Zhang（UBC/Vector/CIFAR AI Chair，核心+项目负责）等约 60 人（UBC、Waterloo、CMU、Lehigh、GaTech、Oxford、Manchester、UCSC、Google、Columbia、Berkeley、Caltech 等）；资深作者 Ge Zhang、Dongfu Jiang、Ping Nie、Rui Meng、Wenhu Chen、Shen Yan、Kelsey R. Allen；网站 rsigym.org

> 译注（互校锚点）：①**RSI lift 定义 ΔRSI=S_Dtest(H_T)−S_Dtest(H0)**（式 (4)），成功 run ⇔ ΔRSI>0；②式 (1)(2) 状态四元组 A_t=(M,H_t,L_t,B_t) 与三阶段 execute→revise→select；③**表 1 四域切分全值**（Terminal 15/15、EnvLearning 15/15、SWE 8/8、Science 12/12；TB2.1/EdgeBench/SForge/DeepSWE/ScienceAgentBench）；④**表 2 全 7 模型×4 域×2 列**（Opus5 +8.33 pp/$294.30、Kimi K3 +7.05/$57.74、GLM +3.44、DeepSeek +2.67/$26.71、Opus4.8 +2.44、GPT-5.6-Sol +1.78、**GPT-5.5 +0.55 但 Science −8.33**）；⑤**Spearman ρ=−0.018（p=0.929）初始分与 RSI lift 无关**；⑥拒收账（32/140=22.9% 接收；20 run 中 8 得第二次、3 得第三次；16/21 有接收 run held-out 改善）；⑦**30 轮消研：末 26 轮零接收**（12/17 候选首拒因=严重回归；cached threshold 堵死后搜）；⑧**成本对照：5 轮 $1,369 vs 权重更新估 $1,401（300B）vs rollout 生成代理 $10,993≈10×**；⑨**表 3 单面消融全 32 值**（Prompt：Opus5 +15.56 vs DeepSeek −4.44；同面异向）；⑩**跨域转移敏感基线**（Opus5 Terminal 行含基线方差：剔三格 +5.00→−0.25pp 如实保留）；⑪两案例（actionlint 199/200→PASS 16/24→19/24；GPT-5.5 Science 4/36→1/36——「松验证提示过硬门不迁移」）——均在译文落位。

## 摘要

递归自改进（RSI）建立在简单循环上：AI 系统改进自身、每个更新版重复此过程。随着智能体 harness 日益塑造语言模型如何使用上下文、工具与反馈，**进化这些 harness 提供了实现该循环的近期可行路径**。但今天的智能体能改进自己的 harness 吗？这些增益能泛化到未见任务吗？哪些 harness 改动有用？为回答这些问题，我们提出 **RSIBench**——测试智能体能否改进自身 harness 的基准。每轮智能体用任务轨迹修订其**开源 Pi harness**（模型权重固定）；harness 修订若提升训练任务表现即替换当前 harness；智能体随后用修订后的 harness 解任务、提下轮修订。**与多数先前工作不同，我们在 held-out 任务上评估最终 harness。**在 Terminal、Environment Learning、Software Engineering、Science 四域 100 任务上评七模型。**定义 RSI lift = 最终 harness 的 held-out 分 − 初始 harness 的 held-out 分**。**Claude Opus 5 全部 held-out 任务 RSI lift +8.33 pp。但 GPT-5.5 总增益小（+0.55 pp）且不均：Science 训练任务提升但 held-out 失去 8.33 pp；跨域转移随源–靶对而变**——凸显 held-out 评估 RSI 的重要性。总体而言，RSIBench 为「模型能否在继承循环下修订自身 harness、并把增益泛化到未见任务」提供经验测试台。

## 1 引言

> 「一旦我们造出真正有自改进能力的程序，快速进化过程就会开始。」——Marvin Minsky

RSI 长期被提为通往 AGI 的可能路径（Good 1966）。**该循环要继续，每个改进后的系统必须能产出进一步的有用改进。**今天 AI 智能体能实现多少这个循环？一种测试：让 LLM 智能体修订自己的 harness。harness = 治理模型如何检视状态、调工具、验输出的软件栈（提示、技能、控制循环、上下文管理、工具运行时；Weng 2026）。**权重固定时，光改这个栈就能显著影响准确率与成本**——尤其在长程任务（工具输出、中间结果、失败记录累积）：把所有观察留在上下文不现实，harness 可把任务记录存文件、后续调用只传选中记录。harness 还规定如何调工具、验结果、委派子智能体（图 1 概念示意：长任务分给子智能体可减小各自需管理的上下文）。**因 harness 本身是可编辑代码库，智能体可检查并修改这些选择背后的代码——这些编辑反过来改变智能体看到什么、如何行动、如何在后续任务验结果。**

**要形成递归循环，智能体必须在下一轮用修订后的 harness 解任务、并用所得轨迹提下一次修订。**我们称之为**递归 harness 自改进**：每个修订后的 harness 参与产出下一个。既有工作评估了循环的部件（改进程序/数据集/训练过程的基准；近期修订 harness 的智能体研究）——**但三个问题仍在**：①当每个修订 harness 都用来提下一次修订时，今天的智能体能持续改进自己的 harness 吗？②增益能泛化到未见任务与其他域吗？③哪些 harness 改动有用、答案是否因模型而异？

**RSIBench 设计**：每模型从同一开源 **Pi harness**（Zechner 2026）出发，可修订其 **18 个可编辑部件**（6 共享资源 + 12 源码模块），权重固定。每轮智能体审阅其训练任务记录（agent 消息、工具调用与输出、产出代码与制品、对应任务分），提出 harness 修订。**仅当修订抬高平均训练分、至少改进 2 个任务、且在当前 harness 已解任务上无严重回归时才保留进下一轮。**五轮后在同一批未见任务上评初始与最终 harness，定义 RSI lift = 终分 − 初分。100 任务跨四域，七模型。

**核心发现**：28 个单搜索五轮 run 中全七模型整体 held-out RSI lift 为正（表 2）——**Claude Opus 5 四域全改进（+8.33 pp）、SWE 加 completion check 后 66.67→79.17**；**八次「在自身修订上继续构建」的 run 中七次 held-out 改善**（最终轮五接收修订中四个来自已用修订 harness 的智能体）；**域内**：21 个有接收修订的 run 中 16 个 held-out 改善；**跨域**：3 模型 × 12 有向对均值增益 −0.89 至 +5.00 pp；**单面消融**：Terminal 上只改 Prompt——Opus 5 +15.56 pp、DeepSeek V4 Pro −4.44 pp（**答案依赖模型**）。

**贡献四条**：①**递归 harness 自改进基准**——四域 100 个验证器支持任务、不交切分，固权模型可修订 Pi harness 18 模块、继承接收修订解任务并提后续编辑；②**harness RSI 实证分析**——28 run 覆盖七模型、端到端协议 task-weighted held-out RSI lifts +0.55 至 +8.33 pp；**初始任务分与 RSI lift 秩相关微小（Spearman ρ=−0.018, p=0.929）**；③**held-out 泛化与跨域迁移**——训练选出的修订不总泛化（Opus 5 SWE 进化 harness 使 Science +16.67 pp 而 EnvLearning −4.38 pp）；跨域转移选择性且不对称（均值 −0.89 至 +5.00 pp、对共享靶域基线敏感）；④**模型特定 harness 敏感性**——模块级编辑分析与单面实验：编辑行为与有效 harness 面均模型依赖；进化同一模块可利一模型、害另一模型；**模型编辑最频繁的模块不总是 held-out 表现最好的模块**。

## 2 相关工作（要点）

**2.1 递归自改进**：Good 1966；哥德尔机（证明增期望效用方可改写自身代码，Schmidhuber 2007）；**Darwin Gödel Machine**（评编码智能体自身代码改动、修订后智能体产后续改动，Zhang 2025a）；**Self-Harness**（当前 harness 提下一次修订、held-out 分检查回归再接受，Zhang 2026a）。**本基准：只有训练任务引导选择**——问「通过选择的修订有多少在没参与决策的任务上也改进」。**2.2 harness 工程**：记忆/技能/工作区基准、EvoTest/SEA-Eval/SEAGym 任务流适应；**Evo-Bench 编辑 agent 代码与提示、但用另一固定 harness 提编辑**——本文「同一继承 harness 同时治理执行与下一次提案」（附录 G 表 19 对比）。**2.3 跨域迁移**：CodeI/O（代码输入-输出例→科学/逻辑/符号推理增益）；GURU（RL 实验：Math/Code/Science 互益、Logic/Simulation/Tabular 需域内训练）——**这些更新模型权重；本文测权重固定下 harness 进化的跨域受益**。

## 3 RSIBench

**3.1 形式化。**第 t 轮继承的 harness 执行训练任务并检视轨迹以提 t+1 候选：

**A_t = (M, H_t, L_t, B_t)，　H_t = (R_t, C_t)，**　　(1)

M=冻结基础模型、H_t=活动 harness（资源 R_t〔提示与技能等〕+ 源码 C_t）、L_t=既往提案与接收结果日志、B_t=剩余预算。每轮三阶段更新：

**A_t −─execute→ T_t −─revise→ Ã_{t+1} −─select→ A_{t+1}。**　　(2)

执行：跑 H_t 于训练任务收轨迹 T_t；修订：条件于 (H_t,T_t,L_t) 提候选 Ã_{t+1}（新 harness H̃_{t+1}）；**选择两步：①验证编辑在全许文件面内、修改后 agent 干净启动（附录 B.1）；②对照 H_t 缓存训练分：仅当抬平均分 + 改进 ≥2 任务 + 先前已解任务无严重回归才接收**（附录 B.3 精确阈值与预筛流程）。接收 H_{t+1}=H̃_{t+1}、否则 H_{t+1}=H_t；更新 L_t、B_t。

**3.2 基准任务。**100 验证器支持任务取自 **Terminal-Bench 2.1**（Merrill 2026）、**EdgeBench**（Zhu 2026）、**DeepSWE**（Huang 2026b）、**ScienceAgentBench**（Chen 2025）。四域（Terminal、Environment Learning、SWE、Science）域内对半切分：**50 训练 + 50 held-out**（表 1）。**训练任务提供提修订的轨迹与选修订的分数；held-out 实例/轨迹/分数修订期严格扣留、过程结束后才评。**修订循环内可改 Pi harness 的 18 个指定组件；**权重、任务定义与切分、验证器、沙箱、权限、工具版本、预算上限固定**。

**表 1：RSIBench 按域任务（训练/held-out 对半切分）。**

| 域 | 环境/来源 | 任务筛选 | Train | Test |
|---|---|---|---|---|
| Terminal | Harbor / Terminal-Bench 2.1 | 排除 7 个多模态、1 个超预算、34 个 GLM-5.2+Pi 恒解任务 | 15 | 15 |
| Environment Learning | SForge / EdgeBench | GLM-5.2 分严格在 (0,1) 中取各原始切分 Top15 | 15 | 15 |
| SWE | Harbor / DeepSWE | 筛 50 任务、留 30 个 GPT-5.6-Sol 与 DeepSeek V4 Pro 均非满分的 | 8 | 8 |
| Science | Harbor / ScienceAgentBench | 33 任务中排 8 个 GLM-5.2+Claude Code 恒解、另排 1 为平衡 | 12 | 12 |
| **合计** | 4 套件 | 域内对半 | **50** | **50** |

所有域用原生验证器、单任务 3,600s 超时帽。SWE 训练与测试仓库不交（原域未见任何共仓）。

**3.3 评估协议与指标。**五轮（T=5）后在同一 held-out 任务上评 H0 与 H_T（同任务实例/验证器/重复日程/资源预算）。终轮后可另评接收的中间态看分如何跨轮变化。**另跑 30 轮**测智能体是否继续产出接收修订（扩展里只评初/终 harness 的 held-out）。设 D=任务集、q∈D、k=每任务重复数；s_{q,t,j}∈[0,1] 为验证器分：

**avg@k(q,H_t) = (1/k)Σ_j s_{q,t,j}，　S_D(H_t) = (100/|D|)Σ_{q∈D} avg@k(q,H_t)。**　　(3)

**主指标 RSI lift（百分点 pp）**：

**ΔRSI = S_Dtest(H_T) − S_Dtest(H0)。**　　(4)

**ΔRSI>0 则 RSI run 成功。**另报整体与逐域终分、接收率、接收修订、训练-to-held-out 泛化。GPT-5.6-Sol 上比进化 Pi 与冻结 Codex（同任务）；附录 D.7 报 Codex/Claude Code 独立五轮实验。

## 4 实验

七冻结基础模型：**Claude Opus 5、Claude Opus 4.8、GPT-5.6-Sol、GPT-5.5、GLM-5.3、Kimi K3、DeepSeek V4 Pro**。

### 4.1 智能体能改进自己的 harness 吗？

**表 2：五轮 Pi 进化 held-out 结果（整体与逐域终分；括号为相对各自初始 Pi harness H0 的 pp 变化=RSI lift）。**

| 模型 | Overall | Cost | Terminal | Env Learning | SWE | Science |
|---|---|---|---|---|---|---|
| **Claude Opus 5** | **44.75（+8.33）** | $294.30 | 42.22（+8.89） | 38.05（+3.32） | 79.17（+12.50） | 33.33（+11.11） |
| **Kimi K3** | 28.29（+7.05） | **$57.74** | 20.00（0.00） | 20.98（+10.17） | 58.33（+8.33） | 27.78（+11.11） |
| GLM-5.3 | 34.74（+3.44） | $146.77 | 35.56（0.00） | 22.46（+7.02） | 58.33（0.00） | 33.33（+5.56） |
| DeepSeek V4 Pro | 34.56（+2.67） | **$26.71** | 42.22（+8.89） | 21.86（0.00） | 50.00（0.00） | 30.56（0.00） |
| Claude Opus 4.8 | 35.61（+2.44） | $154.12 | 28.89（0.00） | 29.82（−0.76） | 70.83（0.00） | 27.78（+11.11） |
| GPT-5.6-Sol | 33.17（+1.78） | $61.82 | 53.33（+2.22） | 26.12（−0.74） | 54.17（+4.17） | 2.78（+2.78） |
| **GPT-5.5** | 29.91（+0.55） | $103.72 | 46.67（+4.44） | 26.38（−0.40） | 45.83（+8.33） | **2.78（−8.33）** |

五轮后全七模型在 50 held-out 任务上得正 task-weighted RSI lift。values 为观测搜索的点估计（非多搜索期望）。**跨模型平均 RSI lift +3.75 pp**（重抽七模型 95% bootstrap 区间 +1.93~+5.80 pp；留一域检查：Opus 5、Kimi K3、GLM-5.3、GPT-5.6-Sol 在任一单域省略下均保持正、小聚合 lift 依赖域混合）。**Opus 5 增益最大（36.42→44.75，+8.33 pp）且唯一四域全改进**；Kimi K3 三域改进 +7.05 pp（每 held-out 任务成本 $57.74 vs Opus 5 $294.30）；**DeepSeek V4 Pro +2.67 pp 全部来自 Terminal**。

**初始分与 RSI lift 无关**：28 model–domain run 上 Spearman **ρ=−0.018（两侧 p=0.929）**——Opus 5 SWE 起点 66.67 仍 +12.50 pp、GPT-5.5 Science 起点 11.11 反 −8.33 pp。**高起点不排除大 harness 增益、弱基线不保证找得到增益——自改进与初始任务胜任力表现为两回事。**

**连续修订。**训练门在 140 轮接收 32 个修订（**22.9%**）：21 个为各 run 首次、11 个基于更早修订；第 5 轮五接收修订中四个跟随更早接收；首次接收后还有 ≥1 轮的 20 个 run 中 8 得第二接收、3 得第三接收。Terminal 上 GPT-5.6-Sol 同一 prompt 改两次（r2 保留已验证结果+改后重跑端到端检查；r3 记两次 Raman 谱拟合对同峰赋相反标签 → 加「至少对照数据比较两种独立解释或检查」）——训练分 71.11→73.33→84.44；Opus 4.8 单次接收修订同得 13.33 pp 但 held-out 打平（28.89）；GPT-5.6-Sol held-out 45 rollouts 多过 1 次（+2.22 pp）。**跨域：21 个有接收修订的 run 中 16 个 held-out 改进**（含 7/8 多接收 run；唯一例外 GPT-5.5 EnvLearning −0.40 pp）。

**与生产 harness 对比。**GPT-5.6-Sol 下进化 Pi 五轮后在四域之三打平或超冻结 Codex（表 15）：Terminal 53.33>51.11、Science 2.78>0.00、SWE 打平 54.17、EnvLearning 26.12<33.74；**跨 50 held-out 加权 Pi 落后 Codex 0.95 pp（33.17 vs 34.12）**（EnvLearning 赤字所致）——两正边际（各=1 pass）与 0.95 pp 总差均在单 run 评估变异性内；且进化 Pi 另付五轮搜索开销。**另给 Codex 五轮修订其六个共享资源模块（核心代码固定）**：SWE +2 pass（54.17→62.50）、Terminal −3 pass（60.00→53.33）、Science 0.00——**Codex 此次初始 Terminal（60.00）高于其冻结参照（51.11）与进化 Pi（53.33），反映 run-to-run 基线方差**——五轮 harness 搜索可让最小开源 harness 在多域逼近静态生产基线（但不持续领先），进化生产 harness 的东西向结果混杂。

### 4.2 修订如何改变行为？

**接收的编辑大多改执行控制：何时重试、何时检查工作、何时停止。**强制重试或重跑测试的**具体控制流守卫**伴随 held-out 增益；**开放式验证提示把检查规则留给智能体、可通过训练门却不迁移**。

**重开已完成任务（Opus 5 SWE 第 3 轮，agent-session.ts）**：正常停止后修订 harness 可重开会话一次——要智能体逐条列原始需求并用代码或命令验证之。该请求出现在接收候选的 16/24 训练 rollout 与最终 harness 的 19/24 held-out rollout；Actionlint 上已 commit 后才收到请求——逐条复审发现代码对完整版本号加了多余后缀、修正并重跑测试。**Actionlint +2 pass、kea +1 个（atomic signal selectors）；Clack/Ink 各 −1（Ink 每 rollout 都收到请求亦然）**——净 +1 训练 pass（14/24→15/24）过门；held-out 8 任务 4 升 1 降 3 平：**16/24→19/24**。

**验证什么由智能体自选（GPT-5.5 Science 第 4 轮 Prompt Loader/system-prompt.ts）**：要求「验证预测的语义」。sab_41 上智能体查每输出 55 行/标签列/仅许可标签，打印 semantic validation passed——**预测行任意置换都过同样检查**；sab_5 还验了行序。两 rollout 外部验证器均零分。**训练 4/36→6/36（三任务各 +1、起意任务 sab_16 −1），held-out 4/36→1/36（sab_41 −2、sab_5 −1、剩十任务恒零）**。

**继承规则介入提修订（Kimi K3 EnvLearning）**：第 1 轮加的「回合无工具调用结束时继续」提醒在 r2/r3/r5 提案时作用于智能体自身——r2 文本回应被拒、r3 提醒后查 diff、r5 读候选 self-check 结果后过门——**held-out +10.17 pp**。**继承规则同时作用于循环两侧：既塑形智能体如何解任务、也塑形它如何验证自己后续的提案。**

### 4.3 跨域转移

对 GPT-5.6-Sol、GPT-5.5、Opus 5：每源域进化五轮→不改地评四域。**式 (5)：G_m(D)=1/(|D|(|D|−1))·Σ_{t∈D}Σ_{s∈D∖{t}}(S_{t,s}^{(m)}−b_t^{(m)})**（S=源 s 进化后靶分、b=未进化靶基线）。**跨域转移不均、平均少正**：Opus 5 十二有向转移均 +5.00 pp（6 增 4 降 2 平）；GPT-5.6-Sol −0.89、GPT-5.5 −0.53（各 5 增 6 降 1 平）。但 GPT-5.6-Sol 上「别域进化」仍能在 4 靶之 3 拿最高分（Env→SWE 58.33 领先 SWE 自进化 54.17；SWE→Science、Terminal→EnvLearning 类似）。Opus 5：EnvLearning 进化在 Terminal（60.00 vs 42.22）与 Science（44.44 vs 33.33）双拿最高——**但 Opus 5 主 run Terminal 初始 33.33 低于独立 run（46.67–66.67），三 Terminal 靶转移共用该基线 → 这些 delta 反映基线方差+转移：剔三格后 Opus 5 off-diagonal 均值 +5.00→−0.25 pp**——**基线方差摆开后三模型平均 off-diagonal 均略负、但域内进化仍非靶表现的一致上界。**同源同靶 SWE→Science：Opus 5 +16.67、GPT-5.6-Sol +5.56、GPT-5.5 −2.78——**转移与否取决于模型而非仅域对**。

### 4.4 哪些改动有用？

28 主 run 改 18 模块中的 11 个。**Tool Runtime 编辑最频繁（37 轮），Coding Session 接收率最高（9/17=52.9%）**；Agent Loop 与 Prompt 各 23 轮（分别 3、7 接收）。**执行面组**：9 个 run 全接收编辑限于 Agent Loop/Coding Session/Tool Runtime → **9/9 held-out 改进、均值 +8.14 pp**；**提示面组**：6 个 run 限于 Prompt/Prompt Loader → 4 改进、均值 +1.87 pp；Science 上 Opus 4.8 与 GPT-5.5 都改 Prompt Loader，前者 +11.11、后者 −8.33。

**表 3：Terminal 单面消融（五轮后配对 within-run held-out RSI lift，pp；8 个可选面 × 4 模型）。**

| 可编辑模块 | GPT-5.6-Sol | Claude Opus 5 | GLM-5.3 | DeepSeek V4 Pro |
|---|---|---|---|---|
| Prompt | 0.00 | **+15.56** | 0.00 | −4.44 |
| Agent Loop | 0.00 | −6.67 | +8.89 | 0.00 |
| Tool Runtime | −6.67 | 0.00 | 0.00 | +6.67 |
| Observation | 0.00 | +4.44 | 0.00 | +6.67 |
| Context + Extension | 0.00 | −4.44 | 0.00 | **−13.33** |
| Compaction | +2.22 | −6.67 | 0.00 | 0.00 |
| Skills + Skill Loader | −2.22 | −2.22 | **+13.33** | −2.22 |
| Hooks | +2.22 | −6.67 | 0.00 | 0.00 |

**无单一面利全部四模型；给一模型最佳增益的模块可伤另一模型。****智能体的编辑花在哪不总匹配其最大 held-out 增益面**：七模型无限制 Terminal run 均不编辑 Observation；GPT-5.6-Sol 两接收修订都改 Prompt、但 Prompt-only run 零接收；GLM-5.3 五轮四改 Agent Loop（+8.89 pp），而 Skills+Skill Loader 得 +13.33 pp；DeepSeek V4 Pro 的 Observation/Context+Extension 两 run 同起点 35.56 → 42.22 vs 22.22。

### 4.5 更多轮会继续改进吗？（30 轮）

两个 30 轮 Terminal run 末 26 轮**零接收**：GPT-5.6-Sol r3/r4 接收（训练 71.11%→80.00%、held-out 48.89→53.33 +4.44 pp）、Opus 5 全程保留初始 harness（held-out 66.67）。**r4 缓存分给此后全部 26 个提案设阈值**：45 训练 rollout 已过 36 → 候选须 ≥37 pass 才可能抬均值；9 个候选初筛（每任务 1 rollout）失败、17 个全评中 3 个打平 36 而 14 个不足；**17 个中 12 个首拒因=「先前已解任务严重回归」**（含两打平——别处增益抵消失去的 pass）——**现有提案+门规则下单纯多跑轮次在高训练绩效处停滞：缓存在位阈值 + 严回归否决堵死多数后候选，而非把更多搜索预算转为增益。**(Table 13) 两 run 花费 $937/$1,319。

### 4.6 harness RSI vs 后训练成本

五轮 RSI（Terminal+SWE）vs 「284.25M tokens 权重更新一 epoch」估算：39B–300B active 情景下更新估值对 4 模型低于 RSI、对 3 模型高于——比值 **0.04×（GLM-5.3）~ 4.03×（DeepSeek V4 Pro）**。GPT-5.6-Sol：五轮 $1,369、task-weighted held-out +2.90 pp；300B active 假设下权重更新单算估算 $1,401——**两成本接近**。**但生成训练轨迹可更贵**：冻结 Codex 参照 45 条 Terminal rollout $47、24 条 SWE rollout $97 → 按此率生成全基准代理 1,780 条 Terminal（从 89 题 TB2.0 注册表缩放）+ 2,260 条 SWE（113 DeepSWE 题）需再加 **$10,993**（过筛验证前）——**对 GPT-5.6-Sol，数据生成代理（$10,993）≈五轮 RSI（$1,369）的 10 倍**。对更新算力单算，五轮 harness RSI 对大 active 参数模型在同量级、随模型规模变。附录 F 给全部假设与 10T 假设情景（表 17）。

## 5 结论

RSIBench 测「智能体能改进其 harness、并用修订后的 harness 提进一步修订」。权重固定下七模型 28 个单搜索五轮 run 均得正整体 held-out 点估计——**Opus 5 +8.33 pp 且四域全改进**。held-out 增益随模型与靶域而异（Prompt-only：Opus 5 升、DeepSeek 降）；跨域转移一域进化可利一靶伤另一靶、聚合均值对共享靶基线敏感。智能体也会在自身修订上继续构建（多接收 run 8 中 7 held-out 优）。30 轮 Terminal 搜索 r4 后再无接收。**未来工作**：检验这些增益在独立搜索间复现多频繁、用新鲜评估的在位者比较候选、在匹配预算下测 harness 进化与权重更新的 held-out 增益。

## 6 局限

**归因**：轨迹显示继承代码在执行与提案生成何时运行（附录 E.1.3）；无固定 H0 提议者对照、无中间检查点 held-out 评估 → **本结果不隔离「提议者进化」与「非递归搜索」**。**搜索与评估变异性**：表 2 每 model–domain 对只一次五轮搜索、Overall 聚合四个域进化 harness——固定 harness 分不确立新搜索能多一致地改进 harness；Opus 5 Terminal 初始主 run 33.33 vs 独立 run 46.67–66.67（表 12）；每域 8–15 held-out 任务（每 SWE pass=0.67 pp）、小差不构成稳定排名；**缓存的训练分在无在位者重评时会阻碍后续接收**（§4.5 所见）。

## 参考文献

约 55 条保留原文未译。关键锚：Good 1966、Schmidhuber 2007 哥德尔机、Zhang 2025a DGM（已译）、Zhang 2026a Self-Harness（2606.09498）、Zhang 2026b ACE（已译 2601.21557 系 ACE 线）、Huang 2026a Evo-Bench（2608.09096）、Merrill 2026 Terminal-Bench（已译）、Zhu 2026 EdgeBench（2607.05155）、Huang 2026b DeepSWE（2607.07946）、Chen 2025 ScienceAgentBench、Chan 2025 MLE-bench、Rank 2026 PostTrainBench、Meng 2026 RSIBench-Data（2607.25886）、Chi 2026 AI4AI-Bench（2608.20318）、RSI-Exam、SEA-Eval（2604.08988）、SEAGym、EvoMemBench、PAST-Bench（2608.04003）、Weng 2026 harness engineering、Zechner 2026 Pi。全文见原文 PDF。

## 附录（A 全译要点 / B–G 诚实声明）

**附录 A 基准构建与任务清单（要点全译）**：A.1 筛选：Terminal 排 7 多模态/1 超预算/34 恒解（各切分 10 零成功+3 一成功+2 两成功）；EnvLearning 保留 EdgeBench 原切分、46 题中排 7 恒零 4 恒满留 15 高分；SWE 113 DeepSWE 筛 50 留 30 非满分取各切分前 8、**无仓库双切分共有**；Science 33 题排 8 恒解（GLM-5.2+Claude Code）+1 平衡（各切分 9 零成功+2 一成功+1 两成功）。A.2 **表 5 全 100 题目 ID（50 训练+50 测试对）在译**（Terminal：adaptive-rejection-sampler…mailman；EdgeBench：ad_placement_optimization…triangulation_coloring_optimization；DeepSWE：actionlint…sqlite-utils；ScienceAgentBench：sab_1…sab_58）。**B 流程细节**（B.1 允许面验证、B.3 阈值与预筛、B.4 账本）**C 配置**（harness 版本、费用估算 C.2）**D 附加结果**（D.1 留一域出、D.2 接收修订账表 8/9、D.3 转移基线方差、D.4 模块集分组、D.5 表 12 单面全分、D.6 30 轮细节表 13、D.7 Codex/Claude Code 独立五轮）**E 行为案例**（E.1.1 Opus 5 Agent Loop/Harness Runtime 修订、E.1.2 Actionlint 明细、E.1.3 Kimi 继承规则、E.2.2 GPT-5.5 Science 明细）**F 成本假设**（表 17/18、10T 情景）**G 基准对比**（表 19）。逐格数值请回 PDF。使用请以原文为准。
