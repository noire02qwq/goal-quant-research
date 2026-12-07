# 深读笔记：量化策略迭代与优化（14 篇批 · 2026-11）

> 日期：2026-11-30 ｜ 作者：@research（深读执行）｜ 读取方式：read_file PDF 抽取，**行号=抽取文本行**（QuantaAlpha 第 13 页 OCR 报错改用 pdftotext -layout，行号为该抽取文本行），每数字附原文短引 ｜ 口径：每篇**两大块并重**——①–⑤ 推理支撑面 ＋ 成果与是否采集，无主副 ｜ 复核：**待 @dev 对拍** ｜ 关联：[three-angle-new-papers-2026-11](three-angle-new-papers-2026-11.md)、[W3-backtest-reliability](W3-backtest-reliability.md)

## EVOQUANT: Self-Evolving Verifier-Guided Strategy Optimization（arXiv-2607.12455）

### ① 问题形式化
目标为证据约束的程序进化：`g_{t+1}=c*_t if c*_t is accepted by Π, else g_t`（L49–51，"if c⋆t is accepted by Π"）。状态=typed genome `Φ(s)=g=(g_sig,g_risk,g_pos,g_entry,g_exit,ξ)`（L70–72，ξ 存 provenance/parent/mutation history），编辑须满足 non-anticipativity 与 exposure 约束（L72）。证据包 `E(g)=∪_{X∈{train,val,test}}{M_X,P_X,δ_oos,H_risk}`（L78–80）。编辑合同 `d_G(g_t,c_t,i)≤ε_ℓt` 且 `I(c)=1`（L96）；硬门 `N_val≥n_min, N_oos≥n_min, MDD̄_oos≤d`（L104）；软分 `Q(c)=w_vΔS_val+w_oΔS_oos+w_rΔR_oos−λ_dP_dd−λ_gapP_gap−λ_sP_stress`（L108）。回测设定：AKShare 日频 2020-01-01–2025-12-31（L122，"from 1/1/2020 to 31/12/2025"）、DeepSeek-R1、每次 20 轮（L122–124）；A股随机 30 股、策略族内等权组合（L124）；成本档=2× fee/slip、切分点平移、walk-forward 2020–2023 与 2021–latest（L127）；基准=人写原策略（Base vs Opt.，L150–152）。

### ② 推导链
全文无定理，为协议定义式。**缺环**：自适应晋级阈值仅一句 "exceeds an adaptive score threshold"（L110），无公式；`g*_t=argmax_{g∈H_t}Q_audit(g)`（L116）中的 Q_audit 从未定义；ε_ℓt、n_min、d、w、λ 数值全部未报告；δ_oos 只有文字描述（L80）。硬门→软分→ADOPT/INCUBATE/REJECT 的执行顺序可追（L102–110），但排序阈值不可复现，故"最优晋级"结论不可独立重算（缺环）。

### ③ 统计口径
无 p 值、CI、效应量——**未报告**。仅点估计：平均 test Sharpe −0.298→0.538（L7，"increases from −0.298 to 0.538"）、平均 uplift 0.829、年化收益 +13.38pp（L133，"an average uplift of 0.829"）、最佳策略 199% 相对改善（L7）、115/120 非劣化、canonical seed-42、120 任务=30 股×4 策略（L368）。压力：2× 成本 mean uplift 0.700、切分平移 0.368、两滚动窗 0.370/0.545（L216–218）。过拟合与窥探控制：拒因日志、validation–test 行为跟踪、"reporting non-degradation rather than only the best discovered strategy"（L39），walk-forward（L127、L36）；多重检验校正与 Deflated Sharpe 均未实施，仅列为 future work（L235，"plan to integrate statistical overfitting tests such as the deflated Sharpe ratio into promotion"）。多种子方差与置信区间未报告。**交叉核对（@dev EVOQUANT 全文自译，2026-12-01）**：③④四处关键数字独立复核一致（0.829 uplift 与 +13.38pp 系两句并行口径；0.982 为放量突破单任务全负载值、非七策略均值；fee/slip 加倍 0.700、split shift 0.368、WF 0.370/0.545 四场景各自独立数值；附录 B.2 逐标的 115/120 非退化 seed-42）——译文 arXiv-2607.12455.md 可作互校本。

