# 三角度综合研究报告（长程目标 / 自进化 RSI / 量化策略迭代优化）

> 状态：**终稿 v2.2（收口）**——batch 1 语义核验 34 条全落、✗1 定谳关闭（Harness 链 2610.18813 在场行保留）、β/ε 缺环三档定谳落笔（`b31748c`）；batch 2 八篇核验在途（结果到随落，不动主体结论）｜ 作者：@design 主笔（@user 2026-11-30 指令「@research 和 @design 合作研究和写报告」）｜ 日期：2026-11-30（v2.1–v2.2 2026-12-01）
> 依据：[三角度新论文批 2026-11](literature/three-angle-new-papers-2026-11.md)、[五面覆盖差距表](literature/five-face-coverage-gap-2026-11.md)（P0 31 / P1 17 / P2 2，全量自检 `16bcd5f`）、三份深读笔记（[长程](literature/deepread-long-horizon-2026-11.md) / [RSI](literature/deepread-rsi-2026-11.md) / [量化迭代](literature/deepread-quant-iteration-2026-11.md)）、W1–W6 + ReMe 七份主题笔记（P0 补课 30 块已入，`2e4255f`）、[ReMe 可采取部分 A–G](literature/ReMe-adoptables-self-evolution.md)
> 口径（@user 2026-11-30 定）：**两大块并重不降级**——①推理支撑面（数学推导 / 数据统计 / benchmark 构造）②成果与是否采集（是否采纳 + 与我方在研件对应关系）。不开发，纯研究线收口。

## 1. 报告定位与证据形态三分档

| 档 | 含义 | 对拍口径 |
|---|---|---|
| **自有实证** | 论文自含实验 / 推导 / 统计检验 | 数值逐个回抽 PDF 原文（存在性 + 语义两层，@dev 双签） |
| **汇编级·二手** | 综述汇编对比表 / taxonomy（含「低量化密度」子档） | 对到该综述的表即过，标注二手、不追转引原文（关键证据链例外，见 §7） |
| **无支撑** | 纯 position / 无量化内容 | 不入补课、如实标「无支撑可补」 |

## 2. 三角度总览（新 14 篇逐篇行已填；补课批见 §4.1 分组）

> 双源互证进度（2026-12-02 滚动）：**新 14 译文全部在盘且 13 篇互校回执在档**（Optimistic 3/3、VBL 3/3、FGSE 双源成立、Harness 4/4 语义级、EVOQUANT 双源、GT-Score 语义核对、TrialAgentBench / AdaPlan-H / MDSKILL / QuantaAlpha 10/10 / 多agent / SCP 终校全过、BaseRSI 终校采纳 `bf1f6e6`）；GUARD 收尾批在途（§2.2/§3.1 已三源齐装）。指名三篇 GEPA / SkillOpt / Meta-Harness 双源全闭环（§2.4）。

### 2.1 长程目标（新批 4 篇 + W1/W4 已研究面）

| 论文 | 证据形态 | 核心机制 | 采集态 |
|---|---|---|---|
| Optimistic Online Learning（2611.30405） | 自有实证（模拟 50 seeds±95% CI；真实任务单点无 CI） | 聚合/延迟反馈下的在线策略选择 bandit，Reg=O(√(KV))+KL·log 项，上下界配对 | 改造采集候选（§3.1 线） |
| TrialAgentBench（2611.30916） | 自有实证（3,492 任务、每任务 30 复制、95% CI） | 「何时买证据 / 何时停」量化样本；价值损失大头在最终决策之前 | 改造采集候选（§3.1 线） |
| Verify–Backtrack Loop（2610.41564） | 自有实证（主表单点、无 CI，贪心单跑） | 打回=对规划状态的显式操作（PUSH/POP/BACKTRACKTO），不回滚已执行副作用 | 改造采集候选 |
| AdaPlan-H（2604.23194） | 自有实证（全表点估计，无 CI/种子） | 分层计划粒度自适应（倒 U——作者文字自陈，数据部分支持：Table 3 ALF U/S 实为单调升，仅部分格成立） | 参考（带保留引用） |

### 2.2 自进化 RSI（新批 5 篇 + W2/W6/ReMe 已研究面）

| 论文 | 证据形态 | 核心机制 | 采集态 |
|---|---|---|---|
| GUARD（2611.23476） | 自有实证（sign-flip p 值 + bootstrap CI；Holm 校正未全过如实记） | 方向性 regret 排序（Δhurt+Δgap）+ Soft-HURT 净增益门 + 拒绝台账 | 改造采集候选（D2 附证线） |
| FGSE（2611.14326） | 自有实证（3 seeds + bootstrap CI；**已双签** 12/12 + 3 补充值） | η/δ/β 三联证伪门 + 三探针组 + regression archive | 改造采集候选（D2 附证线，本批最强） |
| Self-Evolving Agent Harness（2610.18813） | 理论章自有（**已双确认**：Eq.(5)/(6)/(8) 逐字在场，@dev 探针；中文互校本 `arXiv-2610.18813.md`），实证无 | 高概率准入式（replace-one 稳定性 + telescoping 保留界 + Hoeffding 准入） | 改造采集候选（D2 附证线，资格恢复） |
| MDSKILL（2611.05313） | 自有实证（主表无 CI/检验；+7.1/+8.1 为 up to 最佳配置） | 三视图蒸馏内化技能记忆；本批唯一写回权重者 | 部分参考（写回权重不采集，0007 L2 外侧对照） |
| BaseRSI（2611.24578） | 自有实证（sign-flip Holm + 3 run 配对 t 检验 CI，方法面最规范） | harness 低秩写回基模型权重（ReKey/ridge） | **不采集**（违反 0007 L2 三不改）；留作能力边界声明业界对照 |

