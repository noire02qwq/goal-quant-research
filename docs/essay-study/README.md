# 论文 / 文章精读笔记

存放**非每周检索式产出**的深读材料：经典论文精读、方法论文章、外部项目源码走读笔记等。

- 与 `../literature/` 的区别：literature/ 是"按周检索 → 笔记"的产出；这里是主动深读某篇论文/文章的笔记（如 Bailey & López de Prado 的 DSR/PBO 原文、RD-Agent 源码走读）。
- 命名：`<作者或论文短名>-<年份>.md`，例：`bailey-dsr-2014.md`、`rd-agent-walkthrough-2025.md`。
- 必须标注精读范围（全文/部分章节）；引用他人结论时附原文页码或章节号。

## 已归档

| 笔记 | 日期 | 类型与范围 |
|---|---|---|
| [deepeval-2026.md](deepeval-2026.md) | 2026-12-15 | confident-ai/deepeval（开源 LLM 评估框架）源码静态走读（commit `aefa741`；G-Eval 两段式+logprob 概率加权评分 / DAG 判决图 / 阈值·方向校验三面行级细读，未安装未运行）；焦点=「避免模型自己判卷」的工程对照面：方差控制做到了、偏置治理与外部锚没有做；三条改造采集候选（logprob 加权×0008、DAG 判决图×G3、strict_mode×转正确定性层） |
| [extraction-2026-12/](extraction-2026-12/) | 2026-12-02（2026-12-03 增补三篇） | 自进化 / RSI / 记忆 / skill 论文成果提取，27 篇逐篇独立文档（与 `docs/papers/` 的 PDF 同名）：每篇含方法、成果、是否训练、三档适用性（A 工程直接可用 / B 探索后可工程应用 / C 需训模型）、与项目既有设计的关系、存疑与缺口；行号为 `pdftotext -enc UTF-8` 全局行号；SPEM 一篇为主代理样例，其余 23 篇由子代理分读、主代理做结构与数字核验（逐条依据行号未复核）；增补的 GEPA、SkillOpt、Meta-Harness 三篇同样由子代理提取，主代理另用版面文本逐格核对了主结果表。汇总笔记见 [../literature/selfevo-rsi-memory-skill-extraction-2026-12.md](../literature/selfevo-rsi-memory-skill-extraction-2026-12.md) |
| [tick-stock-panel-2026.md](tick-stock-panel-2026.md) | 2026-11-12 | shy3130/tick-stock-panel（TSP · A股智能量化工作台）源码静态走读（README/docs 全文 + 799 模块 AST 地图 + 6 机制行级细读；未安装未运行，外部数字 claimed_unverified，映射 9 条均标候选参考/未改 brief-plan） |
| [rd-agent-2026.md](rd-agent-2026.md) | 2026-11-12 | microsoft/RD-Agent 源码静态走读（README/docs 全文 + 571 模块 AST + RDLoop/bandit/Co-STEER/feedback/持久化六机制行级细读；未安装未运行；含 §12.1 W7 二手结论 3 一致 3 出入核对） |
| [harness2-2026.md](harness2-2026.md) | 2026-11-10 | google-research/harness2（Harness²）源码静态走读（README/docs 全文 + 11 模块 AST 地图 + 关键机制行级细读；未安装未运行，数字均为论文/README 自报） |
| [anthropic-agent-memory-2026.md](anthropic-agent-memory-2026.md) | 2026-11-10 | Anthropic 记忆博客精读 + cookbook/quickstarts 源码静态走读（未编译未运行，无凭据） |
| [rakazo-2026.md](rakazo-2026.md) | 2026-11-03 | Rakazo 源码走读（静态，未编译未运行） |
| [opendots-2026.md](opendots-2026.md) | 2026-11-03 | OpenDots 源码走读 |
| [openmuse-2026.md](openmuse-2026.md) | 2026-11-03 | OpenMuse 源码走读（含 §3 主表四条二手映射判定） |
| [hermes-2026.md](hermes-2026.md) | 2026-11-03 | hermes-agent 文档级 + 关键源码走读 |
| [deepseek-super-agent-2026.md](deepseek-super-agent-2026.md) | 2026-11-01（文档）/ 11-03（源码核对） | DeepSeek Super-agent 官方文章 + 原型走读 |