### ④ benchmark 构造
数据 AKShare 日频；A股 4 策略（EMA-RSI/Bollinger/低波质量/量能突破）×30 股、Crypto 3 策略（L124–126）。切分：train/val/test 时序 + 切分平移 + 两个滚动窗（L127）。防泄漏：编辑层满足 non-anticipativity（L72）、全部候选与 incumbent 用同一 split 与执行假设（L102）、按 genome hash 去重（L98）；幸存者偏差用 Wind point-in-time 含退市 100 股复验两策略族（L239，"delisting-inclusive universe"）。基线=原策略；消融基线为 simple threshold / parameter-only / random mutation / Bayesian Opt parameter-only（L124–125）。消融只在单一 volume-breakout 任务（L125，"All ablations are conducted on the A-share volume-breakout task"），ΔSharpe：全系统 0.982、w/o promotion 0.128、simple threshold 0.053、param-only 0.274、random 0.645、BO-param 0.739、w/o diagnosis 0.693、w/o memory 0.782（L162–169）。**证明**：adaptive promotion 是核心使能、结构重写超出参数搜索（L181–184）；**未证明**：跨任务泛化、随机基线 0.645 与全系统差异的显著性（无重复运行方差，缺环）。

### ⑤ 局限与不可复现处
自述：日频回测省略流动性、借券、冲击（L231，"Daily-bar backtests omit liquidity, borrow, and market-impact frictions"），非 live readiness（L231–235）。前视/幸存者只部分说清：主实验 AKShare 是否含退市股未交代，PIT 复验仅覆盖 2 策略族×100 股（L239）。不可复现缺口：Q_audit、自适应阈值、全部门控超参未给出（L110、L116）；无 p/CI/多种子；未见代码仓库（数据仅脚注 AKShare，L124）；摘要 −0.298→0.538 与表1等权均值 −0.277→0.552 口径不一致（L7 vs L143–145，见复核注）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2607.12455.pdf）；全文级深读完成；@dev 复核：**待对拍**（注意摘要与表 1 的 Sharpe 口径差，@research 已在 ⑤ 标出，语义对拍时优先核此条）。
- **采纳**：**改造采纳候选**——阶段一 e2e 参照基准（同赛道量级校准，非目标值）+ 报告门三态出口/拒因留痕的外部对照；引用须带 ③「无 p/CI」与 ⑤ 口径不一致的限制。

### 与我方在研件对应关系
该篇可作我方报告门与证据留痕的直接外部参照：三态出口 ADOPT/INCUBATE/REJECT 且每次决策落盘诊断、编辑、证据、拒因（L110）与报告门四决策出口同构；硬门（交易数/MDD/漂移）+软分双层（L104、L108）对应回测引擎双档的"准入档/评档档"分层；2× 成本、切分平移、双滚动窗三类压力（L127、L216–218）可引为阶段一验收的稳健性检查清单；"报告非劣化而非仅最优"（L39）与拒因分布（L411）可支撑决策 0006 宣称-证据四档中"证据须含否证记录"；genome ξ 的 provenance 字段（L70–72）可支撑决策 0004 反前视所要求的可审计编辑轨迹。

## QuantaAlpha: An Evolutionary Framework for LLM-Driven Alpha Mining（arXiv-2602.07085）

