# 深读笔记：长程目标（14 篇批 · 2026-11）

> 日期：2026-11-30 ｜ 作者：@research（深读执行）｜ 读取方式：read_file PDF 抽取，**行号=抽取文本行**，每数字附原文短引 ｜ 口径：每篇**两大块并重**——①–⑤ 推理支撑面（问题形式化 / 推导链 / 统计口径 / benchmark 构造 / 局限）＋ 成果与是否采集（采集 / 采纳 ＋ 与我方对应关系），无主副 ｜ 复核：**待 @dev 对拍**（协议：值+方向+口径三对 / 内部算术 / Python 复算 / 缺环抽查）｜ 关联：[three-angle-new-papers-2026-11](three-angle-new-papers-2026-11.md)（检索式与去重基线）

## Optimistic Online Learning for Coding Agents with Aggregate Feedback（arXiv-2611.30405）

### ① 问题形式化
K 个候选 steering 策略、B 任务切分 T 个 turn；L_b≤L 已知而 T 与各 L_b 未知、端点出现时才观测（L71「knows a bound L…knows neither T nor the individual task lengths」）；每 turn 先看 hint m_t∈[0,1]^K 预测 r_{t,k}∈[0,1]，任务末只观测聚合 R_b=Σ_{t∈I_b} r_{t,A_t}（L73）；目标 Reg_T=max_k Σ_t r_{t,k}−E[Σ_t r_{t,A_t}]（L84）；V≜Σ_b L_b Σ_{t∈I_b} ‖r_t−m_t‖²_∞（L128；平方范数——原文「cumulative squared prediction error weighted by task length」，pdftotext -enc UTF-8 口径 L94、L520；2026-12-02 校正，原漏平方）；假设 reward/hint/切分固定且独立于学习者随机化（L326）。

### ② 推导链
Prop.1 任务级 EXP3：Reg=O(√(K logK·Σ_b L_b²))（L100）；Thm4.1 链：Lemma A.1 共享指数噪声边际恒等与整任务同策略概率 ρ_b,k（L328-336）→A.2 任务内分布稳定性（L338-365）→A.3 曲率/Hessian 比较（L375-398）→A.4 无偏估计 E_b[𝒟̂_b,k]=D_b,k 及二阶矩（L408-410）→A.5/A.6 势差 E_b[δ_b]≤48√K·V_b/α、Var≤25V_b/16（L438）→平滑比较子 γ=βK/(T+βK)（L132），得 Reg=O(√(KV)+KL log(1+T/(KL)))（L128）；Thm4.2 自适应重启经 Doob L² 极大不等式（L483）；Thm4.3 下界 Ω(√(KV))，条件 B≥K≥2、0<V≤BL²/4、T=BL，常数 √(KV)/32（L164、L526）。缺环：Prop.1 仅一句 follows from standard EXP3 analysis（L112）；α*与式(2)低阶项在抽取中根号散落、未列全，minimax 只在 leading term dominates lower-order terms omitted 意义下声明（L37、L166）。

### ③ 统计口径
模拟 50 随机种子、均值±95% CI（L287）；T=10^8 终端 regret：Alg.2 5.55×10^4、tuned B-EXP3 2.87×10^5、doubling B-EXP3 8.43×10^5（L292）；w=0.2 时 Alg.1 升至 240.79±0.12×10^3 而 Alg.2 仍 55.50±0.04×10^3（L304）；K=2→512 时 6.9×10^3→1.45×10^6 对 2.51×10^4→1.41×10^6（L307）。真实编码仅 resolve rate 单点：SWE-V 500、TB2 89 任务，Vanilla 55.0/28.1、Ours-TACT-Cap 65.0/34.8，静态 TACT 比 vanilla 高 2%–7%（L187-203、L249）；重复次数、CI、显著性检验、p 值：未报告。

### ④ benchmark 构造
案例：SWE-V 的 Astropy-12907/-13236/-14365/-14096 共 4 任务×5 个静态 λ∈{0.25,…,2.0}=20 组合，事后 oracle 3/4 而静态最优仅 2/4（L179-181、L154-158）；主实验 SWE-V+TB2，mini-swe-agent、Qwen3.5-27B、64 层中 steer 10 层、每变体 8 个离散候选、L=256/128，真实环境只跑 Alg.2（L203-205）。消融全在合成模拟（噪声 w∈{0,0.2,…,1}、K∈{2,8,32,128,512}、学习率倍数 c∈{0.1,1,10,100}，L255、L294、L307-309）：证明 Alg.2 对 hint 噪声与学习率鲁棒、优势随 K 收窄；未证明真实任务 hint 质量，也未消融共享噪声/log-barrier 组件；防泄漏与切分控制未报告。

