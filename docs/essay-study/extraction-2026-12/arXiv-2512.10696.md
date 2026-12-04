# Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution（arXiv 2512.10696）——成果提取与三档适用性

> 日期：2026-12-02 ｜ 作者：Claude Code 会话子代理提取，主代理核验结构与数字锚点（逐条依据行号未复核）｜ 来源：[arXiv 2512.10696](https://arxiv.org/abs/2512.10696) ｜ 本地：docs/papers/arXiv-2512.10696.pdf ｜ 译文：无
>
> 阅读范围：全文（20 页；正文 §1–§5 与 Limitations 全读；附录 A–E 全读，含 Table 7–15 与六张提示词模板；参考文献跳过）。补充材料（开源仓库）不在 PDF 内，未读。行号为 `pdftotext -enc UTF-8` 全局行号（CONVENTIONS §3.x）。
> 修订联动（2026-12-02）：§5、§6 指出的既有笔记与决策记录的出入，已直接修入对应文件；逐条处理见汇总笔记 §4.4。
> 仓库走读（2026-12-03）：原仓库 [agentscope-ai/ReMe](https://github.com/agentscope-ai/ReMe) 已浅克隆到本地 oss-repos/ReMe（CONVENTIONS §2，gitignore 不入库）。论文流水线在 reme_v3 分支的 `reme/extension/procedural_memory/`（summary 三路蒸馏 + retrieve 六算子）完整存在；main 分支（b1ec7bf，2026-12-02）已转型为文件原生记忆库（Markdown + BM25/RRF 混合检索），论文管线不在 main。§4 的四条 B 类按仓库实现逐条再判定，要点见 §5。

## 1. 一句话定位

ReMe 是一个完全不训练模型的程序性记忆闭环：用 LLM 从成功/失败轨迹对里蒸馏「关键点级」经验（带「何时使用」字段做索引），新任务按余弦相似度取 Top-5 并可选重排、改写后注入上下文；运行时只把成功轨迹蒸馏入池、失败轨迹先反思重试（上限 3 次）成功后才入库，并按「被检索 ≥ α 次且平均效用 ≤ β」删旧。在 BFCL-V3 与 AppWorld 上，Qwen3-8B 加 ReMe 的平均 Pass@4 超过无记忆的 Qwen3-14B。

## 2. 方法（详细）

### 2.1 要解决的问题

现有程序性记忆多为「被动累积」范式：把记忆当只增不删的静态档案（L21-23、L74-80）。具体三个毛病：轨迹级经验太粗，夹带无关信息，agent 抓不住核心逻辑；取回的经验不做适配直接用，场景稍偏就失效；没有更新策略，记忆池退化成有效洞察与有毒噪声的混合物（L144-149）。论文提出理想记忆系统的三条标准：高质量抽取、任务落地的利用、渐进优化（L65-73）。

### 2.2 框架与流程

三个交替阶段：经验获取、经验复用、经验精炼（L241-250；图 2，L368-370）。

**经验记录结构**：每条经验 E = ⟨ω, e, κ, c, τ⟩，ω 是「何时使用」的场景描述，e 是经验正文，κ 是关键词集合，c ∈ [0, 1] 是置信度，τ 是用到的工具（L258-263）。

**阶段一：经验获取**（L264-391、L1622-1641）

1. 轨迹采集：执行器 LLMexecute 在训练任务上运行，每个任务查询采样 N = 8 条（temperature 0.9），目的是拿到多样的成功/失败对（L264-268、L674-675）。同任务的 8 条按奖励排序，只留最高分与最低分两条进入后续分析（L1624-1627）。
2. 三路蒸馏，由摘要器 LLMsumm 做（实验中 LLMsumm = LLMexecute，L673-674）：
   - 成功模式识别：成功定义为得分超过阈值 1.0，让 LLM 指出促成成功的关键点（L1628-1630；Table 10，L1872-1910）。
   - 失败分析：让 LLM 定位导致次优结果的「最早关键步骤」（L1631-1634；Table 11，L1912-1950）。
   - 比较洞察：两条轨迹存在奖励差距时，让 LLM 说明哪个具体决策区分了高分与低分（L1635-1638；Table 12，L1952-1990）。
   三张模板的输出都是 JSON：when_to_use、task_query、generalized_query、experience、tags、confidence、tools_used，每次生成 1–3 条。
3. 验证：LLM-as-a-Judge 按 actionability、accuracy、relevance、clarity、uniqueness 五项打分，分数低于 0.3 或有根本性问题的判为无效（L379-382；Table 13，L1992-2019）。
4. 去重：新经验编码成向量，与池内经验算余弦相似度，超过预设阈值的当作冗余丢弃（阈值未给）（L383-387）。
5. 索引：按「何时使用」字段 ω 的 embedding 建索引，存向量库（L389-390）；实验用 Qwen3-Embedding 与 Elasticsearch（L399、L1789-1791），另一处写 text-embedding-v4、维度 1024（L658）。

**阶段二：经验复用**（L396-420、L1643-1649、L1788-1796）

- 用当前任务查询 q_new 对 ω 的 embedding 做余弦相似度，取 Top-K（K = 5）（式(2)，L1647；式(3)，L1792-1796；L660）。
- 可选 LLMrerank：按当前任务的上下文、约束、目标重排候选（Table 14，L2021-2043）。
- 可选改写模块：把多条经验的原上下文改写成一段针对当前任务的统一指导，输入包括当前查询与当前轨迹（Table 15，L2045-2079）。
- 为公平比较，所有方法都只在每个任务开始时检索一次（L654-655）。

**阶段三：经验精炼**（L425-471）

- 选择性添加：对比「全量添加」（所有新轨迹都蒸馏）与「选择性添加」（只有成功轨迹蒸馏入池）。实时执行中单条失败轨迹上下文不足，蒸馏出的经验容易误导，所以选后者（L430-442）。
- 失败感知反思：任务失败后 LLMsumm 分析失败、提取改进点，LLMexecute 据此开新一次尝试；该次成功则把教训并入记忆，否则丢弃；自我反思上限 3 次（L443-451、L665-667）。
- 效用删除：每条经验记录累计被检索次数 f 与历史效用 u，被检索后任务成功则 u 加 1；当 f(E) ≥ α 且 u(E)/f(E) ≤ β 时删除（式(1)，L456-468）；α = 5，β = 0.5，取自先前工作（Xiong et al., 2025）（L662-664）。
- ReMe (fixed) 与 ReMe (dynamic) 的区别只在执行过程中是否动态更新记忆池（L660-662）。

**谁来做**：轨迹采集、三路蒸馏、验证、重排、改写、反思都是 LLM API 推理；去重与索引用现成 embedding 模型；效用计数与删除是程序化统计账本。

### 2.3 关键公式与算法

- 删除规则（式(1)，L461-467）：φ_remove(E) = 1 若 u(E)/f(E) ≤ β 且 f(E) ≥ α，否则 0。含义是「经常被取回却很少伴随成功」才删，取回次数不够不删。
- 检索（式(2)，L1647）：E_r = arg topk[sim_cos(E_i, q_new)]。
- 相似度（式(3)，L1792-1796）：sim_cos(E, q_new) = ϕ(ω)·ϕ(q_new) / (∥ϕ(ω)∥ ∥ϕ(q_new)∥)，ϕ 为 Qwen3-Embedding。
- 没有其他可学习参数或训练目标。

### 2.4 是否涉及训练模型

无。backbone 用 Qwen3-Instruct 8B/14B/32B，未微调（L673、L1569-1571）；embedding 用现成的 Qwen3-Embedding 或 text-embedding-v4（L399、L658、L1789-1790）；重排器是 LLM 推理而不是训练出来的 reranker（L401-407）。论文声称的「自进化」全部发生在记忆池的内容与生命周期上，模型权重不动。

## 3. 成果（详细）

### 3.1 实验设置

- 基准：BFCL-V3 的 base multi-turn 类别随机取 50 个任务建初始经验池，其余 150 个做评测（L482-485）；AppWorld 用 90 个训练任务获取经验，168 个 test-normal 任务评测（L485-487）。附录 D.2 另在 BFCL-V3 的 Missing Parameters、Missing Functions、Long Context 三类共 600 个任务上评测（L1830-1836）。
- 指标：Avg@4（4 次独立尝试的平均成功率）与 Pass@4（4 次中至少 1 次成功的概率）（L489-494、L643-644）。AppWorld 报 Task Goal Completion（L1469-1477）。
- 统计口径：3 次独立运行取均值并给标准差（L645-647、L639-641），无显著性检验。
- 基线：No Memory、A-Mem（用开源代码复现，改提示词抽取程序性记忆）、LangMem 的 episodic memory（L648-656、L1482-1488、L1560-1564）。所有方法都只在任务开始检索一次，且只在成功轨迹出现时触发记忆添加（L654-655）。
- 其他设置：BFCL-V3 开 Qwen3 thinking 模式，AppWorld 关（L1573）；单任务最多 30 轮迭代（L668）。
- 泛化性：另测 GPT-4.1、o4-mini、Qwen3-Max-Preview、Kimi-K2-Thinking、DeepSeek-V3.2、GLM-4.7（L1575-1577）。

### 3.2 主要结果

Table 1（L507-637）：

- Qwen3-8B：BFCL-V3 Avg@4 从 40.33 到 ReMe (dynamic) 45.17，Pass@4 从 59.55 到 68.00；AppWorld Avg@4 从 14.97 到 24.70，Pass@4 从 32.85 到 42.06；两基准平均 Avg@4 27.65 → 34.94，Pass@4 46.20 → 55.03（L515-549）。
- Qwen3-14B：平均 Avg@4 35.62 → 44.66，Pass@4 54.65 → 63.71（L559-593）。
- Qwen3-32B：平均 Avg@4 40.89 → 49.10，Pass@4 61.52 → 69.97（L603-637）。
- 基线 A-Mem 与 LangMem 在 Qwen3-32B 的 AppWorld 上反而低于 No Memory（24.55、28.13 对 27.23）（L615-619）。
- 记忆缩放效应：Qwen3-8B + ReMe (dynamic) 的平均 Pass@4 55.03 高于无记忆 Qwen3-14B 的 54.65（L821-823）；Qwen3-14B + ReMe (dynamic) 的平均 Avg@4 44.66、Pass@4 63.71 高于无记忆 Qwen3-32B 的 40.89、61.52（L824-827）。注意 8B 对 14B 只在 Pass@4 上成立，Avg@4 是 34.94 对 35.62，并不占优；摘要的表述「outperforms larger, memoryless Qwen3-14B」（L32-33）比正文宽。
- dynamic 在三个尺寸、两个基准上都高于 fixed（L829-830）；AppWorld 上的 dynamic 增量（如 8B 的 17.06 → 24.70）远大于 BFCL-V3（44.50 → 45.17），论文没有解释这个差距（L527-537）。
- 其他六个 backbone 上 ReMe (dynamic) 相对 No Memory 的 Avg@4 增幅为 +2.00 到 +8.83 个百分点（Table 7，L1580-1613；图 3，L685-721）。
- 在 BFCL-V3 另外三类 600 个任务上（用 50 个 base 任务建的池）：Overall Pass@4 37.78 → 43.02，Missing Parameters 31.00 → 38.50，Missing Functions 19.00 → 21.50，Long Context 47.00 → 52.00（Table 8，L1676-1725）。

### 3.3 消融与关键发现

- 抽取粒度（Table 2，L761-807；ReMe fixed）：关键点级优于轨迹级。Qwen3-8B BFCL-V3 Avg@4 44.50 对 43.00（No Memory 40.33），Pass@4 65.77 对 60.00；Qwen3-14B Avg@4 51.89 对 49.66，Pass@4 72.44 对 69.33。
- 组件消融（Table 3，L723-759；Qwen3-8B BFCL-V3）：全量添加 40.83 / 62.00；选择性添加 44.33 / 64.66（+3.50 Avg@4、+2.66 Pass@4，L983）；再加失败感知反思 45.00 / 64.66；再加效用删除 45.17 / 68.00（L746-754）。反思只抬 Avg@4，删除只抬 Pass@4。
- 重排与改写（Table 4，L768-839；Qwen3-8B 关思考模式、BFCL-V3）：No Memory 24.41 / 28.50；ReMe 无重排无改写 27.17 / 34.66；只重排 28.91 / 36.67；只改写 28.67 / 37.33；两者都有 29.00 / 40.67（L772-802）。
- 检索键（Figure 4，L900-901；Table 9，L1727-1786）：四种键中「何时使用」在 8B 与 14B 上最好（8B Avg@4 44.50 对 task query 44.00、generalized query 42.50、关键词 44.22）；但在 Qwen3-32B 的 Avg@4 上关键词 56.89 高于「何时使用」56.05（L1769-1782），论文只说「最高或接近最高」（L1853-1855）。
- 摘要器能力（Table 5，L911-920；固定 LLMexecute = Qwen3-8B）：LLMsumm 换成 14B、32B，Avg@4 增量 +1.83 → +3.33，Pass@4 增量 +0.23 → +2.23。
- 检索数量（Figure 5，L950-975）：K 从 0 到 10，先升后饱和，再多的会因噪声下降，故取 K = 5（L1050-1056）。
- 开销（Table 6，L1033-1038）：AppWorld 每任务平均推理延迟 21.42 s → 23.96 s（+2.54 s）。只报延迟，不报 token。
- 错误分析（Figure 6，L1061-1108；Qwen3-8B BFCL-V3）：失败任务 62 → 47，修正 17 个基线独有错误、新引入 2 个；Reasoning Error 22 → 14。

### 3.4 局限与不可复现处

- 论文自陈（L1124-1136）：检索固定在任务开头一次；验证主要靠 LLM-as-judge，可能漏掉细微的质量问题；更强的摘要器带来更大增益，小模型摘要策略待改进。
- 效用归因是相关而非因果：top-5 一次取回，任务成功时被取回的经验都记 u + 1（L456-458 的措辞），u/f 实际是「取回该经验的任务成功率」，受任务难度混杂；论文没有说明是否做单条归因。
- 成功定义依赖基准评分器（BFCL 得分阈值 1.0，L1628），比较洞察依赖 N = 8 采样与奖励排序；没有标量奖励的域无法直接套用。
- 去重相似度阈值、改写与重排在 16KB 级预算中的 token 分配都没有给；开销只给延迟。
- 精炼消融只在 Qwen3-8B 的 BFCL-V3 上做（L862-863），而 dynamic 收益最大的 AppWorld 没有组件消融。
- 数字问题：正文两处把增益标签写反。摘要与 §4.2 写「Avg@4 提升 8.83%、Pass@4 提升 7.29%」（L173-174、L811-812），但 Table 1 的 Avg 列是 Avg@4 27.65 → 34.94（+7.29）、Pass@4 46.20 → 55.03（+8.83）。以表为准。
- Table 2 中 Qwen3-14B 关键点级 Avg@4 的下标写作 +4.23（L766），按 No Memory 48.66 算应为 +3.23，其余下标均能对上；未核图，疑为字形或笔误。
- 基线也采用「只在成功时添加」（L654-655），所以 Table 3 中「全量添加」的对照只在 ReMe 内部成立。

## 4. 三档适用性

| # | 成果点 | 档位 | 说明 | 依据 |
| --- | --- | --- | --- | --- |
| 1 | 经验记录五元组 ⟨ω, e, κ, c, τ⟩，以「何时使用」ω 作主检索键 | A | 数据结构加提示词模板。三张蒸馏模板都强制输出 when_to_use 与 generalized_query，可直接作为经验卡的字段；消融显示 LLM 生成的场景键在 8B/14B 上优于原始查询与关键词。检索可先用现有关键词/全文检索，向量检索可选 | L258-263；Table 10–12，L1872-1990；Table 9，L1727-1786 |
| 2 | 选择性添加规则：运行时只蒸馏成功轨迹入池 | A | 入库规则，与 brief-plan §5.4「晋升须过可计算 gate」同向。论文的「成功」是基准评分器，本域要换成报告门通过 | L430-442；Table 3，L746-754 |
| 3 | 失败感知反思：失败后先反思再重试，重试成功才把教训入库，上限 3 次 | A | 流程控制（重试上限）加入库规则；论文把上限 3 的理由引到 Reflexion（L665-667）。「教训被后续成功证实才入库」正是 BRIEF 举的 A 类例子 | L443-451 |
| 4 | 效用删除规则：f ≥ α 且 u/f ≤ β 则移除 | A | 统计账本加生命周期迁移；按 0003 不物理删除，落地为 SUPERSEDED/ARCHIVED 状态加原因。α = 5、β = 0.5 可作起始参数并注明出处 | 式(1)，L461-468；L662-664 |
| 5 | 每条经验的检索计数 f 与效用计数 u 作审计字段；每任务只在开头检索一次 | A | 记忆命中账本的字段口径，与 0003 的 hits/misses 同构，补上「取回后任务是否过门」 | L452-458；L654-655 |
| 6 | 三路蒸馏提示词（成功模式、失败分析、比较洞察）与关键点级粒度 | A | 提示词模板，LLM 只做 API 推理；粒度消融支持「蒸馏关键点而不是整条轨迹」。失败分析「定位最早的关键错误步骤」可直接用于 Run 收尾蒸馏 | Table 10–11，L1872-1950；Table 2，L761-807 |
| 7 | LLM-as-a-Judge 验证模板（五项标准，分数低于 0.3 判无效） | A | 机制上是提示词加程序阈值，可作入库前的「格式与可执行性」预检；但项目对 LLM 自评持保留，落地时验证层级应低于报告门与人工审批，不作为晋升主 gate | Table 13，L1992-2019；L1130-1133 |
| 8 | 摘要器与执行器解耦，可用更强模型做摘要 | A | 纯配置项。Table 5 显示摘要器换强模型有小幅增益；但这是 BFCL 单点结果，不作承诺 | Table 5，L911-920；L1046-1049 |
| 9 | 按 ω 的 embedding 建索引、Top-K 检索 | A | 原仓库已作参考实现（2026-12-03 走读，reme_v3 分支）：memory_retrieval.py 的 `vector_store.search(limit=top_k)`，top_k 默认 5、threshold_score 默认不启用；向量内容就是 when_to_use（memory_node.to_vector_node 的注释明示），与式(2)(3) 一致；向量库 Chroma，默认 embedding 为 text-embedding-v4（reme_v3 reme/config/cli.yaml，1024 维同论文 L658）。此前归 B 的三个前置：选模型由仓库默认解决；标定 K 降为落地后调优（Figure 5 平台期加仓库默认 5）；中文量化域检索效果属有效性验证——按汇总笔记 §4.1 的既定原则，A 类不要求先有本域效果证明。相似度阈值类开关（检索阈值、去重默认 0.5）v1 不作门启用，启用时用仓库默认并标注出处 | 式(2)–(3)，L1647、L1792-1796；L1050-1056；仓库 reme_v3: reme/extension/procedural_memory/retrieve/memory_retrieval.py、reme/core/schema/memory_node.py |
| 10 | LLM 重排与改写（多条经验合成一段任务指导） | A | 参考实现确认两者是库内开关：rerank_memory.py 的 enable_llm_rerank（默认关，提示词返回 ranked_indices）与 rewrite_memory.py 的 enable_llm_rewrite（默认关，输出单条 rewritten_context）。此前归 B 的三样都有落法——溯源：响应 metadata 同步保留源 memory_list，列表级映射现成，落审计即可；预算：rewritten_context 是单字符串，在 16KB 协议内加 token 上限、超限回退为格式化原始列表，属程序化约束；本域迁移验证后置为有效性测评。v1 建议先只上检索注入，重排与改写按 Table 4 的证据作开关灰度 | Table 14–15，L2021-2079；Table 4，L768-839；仓库 reme_v3: reme/extension/procedural_memory/retrieve/rerank_memory.py、retrieve/rewrite_memory.py |
| 11 | 比较洞察生成（N = 8 采样、取最高最低分对照） | B | 参考实现里机制最全的一块：comparative_extraction.py 有 soft（同任务最高分对最低分轨迹）与 hard（成功/失败步骤对，embedding 相似度大于 0.5 才配对）两档，提示词齐备。缺的收窄为三样域定义：对照跑从哪来（0008 的 trial 账本可供给，口径未定）、比较「分」用哪条回测指标（收益、夏普还是门分）、N 次独立生成跑的预算。仓库不解决这三样。另：N=8 采样在评测 harness（num_trials 参数）不在库内 | L1622-1638；仓库 reme_v3: reme/extension/procedural_memory/summary/comparative_extraction.py、summary/comparative_extraction.yaml |
| 12 | 动态精炼（运行中持续增删）优于固定池；小模型加记忆可追平大一号模型 | B | 仍是实证结论，不是机制；要在本域建评测集（重复任务、对照 No Memory）复现后才能作为成本决策依据。注意 8B 对 14B 只在 Pass@4 上成立。补：仓库 benchmark/ 有论文同款评测脚手架（reme_v3: benchmark/bfcl 与 benchmark/appworld 含检索注入、记忆写入与打分回填），可作建本域评测的确定参照 | L821-830；L1124-1136；仓库 reme_v3: benchmark/bfcl/ |

计数：A 类 10 条（1–10），B 类 2 条（11–12），C 类 0 条。

## 5. 与项目既有设计/结论的关系

- **仓库走读与 B 类再判定（2026-12-03）**：论文流水线的对应实现全部在 reme_v3 分支——summary/（trajectory_preprocess 的 success_threshold 默认 1.0；success/failure/comparative 三路提示词；memory_validation；memory_deduplication 相似度默认 0.5）与 retrieve/（build_query、memory_retrieval 的 top_k 默认 5、rerank_memory、rewrite_memory、memory_deletion 按 freq/utility 阈值删）。五个要点：①向量内容就是 when_to_use（to_vector_node 明示「When when_to_use is set, use it as vector content」）；②重排与改写是默认关的开关；③改写后源 memory_list 保留在响应 metadata；④N=8 采样在评测 harness 不在库；⑤main 分支（b1ec7bf）已转向文件原生记忆加 RRF 混合检索（BM25 + 向量，search 默认 limit 5、vector_weight 0.7，embedding 可插拔 dashscope/openai/gemini/ollama）。据此 §4 的第 9、10 条改 A，第 11、12 条留 B 并收窄缺口。
- **既有笔记（ReMe-adoptables）的采纳结论与本提取一致**：笔记 §3 的 A（效用账本）对应本表 4、5；B（失败教训成功才入库、反思上限 3）对应本表 3；C（三面蒸馏 schema）对应本表 6；笔记 §4 第 4 条把重排/改写管线列为「等召回环落地、有真实召回数据再评估」，2026-12-03 仓库走读后本表 10 改 A（参考实现确认后只剩程序化工作），笔记同步加注。本提取补的是三档拆分与提示词模板的行号锚点。
- **笔记 §6 悬置的「效用度量细节」已可回答**：效用 u 是「每次取回后任务成功则 +1」（L456-458），不是逐条归因；取回一次 Top-5、任务成功，被取回的经验大概率都记一次效用。笔记补课批已指出「失败召回不计负」，本提取补充它还受任务难度混杂。落地时沿用 0003 的 hits/misses 账本，比论文多记一次失败。
- **笔记里的佐证数字要修两处**：一是标签顺序。笔记 §2 与 §3 末写「Avg@4 +8.83% / Pass@4 +7.29%」，沿用论文正文；按 Table 1 应为 Avg@4 +7.29（27.65 → 34.94）、Pass@4 +8.83（46.20 → 55.03）。二是补课批把这两个数解释为「三模型平均」；按 Table 1 算三模型平均约为 Avg@4 +8.2、Pass@4 +8.8，对不上，而论文原句主语是 Qwen3-8B、「on average」指两基准平均（L811-812）。建议笔记改为「Qwen3-8B 两基准平均」。另外 8B 对 14B 只在 Pass@4 上成立，Avg@4 是 34.94 对 35.62，用来佐证 0007「L2 是算力高效路径」时要带这个限定。
- **与 0003（记忆蒸馏）**：ReMe 的删除规则是可计算判据（计数加阈值），符合「晋升与退出不靠 LLM 拍板」；落地时「删除」改为 0003 的 SUPERSEDED/ARCHIVED 迁移加审计事件，不物理删，与笔记 §5 的口径一致。ReMe 的失败教训「后续 trial 成功才入库」与 0003 的 SEPM reproduction gate 同构，但 ReMe 只对失败教训要求复现，成功轨迹一次即入库；落地时成功侧仍走 0003 双 gate，不因 ReMe 放宽。
- **与 brief-plan §5.4 的经验卡格式**：现行格式是 HaMo 三元组（目标 / 初始条件 / 策略级大纲），ReMe 用「何时使用」ω 做检索键并消融证明优于原始查询。两者不冲突，但字段怎么合需要定：把 ω 并入「初始条件」，还是另立检索键字段。这是设计决定，本提取不建议默认改。
- **与 0007（L2 定位）**：ReMe 的进化面全部在记忆池内容与生命周期，不训练、不改判据，定位兼容。它的 LLM-as-a-Judge 验证属 learned judge 一级，按项目验证层级应低于报告门与人工审批，只能做入库前预检。
- **LLM 自评保留**：ReMe 的三路蒸馏与验证全靠 LLM 自评生成与打分，论文自陈这是局限（L1130-1133）。本提取把这些模板归 A，前提是它们产出的只是「候选态」经验，晋升仍由程序门决定。

## 6. 存疑与缺口

- 开源仓库与 `reme.library` 已走读（2026-12-03）：reme_v3 分支承载论文流水线；main（b1ec7bf）是重构后的文件原生记忆库。既有笔记的工程面参数在 main 的 reme/config/default.yaml 得到确认（auto_dream 存在，scan_days = 2、max_units = 5）。
- 去重的相似度阈值论文未给（L383-387），仓库默认 0.5（reme_v3 memory_deduplication.py）。embedding 两处写法（Qwen3-Embedding，L399、L1789-1790；text-embedding-v4，L658）是两套配置，仓库默认后者（reme_v3 reme/config/cli.yaml）。
- Table 2 中 Qwen3-14B 关键点级 Avg@4 下标 +4.23 与按 No Memory 计算的 +3.23 不符（L766），未核图。
- 正文增益标签与 Table 1 相反（L173-174、L811-812），见 §3.4；既有笔记沿用了正文口径。
- 检索键消融在 Qwen3-32B 的 Avg@4 上「何时使用」不是最优（L1769-1782），论文措辞为「最高或接近最高」。
- dynamic 相对 fixed 的增量在 AppWorld 远大于 BFCL-V3，论文未解释，也没有 AppWorld 的组件消融。
- 既有笔记补课批的行号来自另一份抽取文本（curl 版），与本提取的 pdftotext 行号不同；补课批说「± 值与数值错行」，本 pdftotext 输出里 ± 与数值同行，可直接引用。