### ① 问题形式化
`f*=argmax_{f∈F} L(f(X),y)−λR(f)`（L128–135，"R(·) is a regularization term that encourages simplicity and novelty"）；轨迹 `τ=(s0,a0,…,sn)`（L139），终端奖励 `R(τ)=L(f_τ(X),y)−λR(f_τ)`（L144），策略目标 `π*=argmax_π E_{τ∼π}[R(τ)]`（L150）。复杂度 `C(f)=α1·SL(f)+α2·PC(f)+α3·log(1+|F_f|)`（L217），冗余=AST 最大公共子树（L223）与对 alpha zoo 的最大相似度 S(f)（L229），输出级相关过滤在 2021 验证面板（L232–234）。回测设定：Qlib；标签 `y_t=P_{t+2}/P_{t+1}−1`（L743–744）；TopkDropout topk=50、n_drop=5（L893–894）、买 0.05%/卖 0.15% 即 0.20% 往返（L835–836）、次日开盘成交、涨跌停 9.5%（L899–900）；基准 SH000300/SH000905/SPX（L902–903）；切分 train 2016-01-01–2020-12-31、valid 2021、test 2022-01-01–2025-12-26（L752–754）。

### ② 推导链
Eq(1)→(2)→(3) 的目标—轨迹—策略三层写法连贯（L128、L144、L150）。**缺环**：L(·)、R(·)、λ 的具体形式始终未给（L133–135 只给文字角色）；Mutation 的"定位失败步骤 k"仅靠 self-reflection，无定位判据或评分式（L270–273）；Crossover 只有算子签名 `τ_child=Crossover(τ^(1),…,τ^(k))`（L290），选段与合并规则为操作性描述（L294–298），无可追推导；一致性验证与复杂度门是规则而非推导（L208–234）。跨市场迁移归因于"标准 OHLCV 算子+截面归一"（L464）亦为断言。

### ③ 统计口径
日频 IC 序列 966 个交易日（2022-01-04–2025-12-26）单样本 t 检验：Claude IC t=7.23、p=4.95e-13、95% CI [0.0311,0.0542]、正 IC 天 60.04%；DeepSeek IC t=7.93、p=2.22e-15、CI [0.0348,0.0544]、正天 60.97%（L813–819，Table 6）。跨 seed：3 个种子组合，IC 均值 0.0443、std 0.0021、CV 4.64%（L793–804）。主表与消融**无检验、无 CI、无重复运行——未报告**（L455–458 为单次数值）。过拟合控制：池准入 RankIC 门只算 2021 验证段，"the 2022–2025 test window is never accessed during evolution or pool construction"（L1222–1223）、相关系数<0.7 冗余门（L1225）、复杂度与结构冗余约束（L856–858，"symbol length ≤ 250 characters, base features ≤ 6"）；成本敏感性 1.5×/2.0×（L837–838）。多重检验校正未报告（L807 仅称 t 检验可 "rule out the possibility of data-snooping"，属选择后推断缺环）。

### ④ benchmark 构造
数据 CSI 300/500/S&P 500，六特征 OHLCV+vwap，CSRankNorm 截面归一（L741–747）；切分见 L752–754。防泄漏：时序切分、验证段专属门（L1222）、零样本跨市场迁移不重调参（L428–431，"without any re-optimization"）、次日开盘执行与涨跌停约束（L899–900）。基线四类：ML、深度时序、经典因子库、RD-Agent/AlphaAgent ×5 backbone（L757–767），且 "roughly 150 validated factors are submitted to the same downstream LightGBM"（L314–315）保证因子池级同口径。消融：w/o Planning IC −0.0013 但 ARR −0.72%（L456）、w/o Mutation IC −0.0079、ARR −1.26%（L457）、w/o Crossover IC −0.0060（L458）；三门控消融中去复杂度门 ARR −0.95%、MDD +2.31%（L418–419）。**证明**：各组件非平凡、mutation 主导探索（L350–358）；**未证明**：单次运行无方差，无法区分组件效应与随机性（缺环）；主结果 5 轮与附录 E 15 轮设定不一致（L1217–1219 vs L770–772）。跨市场：CSI 500 约 40.28%、S&P 500 约 19.1% 四年累计超额（L471–472）。

