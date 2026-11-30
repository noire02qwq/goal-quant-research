# W3：LLM 生成量化回测代码的可靠性、前视偏差

> 状态：定稿 ｜ 检索日期：2026-11-10 ｜ 对应 brief-plan.md §12.1 第 W3 行（含 §12.2 W3 群组子题衔接说明）
> 触发：@user 2026-11-10 指令「根据进度进行 W3W4 的论文、文献、独立 demo 研究，harness-hub 集成开发先搁置」——W3 暂停令就研究线解除，harness 侧维持搁置。

## 1. 检索式与日期

- 检索日期：2026-11-10
- 检索式（arXiv API，`sortBy=submittedDate&sortOrder=descending`）：
  - `all:"backtest" AND all:"LLM"`
  - `all:"look-ahead bias" AND all:"LLM"`
  - `all:"quantitative trading" AND all:"LLM agent"`
  - `all:"trading strategy" AND all:"large language model"`
- 与计划文档 §12.1 原检索式（`LLM automated quantitative backtesting benchmark`、`look-ahead bias LLM finance`）互补；原表三篇候选（BacktestBench / Look-Ahead-Bench / What survives）本轮全部从「已读摘要」升级为**全文精读**。
- 局限：本轮未接入专业文献库（dataPro 订阅仍不可用），全部走 arXiv API；检索结果以 2026-05 之后新工作为主，符合「优先近 12–18 个月」门槛。
- **补检（2026-11-11，§12.2 W3 群组子题）**：四式 `abs:"role assignment" AND abs:"multi-agent" AND abs:LLM` / `abs:DAG AND abs:"multi-agent" AND abs:LLM` / `abs:"agent workflow" AND abs:(search OR optimize OR graph) AND abs:LLM` / `abs:"role" AND abs:"task decomposition" AND abs:LLM AND abs:agent`，32 候选入选 5 篇全文精读（见 §6）。

## 2. 入选论文（7 篇全文精读 + 1 篇仅摘要级）

