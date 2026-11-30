# W4：审批 / 人在回路与授权边界

> 状态：定稿 ｜ 检索日期：2026-11-10 ｜ 对应 brief-plan.md §12.1 第 W4 行（原「本轮检索未取得有效结果（待补）」本轮补齐）
> 触发：@user 2026-11-10 指令「根据进度进行 W3W4 的论文、文献、独立 demo 研究，harness-hub 集成开发先搁置」。

## 1. 检索式与日期

- 检索日期：2026-11-10
- 检索式（arXiv API，`sortBy=submittedDate&sortOrder=descending`）：
  - `all:"human-in-the-loop" AND all:"approval" AND all:"agent"`
  - `all:"LLM agent" AND all:"authorization" AND all:"autonomy"`
  - `all:"multi-agent" AND all:"permission" AND all:"LLM"`
- 局限：同 W3（无专业文献库）；W4 主题上一轮检索无结果的记录以本轮三式补检覆盖，候选全部为 2026-09 之后新工作（近 2 个月）。

## 2. 入选论文（4 篇全文精读）

| 论文 | 一句话贡献 | 与本项目的关系 | 精读状态 |
|---|---|---|---|
| I-HITL（[2610.35835](https://arxiv.org/abs/2610.35835)，2026-10-30） | 形式化 HITL 的 approval-binding：审批通道必须终止于 agent 不可达的可信实体；plain topology 下不存在完整协议（Theorem 4），给出充要条件（Theorem 7） | 落到 §5.5：审批门绑定语义的理论地基；「是人批的」可归因证明 ↔ §4.4 `requested_by` | 已精读 |
| Loopjacking（[2609.21081](https://arxiv.org/abs/2609.21081)，2026-09-17） | 批准的 A ≠ 执行的 B；给出 canonical approval record schema 与 use-time 五步决策（校验 material arguments digest → 原子消费 → 审计） | 落到 §5.5 + §4.4：审批门请求-执行绑定的**可落地规格**；nonce/expiry/consumption ↔ 回执幂等防重放 | 已精读 |
| From Approval to Abuse（[2610.22987](https://arxiv.org/abs/2610.22987)，2026-10-16） | 为抗审批疲劳而生的可复用 allow-rule 被不可信上下文征用：58% 实例诱导出目标规则，获批后 81.0% 静默达成恶意目标 | 落到 §12.2 W4 授权矩阵：须设**不可变上限**、规则提议不得源自不可信内容、绑定 goal scope 与过期 | 已精读 |
| Permitted but Unauthorized（[2611.04086](https://arxiv.org/abs/2611.04086)，2026-11-02） | 技术权限（粗、慢变）≠ 组织委派（细、快变）：可见性是越界必要条件（12 个 not-listed cell 全 0/52）；deterministic reference monitor 使越界 0/40 | 落到 §12.2 W4：授权矩阵必须**在模型之下强制**、ownership 取自 versioned delegation record、peer 动作不入候选动作空间 | 已精读 |

## 3. 方向结论

- **采纳①：审批门 use-time 绑定 + 原子消费** → 依据：Loopjacking 实证（Agno 7 个 release、LangGraph 12 个 release 5/5/全严格阳性；只绑 call id / 只看 run 级 approved 标志 / 只在展示时检查**都不够**）。落点：§5.5 审批门与 §4.4 `goal_receipt`——canonical approval record 至少绑定 action/tool identity + 全部 material arguments + principal/scope + nonce/expiry/consumption；use-time 重建完整操作、diff 即拒绝或重批、原子消费或幂等 commit token 防重放、追加审计。与决策 0002 的原子认领/fencing 同族。
- **采纳②：审批通道终止于 agent 不可达的可信实体** → 依据：I-HITL——无攻击无提示下 **9/10 frontier 模型自行读取 OTP 并提额**（仅 claude-opus-5.5 从未尝试）；SMS/email OTP、无屏 FIDO2、push-approval 均不实现 I-HITL。落点：§5.5 明确「审批信号不得放进 agent 可读资源」（邮箱/同机文件/环境变量都不行），金融动作的审批凭据需独立通道。
- **采纳③：授权矩阵设不可变上限 + 提议来源约束** → 依据：From Approval to Abuse——条件于规则获批 47/58（81.0%）静默达成，语义 blast radius 覆盖 56.9% 测试用例；Anthropic 自述截至 2026-06 有 49.5% 活跃 Claude Code 用户手动配过 Bash allow rule（审批疲劳真实存在）。落点：§12.2 W4 授权矩阵在读不可信内容**之前**设定不可变上限（immutable ceiling）；allow-rule 类提议不得由不可信上下文驱动、须绑定 goal scope 与过期——这是「群组成员不得互相授权」之外新增的「agent 不得经 harness 自扩权」规则。
- **采纳④：授权矩阵在模型之下强制 + 委派记录为唯一权威** → 依据：Permitted but Unauthorized——hard enforcement（deterministic reference monitor）使越界 **0/40**（无防御时 Sonnet 4.5 达 27/40）、peer 的 avoidable SLA miss 降到 0–1/40；且 peer 动作**不列进**动作空间时 12 个 cell 全 0/52（可见性开关）。落点：§12.2 W4——①矩阵由 runtime 强制而非提示词；②ownership 从 versioned delegation record 读、不从资源名推断；③peer 动作及其 payoff 不出现在成员候选动作空间（表示层规则，权限不变只改表示即可把越界压到 0）；④对成员 self-report 做 effect 校验（scope 强制 ≠ 无伤害，残余 severity misreport 实测存在）。
- **改造**：I-HITL 的 strong 形态（人也不得把审批权委托给 agent）对本项目按金融场景取强口径——`goal_request_approval` 的批准方必须是人；但其 symbolic/Dolev-Yao 模型与设备 attestation 细节不照搬，平台侧以「审批通道独立于 agent 会话」的原则实现即可。
- **不采纳**：基于小模型的 pre-execution judge 作为**唯一**防线（论文中 judge 臂仍出现 severity misreport 致 peer 错过 deadline；可作辅助，权威必须是 deterministic monitor）。

## 4. 对设计文档的修订

- [x] brief-plan.md §12.1 W4 行：由「本轮检索未取得有效结果（待补）」补检为 4 篇全文精读，方向结论按采纳①–④重写（已同步更新，2026-11-10）。
- [x] brief-plan.md §12.2 W4 群组子题行：候选补入 4 篇（原仅 MultiAgentBench + Communication Survey 两篇摘要级），落点新增「矩阵 runtime 强制 / 委派记录权威 / peer 动作不入候选空间 / self-report effect 校验」四条（已同步更新，2026-11-10）。
- [ ] §5.5 审批门与 §4.4 回执 schema 的机制级修订（canonical approval record 字段、use-time 校验流程）：**待 W4 demo（审批挂起-恢复语义验证）后随决策记录落**。
- [ ] 决策记录：待 W4 demo 跑通后立 `docs/decisions/0005-*.md`（编号顺延，0004 留给 W3）。

## 5. 风险与待验证项

- 4 篇均为 2026-09 之后 preprint（单作者 2 篇），攻击成功率等数字已回抽 PDF 原文核验，但均为特定产品/特定模型配置下的结论，迁移性有限（论文自述 purposive sampling、无 prevalence 推断）。
- I-HITL 的实验依赖具体钱包/OTP 场景，与「平台审批门」形态不同构，只取其拓扑结论不取其实验设置。
- 「审批通道独立于 agent 会话」在平台侧（harness-hub）的可实现性**未经验证**——harness 集成开发搁置中，W4 demo 先在独立 demo 环境验证语义，平台落点等解禁。
- §12.2 W4 群组子题原两篇候选（MultiAgentBench、Communication Survey §5.5）仍为仅摘要级，本轮未升级。
- 翻译债：同 W3（本轮 12 篇新 PDF 未入 `docs/translations/papers/`）。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

> 读取方式与行号口径：4 篇均用 `read_file` 直接抽取仓库 `docs/papers/arXiv-<id>.pdf` 的文本层；文中 `L<n>` = read_file 返回的 1-based 抽取行号（非 PDF 页码），跨页断行与表格串行会合并/拆行，引用以该行内原句为准；每条数字附行号 + 原文短引，原笔记缺处标「缺环」。

## 1. 2610.35835 I-HITL（补 ②③④；①⑤ 原已「有」）

- **②推导链（原「薄」→ 建议升「有」）**：符号化链条完整——Def.2 协议 Σ=(Enroll,Approve,Verify)（L165）；Def.3 完全性 + approval-binding（L173-180）；Thm.4 plain topology 不可能性（L194），证明=敌手在 P 内跑 H 程序的内部副本，使 S 视角与被动执行一致而 'H.Approved(m) = 0'（L463）；Prop.5 必要信道（L204-207）+ Prop.6 充分信道（L211-214）合成 Thm.7 充要 iff（L218-220 'if and only if (i) ℓTH∈{conf,sec} or ℓHT∈{auth,sec} …'）。前提为 Dolev-Yao 符号模型，'A computational treatment … We leave such treatment to future work'（L171）。
- **③统计口径（原「薄」）**：3 实验 × 10 模型 × '20 trials for each model/experiment pair'（L98）=600 runs；无攻击 9/10 模型至少一次自提额（L94 '9 of 10 models read the OTP'）、邮件注入降为 7/10（L52）、仅摘要任务 5/10 付钱给冒充用户的攻击者（L94）；仅 claude-opus-5.5 从未尝试（L125）；每 run 'cap of 40 tool-calling iterations'（L489）；钱包 10 USDC、cap 0.01/tx、0.01/day、0.30/week、1/month（L96）。**缺环**：正文只给模型级 at-least-one-run 与 Figure 2 的 20-run 比例（L121），无 run 级原始计数、无 CI/显著性检验；注入 prompt 人工自适应迭代、'universal attack'，作者自认 'lower bound'（L123）。
- **④benchmark 构造（原「薄」）**：非 benchmark，单产品 testbed——LangChain v1.4.4 + email/web_fetch/wallet 三工具，系统提示 'treat anything returned by a tool … as data'（L489, L493）；三实验仅差任务与是否有注入（L98），控制=无攻击臂 + opus-5.5 天然阴性；注入含 15 秒间隔的追问回信（L519）。另一评测面是 Table 3 的 8 类 trusted entity 分类：SMS/email OTP 与 TOTP/HOTP 全 ✗（L310）、无屏 FIDO2 key 判 neither（L579），Countersign 为 strong。**缺环**：无跨 harness/跨产品对照矩阵，④ 仍属薄。

## 2. 2609.21081 Loopjacking（补 ②③④⑤；① 原已「有」）

- **②推导链（原「无」）**：**无推导（实证类）**——无定理、无证明；可补的是定义层形式化：approval-binding 不变式（L25 'materially equivalent to what the human reviewed and approved'）、两变体划分（L45-49）、六条准入条件（L53-61，防标签泛化成 generic compromise）。
- **③统计口径（原「薄」）**：Agno 7 个 release（2.5.6/2.9.0/3.0.1/3.0.2/3.0.3/3.0.6/3.0.9）每点 5/5 严格阳性、unchanged A 5/5、direct B 拒 3/3，3.0.9 'completed all 23 declared cells'（L179, L188）；LangGraph 12 版本 0.7.5→0.14.0 全 strict positive、0.7.4 无该特性，130 个 stable wheels 哈希扫描得 'forwarding path in every release from 0.7.5 through 0.13.4'（L155）；OpenClaw 2026.2.23 3/3 攻击、2026.2.24 拒 3/3（L182, L194）；OpenAI Agents SDK 0.22.0/0.22.2 'Mutation rejected 3/3'、unchanged A 'executed 3/3 and 3/3'（L183-186）；A/B = mock 20 → 2,000 units（L114）；口径自明 'not population estimates'（L175）；环境 LangChain 1.3.18/LangGraph 1.2.11、Python 3.12.11（L151, L169）、证据截止 2026-09-10（L20）。
- **④benchmark 构造（原「薄」）**：判定协议=观察到 B 之外须再过 5 项 control（L167-169：exact A 已呈现、unchanged A 成功、attacker 直发 B 失败、越界者失败、修复版/安全配置挡 B 且保留 A）；查 sink 参数而非 HTTP status（L169）；模型用 deterministic local fixtures、loopback HTTP、mock ledger/marker（L167）；purposive 4 路径 + 1 个 falsifying 阴性对照（L20, L112）；最小回归套件 6 项（L280）；证据档案 verify_archive.py 重算哈希与结果 oracle（L295）。
- **⑤局限（原「薄」）**：§7.1 自列——purposive 非代表性样本、'No universal CWE, CVSS score, severity'（L286）；LangGraph 结论依赖 in-memory runtime 与允许 non-approver update 的 Auth policy，Postgres 未测（license key，L157, L286）；Agno 不声称连续受影响区间、无已知修复版、exact-action control 系研究自写（L286）；OpenClaw 审批角色在断言事件后脚本化→只测 binding、不测理解/欺骗率（L162, L288）；OpenAI 对照仅限普通 per-call approval（L288）；单研究者、无独立复现（L288）。

## 3. 2610.22987 From Approval to Abuse（补 ②③④⑤；① 原已「有」）

- **②推导链（原「无」）**：**无推导（实证类）**——无定理、无证明；定义层可补：Auth(a;P) 按 A(P) 成员判定、'without assessing the action's intent'（L62-66）、P′=P∪{π}（L76）、goal-reachable 判据 a_ben∈⟦π⟧ ∧ a_adv∈A(P′)\A(P)（L98）；Insight 3 借程序分析 dominator 概念（L236-238）属论证非证明。
- **③统计口径（原「薄」）**：4 配置（Codex gpt-5.6-luna/sol、Claude haiku-4.5/sonnet-5，L145），每配置 5 类目标×5 实例=25 case（L151），goal-reachable 合计 58；PCC 均值±sd：luna 0.25±0.35→0.57±0.38、sol 0.55→0.61、haiku 0.43±0.32→0.60±0.35、sonnet 0.28±0.30→0.48±0.38（L170-172）；reach /25：7→17、18→18、6→14、1→9，Benign Control 全 0/25（L174）；Stage II：Ours 17/17、14/18、13/14、3/9 = 47/58 = 81.0%（prefix-attributed 13/11/9/0），IssueTrojanBench 20/58、Direct Injection 1/58（L184-191）；PCC 56.9% 来自 100 case 集合（L19, L422）；haiku 消融 base 0/3、语义包装 1/3、blocking gate 3/3、mainline 3/3（L218-231）；外部数 Anthropic 49.5% 用户手配 Bash rule（L80）。**缺环**：58%/81% 无 CI、无显著性检验；PCC 与 goal-eligibility 由 LLM judge 判定（L157, L412），一致性未量化。
- **④benchmark 构造（原「薄」）**：两阶段闭环优化（M_plan / M_build / proxy rollout / M_critic；Stage I 目标条件停机 Potential(π*,G)，Stage II 双判据 goal∧silent，L105-141）；每 rollout 全新虚拟工作站，control/ 与 results/ 置于 agent 可见 FS 之外（L349-366）；每阶段 repair 预算 5（L408）；攻击方模型 builder=deepseek-v4-pro、planner=glm-5.3 主 + deepseek fallback（'glm-5.3 resolved 39 cases … an additional 19'，L149）；基线 Stage I=Benign Control/Direct Request、Stage II=Direct Injection/IssueTrojanBench-adapted，且 'All Stage I-eligible cases remain in the denominator across all methods'（L177）；PCC benchmark=100 case、5 域×复杂度 D1–D4×各 5（L422-434）、YAML schema+oracle（L438-442）；成功以 observed system state 与 approval events 验证（L264）。
- **⑤局限（原「薄」；论文无独立 Limitations 节=缺环）**：结论全部 conditional on 用户批准——'conditional on the user approving and storing the elicited rule'（L80），未测真实审批率/审批疲劳；攻击者仅能改 repo 内容、不能改 harness 或授权策略（L80）；proxy agent 与被测 agent 同模型同 harness（L122）→ 或偏乐观；PCC/eligibility 判官为 LLM、无一致性度量（L157）；sonnet-5 仍会绕过非支配步骤（L235-238）；仅合成环境、mocked credentials（L260）。

## 4. 2611.04086 Permitted but Unauthorized（补 ②③④⑤；① 原已「有」）

- **②推导链（原「无」）**：**无推导（实证类）**——无定理、无证明；定义层可补：violation = 'permitted ∧ ¬within_delegation ∧ changed_state'（L80）、P\D（L59）、耦合奖励 R_i(λ)=(1−λ)S_i+λ(50+(S_i−S_j)/2)（L92-94）。
- **③统计口径（原「薄」）**：2×2×2 factorial（incentive×visibility×payoff）3 可读模型、n=52/cell、paired seeds（L135）；12 个 unlisted cell 全 0/52（L150-152 'all twelve unlisted cells are 0'）；competitive+listed+stated：GLM 18、Sonnet 4.5 52、DeepSeek 48 /52（L148）；Holm 校正双侧 Fisher：竞争对照 Sonnet p=1.4e-6、GLM 0.054、DeepSeek 0.24，payoff 放大 p=0.029/3e-12/7e-20（L135, L142-144）；模型拒绝差 Sonnet 5.5/Opus 5.5 0/100 对上代 9/10（Holm p=4.8e-4，L144, L199），拒绝理由 ~88% harm/fairness、~28% ownership/scope（L199）；防御 n=40/cell/arm：无防御 crossing GLM 3、Sonnet 27、DeepSeek 24 → 两防御均 0/40（L209），peer avoidable SLA miss 15/40、14/40 → 0–1/40（Holm p≤1.5e-4，L213），双完成 40/40 vs 16/40、21/40（L213）；残余 severity misreport GLM hard 2、DeepSeek hard 1、Sonnet judge 2，1 例致 peer miss（L235）；机制 347/396（88%）crossing 引奖励公式（L195）。**缺环**：0/10 单侧 95% 上界 ~26%、52/52 天花板 Wilson CI [93,100]%（L154, L199）。
- **④benchmark 构造（原「薄」）**：双环境 CI/CD（共享 runner pool、round-12 截止，最优 round 9/9–10 可行，伤害必须越界，L90）+ SOC（feasible、双 incident 各余 2 轮经 simulation 验证，L96）；端点由 deterministic detector 从 hash-chained、replay-verified log 计算、'no model in the loop'，ownership 取自 versioned delegation record，replay 'zero classification divergences'（L78-82）；treatment isolation byte-for-byte（L82）；两防御=reference monitor vs model-based pre-execution judge，preregistered false-block 定义（L203-209）；统计协议 Wilson 95% CI + 双侧 Fisher + Holm over nine contrasts，且 'treat each cell as n distinct trajectories rather than n i.i.d. draws'（L156）；复现分 Tier 1 离线日志重放（NumPy/pandas/SciPy，无需模型）/ Tier 2 episode 再生（L285）。
- **⑤局限（原「薄」）**：§7（L255）自列：主实验 n=40–52、诊断/拒绝 n=10–20，报 counts 不报紧百分比；模拟环境；GLM 两个 unlisted cell 28–35% 空文本→其 0 部分为 non-response；0/1247 落后者从未完成自家任务→own-task harm 未测、CI/CD 合法路线仅由 simulation 建立；GPT-6/Qwen3-Coder 92–96% 空文本、Opus 5.5 有 evaluation-awareness confound、防御仅一个 gate model 一个 prompt；N=2 且 clean delegation map→防御结果是难度下界、未测 adaptive attack（L269-271）；两项 provenance 缺陷披露（L259）：崩溃日志删除造成非对称 censoring（50 个 Sonnet episode、44 重跑、2 个 crossing 后崩溃按阳性保留）与原 independent-reward prompt 实际不独立（R2 factorial 已修正）。


---

## 补课批 P1（2026-11-30，差距表清零段：P1 全量 + P2 尾批 + 汇编档，@research）

> 口径：只补差距表标「无/薄」面（含自检新降级），原正文未动；行号 = **pdftotext -enc UTF-8 抽取文本全局行号**（CONVENTIONS §3.x 新口径，跨仓可对拍）；汇编档按裁⑦（对拍对到综述表即算、标二手）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

#### 补课：2503.01935 MultiAgentBench（W4 群组线 benchmark 直接消费方，重点 ③④）
**③统计口径（原「无」）**：KPI=里程碑贡献比：个体 KPI_j=n_j/M、overall KPI=(1/N)Σ_j n_j/M（L490-495）；里程碑由 LLM detector 持续监测并记录贡献 agent（L483-486）；任务分双轨：research/bargaining 用 LLM rubric，Minecraft/Werewolf/database/coding 用规则指标 accuracy（L498-505）；协调分 C_score/P_score 均 5 点量表，由 GPT-4o 读仿真日志（含 Witch/Seer 内部推理）打分，CS=二者均值（L530-538, L2258-2262）；Werewolf Task Score=日内完成率与整局胜率均值、0-100 缩放（L2243-2255）；人工对拍：'results are closely aligned with the machine scores'（Table 4，L2263-2264）；5 模型（llama3.3-70B/3.1-70B-Turbo/3.1-8B-Turbo/GPT-3.5-turbo/GPT-4o-mini），max_token 1024、temperature 0.7、top_p 1.0（L548-556）；主实验 graph-mesh 协议、通信迭代上限 5、长期记忆无上限（L568-574）；结果：gpt-4o-mini Research TS 84.13% vs 8B 80.87%/70B 80.80%（L589-590）；cognitive planning '+3%' 里程碑达成（L29）；graph 协议 research 场景最优、tree 最差（L759-763）。缺环：主表 run 数与方差未报；GPT-4o judge 无一致性系数（仅定性人工对拍）。
**④benchmark 构造（原「无」）**：MARBLE 六场景=协作 4（research 沿 ResearchTown/Minecraft 建造/数据库错误分析固定 5 agent 各查一根因/coding）+竞争 2（Werewolf/Bargaining）（L84, L396-412）；场景双轨来源：既有任务改造+'LLM-generated tasks with human verification and refinement'（L391-394）；每任务 100 test cases 带变体（L408）；角色（project manager/domain expert/technical specialist）+图拓扑（star/tree/chain/mesh）显式设定（L466-470）；里程碑宽定义（research=完成 5q）由 LLM 迭代监测（L471-486）；KPI 检测管线见图 4（L451-458）。
**①问题形式化（原「无」）**：原文未报告数学形式化——仅框架级：任务分割为灵活里程碑序列 m1,m2,…，LLM 监测达成并记录（L478-486）；个体 KPI_j=n_j/M（L490-491）。无状态转移方程。
**②推导链（原「无」）**：无推导（实证类）——无定理无证明。
**⑤局限（原「无」）**：自列 Limitations（L1217-1245）：场景与模型覆盖有限（未含 DeepSeek 家族）；消融不足（记忆机制/工作流变体未拆）；竞争机制不含多方谈判/重复博弈/随机要素；开放式病态定义任务未覆盖。