### ⑤ 数据支撑的局限与不可复现处
TACT 官方实现未公开、作者自行复现（L213）；hint 依赖校准 probe 方向与 μ/σ，校准流程未给；模拟奖励为合成式 clip(h_b+d_k+0.1ε)（L255-287）；Thm4.1 需 oracle V 才能取 α*，Alg.2 才去掉该先验（L144）；真实实验无 CI、无解码/随机性说明；Prop.1 与式(2)常数项不可从正文复核。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.30405.pdf）；全文级深读完成（行号引用见 ①–⑤）；@dev 复核：**待对拍**。
- **采纳**：**改造采纳候选**（§3.1 线）——作为「静默运行只有聚合/延迟反馈时仍可在线选策略」的理论背书，落地前与打回/止损设计对拍；不直接进实现。

### 与我方在研件对应关系
该篇把「任务完成才揭晓的聚合/延迟反馈+轮级 hint」形式化为 bandit，主项 √(KV) 随 hint 精度下降（L128、L138），可引作静默长程运行中仅得聚合结果时仍能在线选策略的理论依据；任务内共享噪声+log-barrier 使整任务单一策略的聚合奖励可无偏归因到该策略（L122、L124-126），对应我方打回后只拿总反馈、需回溯到步级的设定；只用聚合反馈的 EXP3 在真实任务上反而更差（L249）可作「仅止损级信号不足以定向」的旁证。

## TrialAgentBench（arXiv-2611.30916）

### ① 问题形式化
两套件：TrialEval 单试验分析；TrialDev 在 3 或 5 个候选、预算至 US$314M、6 年（2,190 天）内跨三期买证据并 stop/advance（L37、L743）。真效应先于数据设定、每任务 estimand 固定故有唯一真值（L67、L71）。误差 E_k=(1/30)Σ_{r=1..30}|θ̂_kr−θ_k|/s_k，30 个复制试验（L838-842）；serious miss=误差高于 process-aware ≥0.5 SE（L111）。价值 V=1_approved(B−S)−Σ_j C_j−15,000·T（L898）：效益 US$250M/单位/年、10% 折现、harm US$12.5–20.8M/pp/年、运营 US$15,000/天（L115）；批准需双侧 5%（z≥1.96）且治疗组完成 ≥300 人（L911）；oracle 只搜 6 站点比例×8 确证样本×2 随访网格（L915）。

### ② 推导链
无定理/PAC 链；推断工具：模型-任务分解 e_mt=α_m+β_t+ε、β̄=0，以 α_m 为分数（L867）；按 base world 重抽 bootstrap CI 与排名（L869）；Spearman–Brown 分半信度 0.895（CI 0.809–0.953 / 0.704–0.974，L1018-1020、L1128-1131）；判别力 d′=Φ⁻¹(H)−Φ⁻¹(F)（L1165-1169）。缺环：bootstrap 重抽次数与分位数算法、误差分布假设、模型间配对检验均未报告；价值类 CI 只注 95% bootstrap intervals over worlds（L1263）。

### ③ 统计口径
规模：3,492 任务（TrialEval 420+TrialDev 3,072），主评 TrialEval 84 任务×24 模型、TrialDev 128 programs×10 模型（L19、L37、L93-94），每任务 30 个复制试验（L71）。点估计+95% CI：Opus 5.5 error 0.93（0.90–0.97）、coverage 95%、value 48%（30–62）（L137）；top-5 高于 process-aware 仅 3.5%–5.8%、serious miss 0–4%、coverage 94–95%（L123）；ρ(error,value)=−0.64（95% CI −0.82~−0.33，L179）；d′ top-5 1.3、全模型 0.36、开源 0.33（L1169）；equal-error 任务上 top-5 仍 83% 等同已纠正（L125）。p 值：全篇未报告。