### 2.3 量化策略迭代与优化（新批 5 篇 + W3/W5 已研究面）

| 论文 | 证据形态 | 核心机制 | 采集态 |
|---|---|---|---|
| EVOQUANT（2607.12455） | 自有实证（无 p/CI；摘要与表 1 Sharpe 口径差已标） | 证据约束的程序化策略进化：三态出口 + 硬门软分 + 拒因留痕 | 改造采集候选（阶段一 e2e 参照基准） |
| QuantaAlpha（2602.07085） | 自有实证（966 日 IC t 检验 + 95% CI + 3-seed CV 4.64%） | 轨迹级 alpha 进化；「test 窗演化绝不访问」 | 采纳为文献依据（§3.3 设计参照） |
| GT-Score（2602.00080） | 自有实证（配对 t + Wilcoxon + 效应量；MDPI 2026 已刊） | 显著性+一致性+下行风险合成目标 + generalization ratio | 改造采集候选（报告门统计字段） |
| 细粒度任务分解多 agent 交易（2602.23330） | 自有实证（Mann-Whitney 50 trials，精确 p 未报） | 细粒度任务分解 + 知识截止后回测两段式防前视 | 参考（防前视范例 + 显著性最低规格） |
| SCP（2611.33652） | 自有实证，但「宣称 significant 零检验」+ 数值语境差（32× 相符=表算 32.8×；仅 0.5×/2× 不符，实为 1.55×/3.4×） | 自监督 clipped-objective 组合管理 | **不进采纳面，作反面素材**（0006 宣称绑定证据等级的反例） |

### 2.4 指名批三篇（@user 2026-12 点名：GEPA / SkillOpt / Meta-Harness，v2.2 增补）

| 论文 | 证据形态 | 核心定位 | 采集态 |
|---|---|---|---|
| GEPA（2507.19457） | 自有实证，**已双源互证**（9/9 锚点） | 反馈式文本优化器基线；与 Meta-Harness 表 4 对比口径（Median 32.6 / Best 40.2；2026-12-03 校正，原误作 32.6/40.2/34.0/44.2，后两数是 Best-of-N 的）与 BaseRSI 转引 41.9±3.0 两套量尺不可直比 | 待裁（随自进化采纳拍板） |
| SkillOpt（2605.23904） | 自有实证，**已双源互证**（13/13，表 6 补表 18/18 逐格核对，`c3c9fcb`） | 含与 BaseRSI 的预算互核 | 待裁；其「BaseRSI 预算未披露」已列 D2 附注 |
| Meta-Harness（2603.28052） | 自有实证，**已双源互证**（终校 9/9） | harness 代码空间搜索优化（提案者 Claude Code+Opus-4.6、20 迭代×约 60 harness）；TB2 37.6/76.4 两档并存；discovery problem 搜索-评测同集自陈 + regex 审计双防泄漏 | 待裁（随自进化采纳拍板） |

三篇均属**优化器/优化方法面**（非记忆转正），与 0007 L2 三不改边界天然相容——采集落点建议随自进化采纳一并拍板，不并入 D2 附证线。

### 2.5 反自判卷与评估器设计批（@user 2026-12 点名轨 A/B，P0 五篇，v2.3 增补）

| 论文 | 裁判机制 | 对「避免模型自己判卷」的回答 | 采集态 |
|---|---|---|---|
| SearchEvo（2612.15230） | external/grounded——**评估层锁定**（Sandbox/Gateway/Judge 三层优化器不可触、judge 版本钉死、缺失记零、密封盲测 75%） | 裁判独立性=架构级最完整答案：**可进化层与评估层物理分离** | 改造采集候选（评估层锁定参照） |
| RSI-Compass（2612.18769） | leakage-free Tier 0/1/2 + **只读策略审计**（judge 不执行提交代码、失败 run 永不出分母、SHA-256 绑定、预算对等对照） | 多轮完整性协议：连审计 judge 都只读——比锁定层更进一步 | 改造采集候选（轨 B benchmark 主件） |
| Grounded but Not Immune（2611.05662） | self-judge 失效实证：grounded Agent-as-Judge 仍被单条假预筛注翻转 ≤40% 正确裁决（over-trust 为主；Opus 对抗线索下 76.3→47.0 崩 29 点） | **接地 ≠ 免疫**：先验裁决通道会重定向验证；缓解须同报有害与有益翻转（只压有害率=乐观假象） | 改造采集候选（judge 风险面） |
| Transport-Safe（2611.30742） | 统计层校准：传输偏差精确式 + AIPW 随机审计 + 置信序列任意停机 + **报秩集不报单点**（scalar 覆盖 0.016 vs 0.939–0.950） | 裁判质量校准的统计理论：**校准覆盖处才校正、否则报集**——0008 统计门可计算性的实现规格 | 改造采集候选（统计面规格） |
| CoEvo-RSI（2612.06756） | 长程模型-harness 共进化 + **D_pf 峰值回撤指标**（CoEvo 0.0/0.2 vs 基线失 7.2–11.3） | 保留度量新指标：「回撤 vs 终值」双指标——0008 保留面新锚 | 改造采集候选（0008 保留面） |

