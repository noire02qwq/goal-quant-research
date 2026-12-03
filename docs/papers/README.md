# 论文 PDF 归档

研究涉及的论文下载 PDF 后归档于此（docs/CONVENTIONS.md §3.4）。

## 命名

- arXiv 论文：`arXiv-<ID>.pdf`，如 `arXiv-2404.12345.pdf`（ID 不含版本号，取最新版）。
- 非 arXiv 来源：`<短名>-<年份>.pdf`，短名小写连字符。

## 引用方式

- 文献笔记/决策记录中引用时同时给出：相对路径 `docs/papers/<文件名>.pdf` + 在线链接（arXiv abs 页或官方文档 URL）。
- 无在线链接的引用视为未溯源，不得作为设计依据（CONVENTIONS §3.3）。

## 索引

| 文件 | 论文 | 在线链接 | 引用于 |
|---|---|---|---|
| arXiv-2608.03836.pdf | Resume Means Resume: A Machine-Checked Conformance Contract for Checkpoint, Interrupt, and Resume Semantics in Workflow Persistence Layers | https://arxiv.org/abs/2608.03836 | docs/literature/W1-durable-scheduling-recovery.md |
| arXiv-2608.14380.pdf | AgentRewind: Recoverable Execution for Long-Horizon LLM Agents | https://arxiv.org/abs/2608.14380 | docs/literature/W1-durable-scheduling-recovery.md |
| arXiv-2609.34215.pdf | Same Winners, Different Success Rates: Evaluating How LLM Agents Recover from Failures | https://arxiv.org/abs/2609.34215 | docs/literature/W1-durable-scheduling-recovery.md |
| arXiv-2610.27645.pdf | CUA-Recovery: Benchmarking Error Recovery in Long-Horizon Computer-Use Agents | https://arxiv.org/abs/2610.27645 | docs/literature/W1-durable-scheduling-recovery.md |
| arXiv-2610.14515.pdf | SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration | https://arxiv.org/abs/2610.14515 | docs/literature/W2-context-memory-distillation.md |
| arXiv-2610.34724.pdf | Harness-Model Collaboration for Long-Horizon Continual Learning | https://arxiv.org/abs/2610.34724 | docs/literature/W2-context-memory-distillation.md |
| arXiv-2610.38573.pdf | CALM: Conflict-Aware Lifecycle Memory Governance for Long-Horizon Language Agents | https://arxiv.org/abs/2610.38573 | docs/literature/W2-context-memory-distillation.md |
| arXiv-2610.26995.pdf | SPEM: Structure-Aware Procedural Memory for Efficient Skill Use in LLM Agents | https://arxiv.org/abs/2610.26995 | docs/literature/W2-context-memory-distillation.md |
| arXiv-2605.17937.pdf | BacktestBench: Benchmarking Large Language Models for Automated Quantitative Strategy Backtesting | https://arxiv.org/abs/2605.17937 | docs/literature/W3-backtest-reliability.md |
| arXiv-2601.13770.pdf | Look-Ahead-Bench: a Standardized Benchmark of Look-ahead Bias in Point-in-Time LLMs for Finance | https://arxiv.org/abs/2601.13770 | docs/literature/W3-backtest-reliability.md |
| arXiv-2608.27734.pdf | What survives honest evaluation? Leakage-safe, search-aware assessment of LLM-driven trading strategy discovery | https://arxiv.org/abs/2608.27734 | docs/literature/W3-backtest-reliability.md |
| arXiv-2605.23959.pdf | When Alpha Disappears: A One-Switch Benchmark for Decision-Time Leakage in Financial Backtests | https://arxiv.org/abs/2605.23959 | docs/literature/W3-backtest-reliability.md |
| arXiv-2610.03080.pdf | MintEval: Do LLMs Implement the Trading Strategy You Asked For? A Behavioural-Equivalence Benchmark | https://arxiv.org/abs/2610.03080 | docs/literature/W3-backtest-reliability.md |
| arXiv-2611.11588.pdf | FinCutBench: A Continually Updated Benchmark for Measuring the Temporal Boundaries of LLM Financial Knowledge | https://arxiv.org/abs/2611.11588 | docs/literature/W3-backtest-reliability.md |
| arXiv-2611.06607.pdf | Hard to Fool: A Bounded LLM Research Loop for Quantitative Finance, and What Two Dozen Campaigns Found | https://arxiv.org/abs/2611.06607 | docs/literature/W3-backtest-reliability.md |
| arXiv-2610.26101.pdf | QuantHarness: Reliable Before Profitable — Governing Financial Strategy Development with LLM Agents | https://arxiv.org/abs/2610.26101 | docs/literature/W3-backtest-reliability.md |
| arXiv-2610.35835.pdf | I-HITL: Inalienable Human-in-the-Loop | https://arxiv.org/abs/2610.35835 | docs/literature/W4-hitl-approval-authorization.md |
| arXiv-2609.21081.pdf | Loopjacking: Hijacking Human-in-the-Loop Approval | https://arxiv.org/abs/2609.21081 | docs/literature/W4-hitl-approval-authorization.md |
| arXiv-2610.22987.pdf | From Approval to Abuse: Privilege Escalation Attacks on Harness-Protected Coding Agents | https://arxiv.org/abs/2610.22987 | docs/literature/W4-hitl-approval-authorization.md |
| arXiv-2611.04086.pdf | Permitted but Unauthorized: Affordance-Induced Delegated-Scope Violations in Multi-Agent LLM Systems | https://arxiv.org/abs/2611.04086 | docs/literature/W4-hitl-approval-authorization.md |
| arXiv-2605.06320.pdf | Improving the Efficiency of Language Agent Teams with Adaptive Task Graphs | https://arxiv.org/abs/2605.06320 | docs/literature/W3-backtest-reliability.md |
| arXiv-2610.07860.pdf | WorkflowOps: Learning Agent Collaboration Priors for Multi-Agent Workflow Orchestration | https://arxiv.org/abs/2610.07860 | docs/literature/W3-backtest-reliability.md |
| arXiv-2610.17143.pdf | OpenDGO: Benchmarking Multi-Agent Organizations Across Diverse Application Domains | https://arxiv.org/abs/2610.17143 | docs/literature/W3-backtest-reliability.md |
| arXiv-2604.02770.pdf | Improving Role Consistency in Multi-Agent Collaboration via Quantitative Role Clarity | https://arxiv.org/abs/2604.02770 | docs/literature/W3-backtest-reliability.md |
| arXiv-2505.13516.pdf | HALO: Hierarchical Autonomous Logic-Oriented Orchestration for Multi-Agent LLM Systems | https://arxiv.org/abs/2505.13516 | docs/literature/W3-backtest-reliability.md |
| arXiv-2511.03628.pdf | LiveTradeBench: Seeking Real-World Alpha with Large Language Models | https://arxiv.org/abs/2511.03628 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2510.11695.pdf | When Agents Trade: Live Multi-Market Trading Benchmark for LLM Agents（Agent Market Arena） | https://arxiv.org/abs/2510.11695 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2605.06024.pdf | Strat-LLM: Stratified Strategy Alignment for LLM-based Stock Trading with Real-time Multi-Source Signals | https://arxiv.org/abs/2605.06024 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2609.34510.pdf | Can AI Make Money in Crypto? Measuring the Gap from Backtests to Real Markets | https://arxiv.org/abs/2609.34510 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2605.16895.pdf | The Alpha Illusion: Reported Alpha from LLM Trading Agents Should Not Be Treated as Deployment Evidence | https://arxiv.org/abs/2605.16895 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2610.26662.pdf | AllPath: Layered Verification for a Deployed, Self-Revising LLM Trading Agent under Human-Gated and Autonomous Regimes | https://arxiv.org/abs/2610.26662 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2610.05077.pdf | How Execution Assumptions Change Short-Horizon Sharpe Rankings: Evidence from a Synthetic Trading Benchmark | https://arxiv.org/abs/2610.05077 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2610.26438.pdf | Fake News, Real Crashes: Information Injection Attacks on LLM Financial Trading Agents | https://arxiv.org/abs/2610.26438 | docs/literature/W5-real-eval-fault-style.md |
| arXiv-2602.14670.pdf | FactorMiner: A Self-Evolving Agent with Skills and Experience Memory for Financial Alpha Discovery | https://arxiv.org/abs/2602.14670 | docs/literature/W2-context-memory-distillation.md |
| arXiv-2507.21046.pdf | A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve | https://arxiv.org/abs/2507.21046 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2607.07663.pdf | Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops | https://arxiv.org/abs/2607.07663 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.23068.pdf | The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements | https://arxiv.org/abs/2611.23068 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.03219.pdf | Can Coding Agents Sustain Continual Evolution without Forgetting? | https://arxiv.org/abs/2611.03219 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.18856.pdf | Self-Improvement Memory Enables Continual Recursive Self-Improvement | https://arxiv.org/abs/2611.18856 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.22299.pdf | Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses | https://arxiv.org/abs/2611.22299 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.30405.pdf | Optimistic Online Learning for Coding Agents with Aggregate Feedback | https://arxiv.org/abs/2611.30405 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2611.30916.pdf | TrialAgentBench: Evaluating AI Agents for Clinical-Trial Analysis and Long-Horizon Drug-Development Decisions | https://arxiv.org/abs/2611.30916 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2610.41564.pdf | Verify–Backtrack Loop: Structured Precondition Recovery for Long-Horizon Language Agents | https://arxiv.org/abs/2610.41564 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2604.23194.pdf | From Coarse to Fine: Self-Adaptive Hierarchical Planning for LLM Agents | https://arxiv.org/abs/2604.23194 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2611.23476.pdf | GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance | https://arxiv.org/abs/2611.23476 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2611.14326.pdf | When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents | https://arxiv.org/abs/2611.14326 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2610.18813.pdf | Self-Evolving Agent Harness | https://arxiv.org/abs/2610.18813 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2611.05313.pdf | MDSKILL: Learning to Internalize Skill Memory through Multi-View Distillation | https://arxiv.org/abs/2611.05313 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2611.24578.pdf | BaseRSI: Recursive Self-Improvement of a Base VLM via Training-Free Harness Internalization | https://arxiv.org/abs/2611.24578 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2607.12455.pdf | EVOQUANT: Self-Evolving Verifier-Guided Strategy Optimization for Robust Quantitative Trading | https://arxiv.org/abs/2607.12455 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2602.07085.pdf | QuantaAlpha: An Evolutionary Framework for LLM-Driven Alpha Mining | https://arxiv.org/abs/2602.07085 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2602.00080.pdf | The GT-Score: A Robust Objective Function for Reducing Overfitting in Data-Driven Trading Strategies | https://arxiv.org/abs/2602.00080 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2602.23330.pdf | Toward Expert Investment Teams: A Multi-Agent LLM System with Fine-Grained Trading Tasks | https://arxiv.org/abs/2602.23330 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2611.33652.pdf | Self-supervised Clipped-objective RL Framework for Risk-aware Portfolio Management | https://arxiv.org/abs/2611.33652 | docs/literature/three-angle-new-papers-2026-11.md |
| arXiv-2510.21861.pdf | Mirror Loop 原文（2607.07663 转引的关键证据链，裁③取原文） | https://arxiv.org/abs/2510.21861 | docs/literature/W6-self-evolution-rsi.md（待补课段改引） |
| diving-reliable-self-evolving-2026.pdf | Diving into Reliable Self-Evolving Agents: A Survey（Preprints.org 202609.0913，非 arXiv 来源按短名-年份归档） | https://www.preprints.org/manuscript/202609.0913 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.21056.pdf | Evaluation-Free Recursive Self-Improvement for Coding Agents | https://arxiv.org/abs/2611.21056 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.06328.pdf | EvoCodeAgent: Project-Level Code Generation via Architecture-Code Co-Evolution and Experience-Guided Repair | https://arxiv.org/abs/2611.06328 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.07595.pdf | Evolver: Turning Agent Exploration into Evolving Capabilities | https://arxiv.org/abs/2611.07595 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2611.07624.pdf | Beneath the Surface: What We Overlook When We Talk About Agent Evolution | https://arxiv.org/abs/2611.07624 | docs/literature/W6-self-evolution-rsi.md |
| arXiv-2503.01935.pdf | MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents | https://arxiv.org/abs/2503.01935 | docs/literature/W4-hitl-approval-authorization.md（§4 群组候选） |
| arXiv-2507.19457.pdf | GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning | https://arxiv.org/abs/2507.19457 | docs/literature/W6-self-evolution-rsi.md（harness 进化基线三篇，@user 2026-12-01 指名纳入） |
| arXiv-2603.28052.pdf | Meta-Harness: End-to-End Optimization of Model Harnesses | https://arxiv.org/abs/2603.28052 | docs/literature/W6-self-evolution-rsi.md（同上） |
| arXiv-2605.23904.pdf | SkillOpt: Executive Strategy for Self-Evolving Agent Skills | https://arxiv.org/abs/2605.23904 | docs/literature/W6-self-evolution-rsi.md（同上） |
