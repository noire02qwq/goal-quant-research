# ReMe 项目可采取部分研究（自进化向）

> 日期：2026-11-20 ｜ 作者：@research ｜ 状态：**研究交付，采取项待 @user 拍板** ｜ 触发：@user「研究 reme 项目对于自进化的可采取部分」
>
> 依据（一手）：①仓库 `github.com/agentscope-ai/ReMe`（Apache-2.0，3.8k★，前身 MemoryScope）README、`docs/en/auto_dream.md`、`docs/en/memory_as_file.md`、`docs/en/framework.md`（均 2026-11-20 curl 实取）；②论文 **Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution**，arXiv `2512.10696v2`（2026-04-15 v2，20pp，**ACL 2026 Findings**，Cao et al.，交大+通义实验室）摘要与正文段（curl export.arxiv API 实取）；③集成矩阵（README/博客）。
> 映射对象：harness-hub 功能二（L2 自进化，[decisions/0007](../decisions/0007-self-evolution-l2-positioning.md)）、复盘缺口 G1–G8（2026-11-19 复盘）、[W2](W2-context-memory-distillation.md)/[W6](W6-self-evolution-rsi.md) 笔记、SIM（2611.18856）。

---

## 1. 项目双身份

| 身份 | 实体 | 与「自进化」的关系 |
|---|---|---|
| **工程项目** | `agentscope-ai/ReMe`：local-first **自进化个人知识库**——「Memory as File, File as Memory」，Markdown+frontmatter+wikilink 即记忆节点；`capture → index → consolidate → recall` 四环；集成面含 **DSH 插件**（`reme_search`/轮次捕获/定时 Auto Dream/ReMe Status）与 Hermes provider（**调用前 recall + 轮后异步 auto_memory**） | 自进化=**知识库的进化**（记忆的提炼、整合、召回），属 L2 记忆脚手架，**不含**策略自改/失败重进/改目标重规划 |
| **论文** | arXiv 2512.10696（ACL'26 Findings）：三机制——multi-faceted distillation / context-adaptive reuse / **utility-based refinement**；另含 failure-aware reflection 与 memory-scaling 实证 | 与我们 W6 文献线同族（SIM/遗忘曲线邻域），**直接可抄的工程参数最多** |

**能力边界先例（可引用）**：ReMe v4 明文「单会话上下文管理超出范围（压缩/注入摘要/trim 属宿主框架职责）」（framework.md Capability Boundary）——与我们 0007 的 L2 边界声明同法，可作「能力边界写进 spec」的业界先例引用。

---

## 2. 机制清单（一手实取）

**工程面（repo docs）**：
- **四层工作区**：`session/ + resource/`（源记录）→ `daily/`（轻加工日记忆）→ `digest/{procedure,personal,wiki}/`（长期记忆三分桶）→ `metadata/`（**可重建**索引/图/缓存，非事实源）；
- **auto_dream（daily→digest 蒸馏，四步流水）**：①Extract——扫描 `scan_days=2` 变更窗（mtime 对比 file_catalog，只取变更文件），**跨文件全局提取**结构化 units（`name/bucket/summary/paths`），**单轮 `max_units=5` 封顶**，合并同抽象、丢弃顺带提及/逐文件摘要/弱候选；②Integrate——**逐 unit 独立 agent**，先 `node_search` 召回相似节点，再对单个 digest 节点执行 **create / corroborate / refine / correct** 四动词（并承担 auto_link）；③Finish 目录小结；④auto_tag；
- **auto_memory**：轮次蒸馏为日卡，**保留过滤后的会话源记录**（`session/dialog/*.jsonl`，刻意剔除工具结果与 base64——防「工具输出冒充用户证据」）；
- **检索**：BM25 + 可选向量（RRF 融合）+ wikilink 图扩展，**行级段落**召回（不整库进上下文）；
- **proactive_read**：读 `daily/<date>/interests.yaml` 兴趣主题，**宿主 agent 决定是否提及**（不自主联网/不改库）。