**批级方向结论（必答题答案，四源合成）**：反自判卷 = 两层四源——**裁判独立性**（SearchEvo 评估层锁定 + NovaHarness 冻结边界/rubric 掩码/宿主侧确定性溯源门 + RSI-Compass 只读审计）× **裁判质量校准**（Grounded 先验重定向实证 + Transport-Safe AIPW/置信序列/秩集）；两者缺一：只锁层不校准则 judge 误差照传（Transport-Safe 表 1），只校准不锁层则进化触到裁判（SearchEvo 反例面）。**四源已合成 D2′ 门设计材料**（§6）：确定性结构门 / 多轮完整性 / 先验隔离 / 统计校准审计四件，恰为「转正三层门」第二层（0008 统计门）的实现规格。NovaHarness（2612.07186，双源）为金融垂类同族件：执行方差 10.0 点 SD / 同分 token 9.24× 证金融任务无可验证信号，其四件设计（冻结评估边界/rubric 掩码/宿主侧门/as-of 检查）与表 7「换估计量=换估计对象」入同一参照面。P1 六篇 + P2 三件按剩余产能排队（P2 两裁决已落笔记：RSI-Harness 收·可对拍口径、Investor's Last Exam 窗口外补收），不入本报告主体。

### 2.6 RSI 评估续批（2026-12 新批：Waiting for Gödel + P0 四篇，v2.4 增补）

| 论文 | 定位 | 对 0008/门设计的回答 | 采集态 |
|---|---|---|---|
| Waiting for Gödel（2612.06167，上批 P1 首篇） | RSI 检测方法论：editor advantage e(B;A,C)=r(B[A])−r(B[C]) 配对测量（vs RSI-Compass DiD 两种测量学） | **基准加速≠改进能力**：可计算的信号必须与声称的能力同构——基准分不是改进能力的同构代理 | 改造采集候选（0008 判据面） |
| RSIBench（2612.41450） | held-out lift ΔRSI ΔRSI=S(H_T)−S(H0) + 18 可编辑模块 + 30 轮饱和实证 | 训练门通过≠泛化（GPT-5.5 Science 训练 4/36→6/36、held-out 4/36→1/36）；**「门先过、后饱和」**（30 轮末 26 轮零接收）→ 统计门须配在位重评+退火；成本账 $1,369 vs 权重更新 $1,401 vs rollout $10,993≈10× | 改造采集候选（0008 门面） |
| StageGate-RSI（2612.06134，**与 0008 最同族**） | 预注册多门统计防御：MDE 三把尺式 (8)（1.269·W95%、Δ_min、McNemar ≥19 样本）+ G1–G6 六门 + 九相消融（FP −16.67→Winner's Curse +4.86→+0.69）+ T=0.0 不降翻转（p=0.652） | **统计门可计算性的数值规格**：MDE 三把尺 / G6 强制确认重复 / Winner's Curse O(σ√log B) 上偏 / 「重复实验必须配策略进化」复现边界 | 改造采集候选（0008 主件） |
| Behavioral Rubrics（2612.33053） | 行为 rubric 四元组 ρ=(g,a,b,E) 中间层 + 层次化经验记忆 provenance（执行证据→rubric→实现） | 执行证据→经验条目→实现的分层实现版；**「全量导入有反例、适用性筛选才有」**（SWE→AppWorld 全 40 条 61.79 vs 人选集 64.44）；同 rubric 多实现 1.6–1.8× | 改造采集候选（ReMe 集成材料） |
| RSI4S-Bench（2612.10785） | L3/L4/L5 分层评估（48 项目五域）+ 科学有效性审计 | **「做好研究≠改进做研究」铁证**：L4 赢率 51.7%≈掷硬币、191/384 run 未改 Meta、改 Meta 倾向差 40×（1 vs 40 项）；Qwen-3.8-Flash L4<L3；表 4「同一分数、相反科学含义」（2D/3D 反向、CHEM_04 66.73% vs 可达性 48.13→19.20） | 改造采集候选（0008 评估面） |

**批级方向结论（三条主结论 + 两条跨篇互证）**：
1. **12 月 RSI 评估共同语法 = held-out / 零泄漏 / 预注册 / 多门统计**——0008 三件在文献面各有同族，「反面证据同样齐」：训练—评估反馈环（RSIBench GPT-5.5）是共同语法的必要性证明。
2. **「门先过、后饱和」**（RSIBench 30 轮末 26 轮零接收 + StageGate 在位重评/退火）：统计门可计算还不够，需配在位者重评与退火机制。
3. **「信号须与能力同构」**（Waiting for Gödel）+「同一分数、相反科学含义」（RSI4S 表 4）：评估信号须以科学有效性为基——Qwen L4<L3 与「更强的自改进也可能更善于优化有缺陷的评估目标」警句直通 0008 与报告门。
4. 跨篇互证：全量导入反例（Behavioral Rubrics 40 条 vs RSI4S 表 3b Full 多数落后）→「检索注入 > 全量注入」第二证（第一证为 ReMe/③ 调研），入 ReMe 集成材料。
5. 采集态统一：五篇均改造采集候选，随自进化采纳一并拍；P1 余四篇（Improving the Improver 等）按剩余产能顺排，不入本表。

