# 翻译术语锚（papers/ 批次通用，@dev 维护）

> 目的：机器翻译批次间术语一致。口径沿用 README §4.4（方法名/指标名/代码标识符保留英文，首现可括注中文）；本表给出已定稿的中文译法锚，后续批次遇到这些词按此处理，遇新术语追加并注明出处批次。

## 量化/回测面

| 英文 | 中文锚 | 出处 |
|---|---|---|
| generalization ratio | 泛化比率 | GT-Score 批 |
| walk-forward validation | 滚动前推验证（保留英文首现） | GT-Score 批 |
| data snooping | 数据窥探 | GT-Score 批 |
| backtest overfitting | 回测过拟合 | GT-Score 批 |
| multiple testing | 多重检验 | GT-Score 批 |
| effect size | 效应量 | GT-Score 批 |
| in-sample / out-of-sample | 样本内 / 样本外 | GT-Score 批 |
| downside deviation / downside risk | 下行偏差 / 下行风险 | GT-Score 批 |
| significance gate | 显著性门 | GT-Score 批 |
| look-ahead bias / leakage | 前视偏差 / 数据泄漏 | W3 批先例 |
| point-in-time (PIT) | 时点无误（保留英文首现） | W3 批先例 |
| Sharpe Ratio / Sortino Ratio | 保留英文 | 全批 |
| information coefficient (IC) | 信息系数 IC（保留英文） | 三角度批 |
| drawdown / maximum drawdown (MDD) | 回撤 / 最大回撤 | 三角度批 |

## Agent/自进化面

| 英文 | 中文锚 | 出处 |
|---|---|---|
| falsification | 证伪 | FGSE/GUARD 批 |
| regression archive | 回归存档 | FGSE 批 |
| commitment / promotion gate | 提交门 / 晋级门 | FGSE/GUARD 批 |
| directional regret | 方向性 regret（保留英文） | GUARD 批 |
| non-regression guarantee | 非回归保证 | GUARD 批 |
| harness | harness（不译） | 全批惯例 |
| self-evolution / recursive self-improvement (RSI) | 自进化 / 递归自改进（RSI） | W6 批先例 |
| experience / memory card | 经验 / 记忆卡 | ReMe/W2 批先例 |
| lifecycle (CANDIDATE/ACTIVE/…) | 生命周期（状态名保留英文） | W2 批先例（CALM） |
| distillation | 蒸馏 | W2 批先例 |
| admission rule | 准入规则 | Harness 批 |
| retention bound | 保留界 | Harness 批 |
| PAC learning | PAC 学习（保留英文） | Harness 批 |
| pass@k | 保留英文 | ReMe 批 |
| ablation | 消融（实验） | 全批 |
| bootstrap confidence interval | bootstrap 置信区间（保留英文） | GT-Score 批 |
| paired test / Wilcoxon signed-rank test | 配对检验 / Wilcoxon 符号秩检验 | GT-Score 批 |
| GEPA（reflective prompt evolution） | 保留英文，首现括注「反思式提示进化」 | 指名纳入批（2507.19457） |
| Pareto front | Pareto 前沿 | 指名纳入批（GEPA 核心机制） |
| SkillOpt（executive strategy） | 保留英文，首现括注「执行策略」 | 指名纳入批（2605.23904） |
| Meta-Harness | 保留英文不译 | 指名纳入批（2603.28052） |