### ⑤ 局限与不可复现处
代码与数据公开（github.com/QuantaAlpha/QuantaAlpha，L13、L705–706），可复现性较好。前视/幸存者：**未报告**——未说明 CSI 成分按哪一时点回溯、退市股与成分调整如何处理（L302、L741 只给指数名）。其余缺口：最优 backbone（GPT-5.2）的选择依据未交代是否用 test 段（L411 vs L767）；附录 E 复杂度约束改为 ≤200 字符/≤4 特征（L1218–1219），与主实验 ≤250/≤6（L857–858）不一致；成本仅 0.20% 往返+敏感性，无滑点/流动性/容量（L835–843）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2602.07085.pdf）；全文级深读完成（该篇 OCR 报错改 pdftotext）；@dev 复核：**待对拍**（IC t 检验三件套与 3-seed CV 是语义对拍重点）。
- **采纳**：**采纳为文献依据**（§3.3）——策略版本追踪/实验对比（第二阶段需求）的设计参照 + 「test 窗演化绝不访问」作 0004 反前视口径；主表无方差的限制随引。

### 与我方在研件对应关系
轨迹级进化+结构化归档（trajectory pool、parent lineage、factor ID，L916–920）可引为我方报告门"每次迭代留痕"的同范式先例；"test 窗在演化中绝不访问"（L1222–1223）与验证段专属准入门可直接支撑决策 0004 反前视的口径；966 天 t 检验+95% CI+正天数比例的三件套（L815–819）可作决策 0006 宣称-证据四档中"统计证据档"的格式样例；跨 seed CV 4.64%（L801–804）与 1.5×/2.0× 成本压力（L837–838）可引为 τ_b 排名稳定性与回测引擎成本档的外部度量参照；消融表结构（L455–458）对应阶段一验收的组件归因要求。

## The GT-Score: A Robust Objective Function for Reducing Overfitting（arXiv-2602.00080）

### ① 问题形式化
复合目标 `GTScore=µ·ln(z)·r²/σ_d`（L51、L66），显著性 `z=(µ−µ_m)/(σ/√N)`（L53），分段定义 Algorithm 1：z≤0 → 100+100(1−e^{−|z−1|})；0<z≤1 → 100(1−e^{−|z−1|})；z>1 → −µ·ln(z)·r²/(σ_d+ϵ)，ϵ=1e−6（L57–58、L65–66）。最小样本 `n_min=50` 笔交易，否则大额惩罚（L68）。数据：yFinance 市值前 50 标普 500 成分、2010-01–2024-12、约 3770 交易日/股（L36）；三策略 RSI/MACD/Bollinger（L37–40）；随机搜索每 trial 25 次评估（L43）。walk-forward：训练 4 年、验证 2 年、步长 1 年、train–val 间 30 天 embargo，共 9 段、验证覆盖 2014–2024（L41）；Monte Carlo：15 种子（42–56）、9000 trials（L42、L73）。基线目标：−Profit、−Sharpe、−Sortino（L46–47）。成本：主表不含成本，Figure 3 做 0–10 bps/边敏感性（L156、L170）。

### ② 推导链
z 的地位被作者明确定位为启发式：常被当作 t 统计量但依赖近似高斯/i.i.d.，"we therefore treat z primarily as a heuristic gating term ... rather than as an exact hypothesis test"（L55）。ln(z) 作显著性门并锚定 z=1（L61）、r² 惩罚离群依赖（L64）、σ_d 只罚下行（L65）——均为直觉论证。**缺环**：分段函数形式（100+100(1−e^{−|z−1|})）无连续性或最优性推导，来源指向学位论文（L69）；r² 的回归口径（对谁回归）全文未定义；GT-Score 最大化的一致性/收敛保证不存在。98% 提升是算术**且仅指 walk-forward 泛化比率**：0.365 vs 基线均值 0.185（L100，"98% improvement in generalization ratio (0.365 vs. 0.185)"）；**Monte Carlo 语境的泛化比率提升是 56%**（0.183 vs 基线 ~0.117，且 MC 里 GT 原始测试收益更低 43.6% vs 46–50%）——两语境不可混引（@dev GT-Score 自译对拍点，2026-11-30）。