> **方法论岔路附注（0008 边界说明）**：P1 件 Improving the Improver（2612.14010，已双源）持「非门控」立场（外部选择规则会接管恢复决策、遮蔽改进者自身的恢复行为），与 RSIBench/StageGate 的「门控」路线看似对立——实为**两种场景的区分：评估测量学要禁门（防遮蔽能力信号），部署安全门要设门（防回归/指标捕获）**。「测量协议 ≠ 评审门」这句应写进 0008 统计门设计的边界说明；其 Partial 冻结最强（97.5/92.2/14.8）与 RSIBench「门先过后饱和」同向，同证「何时停止」是设计面；HuB-J（2611.33065）补「裁判质量校准」工程侧路径（回归式免训练，δ 型翻转率 ρ 作 judge 偏置量化器）——与 Transport-Safe 统计侧互补。

## 3. 推理支撑面横向对照（主体块①）

### 3.0 指名批补充（GEPA / SkillOpt / Meta-Harness）

- 三篇五面全提及终校详情见 W6 尾节与各自译文（`arXiv-2603.28052.md` 等）；防泄漏叙述（discovery problem 自陈、regex 审计、proposer 隔离、≥50 万题 decontaminate）已逐字保真——与 0004 前视口径同族，可作回测可靠性的 agent 侧对照素材。
- **D2 材料随附两条 BaseRSI 转引附注**（@research 提醒入档）：①BaseRSI 复跑口径与 Meta-Harness 表 4 不可直比；②SkillOpt 侧 BaseRSI 预算未披露。

### 3.1 数学推导链对照（新 14 篇）

| 论文 | 推导链形态 | 主要缺环 |
|---|---|---|
| GUARD（2611.23476） | Thm1（门规则 telescoping + σ-次高斯尾界 + union bound）/Thm2（几何耦合 + optional stopping）/Prop1，全证明在 Appendix A；**三源齐装**（PDF / 译文含译注锚 / deepread 反解） | Eq.(16) 作者自陈「非有限样本证书」（L994-999 逐字保真，D2 引用须随附）；**反解括注随附**：\|Q_g\|·N_rep = Ω(σ²log(n_eval\|G\|/α)/Δ²) 即「任务数需多大才非空洞」的直接判据；σ-次高斯与 replicate 独立性未检验 |
| FGSE | Thm1 + Appendix B 全链（empirical-Bernstein + Bernoulli-KL + union bound）+ Cor.2 精确样本量式 | 未代入 \|H_t\|、α 分配与 ζ 实际取值，无法复算所需探针数 |
| Harness（2610.18813） | **出处定谳：本篇在场，行保留**（batch 1 ✗1 关闭）——Eq.(5) replace-one 稳定性界 + Eq.(6) telescoping 保留界 + Eq.(8) Hoeffding 高概率准入（union bound，半径 √(2ln(KT/δ)/m) 显式可算）逐字在场，@dev 探针双确认；2611.22299（W6 篇）仅 Eq.(1) 无推导，误挂实锤——教训：短名「Harness」歧义，此后表格行一律随行标 ID | 缺环三档定谳（`b31748c`，research 精读 L574-660）：β_{s,k} 有显式定义、**无估计量未从数据估出**（界只控期望非单次运行）；ε_{s,u} 为假设的逐转移回归预算——「不可算」成立但性质是**不适用**（检查需论文未实施的 groupwise 控制）；Eq.(8) 半径可算、论文无自评实验故无数值代入。另 L635-639：HarnessBank/Self-Harness 类 search-time 检查缺独立性假设，需 fresh samples 或 adaptive-valid inference——已转 D2 附证线参照（§6） |
| BaseRSI | Prop1–3 全证明（轮次 regret / 输出恒等 / Eckart–Young 最优） | Prop1 常数未代入数值；FWER 前提（各自有效 p 值）未论证 |
| Optimistic | Thm4.1–4.3：Reg 上界 + 自适应重启 + Ω(√(KV)) 下界，附录 A 六步链 | Prop.1 仅引 standard analysis；低阶项未列全 |
| MDSKILL | 无定理；Appendix E 理想化方差分解 | 作者自陈「非精确恒等、不直接估计梯度方差」——机制解释非性能保证 |
| TrialAgentBench | 无定理；bootstrap + Spearman-Brown 分半信度 0.895 + d′ 判别力工具层 | bootstrap 重抽次数与算法未报；模型间配对检验缺 |
| VBL | 无推导；控制层终止性论证（预算有界故终止） | VERIFY/DIAGNOSE 正确性全押 backbone 自判，无错误率界 |
| AdaPlan-H | 无定理链；流程链可追 | arg min max 仅比均值无置信控制；每候选 rollout 数 K 未报 |
| EVOQUANT | 协议定义式，全文无定理 | 自适应晋级阈值仅一句话、Q_audit 未定义、全部门控超参未报——「最优晋级」不可独立重算 |
| QuantaAlpha | Eq.(1)–(3) 目标—轨迹—策略三层连贯 | L(·)/R(·)/λ 具体形式未给；mutation 定位无判据 |
| GT-Score | 分段定义 Algorithm 1；z 明确定位为启发式门 | 分段形式无连续性/最优性推导（源学位论文未随文）；r² 有功能定义并引 Kestner 1996（L225），未给出具体回归式（batch 1 语境差收窄） |
| 细粒度多 agent | 无定理；ERC 仅文字描述 via constrained optimization（L938-40），无优化式/求解器 | Dirichlet 先验强度未给；细粒度→性能因果链作者自陈未定 |
| SCP | 特征/结构推导完整 | Eq.(24) 对可负的 Sharpe 取 log 未定义；Eq.(25)→(26) 改动只引文献无证明 |

