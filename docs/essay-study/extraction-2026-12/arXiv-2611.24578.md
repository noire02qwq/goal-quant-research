# BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization（arXiv 2611.24578）——成果提取与三档适用性

> 日期：2026-12-02 ｜ 作者：Claude Code 会话子代理提取，主代理核验结构与数字锚点（逐条依据行号未复核）｜ 来源：[arXiv 2611.24578](https://arxiv.org/abs/2611.24578) ｜ 本地：docs/papers/arXiv-2611.24578.pdf ｜ 译文：无
>
> 阅读范围：正文全读（§1–§6，L1–2000）；附录 A.4、B、C、D、E 全读，F 读 Table 18 与成本汇总段，G 案例研究全读；A.1–A.3 的理论证明与 F 的逐 run 明细表（Table 15–17、19–24）只核了正文引用的汇总数字，未逐格核对；参考文献跳过。代码与开发划分在 GitHub，不在 PDF 内。行号为 `pdftotext -enc UTF-8` 全局行号（CONVENTIONS §3.x）。本抽取下 Table 2 与 Figure 4/5/6 的图内数字按列交错，列级归属不可靠，下文优先引用正文与附录表格里的数字。
> 修订联动（2026-12-02）：§5、§6 指出的既有笔记与决策记录的出入，已直接修入对应文件；逐条处理见汇总笔记 §4.4。

## 1. 一句话定位

BaseRSI 是一个双循环自改进：外环让基模型读自己的失败、提出 harness 条目，并用一道严格的统计接受检验（等 token 预算配对、按图像聚类 sign-flip、留一 benchmark、某 benchmark 显著为负即否决、Holm 控族错误率）只留下泛化的条目；内环把被接受条目「在请求里带来的增益」用教师–学生逐块激活差（ReGap）经岭回归写进每块少量 key–value 神经元（ReKey），在模型自己生成的响应上回放三轮。全程无反向传播、无 API 调用，但**确实改写权重**——标题里的 Training-Free 指「无梯度训练」，不是「不改权重」。

## 2. 方法（详细）

### 2.1 要解决的问题

论文把既有 RSI 分三条线，各有一个缺口（L130-148、L311-318）：

- harness evolution：增益留在请求里，「每次请求都要再付一遍上下文」，拿走 harness 就丢（L144-147）。
- model–harness co-evolution：只在输出端监督（轨迹、奖励、输出分布），harness 在模型内部改了什么看不见，信号要经梯度传回每一层，慢且内化噪声（L148、L311-315）。
- weight editing：位置与强度由预设规则定（最后几层或最后一层），编辑打不中目标、伤通用能力（L315-318）。

目标是让基模型 alone 在原始请求上答得更好（Eq.(2)，L455-471），只有权重进入部署目标。

### 2.2 框架与流程

**定义**（Def. 1，L406-416）：harness H = {c_1, …, c_m}，条目 c = (κ_c, a_c)。scope κ_c(q) ∈ {0, 1} 由基模型当 router 回答 yes/no（无思考、看原始视图，L2794-2796）；action a_c 改写请求——往 prompt 加 procedure 文本、改请求设置、或对图像视图做操作（L2782-2783）。条目是 harness 的参数，如同权重是模型的参数。

**外环：harness evolution**（Appendix B，L2782-2802；Algorithm 1，L2819-2845）

1. proposer：原始权重的基模型读自己在 fitting 题上的回答，参考答案标出哪些失败，据此写候选条目（L2784-2792）。
2. 接受检验（Eq.(3)，L395、L428-436；细节 L2868-2881）：只在 validation 题上打分，与当前系统**等 token 预算**配对比较。d_b(c) 是 benchmark b 上 validation 题的配对准确率增益均值，同一图像的题作为一个 cluster；p(·) 是各 benchmark 效应宏平均的单侧 sign-flip p 值（在 benchmark 内按图像 cluster 翻符号）；α_c 是这一代候选的 Holm 阈值。通用条目：留掉它所来源的 benchmark 后，其余任一 benchmark 上显著即接受；且**任一被计分 benchmark 显著为负（水平除以计分 benchmark 数）即否决**。单 benchmark 条目：在该 benchmark 上显著、其他 benchmark 无显著变差。Lemma B.1 证明 intersection–union 加 Holm 把一代候选的族错误率控制在 α（L2893-2903）。
3. 系统在代与代之间保留两层：通用条目层与单 ID benchmark 条目层（L2796-2798）。报告的运行：8 代、269 个候选、接受 2 条——finer view（第 1 代）、counting procedure（第 2 代），按此顺序内化，procedure edit 叠在 view edit 之上（L2798-2802）。

**内环：internalization**（§4.1，L437-447；Eq.(5)，L684-689；Algorithm 2，L2849-2866）

- teacher = 基模型带着条目 c 在请求里；student = 同一模型看原始请求；目标 Eq.(4)：在 student 自己生成的响应上最小化 KL(π_θc ‖ π_e)；scope 之外 c(q) = q，同一目标要求编辑保持原样（L473-477）。
- 轮次：J = 3（Table 4，L2970）。第 1 轮回放条目下生成的响应，第 2 轮回放未编辑基模型的响应，第 3 轮回放上一轮编辑后 student 的响应（L727-729、L2855-2856）；每轮标签都用未编辑基模型计算，所以各轮标签描述同一目标、可以合并；refit 替换上一轮编辑并最小化累计损失（L729-732）。动机：在 teacher 响应上拟合一次的编辑，到 student 自己的响应上会丢一部分效果（模仿学习的协变量漂移，L679-684）。

**ReGap：教什么**（§4.2，L695-786）

- gap：`g_l = F_l(s^c_{l−1}, z^c_{l−1}) − F_l(s_{l−1}, z_{l−1})`（Eq.(6)，L708-709）——同一响应状态下，条目在第 l 块单独加上的东西；不同块的 gap 不共享部分（L714-718）。
- 它是块 l 到其 teacher 距离的精确下降方向：沿 g_l 走单位步恰好闭合距离，只来自前向（L721-724）。Prop. 2：把每块 gap 加到 student 激活上，输出与 teacher 恒等（L785-786）。
- 低维形式：`E_l(x) = γ Σ_{i=0..r} ω_β(k_lᵀx)(u_{l,i}ᵀx) v_{l,i}`（Eq.(7)，L745-751），每项是一个 SwiGLU 神经元，ω_β(z) = z σ(βz)；一个编辑改写每块 r+1 个神经元，其他权重逐位不变（L779-784）。

**ReKey：写到哪、写什么、写多强**（§4.3，L788-809；Algorithm 3，L2883-2891）

1. site：`η(c) = 1 − KL(π_θc ‖ π_θ^{lin←c}) / KL(π_θc ‖ π_θ)`（Eq.(8)，L802）——把 student 的线性注意力层输出替换成 teacher 的，看消除了多少散度。比例高则条目由 MLP 神经元承接；比例低且是 view 条目则改 patch embedding，把 patch kernel K 重采样为 K′ = BᵀK（L827-835）。
2. reading：D(y) = {(x_l(t), g_l(t))}，每条响应在模板尾部与随机采样的推理位置上取对（Eq.(9)，L836-844）；配对回放三次（有条目、无条目、逐块混合输入，L2905-2924）。
3. writing：每块做岭回归 `Ŵ_l = arg min E_D‖g − b − WᵀPx‖² + λ‖W‖²_F`（Eq.(10)，L753-763），λ 在留出折上选；再降到承载大部分预测的 r 个方向（L762-765）；每个方向填一个 key–value 神经元，再加一个承载均值 gap b_l（L765-767）。key 由岭回归拟合，区分 scope 内请求的响应位置（gap 存在）与其他位置（Eq.(20)，L2943-2985），写成在阈值 ϑ 处开启的 ramp；「所有请求都适用」的条目用常量 key。写入激活贡献最低的 r+1 个神经元，先前编辑占用的神经元排除（L2888-2891、L3000-3003）。
4. strength：γ_j = arg min_γ δ_j(γ)，δ_j(γ) = KL(π_θc ‖ π_{γe(j)})，在当前 student 的留出响应上线搜索（Eq.(11)，L771-774）；Γ 含单位步，所以结果不比单位步差（L2746-2747）。Γ = {0.5, 0.75, 1, 1.25, 1.5, 1.8, 2, 2.6}，选中 1.8（Table 4，L2968-2969；L3594-3595）。

**接受与部署**：编辑本身也要过同一套接受检验，并额外与 null edit（同神经元、同 key、同范数、随机 readout）对比（L2879-2881；Algorithm 1 第 11 行，L2839）。通过的编辑 θ ← θ ⊕ e，条目从 harness 移除（L2841）；每个编辑在基权重上、各自站点拟合，可累加成一个 checkpoint、不需重拟合、可单独移除（L673-677）。

谁来做：proposer、router、teacher、student 全是基模型 θ_0 的前向推理（L737-739）；接受检验是程序化统计；ReGap 是前向；ReKey 是闭式线性求解（岭回归加 SVD），无梯度（L1970-1972）；判断「响应是否执行了条目的步骤」的 judge 是基模型推理，措辞在 40 条校准集上定稿、与人工在 20 条未见样本上 18 条一致（L3149-3153、L3360）。

### 2.3 关键公式与算法

- 外环接受集：A_n = {c : p_gen(c) = max_{b′≠b} p({d_{b′}(c)}) ≤ α_c}（Eq.(3)，L395）——留一 benchmark 后取最大 p 值，与 Holm 阈值比较。
- 内环目标：e_n ∈ arg min_e E_{q∼Q} E_{y∼π_e} KL(π_θc₀ ‖ π_e)，θ_{n+1} = θ_n ⊕ e_n，H_{n+1} = (H_n ∪ A_n) \ {c}（Eq.(4)，L445-449）。
- 轮次：D^(j) = D^(j−1) ∪ D(y)，y ∼ π_{e^(j−1)}(·|q)，e^(j) = ReKey(D^(j))（Eq.(5)，L685-689）。Prop. 1：某一轮的拟合在自己 student 响应上留下的 gap，不超过任何单一线性读出在全部轮次响应上的最小正则化 gap 加一个随轮次缩小的余项（L733-735；形式化 Proposition A.12，L2693-2699；follow-the-leader 加 O(ln N / N)，Lemma A.10，L2701-2727）。
- restoration：1 − KL(π_θc ‖ π_e) / KL(π_θc ‖ π_θ)，编辑在留出响应上消除的散度比例（L3017-3025）。
- Prop. 3：块内 r 对 readout–value 复现岭回归预测的误差达到任何 r 维线性读出的下界（Eckart–Young）（L806-809）。

### 2.4 是否涉及训练模型

无梯度训练、无反向传播、无 API 调用（L1970-1972；Table 6，L3207-3215），backbone 不做 SFT/RL/LoRA（SFT、GRPO 是对照基线，不是 BaseRSI 的组成部分，L3086-3091）。**但确实改写权重**：procedure edit 改 64 块 × 65 神经元 = 4,160 神经元、63,897,600 个权重，占模型 27.78B 权重的 0.230%、语言模型 25.62B 的 0.249%（L3598-3602）；view edit 改 patch embedding 张量（L3605-3606；Table 6，L3217）。其余权重逐位相同，写回原行即精确恢复（L3603-3606）。对照里的「输出蒸馏」与「梯度训练同神经元」是实验对照，需要训练（L3131-3135、L3549-3551）。

所以标题的 Training-Free = 无梯度；按本项目口径它是「改模型权重」，越过 0007 的 L2 边界。

## 3. 成果（详细）

### 3.1 实验设置

- 基模型：Qwen3.8-27B（L = 64，H = 5120），reasoning effort medium（Table 4，L2960-2962）；其他基模型 Gemma-4-31B、Qwen3.6-27B、Qwen3.5-9B（L1027）。
- 基准：5 个 ID（BabyVision、BLINK、CharXiv、VisuLogic、VLMs Are Biased）供 640 道开发题，按图像切成 270 fitting / 370 validation（每 benchmark 54 / 74）（L819-821、L3035-3038）；ID test 640 题用不相交图像；5 个 OOD（ChartQAPro、HallusionBench、PerceptionBench、SpatialViz、VisualPuzzles）各 128 题，「held out from the proposer, the acceptance test, and every fit」（L822-824、L2928-2930）。procedure edit 在 router 送入 counting 条目的 57 道 fitting 题上拟合，key 用 75 道不送入的题作反例（L2926-2927）。
- 数据路由（Table 3，L2803-2818）：fitting 题给 proposer、router 示例、配对回放、回归与 site/strength；validation 题只给接受检验；test 只用于报告。
- 基线：prompting/sampling（CoT、4-shot、self-consistency、Self-Refine）、visual zoom-in（ZoomEye、two-stage）、harness evolution（GEPA、ACE、Meta-Harness、SkillOpt、VideoHarness-RSI、RRSI）、fine-tuning（SFT、GRPO、PixelProof LoRA、LBS-27B），全部同基模型、同 reasoning effort、同 token 预算、同评分器、同测试题；两个闭源模型 Claude Haiku 5.5、GPT-6 Luna 作参照（L825-826、L1013-1015、L3086-3097）。
- 指标与统计：一个 rule-based grader 读最终答案（L3010-3012）；每方法只改进一次，再以 sampling seeds 0、1、2 各答一遍，报均值 ± 样本标准差（L3117-3120、L3012-3013）；BaseRSI 与基模型按 seed 配对做双侧配对 t 检验（L3027-3032）。
- 成本口径：H800 GPU 小时加改进期间 API 输入/输出 token（Table 6，L3177-3227）。

**任务域与量化研究 agent 的距离**：全部任务是单轮视觉问答（计数、图表、空间、视觉逻辑），「成功」是最终答案被规则评分器判对；条目只有两种——图像更细的视图与一段计数 procedure。量化研究 agent 是长程工具使用（数据拉取、回测、评审），反馈来自回测指标门与人工终审，不是单轮答案匹配。能跨域迁移的是外环的统计检验与数据路由（与任务无关）；不能迁移的是内环（patch embedding、图像 token、线性注意力层状态都是 VLM 白盒特有），以及「procedure 文本」这种条目形态——量化域的条目更接近策略级大纲或检查清单，其效果要经回测门而不是答案匹配来计。

### 3.2 主要结果

- Table 1（L870、L998-1011）：基模型 ID 均值 60.4 ± 1.3、OOD 64.5 ± 0.5；BaseRSI 72.1 ± 0.4、70.7 ± 0.4；Δ ID +11.7、OOD +6.1。逐 benchmark Δ：BabyVision +21.6、BLINK +2.6、CharXiv +7.6、VisuLogic +10.4、VLMs Are Biased +16.4；ChartQAPro +6.0、HallusionBench +7.0、PerceptionBench +8.9、SpatialViz +3.4、VisualPuzzles +5.5。
- 显著性（Table 5，L3041-3067；L3027-3032）：ID 增益 95% CI [9.0, 14.4]、p = 0.003；OOD [4.4, 7.9]、p = 0.005；每对 run ID 增 10.6–12.8、OOD 增 5.3–6.6。
- 对照：最强 harness 基线 RRSI ID 65.1 / OOD 68.3，Meta-Harness 63.1 / 67.7（按行序对应，L946-949、L960-963）；SFT 63.3 / 65.1、GRPO 54.2 / 63.9（L986-987）；Claude Haiku 5.5 57.4 / 65.6、GPT-6 Luna 54.4 / 57.4（L865-866）。任一基线的最佳 run 答 396/640 ID、428/640 OOD，比 BaseRSI 最差 run（459、450）低 63 与 22 题（L4605-4607）。
- 成本（Table 6，L3177-3225；L3104-3116）：BaseRSI 45.5 GPU 小时、0 API token、无反向传播；Meta-Harness 51.4 h 加 34.0 M 输入 token；SFT 230.9 h；GRPO 159.3 h；GEPA 186.6 h。
- 其他基模型（Table 18，L4612-4618）：ID 均值 +11.4 / +9.8 / +6.0（Gemma-4-31B、Qwen3.6-27B、Qwen3.5-9B），OOD +5.3 / +4.0 / +2.4，30 个 benchmark 分数全部上升。
- 案例研究（L5863-5865）：1,280 道测试题中 38 题基模型三次全错而 BaseRSI 三次全对，反向 6 题。

### 3.3 消融与关键发现

- **编辑后的模型单独超过 harness 在请求里的同一模型**，10/10 benchmark（L1030-1033）；条目 scope 内两者持平，超出部分来自 router 放过的题——student 的权重里带着 procedure，相当于用特权信息训练的学生（L1033-1037）。
- **编辑可组合且超可加**（L1037-1038）；案例里两个编辑一起 55/56 对，view 单独 31/40，procedure 单独 6/24（L5882-5884）。
- **自响应轮次**：round-1 编辑在 teacher 响应上恢复 0.652、在自己的响应上只有 0.504（Table 8，L3331-3353；L3363-3365）；留出响应上的 restoration 一轮 0.583 → 两轮 0.590 → 三轮 0.593（L1689-1694、L1741-1743）；同样次数的 refit 若全用 teacher 响应，OOD 68.3 对 70.7（L3368-3369）；三轮后不再增加（Figure 4c，L1448-1450：rounds 2–3 增 0.010，rounds 4–7 ≤ 0.002）。
- **ReGap 对输出蒸馏**：同 teacher 只在输出端蒸馏，增益不到 ReGap 的一半（L1985-1986）；限制到 BaseRSI 写的同 4,160 神经元上蒸馏，69.8 ID / 69.1 OOD，对 72.1 / 70.7（L3131-3135、L3546-3549）；同神经元上用梯度训练、以逐块 gap 为目标恢复 0.560 ± 0.037，以输出损失为目标 −0.052 ± 0.159，闭式解 0.593（L3549-3551）——增益来自信号，不来自求解方式。
- **gap 的精确性**（Table 9，L3262-3312；L3409-3414）：沿 gap 单位步后散度 0.0003、99.7% next-token 与 teacher 一致；随机方向 0.102、位置打乱 0.089、别块的 gap 0.073、直接差 0.024、取负 0.271。
- **写哪些块**（Figure 5a「Blocks written」，L1712-1740；Table 10，L3377-3405）：64 块全写 0.997；只写最后一块 0.005、最后 16 块 0.304、前 32 块 0.055、48 个线性注意力块 0.093、16 个全注意力块 0.580；大部分散度在第 40–56 块之间消除。
- **site**（Table 11，L3440-3482；L3609-3614、L5904-5906）：view 条目写进 MLP 神经元，scope 内 +11.8、scope 外 −0.6（γ = 1.0），丢掉 scope 外增益；procedure 写最后一块丢 scope 内增益。测得的 site 与 step：scope 内 +19.0、scope 外 +7.0、scope 外响应短 2.4%。
- **rank**（Table 12，L3484-3493；L3620-3626）：0.075（r = 0，仅均值 gap）→ 0.593（r = 64），96、128 不再上升（0.576、0.566）；回归矩阵方向 0.576、随机方向 0.250、随机神经元 0.474、最活跃神经元 −2.119（L3567-3590、L5897-5903）。
- **strength**（Table 14，L3628-3687）：线搜索选 1.8（散度 0.0271、restoration 0.593）；2.6 时 scope 内并列 +19.0 但散度高 1.9 倍、scope 外降到 +3.9（L3594-3597）。
- **接受检验消融**（Figure 5a，L1705-1710）：只看宏平均、不留一 benchmark，ID 71.1 / OOD 68.8，对 72.1 / 70.7。
- **null edits**（同神经元、同 key、同范数，随机 readout 或 value）ID 均值不变（L1992-1993；Table 2，L1164-1181）。
- **key**：编辑后的模型在 32% 的 scope 内响应里引用 procedure、scope 外 0.5%（L1967-1969）；常量 key 两个均值都降（L1969-1970）。案例里「引用指令」随步长增长：21 题候选的 147 条回复中 46 条，步 0.5 / 1.0 / 1.5 / 2.0 各 0 / 4 / 16 / 21（共 63），基模型 0/42、view edit 0/63（L6260-6265）。
- **回放规模**：每轮 16 条响应 0.541、64 条 0.578，BaseRSI 三轮共 344 条（L3071-3073、L1702-1708）。
- **harness 在请求里的代价**：up-scaled image 直接放请求、不改权重，OOD 67.2，对 view edit 68.8、BaseRSI 70.7（L3098-3102）；Figure 4h 标注 harness 在请求里比 BaseRSI 多 34% token、低 2.5 points（L1623-1624）。

### 3.4 局限与不可复现处

- 论文自陈：没有独立的 Limitations 节，Conclusion 一句话收尾（L1996-1998）；LLM Usage Statement 披露写作润色（L2007-2009）。
- 样本极小：8 代 269 候选只接受 2 条，内环只在这 2 条上演示（L2798-2802）；「编辑可组合」的证据只有两个编辑。
- 域：仅视觉推理，OOD 五个集合同族（L822-824）。
- 统计：接受检验 α = 0.10、计分 benchmark ≤ 5；结果检验 n = 3 配对 t（Table 4，L2963；L3117-3120）。
- 白盒前提：需要 open weights、逐块激活、线性注意力层状态与 patch kernel 的访问（L2905-2917、L827-835），API 模型不可用。
- judge 是基模型自评，只在 40 + 20 条上校准（L3149-3153、L3360）。
- 不可复现处：proposer/router 的提示词、269 个候选样例、两条被接受条目的全文不在 PDF 内（案例只引片段，L6340-6353）；代码与开发划分在 GitHub。
- 我的读法：restoration 从 0.583 升到 0.593 对应的准确率变化很小，它与项目可用的判据（回测门）不同源，不能作为 harness 层的度量。

## 4. 三档适用性

| # | 成果点 | 档位 | 说明 | 依据 |
| --- | --- | --- | --- | --- |
| 1 | 外环接受检验的统计程序：等预算配对差、按实体聚类 sign-flip p 值、留一 benchmark、某 benchmark 显著为负即否决、Holm 控一代候选的族错误率 | A | 纯统计，不训练、不依赖新数据即可写成库函数，接到现有两版对比的 Run 记录上出审计事件；与 0003「晋升必须可计算判据」同向，补上的是负向否决与多重比较校正 | Eq.(3) L395、L428-436；L2868-2881；Lemma B.1 L2893-2903 |
| 2 | 条目结构 (scope κ, action a)、基模型当 proposer（读自己的失败写候选）与 router（无思考判 yes/no）、双层 harness（通用层加单 benchmark 层） | A | 数据结构、提示词模板与 LLM 推理；scope 以文字声明、由 router 判定；条目内化后从 harness 移除进入下一代的流程控制也是纯代码。双层对应通用经验卡与目标私有技能 | Def.1 L406-416；L2782-2802；Algorithm 1 L2819-2845 |
| 3 | 评测口径：与当前系统等 token 预算配对比较；改进成本（一次性）与推理成本（每请求 token）分报；fitting / validation / test 按实体切分互不相交，OOD 对所有环 held out | A | 成本核算与数据划分规则，直接写进评测口径；对应 0007 决策 5 的分辨率提示 | L2868-2870；Table 3 L2803-2818；L2928-2938；L3104-3116；Figure 4h L1623-1624 |
| 4 | 显著性报告格式：多 seed 配对、每对 run 的增益区间、95% CI 与 p | A | 报表格式；n = 3 偏小，落地时建议至少 5 个 seed 并同时报方差 | Table 5 L3041-3067；L3027-3032；L3117-3120 |
| 5 | 把接受检验用作 harness 条目或经验卡的晋升门，含 null 对照（同容量随机条目）与沉淀后复测 | B | 机制不训练，但缺四样：validation 任务集（与 proposer 用的 fitting 题按策略或标的切分）；等预算配对运行的执行记录；聚类单位定义（按策略、按标的池还是按期次）；负向否决里「分 benchmark」的对应物（任务族或标的池）。就位前只能作报表，不能作门 | Algorithm 1 第 11 行 L2839；L2879-2881；Table 3 |
| 6 | 步骤遵循 judge（LLM 判响应是否执行了条目的步骤，与人工 18/20 一致） | B | 不训练，但要先建人工校准集；项目评估器只读、LLM 不任裁判（0007 G4），只能作诊断标签，不能作晋升依据 | L3149-3153；L3360-3362 |
| 7 | ReGap：逐块教师–学生激活差作为内部监督信号（含 Prop. 2 的恒等性） | C | 需白盒激活访问并改写权重。无梯度训练但属权重编辑，越过 0007 L2「不改模型权重」；按「拿不准归更保守档」归 C | Eq.(6) L708-709；Prop.2 L785-786；L721-724 |
| 8 | ReKey：site 度量、岭回归写入 key–value 神经元、key 拟合、强度线搜索、自响应三轮回放 | C | 同上；闭式解，但改 4,160 神经元、0.230% 权重；restoration 等度量依赖 next-token 分布 | Eq.(8)–(11)、Eq.(20)；L3598-3602；Algorithm 2–3 L2849-2891 |
| 9 | Patch embedding 重采样 K′ = BᵀK（view 条目内化） | C | 改 patch kernel 张量，VLM 特有 | L827-835；L3605-3606 |

计数：A 类 4 条（1–4），B 类 2 条（5、6），C 类 3 条（7–9）。

## 5. 与项目既有设计/结论的关系

- **既有笔记**（deepread-rsi-2026-11，BaseRSI 小节）：结论「不采纳（改权重越界），仅取统计工具与代价对照」。本提取一致：三档里 ReGap、ReKey、patch 编辑全归 C，A 类四条正是「统计工具」的落地形态，第 3 条是「代价对照」的口径化。
- **与 0007（L2 定位）**：外环 harness evolution 本身是 L2；内环改写权重是 L1。论文动机「harness 增益每次请求都要再付」是 L2 不改权重所付代价的对照素材，但它自报的差距不大：harness 在请求里与 BaseRSI 在 scope 内持平（L1033），差距来自 router 漏判的题与每请求 token（Figure 4h，L1623-1624）。论文「两个编辑各自站点、单独可移除」的性质（L673-677）与 0003 的 supersede 不删除、版本链可回滚一致，harness 条目天然满足，不需要新增设计。
- **与 0003（记忆蒸馏）**：接受检验是 0003「可计算晋升 gate」的更严格版本——现有 gate 看 coverage 与复现效用，没有多重比较校正，也没有「某个任务族显著变差即否决」的负向条款。建议作为第 5 条 B 类落地时的 gate 增强，不替换现有 gate。
- **验证层级**：BaseRSI 的接受检验用的是执行反馈（validation 题上的配对准确率），不是 LLM 自评，与 0007「形式验证器高于执行反馈高于 learned judge」一致；它的步骤 judge 是 LLM 自评，只能作诊断（第 6 条）。
- **不要照搬的门槛**：论文 α = 0.10、n = 3；项目落地时不应沿用这个宽度。

## 6. 存疑与缺口

- 未读或未核：A.1–A.3 理论证明（L2417-2620）只核了正文引用的命题陈述；F 的逐 run 明细表（Table 15–17、19–24）只用正文汇总，未逐格核对；Figure 4/5/6 的图内数字在本抽取下按列交错，Δ 列（L1378-1429）未逐项归属到面板。
- Table 2（L1057-1363）在本抽取下行列交错，列级数字不可靠；既有笔记的「site preset（view 放 MLP）掉到 62.6 ID」无法从本抽取复核，只能用 Table 11 的 scope 内 +11.8 / scope 外 −0.6（L3444-3445、L5904-5906）佐证方向。
- 补充材料：代码与开发划分在 GitHub；proposer/router 提示词、269 候选样例、两条接受条目全文不在 PDF 内。
- 数字一致性：正文 0.23%（L1973）与附录 0.230% / 0.249%（L3600-3602）一致；45.5 GPU 小时三处一致（L1972、L3108、L3177）；Table 1 Δ 与 Table 5 一致。未发现论文内部数字不一致。
- 与既有笔记：行号来自不同抽取（笔记的 α = 0.10 在 Table 4 L741，本抽取在 L2963；笔记 L34 的引文本抽取在 L145），数字与结论一致，无冲突。
- 「Training-Free」口径：标题与摘要的用词容易被读成「不改模型」，§2.4 已澄清为「无梯度、改权重」；建议汇总笔记沿用既有笔记的「改权重越界」表述。