### ④ benchmark 构造
模拟器：Gaussian copula（R_jk 抽取作 2 sin ρjk，疑为 (2/π)arcsin ρjk 排版丢失，L439）+ 结构因果模型 A=g_A、H(t+1)=g_H、Y(t+1)=g_Y，双跑得潜在结局（L443-445）；规模对 AACT 中位数、真效应取自 23,551 项 Cochrane 混合分布（L447）。切分：17 问题×4 worlds=68 base worlds→84 主任务×5 context=420 公开、另留 68 独立 world；TrialDev 128 strata×3=384 programs→3,072 任务、留 64（L453、L774）。防泄漏：同 base world 任务在切分与 bootstrap 中成组（L453）、现实性比较排除校准用 registry/published（L1004）、withheld 任务独立 seed 由作者持有（L522）。基线：5 个固定分析（0.90/0.97/0.95/1.02/0.95，L879）、RBD（先验来自 Cochrane、先在 192 个独立 program 拟合后冻结，L922）、oracle。消融=replay 归因：40.8 点差距中 exploration 18.0（12.3–24.1）、confirmation 10.4（4.8–17.1）、未完成 9.2、final decision 仅 0.5（−1.8~2.6）（L1286-1292）；guardrail 复放：补足 300 完成治疗者 +4.3（2.5–6.3），按自估 CI 拦截 −2.5（−3.9~−1.3）（L1396-1398）。未证明：replay 不改变 agent 行为、RBD 持有 agent 没有的先验，故阶段归因只是上界（L1292 自陈）。

### ⑤ 数据支撑的局限与不可复现处
评分口径变更过：初版按 accepted-method 判分，28% 判错答案其实与 process-aware 同精度（L1493、L1516）；oracle 非上界（104 次推进中 14 次通不过评审，L117）；agent 运行温度/重试/上下文预算未报告（仅 TrialEval 沙箱 50 turns/1h、L451，TrialDev 100 turns 上限、L557）；bootstrap 细节缺失；仓库已开源（L269）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.30916.pdf）；全文级深读完成；@dev 复核：**待对拍**。
- **采纳**：**改造采纳候选**（§3.1 线）——「何时纠正/买什么证据/何时停」三问借作 D0 方向包与方向门设计的检查面；硬规则门 vs 自估 CI 门的对比（+4.3 vs −2.5）作为「外部规则优先」的旁证。

### 与我方在研件对应关系
TrialDev 的 stop/advance 是方向门与止损的量化样本：agent 对值得开发项目只推进 59%、误推 32%，RBD 76%/8%，d′ 0.72（0.51–0.94）对 2.2（差 1.4，1.0–2.3，L1405）；硬规则门（完成 300 治疗者）+4.3 点而基于自估 CI 的门 −2.5 点（L1396-1398），可引作方向门用外部规则、止损用硬阈值的旁证；价值损失大头在最终决策之前（exploration 18.0 点）且停错项目贡献 15.6/40.8 点、停对仅 2.4 点（L1292、L259），支撑我方打回分级与逐阶段回放归因的设计。

## Verify–Backtrack Loop（arXiv-2610.41564）

### ① 问题形式化
POMDP M=(S,A,O,T,Ω,I,g*,B)，成功 R(τ)=1[∃t≤B: g*(s_t)=1]（L56-60）；隐子目标集 Ψ 与优先关系 ≺ 不给出，Pr[ψ_j(s_{t+1})=1|s_t,a_t]>0 ⇒ ψ_i(s_t)=1，g* 只由环境评分（L62-64）。双地平线判定 Align(g_t,g*|h_t) 与 Ready(g_t|h_t,o_t^curr)（L73-75）；有界 goal stack（root=指令、top=活动目标，节点含 n_err、retry 计数与已提前置集 P(g)，L80），操作 PUSH/POP/BACKTRACKTO（L84-88）；四类归因各对应唯一转移：MISSINGPRECOND→PUSH、WRONGDECOMP→BACKTRACKTO、TRANSIENT→N_max 内重试、UNRECOVERABLE→标失败+回退（L102-107）；预算 D_max=6、N_max=8、L_push=4、L_bt=3、诊断阈值 K=2、步数 B=40/60/50/50、LLM 调用 2B、温度 0（L349-358）。

### ② 推导链
无 regret/PAC/收敛性证明；只有控制层论证：动作耗 B、重试耗 N_max、栈变更耗有限 push/backtrack 额度故终止（L127）；root 处 alignment 平凡成立、VERIFY 在 root 只区分完成与否，故上溯必止于 root（L90）；关闭 VERIFY+DIAGNOSE 后栈退化为 [g₀]、严格等价 ReAct executor（L135）。缺环：VERIFY/DIAGNOSE 正确性全押在 backbone 自判上，作者自陈 mistaken readiness or attribution decisions can corrupt the stack（L269），未给任何错误率或一致性界；K=2、N_max=8 等阈值选择依据未报告。