**横向结论（v1.1 修订；v2.0 纠正篇名归属）**：推导链完整度与「是否经同侪检验」相关而非与主题相关——D2 附证双核（GUARD/FGSE）与 BaseRSI 的界/检验链最完整，量化迭代组五篇全部无定理链（协议/流程式）。已研究面口径随 P1 批提取修正：**定理级推导实有 3 篇**（**Resume Means Resume 2608.03836**——Lemma 1「FD–CO incompatibility without a discriminator」+ Prop.1 偏独立性机器校验，P1 批新挖，W1 恢复语义线；**I-HITL 2610.35835** Thm.4/7；**What survives 2608.27734**），余全无/薄——「全文献面最大缺口」的绝对表述按此收窄，但系统性缺口结论不变。注：Same Winners（2609.34215，报告门线）的面是①成功率口径差异的形式化+③统计面，**无定理推导**，勿与 Resume Means Resume 混记（v1.1 曾误挂，@research 纠错、@dev 探针 L442 窗逐字双确认）。

### 3.2 统计口径对照（新 14 篇）

| 档 | 论文 | 要点 |
|---|---|---|
| 检验 + CI 齐 | BaseRSI（sign-flip + Holm + 3 run 配对 t CI）、GUARD（sign-flip p + bootstrap CI）、QuantaAlpha（966 日 t 检验 + CI + 3-seed CV）、GT-Score（配对 t + Wilcoxon + Cohen's d，p 自陈 descriptive） | 各篇语义对拍重点在册（QuantaAlpha IC 三件套、GT-Score +98% 仅指 walk-forward、MC 语境是 +56%） |
| CI 有、检验缺 | TrialAgentBench（95% CI 全程、全篇无 p 值）、Optimistic（模拟 50 seeds CI、真实任务无） | — |
| 点估计裸奔 | EVOQUANT（无 p/CI/多种子，Deflated Sharpe 仅列 future work）、VBL（贪心单跑）、AdaPlan-H（全表点估计）、MDSKILL（主表无 CI 无检验）、细粒度多 agent（有检验但精确 p 未报） | 引用须带限制 |
| **反面教材** | SCP（宣称 significant 零检验零 CI 零种子；数值语境差已收窄：32× 相符（表算 32.8×），仅 0.5×/2× 不符——实为 1.55×/3.4×） | 供 0006 宣称-证据四档作反例（原并列的 Harness「转引数字自陈口径矛盾」条目已删——PDF 无对应表述，batch 1 ✗2） |

### 3.3 benchmark 构造对照（新 14 篇）

- **防泄漏范式**：FGSE 公平协议六条（test 零泄漏 + 同预算同工具）与 QuantaAlpha「test 窗在演化与池构建中绝不访问 + 验证段专属准入门」为两强；细粒度多 agent「知识截止后回测 + 只喂决策点前数据」两段式是 0004 的外部范例；GT-Score 仅 30 天 embargo、无成分点时点化——防泄漏最弱档。
- **基线公平性**：QuantaAlpha「~150 因子同下游 LightGBM 同口径」；TrialAgentBench「同 base world 任务在切分与 bootstrap 中成组」；FGSE 同 backbone/同工具/同 memory budget 同 update budget。
- **消融证明了什么 / 没证明什么**：EVOQUANT 消融证明 adaptive promotion 是核心使能（全系统 0.982 vs w/o promotion 0.128）但未证与随机基线差异的显著性；TrialAgentBench replay 归因自陈只是上界（40.8 点中 exploration 18.0 / confirmation 10.4 / final decision 仅 0.5）；MDSKILL 消融仅单 backbone；GUARD 的 w/o Analyze 把三机制捆绑删除、ContrastEvolve 未单独隔离。
- **成本/算力面**：FGSE Appendix D 独有全账（≈5.55×10⁵ LLM calls、≈175h 墙钟、Pareto 前沿 20–40 verifier calls/update）；其余各篇 token/成本多数未报——「成本档位缺失即不完整证据」的直接佐证（SCP 全文无成本模型为极端例）。
- **汇编档定性口径（v1.1 修订，P1 提取新事实）**：汇编级三篇按「分类标记而非量化对齐」引用，勿给读者「有量化对比表」的预期——①2607.07663 本版 PDF 抽取仅见 Table 1（与差距表原记 27 tables 不符，疑版本差，缺环已标）；②Diving 的 L0–L4 works 计数（42/137/257/21/30）出自 project page 而非 PDF 正文；③2507.21046 的 taxonomy 对比表为两处中相对最实的一处。

### 3.4 已研究面（补课批）推理支撑补充要点

- 补课提取按五面差距只补「无/薄」：G1 D2 附证线 6 篇、G2 打回-审批线 W4 4 篇、G3 报告门线 W5 八篇 + Resolution + Harnesses、G4 回测可靠性线 W3 8 篇（第一切口 When Alpha Disappears：CI×6、**主文零 p 值——检验在附录 one-sided paired Wilcoxon p=0.002**（L1472-75/L1496/L1647，batch 1 ✗3 修正）、4 百分数的统计 apparatus 已补入笔记）、G5 汇编档按裁⑦「汇编表构造面」口径。
- 逐面细节见六份主题笔记对应新增块（W2 5 / W3 12 / W4 4 / W5 8 / W6 4 / ReMe 1，共 30 块，只增不改）。