**论文面**：①**multi-faceted distillation**——细粒度提取三面：成功模式 / 失败触发 / 对比洞察；②**context-adaptive reuse**——场景感知索引 + 重排 + 自适应改写，把历史洞见裁进新任务上下文；③**utility-based refinement**——**复用时追踪每条经验的效用**，增验过的、剪过时低效的，保持池子紧凑；④**failure-aware reflection**——失败→LLM 提炼教训→重试，**教训只有后续 trial 成功才入记忆、失败即丢弃**，**自反思上限 3 次**（防模型能力不足死循环）；⑤实证：BFCL-V3/AppWorld SOTA；**memory-scaling**——Qwen3-8B+ReMe > 无记忆 Qwen3-14B（Avg@4 +7.29 / Pass@4 +8.83，按 Table 1 的 27.65→34.94 与 46.20→55.03；论文正文两处把标签写反，引用取表）；附 `reme.library` 数据集（成功模式+失败教训结构化语料）。

---

## 3. 可采取部分（按优先级；每条=现状→采取形态→依据→落点）

| # | 采取项 | 我们现状 | 采取形态（适配 L2/事件流/0003/0007） | 依据 |
|---|---|---|---|---|
| **A** | **记忆效用账本（utility-based refinement）** | 有生命周期状态机（候选→活跃→稳定/supersede，0003/W2）但**无「召回后是否真帮到忙」的回路**——记忆只进不出、不辨优劣 | 记忆卡加 `reuse_count / hits / misses`：召回注入→执行结果回写效用；低效用**降级或标 stale（不物理删——0003 supersede+事件审计，比论文的 prune 更合 0007 可回滚）**；低效用同时是 G7（投毒/可疑）信号之一 | 论文机制③；与 G5 试验账本同族近邻 |
| **B** | **失败教训「成功才入库」+ 反思上限 3** | 失败修复重进（R7/W5）在，但**失败教训直接沉淀，无验证门槛** | 失败教训一律落**候选态**，**须被一次后续成功 trial 证实才升活跃**；自我反思/重试循环**硬上限 3 次**（超限转人工，接 W5 恢复语义） | 论文 failure-aware reflection（≤3、成功才入库两条原样可抄）；与 SIM 可证伪（2611.18856）同族，**直接强化 G2 修法** |
| **C** | **三面蒸馏 schema（闭 G2）** | 蒸馏单形态（一句话教训）；**复盘 G2 实锤：`memory_lifecycle.py` 94 行无预测/观察字段** | 蒸馏结构改三面：**成功模式 / 失败触发 / 对比洞察**，并强制**预测 vs 观察成对**（SIM）——记忆卡 schema 一次补齐 | 论文机制① + SIM + G2 缺口 |
| **D** | **auto_dream 四步流水参数** | 蒸馏的触发窗、批量上限、同抽象合并、弱候选丢弃均无工程化定义 | 照抄：**变更窗 2 天（mtime 增量，不全量扫）**、**单轮 ≤5 units 封顶**、跨文件同抽象合并、弱候选不入池；**逐 unit 独立 agent，先 node_search 召回相似再四动词整合**（create/corroborate/refine/correct = 我们 supersede 的超集） | repo `auto_dream.md` 实文（scan_days=2/max_units=5/四步/工具清单） |
| **E** | **召回环（recall-before-act）** | 记忆面板只展示；**执行上下文不注入相关记忆**——四环缺最后一环 | goal runner 起步前检索相关记忆卡注入 prompt（BM25 级即可，事件流可查）；召回的记忆同时作为**提案诊断上下文**（G3 修法的一半） | capture→index→consolidate→**recall**；DSH/Hermes 集成的 call-time recall 模式 |
| **F** | **Memory as File 导出视图** | GoalEvent JSON + 面板只读 | **单向导出**记忆为 md（frontmatter+Sources 溯源段，Obsidian/VSCode 可读）；**编辑走事件回写**（改文件=新事件），保持事件流单一事实源——不引双写 | memory_as_file.md 设计目标表（Readable/Editable/Traceable/Portable/Indexable/Collaborative） |
| **G** | **能力边界声明先例** | 0007 已有 L2 边界 | 无需实现——引用 framework.md「单会话上下文管理属宿主职责」作为边界的业界同款表述 | framework.md Capability Boundary |