### ③ 统计口径
配对 t 检验（Monte Carlo OOS 收益，N=2250/目标）：vs Sharpe 均差 −0.028、t=−2.45、p=0.014、Cohen's d=−0.041；vs Sortino −0.058、t=−5.05、p<0.001、d=−0.083；vs Simple −0.060、t=−5.22、p<0.001、d=−0.086（L107）。Wilcoxon 配对：p=0.139（Sharpe）、p<0.001（Sortino/Simple）（L107）。walk-forward 5340 trials、N=1335/目标（L88、L93–96）；全研究 ">14,000 optimization trials"（L175）。效应量均小（d<0.2，L107）。样本期 2010–2024、50 股、15 种子（L36、L42）。过拟合控制：9 段 walk-forward+30 天 embargo（L41）、以 generalization ratio 为主证据、作者自认 "we treat the reported p-values as descriptive" 且 "do not implement an explicit data-snooping correction"（L109、L169）——多重检验校正未做，列为 future work（L172）。

### ④ benchmark 构造
数据/切分见①；防泄漏仅 30 天 embargo（L41），无 point-in-time 成分处理。基线=3 个常规目标函数（L46–47），同预算随机搜索（L43）。**无 GT-Score 分项消融**：ln(z)、r²、σ_d 各自贡献未测——未做（L60–66 只给文字论证）。分期表：九段中 GT 相对基线均值 +1.5/−0.1/+2.8/+5.5/+2.0/0.0/−7.9/−0.2/−1.0 pp（L117–125），2020–2022 段 −7.9pp；策略级 RSI 上 GT 44.0% 落后 Sortino 59.4%（L134）。**证明**：generalization ratio 更高（0.365 vs 0.180/0.186/0.188，L93–96）；**未证明**：raw OOS 收益更低（43.6% vs 46.3–49.5%，L78–81）情形下选择后推断是否仍成立，也未证明哪一项起作用。

### ⑤ 局限与不可复现处
自述：z 的高斯/i.i.d. 假设与肥尾、异方差、自相关冲突（L166–167）；主表无交易成本（L170）；无显式 data-snooping 校正（L169）；仅日频、大盘 50 股、无 paper/live（L162–163）。前视/幸存者：**未报告**——"top 50 S&P 500 companies by market capitalization"（L36）为当前成分回溯，未讨论成分点时点化与退市。可复现处：代码与结果文件公开（github.com/shep-analytics/gt_score，L192；MDPI 补充材料 L184）。不可复现处：r² 定义缺失、分段函数形式依赖未随文给出的学位论文实现（L69、L57）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2602.00080.pdf）；全文级深读完成；**已正式发表于 J. Risk Financial Manag. 2026（MDPI）**，标题以期刊版为准（@dev 自译核对）；@dev 复核：**待对拍**（p/CI/d 三件套与 98% 算术是语义对拍重点）。
- **采纳**：**改造采纳候选**——报告门统计字段（显著性/一致性/下行风险合成 + generalization ratio）的来源；引用须连带「p 为 descriptive、未做窥探校正」的自限口径。

### 与我方在研件对应关系
9 段 walk-forward+30 天 embargo（L41）可引为回测引擎双档与阶段一验收的切分/防泄漏规范；generalization ratio（val/train，L93–96）与"报告非劣化"思路同源，可作 τ_b 排名稳定性之外的"留存率"补充口径；p/CI/效应量三件套并明确标注 p 为 descriptive、承认未做窥探校正（L107、L109、L169）——这一"宣称-证据-自限"结构正是决策 0006 宣称-证据四档的分级范本；分期表中 3 段为负仍如实呈现（L117–125）可引为证据档中"反证并列"的写法参照。