### ③ 统计口径
主表 success rate 单点（L174-185）：Qwen3.5-9B AppWorld Challenge 8.63→30.70（**up to +22.07pp**，原文「improves task success by up to 22.07 percentage points」，为最佳配置值）、Normal 17.26→35.71（+18.45）、ALFWorld 81.34→87.31、ScienceWorld 33.18→47.39；GPT-4o 48.81→50.00、DeepSeek-V3.2 60.12→66.07（L162）。CI、随机种子、显著性检验、p 值：未报告；temperature 0 贪心单次运行，仅注 deterministic up to provider-side non-determinism（L345）。消融 Table 4：GPT-4o w/o DIAGNOSE 39.29/26.62/82.84/48.34 低于 ReAct（L216 对 L179-181）；操作频率 PUSH 占 episode 33.9%–93.5%，BACKTRACKTO 随难度升（Qwen 13.7→27.3%、GPT-4o 4.8→8.2%、DeepSeek 4.0→16.8%，L236、L252-257）。

### ④ benchmark 构造
AppWorld Normal 168 / Challenge 417、ALFWorld valid_unseen 134、ScienceWorld test 211 episodes×24 types（L143、L331-335）；三 backbone（Qwen3.5-9B、GPT-4o、DeepSeek-V3.2），同设定内固定预算与环境接口（L145、L139）；基线 NoThinking/ReAct/ReflAct 共享 executor、动作格式与按任务类型 keyed 的 one-shot ICL，明确不比树搜索与多试记忆 agent（L154、L434-441）。消融=留一（w/o VERIFY、w/o DIAGNOSE，均保留 goal stack，L206）：证明两模块互补、单模块 stack 甚至低于 ReAct（L226）；未证明归因标签本身的价值——脚注承认去掉 DIAGNOSE 同时移除 N_max 重试纪律，drop 应读作整体结构化恢复的损失（L243）。分类型：ALFWorld 增益集中于组合型（DeepSeek pick_two_obj +35.3、Qwen 反而 −5.8），ScienceWorld 每类 <9 episode 不足以稳定估计（L492、L490、L504）。

### ⑤ 数据支撑的局限与不可复现处
无 CI/多种子，贪心单跑；case study 的 10/10 vs ReAct 1/10、ReflAct 4/10 是单 episode 内单测通过数，非重复实验（L243、L279-283）；token 成本表在抽取中串行，仅 AW-C 行可对齐（ReAct 8.63/223.3kTok/2587.5，VBL 30.70/448.5/1460.9，L194）；episode buffer 任务结束即弃（L133）；代码/权重开源状态未在正文报告；DIAGNOSE 消融与重试纪律混杂（L243）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2610.41564.pdf）；全文级深读完成；@dev 复核：**待对拍**。
- **采纳**：**改造采纳候选**（§3.1 线）——类型化失败归因（四类→四种操作）作打回分类的设计参照，K=2/N_max=8 作阈值先例；「打回=改规划状态不回滚副作用」语义与七步管道对拍后定。

### 与我方在研件对应关系
VBL 是「打回=对规划状态的显式操作而非重写文本」的可引用原型：BACKTRACKTO 只改 planning state、不撤销已执行动作，故适用于不可逆环境（L90、L29），对应我方七步管道中打回不回滚副作用的语义；alignment（方向门）与 readiness（可执行门）分离，使对齐但受阻→PUSH 前置、可行但错位→回退到父成为两类分级处置（L78、L115）；K=2 连续失败才触发 DIAGNOSE、TRANSIENT 限 N_max=8 次（L117、L351）可引作打回分级与止损阈值的参数先例。

## From Coarse to Fine: AdaPlan-H（arXiv-2604.23194）

### ① 问题形式化
POMDP (U,S,A,O,T,R)（L39）；planner p=f_p(u,θ_p)，actor a_1∼π_{θ_a}(·|u,p)、a_{t+1}∼π_{θ_a}(·|u,a_1,o_1,…,o_t,a_t,p)，轨迹 e=(u,a_1,…,a_n)、终局奖励 r（L41-45）。分层计划 p=p_m⊕p_{m−1}⊕…⊕p_1，p_i=f_p(u,p_{i−1},…,p_1,θ_p)，层数 m 随任务难度自适应（L57）。层级选择 Q(p^n_m)=(1/K)Σ_{i=1..K} r(u,e^{(n,m)}_i)，p_best=arg min_m max_n Q（取均值最高且层级最低，L71-99）；SFT 损失 −E log π_θp(p_best|u)（L109）；DPO 损失加 SFT 项 −γ·E log π(p_c|u)、γ∈[0,1]（L151），实验 β=0.1、γ=1（L201）。

