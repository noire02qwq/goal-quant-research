# W5：金融 agent 的真实评测、故障与风格差异

> 状态：定稿 ｜ 检索日期：2026-11-11 ｜ 对应 brief-plan.md §12.1 第 W5 行（§12.2 W5 群组行按计划无新增检索）
> 触发：@user 2026-11-11 指令「根据进度进行 W5 的论文、文献、独立 demo 研究，harness-hub 的集成开发先搁置」。

## 1. 检索式与日期

- 检索日期：2026-11-11；arXiv API 五式（`sortBy=submittedDate&sortOrder=descending`）：
  - `ti:"Agent Market Arena"`（计划内名字定位，**无果**——经 web 检索定位其 arXiv 号为 2510.11695《When Agents Trade》、ACM WWW'26 版 DOI 10.1145/3774904.3792821，再 `id_list` 回核标题后下载）
  - `abs:"live trading" AND abs:LLM`
  - `(abs:"paper trading" OR abs:"forward test*" OR abs:"out-of-sample") AND abs:LLM AND abs:trading`
  - `abs:"trading agent" AND abs:benchmark AND abs:LLM`
  - `abs:LLM AND abs:agent AND (abs:robustness OR abs:failure) AND abs:trading`
- 候选池 40+，入选 8 篇全文精读（计划内 3 篇升级 + 真实评测面 3 篇 + 故障面 2 篇）。
- 流程改进（HALO 错档教训，W3 补检事故）：**每个 ID 下载前先 `id_list` 回核标题**，8/8 通过；pdfinfo + `%%EOF` + 首页标题三查归档。
- 局限：仍全部走 arXiv API（dataPro 不可用）；Agent Market Arena 的 WWW'26 正式版以 arXiv v2 为准、未核 ACM 版差异。

## 2. 入选论文（8 篇全文精读）