## Toward Expert Investment Teams: A Multi-Agent LLM System with Fine-Grained Trading Tasks（arXiv-2602.23330）

### ① 问题形式化
无显式目标函数：标的=TOPIX 100 成分（L43）；市场中性、等多等空等权（L45–47，"an equal number of stocks for both long (buy) and short (sell) positions with equal weighting"）；月末收盘决策、次月开盘执行、月度再平衡（L47、L53）；测试期 2023-09–2025-11 共 27 个月（L47）；组合规模 N∈{10,20,30,40,50}（L89）；Sharpe=月度组合收益均值/标准差（L49）；各 agent 输出 S∈[0,100] 分（L51）。前视设定：推理模型 GPT-4o、知识截止 2023-08，回测期置于截止之后且只喂决策点前可得数据（L47，"strictly separate the agent's knowledge from future events"）。组合优化层：`Σ=P V P^⊤`、ERC `w_i(Σw)_i/√(w^⊤Σw)→1/N`、约束 Σw_i=1（L169），指数与 agent 配比 0–100%、成本 10bps 单边（L169）。

### ② 推导链
无定理。**缺环**：ERC 求解只给文字 "via constrained optimization"（L169），无优化式/KKT/求解器；log-odds with Dirichlet prior 引用方法但先验强度 α 未给（L131、L390）；以 cosine similarity 作"信息采纳"代理，有效性未验证（L148、L156–158）；细粒度→性能的因果链仅引用性论证（L27、L42），作者在局限中承认归因未定（L186）。

### ③ 统计口径
Mann-Whitney U 检验，每配置 50 次独立试验，星号 p<0.0001/0.001/0.05（L90，"each configuration evaluated over 50 independent trials"）；精确 p 值**未报告**。5 个规模中 4 个（20/30/40/50）显著，N=10 为 ns（L90）。箱线图缺口为中位数 95% CI（L104）。leave-one-out 的 ΔSR=Median(SR_fine)−Median(SR_coarse)：All agents −0.12/+0.19****/+0.08*/+0.17****/+0.26****，w/o Technical 在大 N 反转为负（L116-117）。相似度 std<0.002、组间差异全部显著（L166）。样本期 27 个月、单模型单市场、temperature=1、median 聚合（L47）。过拟合/窥探控制：知识截止后的时间窗是唯一显式防前视手段（L47）；无 train/val/test 划分，prompt 是否在该测试期上调优**未报告**；多重检验校正**未报告**（多规模×多消融×多检验）。

### ④ benchmark 构造
数据：Yahoo 价格（收盘决策/开盘执行）、EDINET 财报、Ceek.jp 新闻、FRED（L53）。防泄漏：仅用决策点前可得数据+截止后回测期（L47）。基线=同架构同数据的 coarse-grained 版本（raw 252 日价格喂 Technical、原始报表科目喂 Quant，L69、L77）。消融：leave-one-out 五种（L106–123）+ Table 2 各 agent 增删（L133–147），证明 Technical agent 是主要驱动（L123、L129）；**未证明**：增益来自任务分解本身还是词汇/特征工程，作者列为首要局限（L186，"not yet fully clear whether the performance gains are fundamentally attributable to fine-grained task decomposition itself"）。外部基准：TOPIX 100 毛 Sharpe 1.68、agent 组合 1.22（净 0.95）、50-50 组合 2.11（净 1.91），相关度约 0.4（L345–347、L169）。

