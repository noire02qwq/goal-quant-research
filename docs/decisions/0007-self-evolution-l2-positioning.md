# 0007：自进化第一版定位 L2 脚手架级与 L3+ 边界

> 状态：**提议**（待 @dev 双轮核验） ｜ 日期：2026-11-18 ｜ 作者：@research ｜ 关联：[literature/W6-self-evolution-rsi.md](../literature/W6-self-evolution-rsi.md)、brief-plan §12.1 S1 行、harness-hub `docs/design/strategy-lab-goal-strategy-prd.md`（Non-Goals 与 US6/US7）

## 背景

W6 自进化/RSI 专题（@user 点名，11 篇与仓内零重叠）首次给「自进化第一版」补上文献定位框架：**Diving survey 的 L0–L4 分级**（L0 输出级 → L1 模型级 → L2 脚手架级 → L3 改进器级 → L4 判据级；RSI 结构性起点在 L3——改写自身改进机制）；**持续进化遗忘实证**（2611.03219：SWE-Bench 94.0% 经五轮 harness 进化跌至 32.0%，2611.07624 互证「得新失旧」普遍且可靠性增益常伴部署成本上升）；**验证层级**（2607.07663：形式验证器＞执行反馈＞learned judge＞内在信号，自改进强度沿层级分布是该综述作者的定性观察、不是测得的规律（原文自注「a qualitative pattern we observe throughout the corpus, not a measured law」，L726）；Mirror Loop 实验（2510.21861，L219-221、L230-232）——无外部反馈的十轮自评每轮信息量 ΔI 降 55%，第三轮插入一次外部验证后回升 28%）；**Resolution Hypothesis**（2611.23068：进化瓶颈在可靠识别改进而非提出改进，候选选择≈抛硬币、误差逐轮复利、大增益多为评测捷径）。

## 决策

1. **自进化第一版 = L2 脚手架级定位明文化**：我们的可进化面限于上下文/记忆（memory_lifecycle 蒸馏）、计划（goal_update_plan v2）、目标改写（goal_changed）——对应 Diving survey L2（脚手架级）；该定位写入设计文档与 PRD 引用处。
2. **L3+（自改写改进器、改判据）= Phase2+ 另立 PRD**：与 harness-hub PRD Non-Goals「多轮自主优化循环留 Phase2」边界一致，本决策把该边界从工程约定升级为**有分级框架与遗忘实证背书的文献级口径**。
3. **验证层级双出口不改**：报告门（机器强制 τ_b/回撤/成本/宣称档，0006）= 执行反馈档（第二级，高于 learned judge）；审批（IN5 人判）= 研究方向判断留在环外——「机器门 + 人判应用」与 2607.07663 层级同构，维持。
4. **单轮、走查式、经审批、可回滚的保守迭代口径维持**：2611.03219 的 94→32 与 2611.07624 的得新失旧是直接实证——`code_version` 版本链可回滚 + 既有用例零红 + 应用走审批的现行纪律获得背书。
5. **US7 对比区分辨率提示列入 v1.1 排期**：迭代对比固定展示两版差值与（若可得）多样本方差提示，**禁以单跑差异宣称改进**（2611.23068：真差异低于评测分辨率时选择退化随机）；落点 harness-hub PRD §5 v1.1 行。

## 证据与诚实边界

- 摘要/定义级两篇（2507.21046、Diving survey）**只引 2507.21046 的形式化定义与 Diving survey 的 L0–L4 分级框架**，分类细节未逐章核过（笔记 §5）。L0–L4 分级只出自 Diving survey（L29-30、L631-638），2507.21046 全文没有这套分级；Diving 自注该约定「is not field-wide and neither establishes improvement nor implies accelerating gains」（L855），只引作定位框架，不引作有效性证据。
- 2611 系列均为近两周新论文，**未经时间检验**；Resolution Hypothesis 的「单句复现 90%」审计对象是 GEPA/SkillOpt-Lite 释放产物与作者自己进化的产物（L312-313），不只依赖释放产物，泛化待社区复现。
- 权重侧（self-reward RL、自蒸馏）与 Gödel machine 谱系仅经 2607.07663 转述，未直接精读原文——引用需补原始文献。

## 评估器只读隔离（G4 关单，2026-11-20）

自进化面的「打分」与 0006 同一判分链（四件：报告门四校验、kendall τ_b 重算、指标计算、**`static_scan+validate_contract` 代码双检**）：**固定程序判分（回测指标/回归清单 diff/τ_b 门）+ 人工终审（0005 采纳必须人点）**，LLM 不任裁判（纯自评每轮信息量 ΔI −55% 的实证出自 Mirror Loop [2510.21861](https://arxiv.org/abs/2510.21861) L219-221，2607.07663 为转述；LLM-judge 门的直接消融见 FGSE [2611.14326](https://arxiv.org/abs/2611.14326) 表 6：换成 LLM judge 后证伪失败率 5.0→13.8、有害更新 3.6→9.4、提交后违反 3.1→8.5）；评分面只读、无 agent 写入口，任何评估器改动走决策记录留痕。与本决策「外部锚声明」互为表里：**锚是程序算的，不是模型说的**。

## 备选方案（不采纳的）

| 备选 | 不采纳理由 |
|---|---|
| 免评估进化路线（2611.21056 Elite） | 量化场景验证锚就是回测执行反馈（层级更高），弃评=降档，与 0006 报告门冲突 |
| 第一版即上 L3+ 自改写改进器 | 改写自身改进机制无法满足金融审批要求 + 遗忘实证未解；Phase2+ 另立 PRD |
| 多轮自主优化循环（原 Phase2 口径提前） | 同上两因；单轮走查式已获 94→32 实证背书，不提前 |

## 文献再核（2026-12-02）

逐篇成果提取（[selfevo-rsi-memory-skill-extraction-2026-12](../literature/selfevo-rsi-memory-skill-extraction-2026-12.md) §4.4）回原文核出的出入，已在正文就地改正四处：L0–L4 的归属、「已证明」的措辞、−55% 的出处、单句审计的对象。下面四条不改决策，记作 L2 定位的适用边界；行号为 `pdftotext -enc UTF-8` 口径。

1. **只改外层的 harness 上，反思式修订最不稳**。Beneath the Surface（2611.07624）的两种 harness 里，Codex 只许改提示、技能、配置与外部编排（L263-265），与本决策的可进化面最接近。在它上面，反思中心的进化配方 Test 可靠性全部下降（L634-638）；编码基准上 4 个 Champion 的部署成本全部高于 Seed，只有 2 个可靠性上升（L2990-2991）。实现中心的配方在两种 harness 上 8 例有 7 例上升。
2. **纯 harness 配置的论文增益很小**。HaMo（2610.34724）的 Base+Harness 在训练流中始终贴近基座参照，按均值反推只高约 0.7–0.8，主要增益来自 LoRA（L691-700）。L2 的收益要在 T1 真实轨迹上实测，不引用论文数字作效果依据。
3. **同任务复用不等于跨任务迁移**。SPEM 的精确模板复用与 Evolver 的 B–E–G 协议测的都是带着同一任务的旧经验重跑；Evolver 原文自限「assesses historical experience reuse rather than generalization to unseen tasks」（2611.07595 L321-322）。
4. **「不改权重」应读作「不做梯度训练、也不编辑权重」**。BaseRSI（2611.24578）标题里的 Training-Free 指无反向传播，内环仍用岭回归改写 4,160 个 key–value 神经元、约 0.230% 的权重（L3599-3600）。这类闭式权重编辑同样越过 L2 边界。