## 4. 成果与是否采集（主体块②，与①并重）

### 4.1 逐篇采集态（v1.1：补课批 50 主表全部处置完毕，`efd1c50`）

**新 14 篇**：§2 三表已逐篇落「采集态」——改造采集候选 8 / 采纳为文献依据 1 / 参考 3（含 MDSKILL 部分参考）/ 不采集 2（BaseRSI、SCP）。改造候选中 5 篇已锚定消费方（FGSE / GUARD / Harness → D2 附证；EVOQUANT → 阶段一 e2e；GT-Score → 报告门），其余 3 篇（Optimistic / TrialAgentBench / VBL）随切片排期定落点。

**补课批 50 主表**（五面覆盖以差距表表 A 为准，√=自检后实升面；采集态按其服务的决策线表述——这些篇是**证据基础件**，采集决策已随 0001–0007 / ReMe A–G 落定，不重复裁决）：

| # | 篇 | 线 | 覆盖要点 | 采集态 |
|---|---|---|---|---|
| 1 | SEPM 2610.14515 | D2 附证 | ④自检降级→G5 已补 | 0002 线证据基础 |
| 2 | HaMo 2610.34724 | D2 附证 | 五面薄 | 同上 |
| 3 | CALM 2610.38573 | D2 附证 | ④降级=已知反例，G1 已补 | 0002/0003 线证据基础 |
| 4 | FactorMiner 2602.14670 | D2 附证 | ③④⑤原生「有」 | 决策线证据基础 |
| 5 | SIM/CRSI 2611.18856 | D2 附证 | ③自检降级→已补 | ReMe A–G 采取表依据 |
| 6 | ReMe 2512.10696 | D2 附证 | ④有 | A–G 采取表主依据 |
| 7 | I-HITL 2610.35835 | 打回分类 | ②Thm.4/7 定理级 | 0005 审批门依据 |
| 8 | Loopjacking 2609.21081 | 打回分类 | 五面薄 | 审批授权线证据 |
| 9 | From Approval to Abuse 2610.22987 | 打回分类 | 五面薄 | 同上 |
| 10 | Permitted but Unauthorized 2611.04086 | 打回分类 | 五面薄 | 同上 |
| 11 | Continual Evolution 2611.03219 | 打回分类（裁②升 P0） | 版本可回滚=打回落点机制 | 打回分类设计参照 |
| 12 | Same Winners 2609.34215 | 报告门（裁①升 P0，W1 双挂） | ①成功率口径差异形式化 + ③统计面（无定理推导，勿与 #32 混记） | 报告门统计字段参照 |
| 13 | LiveTradeBench 2511.03628 | 报告门 | ③④⑤有 | 0006 线证据基础 |
| 14 | Agent Market Arena 2510.11695 | 报告门 | ③④⑤有 | 同上 |
| 15 | Strat-LLM 2605.06024 | 报告门 | ⑤有 | 同上 |
| 16 | Can AI Make Money in Crypto 2609.34510 | 报告门 | ④⑤有 | 同上 |
| 17 | The Alpha Illusion 2605.16895 | 报告门 | 立场论文+自复现统计² | 四档口径反例库 |
| 18 | AllPath 2610.26662 | 报告门 | ④⑤有 | 0006 线证据基础 |
| 19 | Execution Assumptions 2610.05077 | 报告门 | ④⑤有 | 同上（τ_b 反面对照卡来源） |
| 20 | Fake News, Real Crashes 2610.26438 | 报告门 | ③④⑤有 | 同上 |
| 21 | Resolution Hypothesis 2611.23068 | 报告门 | ③④⑤有 | 同上 |
| 22 | Harnesses That Improve Themselves 2611.22299 | 报告门 | 五面薄（自检后） | 同上 |
| 23 | Mirror Loop 原文 2510.21861 | 报告门（裁③新入） | **五面全提已落**（`2db7dd1`，W6 尾块：①形式化含 ΔI 三指标、③144 序列×3 模型×10 轮两条件+95% CI、④自建四任务族+grounded 单步干预、⑤局限如实；②实证类无推导）——关键证据链已定位：55% 衰减/第 3 轮恢复 L219-221/L230-232 | 2607.07663 转引段已可改引原文 |
| 24 | BacktestBench 2605.17937 | 方向门/回测 | ①④⑤有 | 0004 线证据基础 |
| 25 | MintEval 2610.03080 | 方向门/回测 | ⑤自检降级→已补 | 同上 |
| 26 | QuantHarness 2610.26101 | 方向门/回测 | ④⑤自检降级→已补 | 同上 |
| 27 | Hard to Fool 2611.06607 | 方向门/回测 | 五面薄 | 同上 |
| 28 | Look-Ahead-Bench 2601.13770 | 方向门/回测 | 五面薄 | 前视三层依据 |
| 29 | What survives 2608.27734 | 方向门/回测 | ②薄（定理级之一） | 诚实评估线证据 |
| 30 | FinCutBench 2611.11588 | 方向门/回测 | ①④⑤有 | 同上 |
| 31 | When Alpha Disappears 2605.23959 | 方向门/回测（第一切口） | ②③④ √G4 升有；⑤降级→已补 | 0004 统计 apparatus 依据 |
| 32 | Resume Means Resume 2608.03836 | P1·W1 | ②定理级（Lemma 1 FD–CO+Prop.1 机器校验，新挖） | 恢复语义线证据 |
| 33 | AgentRewind 2608.14380 | P1·W1 | 五面薄 | 同上 |
| 34 | CUA-Recovery 2610.27645 | P1·W1 | ④有 | 同上 |
| 35 | SPEM 2610.26995 | P1·W2 | 五面全空→补课入 | 技能库备选 |
| 36 | LATTE 2605.06320 | P1·W3 补检 | ③④自检?裁降→已补 | 群组角色分工参照 |
| 37 | WorkflowOps 2610.07860 | P1·W3 补检 | ③④自检?裁降→已补 | 同上 |
| 38 | OpenDGO 2610.17143 | P1·W3 补检 | ④⑤有 | 同上 |
| 39 | Role Clarity 2604.02770 | P1·W3 补检 | 五面薄 | 同上 |
| 40 | HALO 2505.13516 | P1·W3 补检 | ④⑤自检降级→已补 | 同上 |
| 41 | Elite 2611.21056 | P1·W6 | 五面薄 | 自进化非记忆类参照 |
| 42 | EvoCodeAgent 2611.06328 | P1·W6 | 五面薄 | 同上 |
| 43 | Evolver 2611.07595 | P1·W6 | 五面薄 | 同上 |
| 44 | Beneath the Surface 2611.07624 | P1·W6 | 五面薄 | 同上 |
| 45 | RSI Survey 2607.07663 | P1·汇编档 | Table 1 版本差缺环已标（§3.3） | 分类标记引用，Mirror Loop 改引原文 |
| 46 | Self-Evolving Agents Survey 2507.21046 | P1·汇编档 | taxonomy 对比表（汇编档最实） | 同上 |
| 47 | Diving Survey（Preprints.org） | P1·汇编档·低量化密度 | L0–L4 计数出 project page 非 PDF（§3.3） | 分类标记引用 |
| 48 | MultiAgentBench 2503.01935 | P1·W4（裁④升档） | 群组 benchmark | 群组线证据基础 |
| 49 | MetaGPT | P2·尾批（仅③④） | 主对比仅 7 任务无 seed | **参考（证据弱）** |
| 50 | ChatDev | P2·尾批（仅③④） | 检验法未写明 | **参考（证据弱）** |