| 论文 | 一句话贡献 | 与本项目的关系 | 精读状态 |
|---|---|---|---|
| BacktestBench（[2605.17937](https://arxiv.org/abs/2605.17937)，KDD 2026） | 18,246 题 A 股回测基准 + 标准化回测协议（long-only、T-1 信号、双盲 KPI 实现、误差 <1e-3 判分） | 落到 §5.6/§6.1：指标计算统一走指标库不讓模型写公式；其 look-ahead 约束**只写在 prompt** 是反面教材 | 已精读 |
| MintEval（[2610.03080](https://arxiv.org/abs/2610.03080)，2026-10） | 行为等价基准：逐 bar 动作比对而非读码；引擎物理强制因果（bar t 回调前才入 buffer，访问 t+1 抛错） | 落到 §5.6：GoalStrategyBase 把前视从约定变成**不可违反的 API 事实**；读码 LLM judge 会放行全部静默失败（Opus 5.5 0.275 silent 全过） | 已精读 |
| QuantHarness（[2610.26101](https://arxiv.org/abs/2610.26101)，2026-10） | 三边界（Information/Action/Commitment）harness 治理策略开发全程；FinRelBench 97 任务 Task Success 90.72% | 落到 §8 A2/§6.1：append-only budget ledger、commitment seal（路径+内容哈希）、预算化优化（≤3+1、final 期不回流）、repair AST guard | 已精读 |
| Hard to Fool（[2611.06607](https://arxiv.org/abs/2611.06607)，2026-11-04） | 约 24 个 campaign 只有 2 个幸存；绝对门合取 + 单次 holdout receipt + 哈希链账本 | 落到 §8 A2：门禁合取替代单分数、holdout 凭 receipt 只开一次、重复先于 trial 拒收 | 已精读 |
| Look-Ahead-Bench（[2601.13770](https://arxiv.org/abs/2601.13770)，2026-01） | 双时段 alpha 衰减区分真预测与记忆：DeepSeek 3.2 P1 alpha +20.73pp → 衰减 −21.77pp；PiT 模型稳定（+0.31~+1.30pp） | 落到 §6.1/样本外窗口：模型时间泄露是**可测量的**，「Scaling Paradox」——标准模型越大衰减越狠 | 已精读 |
| What survives honest evaluation?（[2608.27734](https://arxiv.org/abs/2608.27734)，2026-08） | 两个结构性护栏：注册表让前视**不可表达** + 单入口试验账本喂 DSR/PBO；泄漏 oracle（design SR 34.7）DSR 仍 1.00，只有结构护栏能拦 | 落到 §5.6/§8 A2/§6.1 三处：registry flag、账本单入口、evaporation curve；本轮从仅摘要级升级全文 | 已精读 |
| FinCutBench（[2611.11588](https://arxiv.org/abs/2611.11588)，2026-11-08） | 9,000 题（2023-01～2026-09）月度知识剖面测**实测知识边界**（FinCut Boundary + Tight/Wide 置信标签） | 落到 §6.1：样本外窗口起点从「vendor 披露日期」升级为「实测 boundary + 置信标签」 | 已精读 |
| When Alpha Disappears（[2605.23959](https://arxiv.org/abs/2605.23959)，2026-05） | one-switch 配对消融量化单个评测约定贡献的 Leakage Gain（中心化时序特征与 same-day-open 执行贡献最大） | 落到 §5.6：作为「API 规则确实生效」的**验证工具**（报 Leakage Gain 而非断言无视视） | 仅摘要级 |

## 3. 方向结论

- **采纳①：前视偏差构造性防护再加固（三篇互证）** → 依据：What survives 的注册表 flag（前视构造不可表达，泄漏 oracle 过 DSR/PBO 也过不了结构护栏）+ MintEval 的物理因果引擎（越界访问抛不可吞错误）+ BacktestBench 的反面教训（look-ahead 只写 prompt，防线为零）。GoalStrategyBase（§5.6）目标不变、证据升级：**API 面 + 数据 registry flag + 回调前入 buffer** 三层。
- **采纳②：试验账本单入口，三仪器齐算不可省** → 依据：What survives——账本经单一 evaluation entry point 构造性完整，DSR 的 N/V 从账本读、CSCV 候选矩阵列数=N 为不变式；且 E3 案例 PBO 0.01 仍样本外崩（eval SR 0.18 vs B&H +40.8%），**PBO 低不豁免 held-out CI**。Hard to Fool 补哈希链 append-only、重复先于 trial 拒收、holdout 凭 receipt 单次消耗。落点：§8 A2 强制 gate + §6.1 `trial_count/effective_trials/psr/dsr` 从账本取数。
- **采纳③：回测代码验收用行为等价，不读码** → 依据：MintEval——1,767 个 spec 完全正确的编译运行中 0.792 的 ActionMatch<0.9；QuantCode-Bench 的读码 judge 放行 Opus 5.5 全部 55 个静默失败。落点：demo/验收以**与参考实现逐 bar 动作比对**（ActionMatch/TradeF1/|ES|）为准；KPI 数值用 BacktestBench 的 <1e-3 容差 + 双盲实现。
- **采纳④：样本外窗口起点用实测知识边界** → 依据：FinCutBench——GPT-5.6-Sol 披露 2026-02-16、实测 Boundary 2026-06（晚约 4 个月），GPT-6-Astra 披露 2026-04-30、实测 2026-06；Haiku-4.5 实测 2025-02 但 Boundary Range 为 Wide（2024-07～2025-04）。把 §12.1 既有结论「样本外窗口取晚于模型知识截止」从**单点 vendor 日期升级为实测 boundary + Tight/Wide 置信标签**，Wide/ND 模型取更晚起点或弃用。
- **采纳⑤：门禁合取 + 预算化选型** → 依据：Hard to Fool（绝对门合取、ranking 只在过门者中选、5% 下尾按 shortlist 校正）+ QuantHarness（≤3 次优化评估 + 1 次 final、候选哈希去重、final 结果不回流、repair AST guard 禁止为出单改规则）。落点：§8 A2 与 DSR/PBO 并列为合取项。
- **改造**：Hard to Fool 的声明式 JSON 词表（模型只许 propose 数据、不写代码）与本项目「LLM 生成回测代码」前提冲突 → 改造为「**代码必须实现声明式 spec + 行为等价/引擎因果校验**」，词表思想用于 spec 层而非禁掉代码生成。
- **不采纳**：单一分数/单一仪器验收（任一论文均证明单仪器有盲区——DSR 拦不住泄漏、PBO 拦不住绝对崩塌、ranking 分不能放行）；不采纳把 Leakage Gain 消融当认证（2605.23959 自述 diagnostic only，不能替代 DSR/PBO/held-out）。

## 4. 对设计文档的修订

- [x] brief-plan.md §12.1 W3 行：候选论文升级为 7 篇全文精读 + 1 摘要级，方向结论按采纳①–⑤重写（已同步更新，2026-11-10）。
- [ ] brief-plan.md §5.6/§6.1/§8 A2 的机制级修订（registry flag、账本单入口字段来源、行为等价验收、实测边界窗口）：**待 demo 证据后随决策记录落**，本轮不直接改设计正文。
- [ ] 决策记录：待 W3 demo（回测验收路径）跑通后立 `docs/decisions/0004-*.md`。
- [x] §12.2 W3 群组子题（角色分工×goal_plan_task DAG）：**2026-11-11 补检完成**——新增 5 篇全文精读（见 §6），MetaGPT/ChatDev 维持仅摘要级作经典对照；`assigned_role` opt-in 结论不变，补检方向作为落点参考已回填 brief-plan §12.2 W3 行。

## 5. 风险与待验证项

- 全部为 arXiv preprint（BacktestBench 标 KDD 2026 但 DOI 版未核），单作者/未评审占多数；数字均已回抽 PDF 原文核验（grep -a 命中），但结论强度按 preprint 对待。
- MintEval/QuantHarness 的验收机制在**本项目 T1–T4 规则型策略**上的迁移性未验证——行为等价比对需要参考实现，规则型策略的「参考」由谁写（人/spec/双盲）待 W3 demo 定。
- FinCutBoundary 实测依赖题库持续更新（月度），本项目只消费其方法结论，不接题库。
- ~~翻译债：本轮 12 篇新下载 PDF 尚未入 `docs/translations/papers/`~~（已清：12 篇 2026-11-10 入库并经 @dev 四项核验）。~~**新债**：§6 补检 5 篇（2505.13516/2604.02770/2605.06320/2610.07860/2610.17143）尚未中译~~（已清：5 篇 2026-11-12 入库、机器终检 33 OK / ALL PASS，待 @dev 四项核验，见 PROGRESS）。


## 6. 补检：§12.2 W3 群组子题（角色分工 × goal_plan_task DAG）

> 补检日期：2026-11-11 ｜ 触发：PROGRESS 待办④ ｜ 5 篇**全文精读**（2 个并行子代理分页读毕、关键数字由 @research 独立回抽命中：47.5% 提取件 L405、0.890 L116、62.6% L123（Tree 的 Sequential 均值；角色放置 Center=67.7% 另于 L131/L427 回抽，@dev 核验纠错后补）、46.4→8.4 L47、95.2/78.6/14.6 L427+L536）｜ 检索式见 §1 补检行

| 论文 | 一句话贡献 | 与本项目的关系 | 状态 |
|---|---|---|---|
| LATTE（[2605.06320](https://arxiv.org/abs/2605.06320)，2026-05） | 动态任务图协调：1 Lead+N Worker、七算子（DISCOVER/ASSIGN/CLAIM/COMPLETE/RELEASE/CLOSE/VERIFY）按「图级后果」分权限、frontier 决定并行数；token 成本 47.5% vs 静态图消融 86.9%、准确率 79.7% vs 57.6%（p<0.01，MetaGPT 对照仅 33.9%） | `assigned_role` 应为**节点可变属性**（RELEASE 可退回重派）；五态状态机+heartbeat 兜底；领取式（CLAIM FIFO）分工；校验按需插入（19% trial 才触发） | 已精读 |
| WorkflowOps（[2610.07860](https://arxiv.org/abs/2610.07860)，2026-10） | 编排先验学习：角色转移矩阵 P 给 DAG 补**软边**（硬依赖不可覆盖）、子任务能力描述与角色卡 embedding 余弦指派（τ=0.45 以下才 LLM 复核/新建角色）；Mixed 0.890 vs 最强基线 0.751（+13.9pp，p<0.001） | **能力驱动的 assigned_role** + 匹配阈值门槛（两级匹配省 80%+ LLM 路由调用）；角色卡 schema（id/description/instructions/…）可直接借用；软硬依赖分层=角色分工无权否决任务逻辑 | 已精读 |
| OpenDGO（[2610.17143](https://arxiv.org/abs/2610.17143)，2026-10） | 组织基准：组织五元组 O=(G,R,P,I,B)，**任务依赖图 H 与通信图 G 解耦**（同一 DAG 可挂不同组织评测）；learned 组织赢 13/18 条件；Sequential 任务关键角色放 Center **67.7%**、移到 Edge 降至 60.2%（Δ7.5pp；62.6% 是 Tree 的 Sequential 均值，勿混） | **DAG 形状 → 角色放置查表**（Sequential→Center+集中输入、Parallel/Integration→Bridge+分散）；角色分配本身是性能变量非实现细节 | 已精读 |
| Role Clarity（[2604.02770](https://arxiv.org/abs/2604.02770)，2026-04） | 角色越界（disobey role specification）量化：行为-角色相似度经 softmax 得清晰度矩阵 M，对角=一致性、非对角=越界；微调后越界率 Qwen 46.4%→8.4%、Llama 43.4%→0.2% | `assigned_role` 的**守规审计**：群组结束算一次清晰度分；无护栏基线近半任务越界 → 越界告警有动机；格式合规与角色遵守分开报数 | 已精读 |
| HALO（[2505.13516](https://arxiv.org/abs/2505.13516)，2025-05） | 三层编排 plan（逐步分解）→ assign（按子任务实例化角色+模板）→ execute，MCTS 搜索工作流边；Avg 78.6 vs ADAS 64.0（+14.6pp）；去分解层 −11.3pp | `assigned_role` 三元组（角色名, 子任务, prompt 模板）随节点下发而非全局静态角色表；分解一步一做、回看执行历史 | 已精读（ID 见事故披露） |

**方向结论（文献级，未在本项目实证；供 §12.2 落点参考，随群组 opt-in/W8 实证）**：

- **采纳方向①：`assigned_role` 为节点可变属性，不是规划期定死的枚举**。依据：LATTE——固定分解在非平稳任务系统性失配（MetaGPT 对照 33.9% vs 79.7%）、RELEASE 把节点退回 pending 重派；**边界条件**：结构完全预知的任务上动态与静态持平（40±2 vs 40±2），动态化收益依赖任务非平稳性。
- **采纳方向②：改图级权限按「图级后果」分层**。依据：LATTE 七算子权限表——局部发现/完成归执行者，RELEASE/VERIFY/CLOSE 等全图操作归协调者；与 0005「矩阵不可变上限、越权拒」同族。
- **采纳方向③：能力驱动指派 + 阈值门槛**。依据：WorkflowOps——子任务带能力需求描述、余弦匹配 argmax、τ 以下才走 LLM 复核/新建角色；角色池持续演化**不作默认**（+1.7 点要 2.7× token、长期复用未测），静态池+按需开关。
- **采纳方向④：角色守规可审计（清晰度分/越界告警）**。依据：Role Clarity——行为-角色相似度对角值即映射质量；基线越界 43–46%（无护栏近半违规）。
- **采纳方向⑤：任务图与通信图解耦，DAG 形状决定角色放置**。依据：OpenDGO——H（任务依赖）与 G（组织）分离评测；Sequential→Center 67.7%（vs Edge 60.2%）、Parallel/Integration→Bridge；**注意**：结构-属性关联作者自认非因果（not an identified causal chain），查表规则按经验参考对待。
- **不采纳/存疑**：WorkflowOps 角色池持续演化作默认（性价比与长期效果未证）；HALO 66% 早停阈值（拜占庭类比、未调参敏感性）；全部 preprint、多为单框架单骨干（GPT-4o/gpt-5/同质模型 N=5），「专家型异质分工」证据有限；OpenDGO 胜场口径正文两处不一（12/18 L121 vs 13/18 L384，以后者附录拆解 7+5+1=13 为准并双注）。
- **执行细节留设计参考**（不升格为结论）：五态状态机（pending/assigned/in_progress/done/verified）+ heartbeat 掉队兜底、领取式 FIFO 分工、协调指标五项（跨执行者覆盖/并发写/浪费字符/空闲轮/掉队尾延迟）、按拓扑层并行+多前驱 fan-in——随 §12.2 落点、留群组扩展实证。

**事故披露（ID 错档，已修复）**：初检 API 结果把 HALO 误配为 2605.13516（实为 eess.SP 的 UAV 论文），下载后由精读子代理发现标题不符、经 `id_list` API 复核正确 ID 为 **2505.13516**（cs.MA）。处置：错档 PDF 删除未入库、正确 PDF 重下（2,866,963 字节、`%%EOF` 通过）、重提取与子代理提取件前 20 行一致、README 索引行已改。教训：**ID 关键的下载前先按 `id_list` 回核标题**（本轮子代理与我各复核一次才闭环）。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

### G4-1 2605.17937 BacktestBench（补 ②③）

**②推导链（无→公式级）**：7 个 KPI 以 Short Code 闭式给出——Sharpe =(MEAN(r)−0.0001)/STD(r)·√252（L691「…−0.0001) / STD(…)∗SQRT(252)」）、Calmar 用 (PV_last/PV_first)^(252/N)−1 除最大回撤绝对值（L694）；判分容差 |Δ|<1e−3（L189「absolute error … is below 10−3」）；组合规模系穷举算出：≤4 个原子函数无放回 → 92,170 买 / 112,791 卖（L104）；指标引擎走双盲双实现，「match exactly across all test cases」才采纳（L102）。错误做机理归因：Vol 失败=未插 Day0 使首日收益被丢弃+CCI 的 MAD 被换成简单滚动均值+末日未禁开仓（L458–459），Sharpe 同源「destroying statistical validity」（L461）。**缺环：全文无置信区间、无 p 值、无多重检验**，消融只报点估计（Short Code 使 EA「improvements exceeding 20 percentage points」，L323）。

**③统计口径（薄→实）**：沪深北三所 2020-01-02～2025-09-30，「6,549,254 records covering 5,401 … 1,395 trading days」（L77）；18,246 对按任务分层 train 10,215 / val 4,195 / test 3,836（L153），单题回测窗为连续 ≥252 交易日（L418）。摩擦=基线「transaction costs and taxes to zero」（L102）、long-only、禁 T+0、买开卖收、整手 ≥100 股、252 年化、日无风险 0.0001（L102/L902）。人工抽检 200 例（≈测试集 5%）：完整率 97.5%（195/200）、代码-规则一致 98.5%（197/200），另设 70 条专家策略作对照（L153）。23 个模型、temperature 统一 0.6、未报重复采样（L185）。泄漏控制只在 prompt 层：「MUST strictly use historical data from T-1 day and prior, with ONE exception … current day's Opening Price」（L893–894），判分另有 Future Function Detection 检查项（L787）——补强原笔记结论：**物理强制为零，全靠文字约定**。

### G4-2 2610.03080 MintEval（补 ②③）

**②推导链（无→有）**：主效应是回归不是均值——「OLS of ActionMatch on log τmax with model dummies and task-clustered errors gives −0.065 (s.e. 0.013) per decade in the open setting and −0.088 (0.013) in the closed」（L96–97）；加入描述长度 K 后不变（−0.066 / −0.088，因 corr(log τmax, K)=−0.03，L47/L97）；再加信号与风险块固定效应+寄存器数缩至 −0.041 (p=0.014)、−0.058 (p=0.00023)，补 McCabe 复杂度与 log 笔数后 −0.033 (p=0.049, borderline)、−0.063 (p=3.7e−05)（L97）——**块内效应小于原始梯度但不消失**，作者自认 open 侧需 v1 更大样本。判据阈值做敏感性：silent 份额在阈值 0.8 下 0.370–0.741、0.99 下 0.372–0.884（GPT-5.4-mini open 0.655/0.729/0.840，L45）；图 1 报 95% bootstrap CI（L41–43）；读码 judge 负对照「rejected 7 of 7」（L99）。

**③统计口径（薄→实）**：800 题 BTCUSDT 15 分钟（L11）；15,000 候选筛至 14,393（≥20 次往返，607 笔太少、63 从不交易被剔，L47）；因短状态跨度交易更频、费用与 τ 混淆，按 τ 五分位 × 参考收益五等宽带各抽 32 得 800，五分位中位参考收益 −0.37/−0.37/−0.37/−0.34/−0.34（L47）；参考程序两年中位 −35.1%、成本后仅 8.9% 盈利，零费重跑中位 −0.6%、47.8% 盈利 →「randomly assembled rules with no edge that trade frequently at 6 bp per fill」（L47），即 **v0 摩擦 6bp/边**，v1 降「2–3 bp」并加 1 小时线（L49）。温度 0、每题一采样，frontier 仅跑 200 题子集（每 τ 五分位 40，L51）；沙箱限 math/numpy、无 I/O、10s（L23）；盈亏符号不进评分：「−0.11 ActionMatch per 100% of return, p = 3e−05」（L47）。

### G4-3 2610.26101 QuantHarness（补 ②③）

**②推导链（无→有，判据形式化）**：语义门 G_ik = 1[全 must 满足]·1[Σ_should ≥ 0.75|H|]·(1−v_ik)（Eq.1，L254）；任务成功 TS_i = P_i·G_id·G_is·1[∀c∈E_i: s_ic=e_ic=1]（Eq.2，L258）——**显式要求须同时「满足」且「有运行时证据」**；RS/REC 为任务内准则分数均值（Eq.3，L260–263），系统级取 unweighted task-macro average 并给 4 题 vs 8 题 → 75% 而非 8/12 的算例（L295）。评审协议：双措辞双评审 + DeepSeek V4 Pro 盲仲裁判，冲突取「the weaker of the two evidence-strength labels」、Disagreed 计 0（L285），17 个已知答案 fixture 校准（L287），实测 exact agreement 97.5%–99.4%（L377）。选型亦形式化：ΔR = R_final − R_optimization（L487）；模型候选排名分 = 月度中位 − 0.5×总体标准差 − 0.5×(中位−最差)，且须 4 个月中 ≥3 个月胜过被改候选（L503）。

**③统计口径（薄→实）**：三段不重叠窗 Training 2025-01-02～08-29（成分快照 2024-12-31）、Optimization 2025-09-01～12-31（快照 2025-08-29）、Final 2026-01-05～05-29（快照 2025-12-31），快照均早于窗（L475–477）；FinRelBench 用 CSI 500 2025-12-31 快照，日线 2025-01-02～2026-05-29、分钟 2026-04-29～05-29（L780）。摩擦：起始 CNY 100 万、佣金 3bp（最低 5 元）、卖出印花税 5bp、过户费 0.1bp 双边、滑点默认 5bp（filtered-reversal 预设 8bp），单笔 ≤成交窗成交量 10%、T+1、涨跌停、整手 100 股（L782）；收盘分次日 09:30–10:00 VWAP、盘中信号 ≥1 分钟后才可成交（L782）。预算 ≤3 次优化评估 + 1 次 final，append-only budget ledger、候选哈希去重、final 结果不回流（L479/L495/L499）。指标：年化 (V_T/V_1)^(252/T)−1、Sharpe=年化收益/(总体标准差×√252) 且不减无风险（vol=0 记 0）、MDD、换手（L485）。**缺环：无置信区间与显著性检验**；97 任务单次跑，未完成评估「no credit」但不计零分（L153/L297）。

### G4-4 2611.06607 Hard to Fool（补 ②③④⑤）

**②推导链（无→有）**：置信下界=「weekly-cluster bootstrap lower bound on net P&L > 0 (2,000 deterministic resamples, clustered by ISO week…)」（L53）；多重检验在 shortlist 层做——验证期「divides the 5% lower-tail probability by the shortlist size」（L41），flow-crypto 84 格报「0 cleared Bonferroni」（L100）；门禁为合取而非分数，ranking score = min(绝对边际, bootstrap 下界, 高成本 P&L, 最差年) 只在过门者中选（L54）；漂移归因用回归「attributes 13–30% of the payoff to market direction」（L121）；幸存者 off-exchange IC 的 t 值「between −3.1 and −5.8」（L131）；账本每条带前驱哈希、预注册以 SHA-256 绑定（L57）。

**③统计口径（薄→实）**：SPY 参考任务 discovery 2016–2021 / validation 2022–2024 / holdout 2025 起；0DTE 2024-01-19～2025-08-05 / 2025-08-06～2026-02-05 / 2026-02-06～2026-08-10（L35）。样本地板：discovery 120 笔+40 有效周、validation 60+24（2022/23/24 各有证据、每年 ≥15 笔+8 周且无负年）、holdout 30+12，0DTE 为 40/15/15（L54）；成本 0.5% of width 往返、breakeven「between 0.5% and 1.0% of width」（L121/L123）；契约在首题前哈希冻结（L37）。主案例 QQQ LM 幸存者三段净利每笔 +5.69/+4.82/+0.52（% width）、Sharpe 2.94/3.34/0.26、笔数 221/43/72、passed/passed/rejected（L113）；SPY 0DTE 两段 +55.7/+71.6 bps、总胜率 95.2%（L121）；1DTE 借方价差周 Sharpe 2.27 但「56% of its validation payoff was the underlying's own move」（L135）；232 格日线规则「4 discovery passers, 0 promotions」（L87/L127）。

**④benchmark 构造（薄→实）**：声明式 schema v3——proposal 仅 hypothesis+rationale，含 5 分钟网格入场时点、受限布尔信号式与唯一 defined-risk 价差，「A response with extra fields, invalid JSON, unsupported vocabulary … is rejected before any scientific evaluation」（L31）；阶段存储各带 content hash/manifest hash、按能力解耦（L35）；admission 把 formulation 与 trial 分开计数、语义重复先拒、「A 50-trial budget therefore buys 50 distinct ideas」（L39）；holdout 需不可逆 receipt，崩溃也消耗（L43）；评测器为确定性 CPU、仅 proposer 用模型（本地 7B，L61）；全量 campaign 表含每条否决（L65–107）。

**⑤局限（薄→实）**：作者自列——词表刻意小、词表外假设不可测；短样本（Kalshi 46 天、ETF flow 60 个周末）「nulls are statements about power」；2024 起的期权结果不含 2022 式熊市；部分价格为 modeled；成本多为假设值只给 breakeven；**本文由系统作者本人撰写**（L149）。另列 6 条门禁漏检失败模式：漂移当 alpha、单向 discovery 窗口、成本假设未测、经特征的前视（138 个 Kalshi 假设唯一通过者条件在同窗成交量上，L141）、规格丢失、无谓消耗 holdout（L133–145）。

### G4-5 2601.13770 Look-Ahead-Bench（补 ①②③④⑤——几乎全补）

**①问题形式化（薄→实）**：双时段设计 P1 样内 2021-04-01～09-30（6 个月，B&H +25.32%）、P2 样外 2024-07-01～12-31（6 个月，B&H +24.75%，「similar to P1」，L92–101）；宇宙 5 只大盘科技 AAPL/MSFT/GOOGL/NVDA/TSLA（L105）；α = R_LLM − R_B&H（Eq.1，L110）、αDecay = α_P2 − α_P1（Eq.2，L115），「Negative alpha decay indicates … potential lookahead bias in the in-sample results」（L117）。

**②推导链（无→仍薄，缺环）**：全文仅此两式，六个量化基线只给规则文字（B&H / 月度等权 / 3M 动量上半 / 3M 反转下半 / 50-100 日均线日调 / 随机噪声 ±40% 多空+20% 现金，L119–131）。**缺环：无置信区间、无显著性检验、无重复采样**，故「alpha decay exceeding −15 percentage points」（L50）无误差棒；补法由作者写进 future work——合成/反事实数据与 Paleologo 的 Rademacher Anti-Serum 过拟合检验（L214–215）。

**③统计口径（薄→实）**：两期各 6 个月、B&H +25.32% / +24.75% 以对齐市场状态（L95/L101）；统一初始资金、允许碎股、除注明外月度再平衡（L121），agent 侧「at the start of each month … generate target weights … normalized and executed」（L143）。**摩擦缺环：正文只写「Trades are simulated only (no live execution)」（L137），未报佣金/滑点/税费**。结果：P1 收益 Llama 8B +39.13 / 70B +44.59 / DeepSeek +46.05，Pitinf S/M/L +25.07/+27.76/+31.34（L173）；DeepSeek P1 α +20.73pp、P2 衰减 −21.77pp（L179/L185），PiT 衰减 +0.31/+0.85/+1.30pp（L185）；基线 Momentum +7.96→+5.75（衰减 −2.21）、Mean Reversion 衰减 −10.78、随机噪声 P1 +11.43（L173–176）。

**④benchmark 构造（薄→实）**：跑在 AI Hedge Fund 框架（「+45k stars」L47；L136 记 45.3k as of January 2026），多智能体含 Valuation/Sentiment/Fundamentals/Technicals/Risk Manager/Portfolio Manager，只模拟不实盘（L136–137）；agent 协议改造成与量化基线一致的月度再平衡（L143）；受测模型 Llama 3.1 8B/70B（cutoff 2023-12）、DeepSeek 3.2（cutoff 2024-07）、Pitinf S(<10B)/M(<100B)/L(>500B)（effective cutoff 2020-01，L149–155）。

**⑤局限（薄→实）**：作者自列：仅 5 只美股科技，需扩到 20–30 只跨行业+小盘+非科技+商品/FX+4 个以上时段（L196–202）；需扩 agent 与模型（L203–209）；需扩回测方法论（合成数据、反事实、RAS，L210–215）；自认「proof-of-concept … diagnostic tool」（L190）。补课方加注：零成本、无显著性、两期无法分离「市场状态漂移 vs 记忆」，比作者清单更硬。

### G4-6 2608.27734 What survives（补 ②③⑤）

**②推导链（薄→实，本批最完整之一）**：PSR(SR*) = Φ((SR̂−SR*)√(T−1) / √(1−γ3·SR̂+(γ4−1)/4·SR̂²))（Eq.1，L90–95）；阈值 SR*_0 = √(V(1−γ)Φ⁻¹(1−1/N)+γΦ⁻¹(1−1/N_e))（Eq.2，L97–99），N 与 V 取自 trial ledger 而非作者估计（L101）；PBO 经 CSCV：S=16 块、S 选 S/2 组合、λ=ln(ω/(1−ω))、PBO=P(λ≤0)，且「the column count equals the trial count by an enforced invariant」（L105）；样本外用 stationary-bootstrap CI + 对 B&H 的 paired block-bootstrap（L119）；evaporation curve 为 best-of-first-k 与其阈值对照（L123）；推论 N=1 时阈值塌缩、DSR=PSR（L127）；功效算术「a t-statistic … grows as SR·√years」、SR=0.6 约需 11 年（L281），10⁴ 候选门槛约高 1.5×（L283）。

**③统计口径（薄→实）**：453 只美股大盘+SPY（Tiingo 2015–2026），PIT top-200 按 63 日成交额、每 21 交易日重选（L133）；39 只跨资产 ETF 2005–2026（L133）；窗 E1–E4 design 2017–2021 / eval 2022–2025，E5–E6b design 2007–2016 / eval 2017–2025（九年为功效选择，L148）；成本「1bp commission, 2bp spread, square-root market impact … 50bp annualized borrow」，E4 做 ×0.5/×2 压力（L150）；模型 gpt-4.1 + claude-sonnet-5 复现（L152）。关键数字：E1 泄漏 oracle design SR 34.7 / eval 51.5 / DSR 1.00（L143/L158）；E2 N=9、PBO=0.83、主动臂 DSR≤0.32、B&H 0.97 / SPY 0.94（L162）；E3 N=102、PBO=0.01、best design SR 1.69 → 阈值 1.21 → DSR 0.86，eval SR 0.18（+4.7%，CI [−0.80,+1.14]）vs B&H +40.8%（L192/L204）；claude 复现 80/100 valid、design 0.44→eval −0.33、DSR 0.18、PBO 0.51（L206/L237）；E4 五 seed 各 N=18、0/5 幸存（L221）；E5 N=20、PBO=0.80，认证=eval Sharpe CI 不含 0（SPY [+0.24,+1.53]、39ETF B&H [+0.07,+1.46]，L225–230）；随机空档 eval +23% 而 DSR 0.0008（L268）；E6b 人系统 design 0.33/+34% → eval −0.12/−13%、CI [−0.77,+0.49]、p<0.001（L256–262）。

**⑤局限（薄→实）**：作者自列 7 项（L297）：成分是固定现时名单（仅 8 只中途退市）→ 偏袒主动策略，对本研究零结果**保守**；新闻情绪与 PIT 基本面被排除（可复现性）；只测 gpt-4.1 与 claude-sonnet-5，且 5 次重复中 3 次收敛到近同解 → multi-seed 方差低估搜索多样性；2017–2025 评测窗含金股大牛市、时序系统结构性吃亏；E6b 移植只在规则层等价（滚动五日周/名义仓位 vs 日历周/现货/固定手/零成本）；DSR 假设试验可交换而假设轮换使候选异质、重复候选按面值计（对 agent 保守）；N≈20 时 PBO 粗糙。

### G4-7 2611.11588 FinCutBench（补 ②③）

**②推导链（无→有，本批统计推导最完整）**：窗口式 lo_j = max{data_start, rel−12−6(j−1)}、hi = min{rel, data_end}（Eq.1，L536），窗长 13/19/25… 月（L538）；题分 = 3 次作答正确性均值、题间等权（L540）；下降检验 H₀: μ_early ≤0.25 或 ≤ μ_late，H₁ 两式同时成立（Eq.2，L550–553）；**单侧 Hoeffding 按 fact group 构造保守 p 值 p=exp(−2·max(stat−null,0)²/rngsq)**（Eq.3，L555–557），rngsq 为各独立 fact group 平方和（L559），跨全部切分点 Holm 校正，α_j=0.05/[j(j+1)]（首窗 0.025、合计 0.05），组内允许相关、组间独立 → 单模型整体假阳性 ≤5%（L123）；knot 定位为三段拟合（高台/线性下降/低台各 ≥2 月，取平方误差最小，低台最小期改 3 月复检）（L123/L127）；稳定性=1,000 次重抽样得 Localization Rate 与 Boundary Range（中央 90%），≤6 月标 Tight（L129）；每月另报 95% CI（L122）。

**③统计口径（薄→实）**：45 个月题集 2023-01～2026-09、每月 200 题（4 轴×50，报告 70/指标 30/行情 100，中英各半），共 9,000 题（L87）；时间口径：美指用「FRED data vintages available by the end of the question's assigned month」、中国月频用 t−1 及更早（L90/L106）；人工复核抽 3 个月×2 市场=6 套、3 专家 2 票通过，126 道终稿全数多数通过、Wilson 95% CI 97.04%–100.00%，122/126 全票（96.83%）（L110–111/L516）；观测窗=发布月+前 12 月（受题库覆盖限制，L122），温度 0、max 16,384 tokens、每题独立答 3 次（L122/L132–133）；窗不足则前扩 6 月，状态 ND/Unresolved/Pending（L131）。验证：9 个有 Boundary 的模型全过 knot check，低台 2→3 月时仅 Sol 两 knot 各移 1 月（L210）；Localization Rate 89.6%–100%（Qwen3.5-4B 仅 7.2%，与全数据未检出一致，L210），Astra 100%/DeepSeek 95.6%/Haiku5.5 81.5% 落在点估计 ±1 月（L226），Qwen3.5-122B 定位率 99.6% 但 ±1 月仅 38.2%（L228）；语言/市场差 9.7/10.0/7.1pp 经 9 模型 Holm 校正后达 5% 显著（L774）。**摩擦项不适用**（闭卷选择题，无交易成本）。

### G4-8 2605.23959 When Alpha Disappears（补 ①②③④；原仅摘要级 → 本轮全文）

**①问题形式化（薄→实）**：核心概念 decision-time semantics——「At each decision time t, the signal must be constructed using only information that would have been available before the decision is made」（L19）；设计为 one-switch：固定 data、walk-forward split、model family、horizon、portfolio rule、cost，每次只换一条协议（L31/L56）；形式化在附录 C：OHLCV 记号 b_i,t，clean 标签 y=log(O_{i,t+h+1}/O_{i,t+1})、成交收益 r=O_{i,t+2}/O_{i,t+1}−1（L417–425），clean 关系图取「last 252 trading days strictly before the monthly anchor」（L431）；Leakage Gain LG_q(v;m,a,h,c)=q(v)−q(CLEAN)（L94/L497/L505）。

**②推导链（无→有）**：五个开关各给式——TEMP_CENTER future_days=3：R̃_w[x]_t = R_w[x_{·+3}]_t（L442–444）；NORM_GLOBAL 用 Stats(D_full) 替 Stats(D_train)（L446）；STRUCT_GRAPH 对称窗 τ_m−126≤s≤τ_m+126（L451）；EXEC_CLOSE/EXEC_OPEN 同时改标签与成交收益（式 3–6，L453–459）；净值与指标形式化：net = gross − τ_t·c/4·10⁴（L469）、SR@cbps=√252·E[R_net]/Std[R_net]（L471）、RankIC=截面 Spearman（L481）、AUC（L491）、LG-SR=variant−CLEAN（L497）。**推断链**：逐年配对差 +「bootstrap 95% confidence intervals … one-sided paired Wilcoxon signed-rank test」（L306/L623），表内格=均值 [CI] 与「9/9, p = 0.002」（L630–641）。

**③统计口径（无→实）**：US=S&P500 成分 2010-01-04～2024-12-30、439 只、日截面 422–439；中国=CSI300 2010-01-04～2024-12-31、186 只、135–186（L110/L519–521）；测试=2016–2024 逐年 walk-forward，切分文件随基准发布且所有变体共用（L576–578）；h∈{5,20}，成本 0/5/10bps 为主并做 0/5/10/25/50bps 敏感性（L112/L647：50bps 时 clean −2.43/−3.91 而 EXEC_OPEN 14.73/20.93）；组合=十分位 long-only 等权（L68/L524）；超参跨变体冻结（L572/L607）。负对照：四非线性族两期均值 LG-SR@5bps US 0.07/0.09/0.10、中国 0.06/−0.01/0.11（L261）；干预式 sanity check：扰动未来后缀使 score 变化 3.06（US）/2.41（中国），遮蔽盘后字段使 EXEC_OPEN ∆SR −35.35/−20.43（L267）；换手 clean 0.746→1.171→1.697（h=5，L265）；主数 Ridge h=5：TEMP_CENTER +19.43/+21.70、EXEC_OPEN +21.65/+26.16（L245）。

**④benchmark 构造（薄→实）**：clean+五变体的开关表与诊断角色（Table 6，L584–595）；指标集 RankIC/AUC/SR/换手/MDD（L100/L621）；四个研究问题 RQ1–RQ4（L106）；每次运行由 (market, model family, h, cost, variant) 五元组指定（L611–613）；超参表跨变体共享（Table 5，L558–572）。**⑤不属本轮补面**（原笔记已标「有」），仅提示作者自述 diagnostic rather than a claim of tradable alpha（L9/L102/L320）。

---

**缺环汇总（如实标）**：②统计推导真为「无」的两篇=2605.17937（全文无任何区间/检验）与 2601.13770（仅两式、无推断）；③摩擦/成本完全未报=2601.13770（L137 只写 simulated only）；2611.11588 无摩擦项（题型使然，非欠账）；2605.23959 ⑤ 未补（原笔记已标有）。以上八块可按 `### G4-n` 整块插入 W3 笔记 §2 表后或新设 §7，数字均已回抽命中。

### 自检降级补遗（G5）

#### 补课：2610.03080 MintEval · 局限

论文有独立 **Limitations** 节（L561），自陈 7 条：
1. **诊断性、非真实分布**："controlled generation lets us vary τ, K and block type independently ... but it does not sample the distribution of real strategies"（L563-566）；真实子集（开源框架移植 + 交易所规格、人写意图、人审参考移植）尚在建设（L567-570）。
2. **v0 规模小**："one instrument (BTCUSDT), one data window, 800 tasks and four models with one sample each"（L571-572）——单标的、单数据窗、每题单样本，无重复采样。
3. **指令由 LLM 起草**：instructions 可能比真实交易者消息对 LLM 更友好，俚语词典仍在人审；人类基线与人改写子集"in progress"（L573-576）。
4. **不含延迟**："Latency is deliberately excluded: fidelity and latency are orthogonal goals"（L576-577）。
5. **观测单元止于 bar 级动作与完整往返**，不建模 bar 内成交等仓位内动态（stop/take 优先级之外）（L577-579）。
6. **作者同族偏置**：参考库、接口文档与 desk conventions 由 Claude Opus 5.5 协助撰写，与前沿被测模型同族，"shared conventions may favour it"，跨族复现列为 v1 优先（L580-583）。
7. **归因残余**：失配也可能源于指令本身含混而非模型，round-trip reader "bounds but does not eliminate this"（L584-586）。
散见（非 Limitations 节）：开设置全控制下 τ 梯度估计 borderline、"needs the larger v1 set"（L465-466）；静默失败分类学留待 v1（L476）；v1 需更难题与他族前沿模型（L445-446）。

#### 补课：2610.26101 QuantHarness · benchmark 构造

- **构成**：FinRelBench = 97 题显式规则型 A 股策略开发任务，80 题改编自 QuantCode-Bench 的 400 题、17 题自设（L429-431）；筛除依赖做空、衍生品或不可得外部数据（另含非股票、ML）的题，改编保留核心交易逻辑并对齐 A 股规则含 **T+1 结算**（L435-440、L1093-1096）；原难度标签 41 easy / 29 medium / 10 hard（L443-444）；输出类型 64 daily-score（50 改 + 14 原）与 33 minute-order（30 改 + 3 原）（L449-451）。
- **任务包与判据**：每题为自足评测包，agent 可见（公开 query、版本化只读市场快照、数据与提交文档）对 evaluator-only（测试期与成交执行设置、题专属 rubric）（L467-470、L475-477）；rubric 分 must/should/forbidden，"use future prices to generate earlier signals" 属 forbidden、一经确认任务即失败（L484-491）；Task Success = 两机械检查全过 + 所有 must 满足 + ≥75% should（向上取整）+ 无 forbidden 或独立确认的 fatal defect（L513-515）。
- **切分**：无训练/验证切分（纯评测套件）；边界消融用**实验前预选的固定 30 题**子集（20 daily-score + 10 intraday-order，8 基础/14 中等/8 进阶，L1745-1750、L639-642）；回测门用 CSI 100 快照（2025-12-31）股池、窗口 2026-01-05–2026-05-29（L1758）。
- **基线集**：Codex CLI、OpenHands、SWE-agent、Aider，全部同一生成骨干 GPT-5.5、同请求同冻结数据同文档、保留各自原生 agent loop（L533-539）；语义判分由 Claude Opus 4.6 与 Gemini 3.1 Pro 对同一 rubric 的两种等价措辞独立评审、DeepSeek V4 Pro 盲裁分歧（L549-551）。
- **聚合**：Task Success 与两机械指标 = 97 题通过率；Requirement Satisfaction / Runtime-Evidence Coverage = 题内判据满足比例再跨题**等权平均**（每题等权，与该题判据数无关，L574-577）；附带 FinResearchSuite 22 题单独评测、不并入主基准（L1083-1084）。

#### 补课：2610.26101 QuantHarness · 局限

有独立 **Limitations and Future Work** 节（L883），两条主局限：
1. **单生成骨干**：统一用 GPT-5.5 便于隔离系统级差异，但 "the findings remain specific to a single generation model"（L885-887）；扩到其他模型族与能力档需大量资源，因每题都是含多阶段生成与评估的完整开发轨迹（L887-889），泛化性与"可靠完成 vs 推理成本"的权衡待验证（L889-891）。
2. **任务域窄**：FinRelBench 目前只覆盖 "explicitly specified rule-based tasks in a long-only A-share environment through daily-score and minute-order interfaces"（L892-894）；需扩其他市场、资产类与更开放式研究任务、更多历史区间，才能检验不同数据约定与交易约束下的开发可靠度（L896-899）。
散见（正文，非该节）：金融收益只作辅助检查、"does not enter FinRelBench's reliability scores"（L423-424）；附加 22 题研究套件与主基准分开评测、不池化（L1083-1084）。判分面板（Opus 4.6 / Gemini 3.1 Pro / DeepSeek V4 Pro）更换的敏感性论文未讨论——此条为我方观察，非论文自陈。

#### 补课：2605.23959 When Alpha Disappears · 局限

有独立 **Limitation** 节（L708）：本工作是**固定日线评估设置下的诊断基准**，只研究两个大盘股市场、long-only 十分位组合、比例交易成本、**一次只动一个协议违规**（L709-711 "one protocol violation at a time"）；不建模交互式泄漏源、完整 point-in-time 股票池维护、容量、市场冲击与日内执行（L711-712）；"These boundaries limit claims about absolute tradability, but not the central paired result"（L712-714）。
正文 Scope 段同义重申："The benchmark is diagnostic rather than a claim of deployable trading alpha"，在固定 universe/split/model/portfolio/horizon/cost 下每次只改一条 daily-OHLCV 规则（L231-233）；摘要亦自陈 "diagnostic rather than a claim of tradable alpha"（L30-31），结果段提醒 Leakage Gain 是"diagnostic signal of protocol-induced inflation, rather than evidence of a realistic trading edge"（L512）。
散见：结论留 future work——同一配对设计扩到更多市场、模型类与**交互违规**（L705-706）；伦理段承认双用风险，"knowledge of high-impact protocol violations could be misused to construct evaluations that exaggerate model performance"（L836-838）。
对 W3：原笔记"不采纳把 Leakage Gain 当认证（diagnostic only）"的直接论文依据即 L231/L709-714 的自陈边界。


---

## 补课批 P1（2026-11-30，差距表清零段：P1 全量 + P2 尾批 + 汇编档，@research）

> 口径：只补差距表标「无/薄」面（含自检新降级），原正文未动；行号 = **pdftotext -enc UTF-8 抽取文本全局行号**（CONVENTIONS §3.x 新口径，跨仓可对拍）；汇编档按裁⑦（对拍对到综述表即算、标二手）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

#### 补课：2605.06320 LATTE（W3 §6）
**②推导链（无→无推导可补）**：实证系统论文，全文无定理/证明/界，仅状态机与七算子权限表的形式化整理。
**③统计口径（薄→实，自检?裁降）**：检验=单侧 Mann-Whitney U，但正文仅明写用于归一化成本（L571「one-sided Mann-Whitney U tests on normalized, pooled costs」）；准确率对比只报 p 值未名检验法（L671-673「79.7% vs 57.6% p<0.01」）。Table 2 均值±SEM 且**只统计成功 trial**（L576「across successful trials per task (± SEM)」——失败即出局，口径偏乐观）。每条件 10 trials、共 300=5 结构×2 模型×3 任务×10（L557-558）；成本按任务归一（L538）。temperature 0.7、单 call 4,096 tokens、40 轮上限（L1572/L1574）。**缺环：无 CI、无重复采样声明**。
**④benchmark 构造（薄→实，自检降级）**：3 任务全自建——T1 仿真 HR 数据 400 条埋 3 个 ground-truth 性质、private suite（L1865-1872）；T2 信号库埋 8 bugs、public suite 全过（L1877-1881）；T3 库扩展 2 类+6 模块（L1883-1887）。基线 4：Leader-Worker／MetaGPT（原版论文代码，L1629）／5 peers 去中心／静态图消融，N=5，Claude Sonnet 4-6 + GPT-5.2 双骨干（L551-556）。**缺环**：任务仅 3 个全 coding/data 类；成本只给 $250/$260 总额（L1905）。
**⑤局限（薄→实）**：作者自列（L941-950）：规划开销在短/简单任务可能得不偿失；评估限有自然子任务边界的 coding 类域；团队规模固定未测扩展；VERIFY 涌现机制待理解。

#### 补课：2610.07860 WorkflowOps（W3 §6）
**②推导链（无→无推导可补）**：Def 1–5（agent pool/分解/匹配/转移矩阵/工作流）为形式化定义非定理，全文无界。
**③统计口径（薄→实，自检?裁降）**：主指标 pass rate=抽取终答匹配 ground truth、代码题沙箱跑 canonical tests（L658-660）；Mixed 上 vs MetaAgent 配对 bootstrap p<0.001（L691-693）；消融每格 300 题、95% CI nboot=2000（L727-728「0.890 [0.853, 0.923]」），附录 C 另有 per-row 配对 bootstrap（L1239）。统一 gpt-5 骨干、τ=0.45/θ=0.3、3–7 子任务、900s 超时（L637-656）。**缺环**：Mixed_Hard 无显著性检验（正文只做 Mixed）；无多 seed；单骨干。
**④benchmark 构造（薄→实，自检降级）**：Mixed=HumanEval/MBPP+GSM8K/MATH+DROP/HotpotQA，120 val/300 test 按源均采（L576-587）；Mixed_Hard=AIME 2025/LiveCodeBench/CodeContests/GPQA Diamond，180 val/694 test，编排器不知基准身份（L588-589）。基线 AFlow/ADAS/MaAS/MetaAgent。**可比性缺口**：基线数字取自各系统在同一 split 的既有评测（L671-672「taken from the respective systems' evaluation runs」，二手口径）；MaAS 在 Mixed_Hard 死锁（L629）、ADAS 仅 10/25 策略完成按 partial 计（L1308）——「fully-completed baseline」限定词即由此起。
**⑤局限**：原笔记已标「有」，不属本轮补面。

#### 补课：2505.13516 HALO（W3 §6）
**②推导链（无→无推导可补）**：仅 MCTS 价值式与 UCT 选择式等定义，无定理。
**③统计口径（薄→实）**：指标=HumanEval pass@1、MMLU/MATH accuracy，Avg 为 **3 次运行均值**（L607-608「mean performance over three runs」）；GPT-4o、seed 10、temperature 0.8、max 2048（L874）；MMLU 按学科分布随机抽 13%（L779）、MATH 随机抽 500 题（L782）。**缺环：全文无 CI、无 p 值、无检验**（「significant」皆修辞性，L889）；抽样种子按方法如何控制未写明；消融（去 prompt 精炼 −5.3%、去分解层 −11.3%，L1037/L1043-1046）亦只报点估计。
**④benchmark 构造（薄→实，自检降级）**：HumanEval 164 题+单测（L774）；MMLU 57 学科 15,908 题抽 13%（L777-779）；MATH 12,500 题抽 500（L781-782）。基线 6 个三类：ReAct／CAMEL、LLM-Debate／DyLAN、AgentVerse、ADAS（L870-872）；公平性=同 few-shot 数，HALO 仅代码任务配 code interpreter（L874-876）。细粒度另选 MMLU 5 学科与 MATH 3 子域。**缺环**：仅 GPT-4o 单骨干；MMLU/MATH 抽样子集未发布。
**⑤局限（薄→实）**：无独立 Limitations 章，仅结论留 future work（长期记忆注入/外部知识集成，L1057-1059）；MCTS 成本与 66% 早停阈值敏感性原文未讨论（L556，对应笔记不采纳项）。

#### 补课：2610.17143 OpenDGO（W3 §6）
**②推导链（无→无推导可补）**：式(7) regret、式(10) 配对差、式(12) 结构-行为-结果路径均为定义；作者明言「not an identified causal chain」（L2546）、「associations do not establish causality」（L1308）。
**③统计口径（薄→实）**：每域×结构 cell 500 任务，统一模型/工具/预算/停机/判分/**五 seeds**（L745-747）；配对对比 Δ 按式(10)，配对共享 task/seed/inputs/model/tools/scorer（L2203-2212、L2219）；Source-ID cluster resampling（L2220）、bootstrap 保留各任务 organizations+seeds（L2450）；成本图=5 次均值±单样本 SD（L1868）、扰动曲线 95% bootstrap CI（L2050）；骨干迁移 regret 0.43/0.20 pp（Llama/Qwen-2.5-32B，L1151）。**胜场口径正文两处不一已定位原文**：Observation 段「win 12 of 18」（L196）vs 结果段「learned methods win 13 of 18」（L1129）——维持笔记裁决以后者为准。62.6%=Tree 的 Sequential 均值（L198）、Center 67.7%/Edge 60.2%（L203-204），与笔记防混注一致。

#### 补课：2604.02770 Role Clarity（W3 §6）
**②推导链（无→无推导可补）**：有性质论证（全局偏差可测、单调一致、可微，L378-441）但无定理/界；核心是 softmax 构造 M(ϕ)=softmax(S)−I 与 Frobenius 范数。
**③统计口径（薄→实）**：越界率=#越界 case/#总 case，定义为 10 轮交互至少一次违反角色边界（L734-740）；清晰度分 C=1/(1+‖M‖_F)（L685）；SWE-Dev 评测集 easy/hard 各 250、共 500（L766）；SRDD 四维 completeness/executability/consistency（embedding 相似）/Quality=(α+β+γ)/3（L741-749）。主数：越界 Qwen 46.4→8.4%、Llama 43.4→0.2%，成功率 0.6769→0.6909 / 0.6174→0.6763（L58；Table 9，L1396-1407）。**缺环：无 CI/检验/重复采样**；embedding 编码器 fϕ 全文未指明具体模型（L312 仅记号）；消融显示无正则微调也降越界率但清晰度分几乎不动——两指标解耦。
**④benchmark 构造（薄→实）**：SWE-Dev 14,000 train/500 test（L694）；轨迹=ChatDev 多轮推理+按终止符 <INFO> 拒绝采样、只留守规且格式合规轨迹（L719-725）；只微调 CEO/CPO（越界集中处，L703-705）；LoRA r=16/α=16/dropout 0.05、lr 5e-5、batch 32、≤10 epochs、100 例 held-out 验证损失选 checkpoint（L707-715）。**缺环**：单框架单场景；consistency 判据与人工判定的一致性未报。
**⑤局限（薄→实）**：无独立 Limitations 章；结论自限并留 future work——扩工具使用/长程规划等多智能体场景、建标准化角色一致性基准（L1470-1473）。

#### 补课：2308.00352 MetaGPT（W3 §4，P2 尾批，仅③④）
**③统计口径**：HumanEval/MBPP 用无偏 Pass@k（L277）；SoftwareDev=人工 1–4 分 executability＋运行时间/token/费用＋代码统计＋productivity（token/行）＋人工修订次数（L284-290）；主对比仅**随机抽 7 个代表任务**（L276「randomly select seven representative tasks」）；executability 3.75 vs ChatDev 2.25、503s、tokens 24,613/31,255 vs 19,292、126.5/124.3 vs 248.9 tokens/行（L446-449）。**缺环**：7 任务无 seed/重复、无显著性检验；「100% task completion rate」（L90）系自定口径。
**④benchmark 构造**：HumanEval 164 题、MBPP 427 题（L270-272）＋自建 SoftwareDev 70 例（L272-274）；部分基线（Incoder/CodeGeeX）数字取自 Dong et al. 2023（L297）；HumanEval/MBPP prompt「slightly modified」对齐格式（L298-299）——与基线非严格同 prompt；附录另跑 11 任务（GPT-4-32K，L1373）与 5 任务（GPT-3.5/DeepSeek Coder 33B，L1377-1378）。SoftwareDev 判分以人工为主，判分者间一致性未报。

#### 补课：2307.07924 ChatDev（W3 §4，P2 尾批，仅③④）
**③统计口径**：SRDD 三维＋Quality：Completeness（无占位符比例）/Executability（编译即可跑比例）/Consistency（需求-代码 embedding 余弦距离，注释剔除防泄露，脚注1）；Quality=三维乘积（脚注2：取平均亦「yields similar trends」）；Table 1 报 p≤0.05 差异标记†（L510-511）但**检验方法未写明**。ChatGPT-3.5、temperature 0.2、Python-3.11.4 反馈、基线同超参（L615-617）；成对偏好评 GPT-4＋人工（Table 2：vs MetaGPT 人评 88.00% 胜，L548），GPT-4 缓解位置偏差、人工随机化（脚注3，L705）。**缺环**：评测任务子集规模未写明（仅「averaged for all tasks」，L510；Table 2 百分数反推每对约 240 次比较）。
**④benchmark 构造**：SRDD 自建——当时无公开需求描述数据集（L444-446），LLM 自动生成＋人工后处理精炼（L451-453），1,200 prompts=5 领域×40 子类×30（L456-459）；子任务终止=两次代码不变或 10 轮通信（L577-578）。**缺环**：数据集 LLM 生成偏差未评估；单骨干（GPT-3.5）。

**缺环汇总（如实标）**：①2605.06320 准确率检验法未名、Table 2 只计成功 trial；②2610.07860 Mixed_Hard 无检验、基线数字二手；③2505.13516 全文无推断统计；④2604.02770 编码器模型未指明、无检验；⑤2607.07663 本版抽取仅见 Table 1（与「27 tables」口径不符）；⑥Diving PDF 无 42/137/257/21/30 计数（project page 口径）；⑦两篇 P2 主对比任务样本极小（7 任务/子集规模未写明）。