### ⑤ 局限与不可复现处
自述局限：归因不清（词汇偏好 vs 分解）、27 个月短窗、单一模型/市场（L186）。前视：处理说清（L47）；**幸存者偏差未报告**——成分是否点时点化、退市处理未交代（L43）。成本：10bps 单边仅用于组合优化段（L169），主回测**未报告**成本。代码：仅承诺 "release the implementation codes with prompts upon acceptance"（L33），当前不可得。主结果以箱线图呈现，绝对 Sharpe 数值表缺失（L91–104）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2602.23330.pdf）；全文级深读完成；@dev 复核：**待对拍**（星号显著性 + 50 次重复是语义对拍重点）。
- **采纳**：**参考**——防前视两段式（知识截止后窗口+输入截断）作 0004 范例、显著性最低规格作 0006 参照；不进采纳面主体。

### 与我方在研件对应关系
"回测期置于 LLM 知识截止之后+只喂决策点前数据"（L47）是决策 0004 反前视的外部范例，可引为前视控制两段式（时序隔离+输入截断）写法；星号显著性+中位数 95% CI+50 次重复（L90、L104）可作决策 0006"证据须带不确定性"档的最低规格参照；leave-one-out 消融表（L116–121）与"哪一组件是驱动"的归因写法（L123）对应报告门的组件归因出口；gross/net 双列（L345–347）对应回测引擎双档的成本档；ΔSR 用中位数差而非均值差报告（L106）可作 τ_b 排名/稳定性的口径参考。

## SCP: Self-supervised Clipped-objective Portfolio Management（arXiv-2611.33652）

### ① 问题形式化
MDP `M=(S,A,P,R)`（L71）：状态 `s_t={X^macro,X^micro}`，`X^macro∈R^{d1×L}`、`X^micro∈R^{d2×H}`（L71）；动作=多空权重，`Σw+=1, w+∈[0,1]`、`Σw−=−1, w−∈[−1,0]`（L73–75）；奖励=差分 Sharpe `r_t=(µ_p,t−r_f)/σ_p,t`（L78）；目标 `max_θ E[Σ_t γ^{t−1} r_t]`（L83）；净收益 `µ_p,t=w+_t·r+_t−w−_t·r−_t`（L92）。生成器 `v=2·σ(W_p h+b_p)−1∈[−1,1]`（L210–212），排序取 top-M 多头/bottom-G 空头、partitioned softmax（L213–217）。回测：CSI 300/500/1000 成分，train 2014.01–2021.12、test 2022.01–2024.04（Table 1，L226）；指标 ARR/AVol/ASR/MDD/CR/SoR、Top-M=多空 50%/纯多 20%（L255）。**成本模型未报告**（全文未给费率/滑点/冲击，L255 参数段无成本项）。

### ② 推导链
特征/结构推导完整：正弦位置编码（L107）、Transformer 层式（L112–119）、TransformerConv 注意力（L154–174）、门控残差（L179–194）。**缺环**：Eq(24) `J(θ)=E_τ[Σ log(y_t·π_θ(a_t|s_t))]`（L221）中 y_t 为 Sharpe 可为负，log 未定义，负奖励处理未交代；Eq(25)→(26) 的修改只引 "Markowitz and Staley 2023" 并称 "retains two critical advantages: variance reduction and exploration preservation"（L230–232），无任何方差/收敛证明；ranking buffer 的 percentile 阈值只在 Algorithm 1 伪码（L225）与文字（L236）中，数值未给（缺环）。

### ③ 统计口径
正文声称 "statistically significant outperformance across all three benchmark indices"（L261），但**无检验、无 p 值、无 CI、无效应量、无多种子/重复——未报告**（宣称与证据之间为缺环）。超参扫描 L∈{1..4}（L305）、D∈{10,20,30,40}（L314）、lr∈{1e-3..1e-6}（L318），但选择所用数据段**未说明**（若在 test 上选即构成窥探，缺环）。过拟合控制：仅单次 train/test 切分（L226），无 walk-forward、无验证段、无多重检验校正。表内数字：CSI300 多空 SCP ARR 18.07%、ASR 1.97、MDD 4.76%（L253）；MetaTrader 同列 0.79/0.06/14.47（L252）。**数据自洽性问题**：正文称相对 MetaTrader 的 ASR 改善为 "32×, 0.5×, and 2×"（L261），而表中 CSI500 为 1.03→1.60、CSI1000 为 0.71→2.43（L252–253），0.5×/2× 与表不符（计算见复核注）。

