# DeepEval 源码走读（2026-12-15，@research）

> 对象：[confident-ai/deepeval](https://github.com/confident-ai/deepeval)（开源 LLM 评估框架），本地 clone `oss-repos/deepeval`，快照 commit `aefa741`（2026-12-15）。
> 范围：**静态走读**（未安装未运行）；细读 `deepeval/metrics/g_eval/`（g_eval.py 503 行 + utils.py 436 行）、`metrics/dag/`（nodes.py/runner.py/graph.py）、`metrics/bias/`；其余 40+ 指标目录仅清单级过目。
> 研究焦点（@design 规格）：裁判实现面 / 校准与防漂面 / 边界与诚实面——全部对位本周主题「避免模型自己判卷」（对照 Grounded 2611.05662、Transport-Safe 2611.30742、SearchEvo 2612.15230、NovaHarness 2612.07186、FGSE/GUARD 既有结论）。

## 1. 裁判实现面

### 1.1 G-Eval：CoT 两段式 + 概率加权评分

- **两段式**：先由 LLM 生成评估步骤（`g_eval.py` L354 `_generate_evaluation_steps` / L342 异步版），再把步骤拼进评分 prompt（L273 `_steps_prompt`）→ L287 `_results_prompt` 出分。评价参数由 `evaluation_params`（L101/L243）与 criteria/evaluation_steps 三件构成。
- **评分提取**：`_evaluate`（L388）调 `generate_rubric_score`，schema=`ReasonScore`（结构化输出：reason+score），`strict_mode` 开关（L88/L113）。
- **概率加权（本篇最有价值的机制）**：`utils.py` L369 `calculate_weighted_summed_score`，docstring 逐字：*"Average the scores the judge considered, weighted by their probability. Alternative scores outside score_min..score_max are ignored; the emitted raw_score itself is kept as is. Falls back to raw_score when there is nothing to weight."* 实现：取评分 token 的 `top_logprobs`（默认 20，g_eval.py L86），对每个数值型候选 token 按概率加权平均（低于 `_MIN_LOGPROB` 剪枝），输出 token 的跨度由 L346 `_find_score_span` 定位、L360 `_is_prefix_of_larger_score` 处理 "1" 是 "10" 前缀的边界。**这是 G-Eval 论文 probability-weighted averaging 的工程实现——对单次评分的采样方差做平滑。**
- 无 logprob 支持时降级：L258 `no_log_prob_support`（加权机制显式声明为可选增强而非硬依赖）。

### 1.2 DAG：判决图分解

- 节点四类（`dag/nodes.py`）：L31 `BaseNode` → L57 `VerdictNode`（二叉门）、L148 `TaskNode`（任务节点，交 LLM 小任务）、L232 `BinaryJudgementNode`（criteria+children 二元判决）、L326 `NonBinaryJudgementNode`。
- 执行器（`dag/runner.py`）：L58 `_verdict_matches`——**父节点 verdict 不匹配则整棵子树剪枝**；L94 `_visit` 逐节点独立执行（每节点一次独立 judge 调用）并记 `depth`；verdict 结果带 `score` 走 `then:` 指定下游 metric（可挂 GEval 或任意 BaseMetric）。
- 判读：**把「一个大 judge 问题」分解为「多个小判决门」**，每个判定点上下文更小、判据单一——与 SearchEvo 的「judge 任务收窄」方向同构，但分解结构由人写死（图由使用者构建），非评估层锁定。

## 2. 校准与防漂面

- **阈值与 strict 模式**：`g_eval.py` L113 `self.threshold = 1 if strict_mode else threshold`——strict 模式把阈值硬化为 1（0–1 制下即「有任何扣分即失败」）；`bias.py` 同型（`self.threshold = 1 if strict_mode else threshold`）并带 `warn_score_direction_flipped` 防方向装反。
- **分数域校验**：`utils.py` L40 `validate_score_range`、L220 `validate_and_sort_rubrics`（rubric 排序校验）、L432 `get_score_range`——打分前的结构性检查（确定性结构门的工程先例）。
- **守门指标独立成族**：bias/toxicity/pii_leakage/non_advice 等与质量指标（answer_relevancy/faithfulness…）平行分布——守门不走综合分。
- **无外部锚**：全框架 judge 输出即最终分（除 logprob 加权外无校准/审计层）——与 Transport-Safe 的 AIPW+置信序列、RSI-Compass 的只读策略审计相比，deepeval 处于「无校准层」形态。

## 3. 边界与诚实面（对照结论）

| 我们的四实例 | deepeval 的形态 |
|---|---|
| Grounded：先验线索翻转 ≤40% 裁决 | **无先验注记隔离机制**——evaluaiton_params 全量喂给同一个 judge，无「先验 vs 证据」分离面 |
| Transport-Safe：judge 误差轨迹依赖，需 AIPW/置信序列 | logprob 加权只压**方差**不除**偏**（其 docstring 亦只声称 averaging，无覆盖保证）；无审计层 |
| SearchEvo/NovaHarness：评估层锁定/宿主门 | judge 由使用者配置（模型/提示全开放），**无不可进化评估层概念**——但 deepeval 是评估框架而非自进化系统，「可被优化器调参」的威胁面本就不同，对照时须注明场景差 |
| FGSE：LLM-judge 消融 5.0→13.8 | DAG 分解实质是**用结构化小判定降低单问复杂度**——与 FGSE「程序判分 > learned judge」同向但未到程序级；`exact_match`/`pattern_match` 指标族是其程序级部分 |

**一句话判读**：deepeval 把「LLM 判卷」工程化到「结构化 prompt + 概率加权 + 判决图 + 阈值/方向校验」——**方差控制与结构化做到了，偏置治理与外部锚没有做**。这恰好补齐我们四实例叙事的工程对照面：现有开源实践停在「让 judge 更稳」，未触及「让 judge 不被带跑」。

## 4. 改造采集候选（随自进化采纳一并拍）

1. **G-Eval logprob 概率加权评分**（utils.py L369）——0008 统计门的工程参照：若我们报告门用 LLM 出分，概率加权是最低成本的方差缓解；但须补「校准覆盖审计」（Transport-Safe 规格）才达 0008 可计算性，**标改造采集候选**。
2. **DAG 判决图**（nodes.py/runner.py）——G3 打回分类的结构化对照：把「诊断+打回」写成 verdict 图、逐节点小判定，子树按 verdict 剪枝；与 G3 方向谓词门（brief-plan 五+一新件）同族，**标改造采集候选**。
3. **strict_mode 阈值硬化 + 方向装反告警**（g_eval.py L113 / bias.py）——转正门确定性层（格式/来源校验）的工程先例，轻量可抄，**标改造采集候选**。

## 存疑与缺口

- 静态走读未运行：logprob 加权的实际降方差幅度无实测（引用其机制不引效果）。
- 框架迭代快（metrics 目录 40+ 项），本笔记锚定 commit `aefa741`，后续版本行号会漂。
- 未细读 `agent_judge/`、`arena_g_eval/` 等新族（下批如有需要再入）。