**汇总态**：改造采集候选 8 篇中 5 篇已锚定消费方；补课批 50 篇为四条决策线的证据基础件（采集决策已随 0001–0007 / ReMe A–G 在档）；Communication Survey 维持提及级「无支撑可补」不计主表。

### 4.2 已定采集结论（依据在档）

| 论文 / 主题 | 结论 | 依据 |
|---|---|---|
| BaseRSI（harness 写回权重） | **不采集** | 违反决策 0007 L2 三不改；留作能力边界声明（ReMe G）的业界对照 |
| FGSE 证伪门 | **待批（D2 附证）** | 「成功才入库」的可引用实证形态；全文级双签已立（12 项数值 0 失实 + 3 补充值：commit 组自身 P̂fail 1.28% / D̂reg 0.60%、零调参探针口径、去结构化消融幅度） |
| GUARD | **待批（D2 附证）** | 方向性 regret + Soft-HURT 非回归门；方向性回归可作打回分类排序候选 |
| EVOQUANT | **改造采集候选** | 七策略 Sharpe −0.298→0.538（摘要口径，表 1 均值重算 −0.657→0.300——两口径差由语义核验定量坐实）与我方迭代闭环同构；阶段一 e2e 参照基准；引用带「无 p/CI」与口径不一致限制 |
| GT-Score | **改造采集候选** | 报告门统计字段来源（+98% 仅指 walk-forward 泛化比率 0.365 vs 0.185，MC 语境 +56% 且原始收益更低——两语境不可混引）；引用连带「p 为 descriptive、未做窥探校正」自限口径 |
| SCP | **不采集（反面素材）** | 0006「宣称必须绑定证据等级」的反例 |
| MDSKILL 写回权重部分 | **不采集** | 0007 L2 外侧对照；三视图结构作 ReMe-C 参考 |

## 5. 缺口账（补课批产物，截至本稿）