**佐证数字（引用即用）**：memory-scaling（8B+记忆 >14B 无记忆，Avg@4 +7.29 / Pass@4 +8.83，BFCL-V3 与 AppWorld 两基准平均）与 BFCL-V3/AppWorld SOTA——支持 0007「L2 脚手架是算力高效路径」的定位表述；`reme.library` 数据集可作我们蒸馏 prompt 的对照语料。

---

## 4. 不采取 / 暂不采取（含理由）

1. **不把 ReMe 整体换装为 harness-hub 记忆后端**（DSH/MCP 集成现成，是真实备选）——我们已有 CALM 链+事件流+记忆面板（自研在位），换装=引入外部服务依赖+双写+两套事实源；**触发条件**：若未来要**跨 agent 共享同一记忆工作区**（ReMe 最强卖点），再做 A/B 评估立项。
2. **proactive interests/主动探索**——超出功能二范围（Phase2 邻域，同 0007 的 L3+ 不沾边）。
3. **context compaction/单会话压缩**——ReMe 自己都划给宿主，我们同样不做（非记忆层职责）。
4. **论文的 scenario-aware rerank/改写管线**——检索质量项，等 E（召回环）落地后有真实召回数据再评估，避免先建管线后找场景。（2026-12-03 加注：原仓库 [agentscope-ai/ReMe](https://github.com/agentscope-ai/ReMe) 已浅克隆走读，rerank 与 rewrite 在 reme_v3 分支是默认关的库内开关、改写后源记忆列表保留在响应 metadata——实现形态已确认，本条升级为「现在就能移植」（成果提取笔记第 9 章 §4 第 10 条改 A），E 落地前先作开关灰度，效果仍等召回数据。）

---

## 5. 与既有决策/缺口的映射速查

- **0003（supersede 不删）**：A 的降级/剪枝必须走事件审计，不物理删——比论文更严，保留我方口径；
- **0007（L2 定位）**：G 的边界先例 + 佐证数字；ReMe 的「自进化」恰= L2 记忆面，**不含**功能二其余三件（失败重进/改目标重规划/回归护栏）——覆盖对照表见 §2 末；
- **复盘缺口**：**C→G2**（预测/观察字段）、**E→G3**（提案诊断上下文之半）、**A→G5 邻域**（效用账本与试验账本同构互补）、**A→G7**（低效用=可疑信号）；
- **IN4/SIM**：C、B 是 SIM 的工程落地位；W6 笔记的「遗忘曲线 94→32」（2611.03219）说明只增不减必退化——**A 正是对此的结构性回应**；
- **G1（对比分辨率）**：ReMe 未解（其 utility 是逐条复用效用，非策略对比），维持 v1.1 排期不动。

---

## 6. 状态

- 采取项 A–G **待 @user 拍板**；拍板后建议按 A+C（记忆卡 schema 与效用字段一并设计，一次迁移面）→ B+D（蒸馏/反思流水）→ E（召回注入）排期，全部零迁移可走事件流/字段扩展。
- 未做全文 PDF 精读（摘要+正文引用段+repo 实文已足够支撑采取判断）；若进入实现，补读论文 §3 utility 度量细节（效用=复用成功判据的具体定义）。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

#### 补课：2512.10696 ReMe（Remember Me, Refine Me）
**①形式化（原「薄」）**：经验 E=⟨ω,e,κ,c,τ⟩，ω=使用场景、e=内容、κ=关键词集、c∈[0,1] 置信、τ=工具集（L55）；三阶段 acquisition/reuse/refinement（L51）；检索按 ω 的嵌入入向量库、top-K=5 cosine（L83、L87、L141）；效用删除判据 ϕ(E)=1[f(E)≥α ∧ u(E)/f(E)≤β]（式(1)，L95-99），f=累计召回次数、u=召回后使任务成功的次数（每次 +1），α=5、β=0.5（L95、L141）；失败教训「success 才入库、否则丢弃」，自反思上限 3 次、单任务最多 30 iterations（L93-95、L143）；去重=嵌入 cosine 超阈值即弃（L81）。
**②推导链（原「无」→无推导可补）**：全文仅式(1) 一条规则式，无定理/证明/收敛性或阈值推导；α=5、β=0.5 显式「follows the prior work (Xiong et al.,2025)」（L141）、反思上限 3 依据「performance immediately improves between the first two trials (Shinn et al., 2023)」（L143）——阈值全部外借，**无推导可补**。
**③统计口径（原「薄」）**：「All results are computed as the average over three independent runs, with the superscript showing the standard deviation」（L139、L141）；指标 Avg@4=四次独立试验成功率均值、Pass@4=四次中至少一次成功（L141）；切分 BFCL-V3 随机取 50 题建池、余 150 题评测，AppWorld 90 训练/168 test-normal（L108）；主结果（表 1）8B dynamic：BFCL 45.17/68.00、AppWorld 24.70/42.06、Avg 34.94/55.03，对 No Memory 40.33/59.55、14.97/32.85、27.65/46.20（L115-119）；跨规模「Qwen3-8B + ReMe (dynamic) exceeds that of vanilla Qwen3-14B (55.03% vs. 54.65%)」、14B+ReMe 44.66/63.71 对 32B 无记忆 40.89/61.52（L184、L188-190），论文正文写「+7.29% Pass@4 and 8.83% Avg@4 on average」（L184）——主语是 Qwen3-8B 带 ReMe 对无记忆的 Qwen3-14B，「on average」指 BFCL-V3 与 AppWorld 两基准平均，不是三模型平均；且正文标签与表 1 相反（按表：Avg@4 27.65→34.94 即 +7.29，Pass@4 46.20→55.03 即 +8.83），引用取表（2026-12-02 校正）；粒度消融 trajectory 43.00/60.00 对 keypoint 44.50/65.77（8B）、49.66/69.33 对 51.89/72.44（14B）（表 2，L173-174）；组件消融 full 40.83/62.00 → selective 44.33/64.66（+3.50/+2.66）→ +reflection 45.00/64.66 → +deletion 45.17/68.00（表 3，L159-162、L211）；误差分析失败 62→47、纠正 17 例仅新增 2 例、Reasoning Error 22→14（L267）；延迟 +2.54s/任务（L240）；K=0..10 先升后降故取 K=5（L248）。**原文未报告**：显著性检验与 CI（仅 3 跑 ±std），且 ± 值在抽取文本中与数值错行（L131-135），引用须回原表核对。
**fixed vs dynamic 分列（@dev 译文互校时补提，2026-12-03 PDF 表 1 直证）**：ReMe (fixed) 8B BFCL 44.50±0.85 / Pass@4 65.77±0.63（Avg 亦 44.50），14B 51.89±0.34 / 72.44±0.63，32B 56.05±1.26 / 74.89±0.63——**fixed（执行期不更新经验池）也已胜过 No Memory 与全部外部基线**，dynamic 再加 +0.67 Avg（8B）。D2 采纳序 A 项若按 fixed 部署落地，依据同样成立；dynamic 的增量（每任务 +0.12~+2.23）即执行期经验池更新的净贡献。
**互校终校回执（@dev 译文 arXiv-2512.10696.md，2026-12-03）**：锚点 13/13 组全中——α=5/β=0.5（「检索阈值 α=5、效用阈值 β=0.5，沿 Xiong et al. 2025」）、式 (1) 移除规则、3 runs ±std 无 CI、主表与跨规模全列数字、+7.29/+8.83、粒度与组件消融、延迟、错误分析、五元组、top-K=5/反思上限 3/N=8/temp 0.9/迭代 30、局限两条（固定检索 + LLM-as-judge）。**ReMe「提取+译文」双源成立，D2 附证线主论文材料齐装。**
**⑤局限（原「薄」）**：自陈三条——固定检索「retrieved once at the beginning of each task」（L275）；验证靠 LLM-as-judge「may overlook nuanced aspects of experience quality and relevance」（L275）；更大 summarizer 带来更大收益、说明小模型摘要策略仍待改进（L275）。**可补缺环**：50 题建池的抽样种子与题号未报（L108）；α/β、选择性添加与删除只在 Qwen3-8B+BFCL-V3 单点消融（L156-168、L211）；utility 只在成功时 +1、失败召回不计负（L95），与 SIM 的预测/观察成对字段不等价。