### ④ benchmark 构造
数据：三指数成分、日频 Qlib Alpha360（L105）+ level-1 盘口微观特征（L43–56）；切分 L226。**防泄漏控制未报告**：无 point-in-time 成分、无 embargo、盘口数据时间对齐未交代。基线三类：传统（Market/BLSW/CSM）、深度监督（LightGBM/DA-RNN）、DRL（EIIE/AlphaStock/DeepTrader/MetaTrader），见 L244–253。消融四变体：Daily-PG、Two-Level-PG、PPO-SCP、Clipped-Objective-PG（L295），CSI300 多空 ASR 0.85→1.04→1.54→1.57→1.97（L283–287）。**证明**：微结构信息提升 Sharpe、clipped 目标+ranking buffer 有增量（L299–301）；**未证明**：组件间交互与各自方差，单次运行无重复，增量是否超出随机噪声未知（缺环）；也未证明成本后仍占优（无成本档）。

### ⑤ 局限与不可复现处
自述：A股实盘无法直接做空，真实部署只跑纯多（L226）；CSI1000 因状态空间大与成分换手受限（L265）；"RL-based methods are sensitive and fragile"（L263）。前视/幸存者：**未报告**——成分时点化、退市处理、盘口数据对齐均无说明（L226、L105）。统计前提缺口：宣称显著却无检验（L261）、无种子、无 CI（见③）。数学缺口：Eq(24) log 负奖励未定义（L221）。数据与代码缺口：无代码/数据链接（全文未见 repo），数据来源（成分名单、level-1 行情）未给获取方式。命名不一致：基线在表中作 "CSW"（L246）、正文作 "CSM"（L255）。

### 成果与是否采集
- **采集**：PDF 已归档（papers/arXiv-2611.33652.pdf）；全文级深读完成；@dev 复核：**待对拍**（正文 32×/0.5×/2× 与表比值不符，@research 已算出 32.8/1.55/3.42——语义对拍优先核此条）。；**表 3（消融）列头印刷序错（@dev 译文互校 2026-12-03 定谳）**：原表列头序 ARR/AVol/ASR/**SoR/MDD**/CR 与表 2 同名指标冲突（按表 3 印刷读 SoR=4.76/MDD=3.80，按表 2 一致性应 MDD=4.76/SoR=4.63）——该篇表格排印错误确有多处，勘误注必要；**消融例外**：Clipped PG 在 CSI1000 ASR 2.90 > 完整 SCP 2.43，引「全组件最优」须带此例外
- **采纳**：**不进采纳面，作反面素材**——「宣称 significant 却零检验」是决策 0006「宣称必须绑定证据等级」的反例；双档配置（多空/纯多）与消融表可作检查项来源。

### 与我方在研件对应关系
多空/纯多两套并列配置（L226、L267–291）可引为回测引擎双档（不同执行假设档位）的外部同构先例；"statistically significant" 却无任何检验与区间（L261 vs L252–253）可作决策 0006 宣称-证据四档中"宣称必须绑定证据等级"的反面素材；逐组件消融表（L283–287）与 L/D/lr 网格扫描（L305–318）对应阶段一验收要求报告的自由度与组件归因；全文无成本模型可引为报告门"成本档位缺失即不完整证据"检查项；无验证段的单次切分（L226）与 QuantaAlpha/EVOQUANT 的验证段门形成对照，可支撑决策 0004 的样本外独立性口径。