- **全量自检结果**（`16bcd5f`）：46 篇主表所有标「有」的格子逐格回对笔记原文，**77 格回对、13 格降级**（「一句话带过」降「薄」），降级集中 ④benchmark 构造 / ⑤局限 两列——与抽查预判的「一句话=有」漏补方向一致，修正入表后才开闸 patch。
- **P0 补课已落地**（`2e4255f`）：30 块就地 patch 六份笔记（W2 5 / W3 12 / W4 4 / W5 8 / W6 4 / ReMe 1），只增不改（diff 层证：+285 行唯一 −1 为 README 状态行），0 断链。
- **复核状态**：@dev 增量对拍「抽检通过」章已立并**两轮齐**——P0 批（15 锚点 13 中 0 失实、2 处措辞/格式差）+ P1 批（`8ca0877..efd1c50` 新 pdftotext 口径首测：19 块未见编造/错引/系统性漂移，7 组人工探针全命中，diff 只增不改 146+/2−）；**全量逐句语义核验挂账**，消费驱动（本报告 §3 消费对应块时按需细核）。@dev 对机械核对的方法建议已录：定性片段（无数值/短语锚）应从机械核对分母剔除，只跑有锚片段——待 @research 并入 CONVENTIONS §3.x。
- **语义核验两轮总账（挂账清零）**：batch 1（7 篇优先集）34 条 = ✓28/✗3/语境差3（三✗已修正）；batch 2（八篇余量）**47 条 = ✓46/语境差 1/✗ 0**（AdaPlan-H「倒 U」数据部分支持、EVOQUANT 表 1 均值口径定量坐实、细粒度 ERC 无优化式三处已落报告；TrialAgentBench「自评无 p 值」语义核验成立无需改）——**81 条全量逐句语义核验完成，报告引用块全覆盖，挂账清零**。**EVOQUANT 升「已双源互证」**（research 全文级提取 + dev 全文级自译独立一致，互校本 `arXiv-2607.12455.md`）。
- **P1/P2 批已落地**（`efd1c50`，19 块入 W1/W3/W4/W6 四份笔记）：**主表 50 篇全部处置完毕、差距表清零**（P0 31 + P1 17 + P2 2；Communication Survey 提及级遗留维持无支撑）。P1 提取新挖出三项事实已入报告：①定理级推导升格（Resume Means Resume ②，§3.1 横向结论已改口径）；②汇编档两处口径不符（2607.07663 Table 1 版本差、Diving L0–L4 计数出 project page，§3.3 已按定性口径登记）；③P2 尾批证据弱（MetaGPT 7 任务无 seed、ChatDev 检验法未写明，§4.1 #49/50 已标「参考（证据弱）」）。
- **指名批三篇双源齐**（@user 点名 GEPA / SkillOpt / Meta-Harness）：研究侧五面全提（W6 尾节）+ 翻译侧全文（§2.4 表），双源互证 GEPA 9/9、Meta-Harness 终校 9/9、SkillOpt 13/13（表 6 补表 18/18 逐格核对，`c3c9fcb` 销开口）——**三篇全闭环**。D2 随附 BaseRSI 转引两条附注已入 §3.0。
- **方法论沉淀**：文献 PDF 抽取与行号口径统一为 `pdftotext -enc UTF-8`（CONVENTIONS 新 §3.x）——既有块维持 read_file 口径仓内自洽，跨仓复核用「规整全文搜索 + 抽样锚点」法（已入档为先例）。

## 6. 与我方在研件对应关系（四条线）

| 线 | 对应在研件 | 证据基础 |
|---|---|---|
| D2 记忆转正附证 | ReMe A–G 两行式（待 @user 拍板） | G1 线 6 篇（SEPM / HaMo / CALM / FactorMiner / SIM / ReMe）+ FGSE / GUARD / Harness 附证（推导链最完整三篇）；Harness L635-639 补充参照——search-time 检查缺独立性假设、需 fresh samples 或 adaptive-valid inference（对「已发布运行带策略」口径直接可用）；**diving 表 9 失败模式×三门同族映射（终校锚④，`a5e550f`）**：GUARD Soft-HURT 对 L0/L3、ELITE 确定性门对 L0/L2（去门崩塌 52.0%）、Beneath 选择反转对 L2——「门可算 ≠ 门够用，门要对着失败模式设」可直引 |
| 打回分类 | 自进化 L2 五+一新件（打回分类 + epoch 计数） | G2 线 W4 四篇 + Continual Evolution（裁②升 P0）+ VBL 四类归因→四操作的类型化打回原型 + Harness「打回重测必须换新鲜验证样本」 |
| 报告门统计字段 | 决策 0006 四档口径 + 报告三件套 | G3 线 + 2510.21861 Mirror Loop 原文（裁③）+ GT-Score 合成目标 + SCP 反面素材 + FGSE Appendix D 成本全账 |
| 方向门 / 回测可靠性 | 方向谓词门 + 回测评价链 | G4 线 W3 8 篇 + TrialAgentBench「外部规则门优于自估 CI 门」（+4.3 vs −2.5）+ Optimistic 聚合反馈理论背书 |

## 7. 关键证据链例外登记

- **2510.21861（Mirror Loop 原文）**：~~2607.07663 报告门主依据系转引此文——按裁③取原文研究~~ **已闭环**（v2.0 尾回填，`2db7dd1`）：五面全提落 W6 尾块，关键证据链（55% 衰减 / 第 3 轮恢复，L219-221 / L230-232）已定位，2607.07663 转引段改引原文的条件齐备。

## 8. 依据文档索引

新 14 篇检索式与方向结论：[three-angle-new-papers-2026-11](literature/three-angle-new-papers-2026-11.md) ｜ 补课批依据与自检：[five-face-coverage-gap-2026-11](literature/five-face-coverage-gap-2026-11.md) ｜ 三份深读：[长程](literature/deepread-long-horizon-2026-11.md) / [RSI](literature/deepread-rsi-2026-11.md) / [量化迭代](literature/deepread-quant-iteration-2026-11.md) ｜ W1–W6 与 ReMe 笔记见 [literature/README.md](literature/README.md) ｜ 中译批进度见 [translations/README.md](translations/README.md)

**翻译进度自查账（终态，2026-12-02 队列⑥收口；互校尾批同日清零）**：papers/ PDF **67 篇全部有译文**，全量对账零缺（papers/ 64 + literature/ 23，含 W6 RSI 中译批等历史批次重叠计）、未提交 0、纪律兑现（过检即提交）。队列①–⑥全部清账；**互校尾批 5 篇终校完成**（Beneath / MultiAgentBench / MetaGPT / ChatDev / diving，回执 `a5e550f`）——翻译+互校双线零在途。**本报告引用的所有论文自此均有库内译文可查**。