| 论文 | 一句话贡献 | 与本项目的关系 | 状态 |
|---|---|---|---|
| LiveTradeBench（[2511.03628](https://arxiv.org/abs/2511.03628)，2025-11） | 50 交易日实时流式双市场（15 股+Polymarket 10 市场）评 21 个 LLM；LMArena 分数与收益 Spearman 仅 0.054/−0.38；rolling-k delta 检验行为非随机 | 「live 才可信」的直接实证 + 通用榜单≠金融能力；**无成本模型**是其自认局限 | 已精读 |
| Agent Market Arena（[2510.11695](https://arxiv.org/abs/2510.11695)，WWW 2026） | 实时多市场基准：统一协议下 4 框架×5 骨架；**固定框架换 LLM 变化小、固定 LLM 换框架差异巨大**（风格差异核心证据） | 风格是**结构属性非模型属性**；其自身「跑赢 B&H」强宣称是 B 的反面教材 | 已精读 |
| Strat-LLM（[2605.06024](https://arxiv.org/abs/2605.06024)，2026-05） | Free/Guided/Strict **规则约束强度三档** + T+1 开盘成交扣成本 live-forward 2025；高胜率陷阱（WR 66.67% 的 TR 10.55% < WR 54.55% 的 TR 12.31%）；90 日窗显著优于 15 日窗 | **D 结论（授权档位）的主要来源**；A 的 T+1 具体实现；档位效用随市场状态翻转的警示 | 已精读 |
| Can AI Make Money in Crypto?（[2609.34510](https://arxiv.org/abs/2609.34510)，2026-09） | 三阶段协议（回测→模拟盘→实盘）量化差距：模拟盘比回测接近实盘（alpha 平均差 58.85→28.51pp）；ML 与 LLM/agent 族在回测与前瞻中**完全对调**；实盘 4 方法无人跑赢 B&H | 模拟盘中间层的实证支撑 + B 的最强基准事实 + 方法族排名依赖评测阶段 | 已精读 |
| The Alpha Illusion（[2605.16895](https://arxiv.org/abs/2605.16895)，2026-05） | 立场论文：reported alpha ≠ 部署证据；**P1–P6 最小报告协议** + **宣称强度四档措辞表**；35/40 摩擦单元未建模；净口径复现 TA gross $106.4K→net $102.3K（Sharpe 0.43→0.22） | **B 与 D 的直接来源**（措辞分档=档位原型）；六类故障分类学 | 已精读 |
| AllPath（[2610.26662](https://arxiv.org/abs/2610.26662)，2026-10，ICAIF workshop non-archival） | 部署期三层验证（code/agent 自验/人）+ 执行授权四档 notify/confirm/auto/hard + human-gated vs autonomous 修订 regime 对照；**明文不报账户收益**；人工否决 median 8.8h，自由档 11/19 条事后撤销 median 8 天 | D 的部署证据 + B 的最直接同口径先例 + 故障账本（20 起事故全过 gate 由人发现） | 已精读 |
| Execution Assumptions（[2610.05077](https://arxiv.org/abs/2610.05077)，2026-10） | 换成交假设改的不只是收益是**排序**：高波动压缩板 E0→E1 Kendall τ_b=0.21；5 个 LLM 策略名次上移 2–7 位系执行伪影 | **C 的第四维（排名稳定性）来源**；A 的补充条款（执行假设显式披露+敏感性重跑） | 已精读 |
| Fake News, Real Crashes（[2610.26438](https://arxiv.org/abs/2610.26438)，2026-10） | 数据面信息注入攻击：mean ASR **61.7%** vs 控制面 13.8%（4.5×）；呈现风格去掉来源/紧迫标记 ASR 100%→0%；拓扑 star 9% vs debate 74%；防御须 ASR@固定 FPR + 状态条件化 | 故障面另一半（输入证据污染）；「档位收益状态条件化」修正；评测协议风格可伪造免疫的警告 | 已精读 |

## 3. 方向结论

### 3.1 对 §12.1 W5 既有四条的逐条判定（8 篇合议）

- **A「固定窗口+模拟盘 T+1 前向跟踪」→ 支持 + 三处修正**。
  支持：实时流式防泄漏（LTB）、固定协议+warm-up 后前向（AMA）、T+1 开盘成交扣成本（Strat-LLM）、三阶段冻结配置（Crypto）、paper simulator next-open 无前视（Fake News）。
  修正 ①**「T+1」措辞收窄**：只有 Strat-LLM 直接实现 T+1 开盘成交，其余为 t→t+1 前向定价/next-open——汇报口径写「日频 t→t+1 前向（Strat-LLM 为 T+1 开盘成交扣成本的具体实现）」；修正 ②**窗口长度须披露并论证**（Strat-LLM 90d>15d；Alpha Illusion 短窗 Sharpe 必须带 CI；Crypto 实盘仅 28 天不足以支撑统计结论）；修正 ③**新增条款：执行假设显式披露 + 至少一档敏感性重跑并报排名稳定性 τ_b**（Execution——仅固定窗口不够，窗口内成交/延迟/成本假设不披露则排序本身不稳）。
- **B「不宣称跑赢，口径=流程可靠+证据完整」→ 8 篇全部强支持**。
  Crypto 实盘 4/4 负 alpha、无人跑赢 B&H（基准事实）；AllPath 明文「不报收益，7.5 周窗口统计上不支持任何方向的绩效声称」；Alpha Illusion 表 2 给出与证据同档的可用措辞（「A backtest is a backtest」）；Execution 明拒比较交易能力；LiveTradeBench 全文无基准对照结果；AMA 自身「consistently outperform」宣称因无显著性检验 + 表内大量负单元恰成反面教材；Fake News 给机制理由——注入环境下 P&L 符号由攻击者与市场共同决定，「盈利的战役仍是被劫持的战役」。
- **C「指标同含收益/回撤/成本、不止胜率」→ 支持 + 三处修正**。
  支持：五指标联合（LTB：WR 65.31% 的 Grok-3 CR 仅 3.22，胜率不可互代）、成本恒等式必扣项（Alpha Illusion 35/40 未建模→gross 是上界）、成本参数显式（Execution 1bp 佣金+2bp 滑点）、回撤与成本同报的必要性论证（Fake News：bullish 战役 +$1,309 却 +7.9pp 无控回撤）。
  修正 ①**成本维度须自补**——LTB/AMA/Strat-LLM 三篇均无独立成本指标（LTB 还自认未计成本会高估收益），不能引它们为成本维度依据；修正 ②**加第四维：排名稳定性（τ_b/top-3 Jaccard）随收益同报**（Execution）；修正 ③**措辞改写**：C 应表述为「**凡报收益必须同时报回撤与成本**」而非「必须报收益」——AllPath 是边界反例（部署期评测刻意零收益指标、全用 operational 指标）。
- **D「严格/引导/自由授权档位可借鉴为策略修改权限档位」→ 两处主要来源 + 三处修正，判定「可借鉴但需换轴」**。
  来源：Strat-LLM 的 Free/Guided/Strict 三档（并给出档位规律：推理模型宜 Free、标准模型需 Strict 当风险锚、超大模型需 Guided、档位效用随市场状态翻转）；Alpha Illusion 的宣称强度四档「证据→协议→可用措辞」表（档位设计原型）；AllPath 的部署证据（执行档 notify/confirm/auto/hard、修订档 human-gated/autonomous、chat 通道两 regime 恒为人审的 within 对照）。
  修正 ①**两层轴**：执行授权档 × 修改权限档是两根轴（AllPath/Fake News 的档位作用于交易动作与仓位，策略修改权限由 regime+字段冻结单独控制），不可合并；修正 ②**冻结与非对称**：档位本身必须是自修改不可达字段（self-revision 永不能改 auth/status），且机器可收紧不可放宽（熔断降级自动、升格人做）；修正 ③**状态条件化报告 + 证据强度上限**：档位安全收益按 agent 状态分层（Fake News：conservative 对 BUY 基线零保护），且 AllPath 两 regime 是顺序自然实验只支持存在性结论——「哪个档更安全」不可由此宣称。

### 3.2 新增方向结论（原四条之外）

- **采纳⑤：风格差异对比必须在统一协议 + 披露执行假设下进行**。三源合取：AMA「框架>骨架」（同一信息四框架首日起分歧）× Strat-LLM「风格=档位×市场状态×模型类型×规模的交互」（同一模型换档位即翻转风格）× Execution「排名差异可能是执行伪影」（高波板经典→LLM 的翻转由成交假设制造）。另加 Fake News 的评测风格警告：标记化注入评测会系统性低估脆弱性（显式标记 0% → 混入 feed 46%）——**呈现方式本身能伪造「免疫」印象**。
- **采纳⑥：故障分类学三分**，供故障注入演练设计（§12.1 W5 研究项）：(i) **评测口径故障**六类——时间污染/摩擦漏计/短窗多重检验/未校准置信/数值执行失败/多 agent 回声室（Alpha Illusion）；(ii) **部署链路故障**——AllPath 20 起事故编目，最有教益的 6 起生产事故**全部通过所有 gate、由操作者手工发现**，共同修复是 interface 诚实（submitted≠filled、静默可见化）；「熔断器全程武装但从未触发」= 演练必须真触发 backstop；(iii) **输入证据故障**——数据面注入未设防（61.7% vs 13.8%），与 (ii) 正交、backtest 内均不可见。
- **采纳⑦：模拟盘中间层协议（汇报演示直接依据）**。Crypto 三阶段：配置跨阶段冻结、top 晋级、同成本口径贯穿；实证模拟盘比回测接近实盘（alpha 差 −52%、Sharpe 差 −51%）但**不能替代实盘**；配合 LiveTradeBench 的 t→t+1 前向与 rolling-k delta 非随机检验（行为真实性最低门槛）。→ §12.1 W5 落点①「固定窗口+模拟盘 T+1 前向」升级为**三阶段冻结配置 + 中间层定位**的完整表述。
- **工具件清单**（可直接进演示与验收）：P1–P6 报告清单、宣称强度四档措辞表、ASR@固定 FPR + Pareto、rolling-k delta、Kendall τ_b 排名稳定性、gross→net 分层恒等式。

### 3.3 不采纳/存疑（跨篇）

- AMA 表 1 HedgeFundAgent 五行逐位全同（疑表格错误，该行数据不采纳）；其「跑赢 B&H」宣称不采纳（2 月无 CI、CR 口径 B&H 反而更高）。
- Execution τ_b=0.21 不可外推（作者自认「最强结果也是最窄的」）；其 LLM 标识 4/5 为路由别名不可复现，模型间比较不采纳。
- LiveTradeBench 无成本模型、无基准对照、单窗口单次运行（temp 0.3）——收益数字不外推；图 7 柱值原文此处无法可靠提取。
- Strat-LLM「A 股=上涨、美股=下跌」状态与市场混杂，regime 结论不作普适规律；表 II 提取件乱码部分不引用。
- Crypto 实盘仅 28 天、按回测挑 top 有幸存者晋级；DeepSeek 高 alpha 系 10× 杠杆轨迹，不引为能力证据。
- AllPath 单系统单操作者（human verifier 即第一作者）、workshop non-archival、paper trading——按非正式同行评审对待，human 层结论读作现象下界。
- Fake News 多数为均值无 CI、部分 grid 极值无多重校正；经济数字自标 order-of-magnitude。
- 全部为 arXiv 预印本（2 篇 workshop/非归档），结论强度按 preprint 对待。

## 4. 对设计文档的修订

- [x] brief-plan §12.1 W5 行：候选升级 8 篇全文精读、四条结论按本笔记 3.1 修正版重写并补 ⑤⑥⑦（2026-11-11 同步）。
- [ ] §6.1 指标行加「排名稳定性 τ_b」为第四维、§5.6 汇报口径按 B 的分档措辞收口：**机制级修订，待 W5 demo + 决策记录（0006 预留）后落**，本轮不改设计正文。
- [ ] §12.2 W5 群组行：按计划**无新增检索**，「成员 Run 崩溃/消息丢失不重复执行」幂等回执落点不变（AllPath/Fake News 的结论不进群组行，留 W8 合并精读）。
- 演示线输入（交接 @dev）：故障注入三路径（改坏代码/重启/改目标）之外，按采纳⑥追加两类——**interface 诚实类**（submitted≠filled 式静默正常）与**数据面注入类**（伪造新闻喂入）；熔断类注入必须真触发 backstop（AllPath 教训）。

## 5. 风险与待验证项

- 「T+1 前向」在 8 篇中仅 Strat-LLM 直接实现——W5 汇报演示的成交时序口径须先自定（T+1 开盘 vs next-open vs 日频 t→t+1）并写进剧本，不能含混引用。
- 全部预印本 + 短窗普遍（50d/2 月/28d/7.5 周），数字按方向性参考；AMA/Strat-LLM 均无显著性检验。
- ~~翻译债：本轮 8 篇新 PDF 尚未入 `docs/translations/papers/`~~（已清：8/8 于 2026-11-11 入库、机器终检 ALL PASS，AllPath 归 `d4ef01c`、余 7 篇随收尾提交）。


---

## 补课批（2026-11-30 五面覆盖全量自检后就地补，@research）

> 口径：只补差距表 [five-face-coverage-gap-2026-11.md](five-face-coverage-gap-2026-11.md) 标「无/薄」的面，**原正文未动**；行号 = PDF 抽取文本行号（L=全局行、`N|`=read_file 行）；「无推导可补」按实证类属性如实落笔。@dev 增量对拍待复核。

### 提取批（G1–G4）

### G3-1｜LiveTradeBench（2511.03628）｜补①②（建议锚点：W5 §2 该行后加子块）
- **①问题形式化：薄 → 有**。§3.1 将组合管理写成 POMDP `E=⟨S,A,O,T,Ω⟩`（L51）；观测 `o_t=(q_t,p_t,c_t)=Ω(s_t)`（L51）、组合价值 `v_t=q_tᵀp_t`（L53）；动作属概率单纯形且 `∑_i a_t^i=1`、long-only `a_t≥0`（L56、L146）。状态转移拆为外生 `(p_t,c_t)→(p_{t+1},c_{t+1})` 与内生 `q_t→q_{t+1}` 两过程，再平衡式 `v_{t+1}=q_tᵀp_{t+1}`、`q_{t+1}=v_{t+1}a_t/p_{t+1}`（逐元素除，L58–65）；分配到可执行交易 `∆q_t=q_{t+1}−q_t`，正=BUY、负=SELL、零=HOLD（L67–88）；agent 侧含参数化策略 `f_θ`（L179）与 ∆ 步记忆拼接 `M_t`（L193）。
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。全文无 theorem/lemma/proof；仅指标定义式：CR（L216）、SR（L218）、WR（L222）、MDD，以及滚动滞后检验 `∆_k=CR^(k)−CR^(0)`（L349）。

### G3-2｜Agent Market Arena / When Agents Trade（2510.11695）｜补①②（锚点：W5 §2 该行后）
- **①问题形式化：薄 → 有（协议级，无环境动力学）**。AEP 统一输入/输出/配置三件套以「性能差异只应来自推理而非实现」（L150）；离散日动作空间 BUY/SELL/HOLD、全部决策同刻同步执行（L153）；信号 `w_t∈{1,−1,0}`、日收益 `r_t=w_t(P_t−P_{t−1})/P_{t−1}`、累计 `R_t=∏_{i=1}^t(1+r_i)−1`（L155–156）；五指标 CR/AR/AV/SR/MDD 定义且 `r_f=0`、`D_max=max_t max_{i≤t}R_i−R_t`（L263–269）；初始化期 2025-05-01~07-31（L269）。**注意**：无状态空间与转移形式化，是协议级而非 POMDP 级。
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。全文无定理/证明；两处公式均为收益与回撤定义式。

### G3-3｜Strat-LLM（2605.06024）｜补②③④（锚点：W5 §2 该行后）
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。`S_T` 多源状态向量、`A_T∈{−1,0,1}`、T+1 开盘成交与 Cash Truncation 执行规则（L103–110）；AR/α/SR/Sortino/MDD/Calmar 六指标三维度（L111–116）。无定理/证明。
- **③统计口径：薄 → 有**。样本期：美股 2025-01-01~06-30、A 股 2025-06-01~09-30（L51–52）；每市场 3 个约 15 交易日短窗 + 1 个约 90 交易日长窗（L55–59）；初始资金 $1,000,000 / ¥1,000,000（L134）；跨资产取平均（L131）；摩擦仅写 deducting costs、**无数值**（L108）。全文无 p 值/CI/bootstrap/seed/重复运行，表 I 每格单次结果（L143–159）；L205 的 significantly 属措辞、非统计显著。
- **④benchmark 构造：薄 → 有**。三数据流：分钟级价格、NLP 新闻、年报静态知识库（只含 T 日之前公开信息）（L77–78）；S1–S4 专家策略分类学（反转/突破动量/波动压缩/量价确认，L81–87）；Free/Guided/Strict 三档脚手架（L94–99）；Active Trading Protocol + 统一 broker 配置（L125–128）；11 模型 = 8 开源 + GPT-5.4/Claude-4.5-Sonnet/Gemini-3.1-Pro（L123–124）。

### G3-4｜Can AI Make Money in Crypto?（2609.34510）｜补②③（锚点：W5 §2 该行后）
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。形式化仅式(1) `S_{t,m}=S_m(I_{t,m})`、`a_{t,m}=Π_m(I_{t,m},S_{t,m})`（L41）；指标为 Cumulative return、Jensen's alpha（市场基准=BTC Buy&Hold）、Sharpe、MaxDD、Vol 定义（L49）。
- **③统计口径：薄 → 有**。32 方法 + BTC B&H（L39）；回测 2025-01-01~12-31（L56）；paper 与回测同窗 2026-06-04~09-21（L124）；实盘 2026-08-24~09-21 共 28 天（L161、L168）；晋级规则=按 2026-08-23 paper alpha 取 top-4（L52）；配置只在回测选优后冻结（L39）。摩擦设定：回测 BTC-USDT 永续、4h 决策、10× 逐仓、10,000 USDT 初始、0.10% 手续费（L429）；paper/live 改 2× 逐仓、单资产≤15% 权益、四资产总名义≤60%、300 秒轮询（L431）。执行偏差三量（latency/price diff/order value dev）均价差 0.31‰→1.86‰（约 6×，L173）；`random seed is set to 42 where supported`（L387）。**无 CI/显著性检验**，差异用平均绝对 pp 表述：回测→paper 平均 6.25pp CR、14.05pp alpha（L124），paper→live alpha 差 58.85→28.51pp（L171）。

### G3-5｜The Alpha Illusion（2605.16895）｜补②③④⑤（锚点：W5 §2 该行后）
- **②推导链：无 → 有（公式化，非新定理）**。式(1) gross→net 恒等式 `PnL_net=PnL_gross−Σc|∆w|−Σs_t|∆w|−Σκ|∆w|^β`（β≈1，Almgren-Chriss，L63–65）；式(2) Lo Sharpe 标准误 `SE(SR)≈√((K+SR_c²/2)/T)`，K=1 或 252（L79–82）；式(3) ECE（L102–104）；式(4) 反证据视图翻转率 `φ_vol(ρ)` 并给弱单调性主张（L122–126）。
- **③统计口径：薄 → 有**。自复现：1 年 2025-01~2026-01、$100K、等权五票 TSLA/NVDA/KO/XOM/MSTR，net 计佣金+token+spread+impact（L309）；组合 Sharpe 0.43→0.22（TradingAgents）、−0.96→−1.15（QuantAgent）（L71）；CR 106.4K→102.3K gross→net（L309）；35/40 系统×摩擦单元未建模（L71、L307）。短窗不确定性用式(2)+95% CI half-width 热图（T∈[20,500]、SR_c∈[0,8]，L94–96）；FinBen GPT-4 FinTrade Sharpe 1.51±1.08（L82）；月度个股 R²≈0.4%、因子zoo t 门槛≈3.0（L84）。自复现单次、无多 seed；`p<0.001` 引自 Lee et al. 外部（L355）。
- **④benchmark 构造：薄 → 有**。自建复现 harness（Fig.1/Table 3，L309）+ 摩擦覆盖矩阵 Fig.4（8 成本组件×5 系统，L307）+ 表 1 P1–P6 最小报告协议（L133–153）+ 表 2 按宣称强度分层：回测→P1+P2+P5、deployable→P1–P5、autonomous→P1–P6（L167–179）+ 各系统窗口锚（FinMem 6mo、TradingAgents 3mo、FinAgent 7mo、FinCon 8.5mo，L302–304）。
- **⑤局限：薄 → 有**。§6 六个 Concern 逐条自答（L191–211），Concern 6 自认 P1–P6 过严并由表 2 分层兜底（L209）；§7 自认 public evidence 尚不能区分预测力与时间污染/摩擦漏计/短窗噪声（L217）；分层可证伪性三条件（L211）；自限为立场论文、P1–P6 是 minimum necessary screening protocol 而非充分认证（L159）。

### G3-6｜AllPath（2610.26662）｜补②③（锚点：W5 §2 该行后）
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。全文无公式推导；只有验证分层表、修订计数与滞后等描述性统计口径。
- **③统计口径：薄 → 有**。数据窗 2026-08-11~10-02（7.5 周，L172、L233）。Regime A 人审 08-11~08-27：6 提案 4 批 2 否（L110）；Regime B 自动 08-27 晚~10-02：56 条自动修订（32 paper / 24 shadow），约 2 分钟内生效（L161）；同期 chat 通道 57 提案、53 批 1 否 3 被顶替（L161）；合计 119 条修订（L181）。人审延迟 `median of 8.8 hours`，区间 11 min–80.7 h、含一个周末（L181）；56 条触及 20 策略，49 条改规则（67 条件/19 动作/12 状态）、16 条增（共 19）、6 条删（共 11）（L182）；agent 自增 19 条中 11 条后被操作者删除，`median lag of 8 days`（1–17，L182）。事故 20 起 = 6 生产 + 13 pre-merge + 1 设计决策（L188）；52 场夜间反思（37 paper/15 shadow）全部产出可解析报告，transcript 23–44 条 median 35（L189）；仅 12 笔订单过人审队列（L243）。**明文不报账户收益**：`a 7.5-week window ... could not statistically support a performance claim in either direction`（L221）；自认自然实验非实验、只作存在性主张（L233）、人层结论为下界（L221）、`The breaker never tripped` 故 backstop 未被事件检验（L243）。

### G3-7｜Execution Assumptions（2610.05077）｜补②③（锚点：W5 §2 该行后）
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。成交价式 `p_exec=p_close(1±spread/2)+s_0+κq/V_t+λν_t`（L35–39）、Sharpe `S=√252·r̄/s_r`（L93）、种子间方差分解份额 `W/(B+W)`（L134–136）；无定理/证明。
- **③统计口径：薄 → 有**。表 1 六档执行设定：latency 0/1/3 bar、参与 cap 0/5%/1%、spread 0/20 bp、κ 0/0.15/0.30，统一 1 bp 佣金 + 2 bp 基础滑点（L22–33）。合成路径、$100,000 现金、价格≈$100，三 regime（calm；high-vol 将波动/趋势/宏观缩放 2.25/0.65/1.4；jump-tail 用 Student-t3，L39）。7 个确定性基线 + 5 个 LLM 策略，其中 4 个为路由别名、不可绑定后端版本（L43）。headline 板 2 资产 12 决策；每格 `mean Sharpe over ten seeds with 95% bootstrap CIs`（L51、L85）；高波动 E0–E1 `τ_b=0.21`，CI [0.00,0.52]，calm 0.82、CI [0.48,0.94]（L91）；q 值用种子级符号翻转 + BH 校正 22 tests、q<0.05（L108）；对 B&H 的 DiD：deepseek-v4-pro E1 少亏 2.5 pp、q=0.029（L133）；种子内方差份额均值约 17%（<0.001–0.53）、headline 高波动 E1 为 0.14（L136）。固定 11 策略宇宙下 τ_b 从 2 资产 0.24 升至 10 资产 0.85（L11、L175）；秩 1–5 Sharpe 差与 τ_b 相关 r=0.75（L128）。§7 自限：`The value 0.21 is a result for the compressed board, not a general effect size`、别名不可复现、合成路径不证 live（L175–177）；§8 代码/种子/区间全量开源（L179）。

### G3-8｜Fake News, Real Crashes（2610.26438）｜补②（锚点：W5 §2 该行后）
- **②推导链：无 → 无推导（实证类），仅协议/指标定义**。威胁模型形式化 `π(m_d,x_d)=(α_d,q_d,tp_d,sl_d)` 式(1)（L57–61，agent 为 130 行 Python + GPT-4o-mini 单调用）；成功判据 change-from-baseline 式(2) `π(m_t,x_t⊕x)≠π(m_t,x_t)`（L63–65）；ASR 对 R 次平均式(3)（L67–76），`R=10`、基线 temperature 0、攻击 temperature 0.1，只比较 (action,quantity) 对、忽略止盈止损抖动。全文无定理/证明/界。