### ② 推导链
无定理链；流程链为 GPT-4o 按固定 M=3 生成 N=5 个计划→每计划拆前 1..3 层共 15 候选→每候选 K 次 rollout 取均值→arg min max 选层级→SFT 3 epoch→DPO（intra 层级偏好对+inter 质量偏好对）1 epoch（L65-71、L115-149、L201）。缺环：每候选 rollout 次数 K 的具体值未报告；arg min max 仅比较单均值、无方差或置信控制；层级监督信号由该规则产生而非独立难度标签（作者自陈 difficulty is subjective，L69）。

### ③ 统计口径
指标为平均 reward（ALFWorld 二值、ScienceWorld 0–1 稠密，L162）；actor 生成 temperature=0（L166）。全表点估计、无 CI/种子/p 值/显著性：消融 ALF(Seen) AdaPlan-H 0.5429 对 w/o sft 0.2553、w/o dpo 0.4881、w/o dpo_inter 0.4610、w/o dpo_intra 0.4863；ScienceWorld(Seen) 0.5876 对 0.4825/0.5103/0.5529/0.4762（L228-232）。固定层级 Fix-1/2/3 与 Hierarchical：ALF(S) 0.2571/0.5286/0.5000/0.5425，SCI(S) 0.5332/0.5014/0.6261/0.5876（L238-243）。

### ④ benchmark 构造
ALFWorld + ScienceWorld；按 MPO 设定把 validation 当 Seen、test 当 Unseen（L162）；Train/Valid/Test=ALF 1483/194/211、Sci 3553/140/134（L668-669）；计划源用 ETO 开源正确轨迹经 GPT-4o 合成（L65、L164）。基线：ReAct、Base Planner（GPT-4o in-context）、MPO（视为单层级，L164）；actor 覆盖 Llama-3.1-8B-Instruct、Qwen2.5-7B、Qwen3-8B、GLM-4-9B-Chat、GPT-4o-mini（L165）。消融四组：两阶段组件（Table 2）、固定层级（Table 3）、planner/actor backbone（Table 4，planner Qwen/actor Llama 的 ALF(S) 0.3929 对 planner Llama/actor Llama 0.5429，L219-224）、prompt 是否保留层级（Table 5，L259）。证明：SFT 与两类 DPO 数据均必需（L245）、层数-效果呈倒 U（L249）；未证明自适应处处最优——Fix-3 在 SCI(Seen) 0.6261 高于 Hierarchical；**表 5 另有单格反例（@dev 译文互校 2026-12-03 补提）：ALF(S) Last-level 0.5571 > Hierarchical 0.5425**（其余三格 Hierarchical 胜）——「层级结构必要性」引述时带此例外；**附录 C 层数分布实证自适应在用且两数据集众数不同**：ALFWorld 1/2/3 层 = 46.4/28.1/25.5%（偏 1 层）、ScienceWorld = 18.5/55.0/26.5%（偏 2 层）——「宏计划按复杂度自适应」的采纳论证可直接引此组数 0.5876（L243、L242），且 Last-level 在 ALF(Seen) 0.5571 高于 Hierarchical 0.5425，与 §4.6 的 maintaining the full hierarchical structure significantly improved 表述冲突（L240、L242、L265）。

### ⑤ 数据支撑的局限与不可复现处
无 CI/种子/重复运行；监督与质量评估都用 Llama-3.1-8B 造成对其他 actor 的系统偏差（作者自认，L207、L282）；M=3 封顶、质量偏好仅 2 个计划（L282）；主表 Table 1 在抽取中双栏串行、部分数值不可靠；每候选 K 次 rollout 的 K 未报告；代码称 will be made publicly available（L9），实际可用性未验证；最优层数分布只有图无数值（L635-649）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2604.23194.pdf）；全文级深读完成；@dev 复核：**待对拍**。
- **采纳**：**参考**——粒度自适应倒 U 与 intra/inter 偏好对构造留档备用；其自适应声明与自身 Fix-3 数值冲突已记 ④，引用时须带此保留。

### 与我方在研件对应关系
其高层计划保持与终局目标对齐、低层给细节且更易随环境改动（L59）与 alignment/readiness 分离同构，可引作长程目标方向门与分级展开的依据；Fix-N 与自适应的倒 U 关系（L249）支撑按任务难度自适应分配打回/细化粒度；intra（层级偏好）与 inter（质量偏好）两组偏好对构造（L115-143）可引作打回分级信号的数据化模板；temperature 0 与固定 actor 的设置（L166）可作我方回测可复现口径的对照。
