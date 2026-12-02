---
rating: 4.5
tags:
  - evaluation
  - agent-harness
  - memory
  - verification
  - rsi
---

# A Survey on Evaluation of LLM-based Agents

**Authors:** Asaf Yehudai et al.  
**Version:** arXiv:2503.16416v2 (2026-04-23); Findings of ACL 2026  
**Source:** [Paper](https://arxiv.org/abs/2503.16416v2) · [Source record](source.md)

## TL;DR

这是一篇 Agent Evaluation 的学术地图，而非提出新评测框架的实验论文。最值得关注的研究缺口是：如何区分底层模型和 Harness 对性能的贡献，如何从执行轨迹定位失败，以及如何在资源预算和安全约束下评价 Agent。对 RSI 而言，单一成功率不能解释应该更新哪项资产，更不能证明更新具有跨任务泛化收益。

## Key Insights

- 评价对象应明确：单项能力、特定应用、通用任务，还是完整系统（§2–4）。
- Benchmark 不只是题库；环境、交互方式、评分与安全约束共同定义了被测能力（§5）。
- 过程评价可以提供诊断线索，但从 Trace 直接推断因果关系并不可靠（§6）。
- 作者提出将 Model、Harness 和 Memory/Planning 等组件独立控制，以研究各自的贡献（§7.2）。

## Technical Details

### 1. 阅读地图

| 章节 | 重点 | 阅读用途 |
| --- | --- | --- |
| §2 / Appendix B | Planning、Tool Use、Reflection、Memory | 选择能力级测试 |
| §3–4 | 垂直应用与通用 Agent | 选择目标任务分布 |
| §5 | 数据、环境、接口、指标、鲁棒性 | 定义公平可复现的评测 |
| §6 | Stepwise / Trajectory Evaluation、实验平台 | 建设诊断基础设施 |
| §7.2 | 粒度、成本、自动化、安全、模型与 Harness 解耦 | 提炼研究问题 |
| Appendix A / E | 文献筛选方法与选型建议 | 核对覆盖范围 |

Appendix A 说明了关键词搜索、前后向引用追踪、筛选及专家咨询方法。作者维护了[配套文献索引](https://github.com/Asaf-Yehudai/LLM-Agent-Evaluation-Survey)，可用于后续人工选题。

### 2. 候选 Benchmark 索引

以下是从论文筛选出的入口；用途为本笔记的选型判断，不代表作者排名或已完成测试。

| Benchmark | 候选用途 | 论文位置 |
| --- | --- | --- |
| Terminal-Bench | CLI / 环境操作 | §3.2, E.2 |
| SWE-bench Pro | 复杂代码修改 | §3.2, E.2 |
| ScienceAgentBench / PaperBench | 科学代码与复现 | §3.3 |
| StreamBench | 随任务流积累经验 | B.4 |
| LoCoMo | 长期记忆 | B.4 |
| PlanBench | 规划 | §2, B.1 |
| BFCL | 工具选择和调用 | §2, B.2 |
| LLF-Bench / LLM-Evolve | 反馈与反思 | §2, B.3 |
| AppWorld / GAIA | 多工具操作与综合能力 | E.5 |

优先进一步调查 Terminal-Bench、StreamBench、ScienceAgentBench。它们分别对应真实执行、经验累积、科学任务，仍需核对现行版本、许可证、运行环境和成本。论文 §7.2 还指出 Harbor 与 Exgentic 是统一模型/Harness 评测的相关工作。

### 3. 过程评价的选择

Reference-based 方法依赖预期路径，易复核但可能惩罚正确的替代解；reference-free 方法容许不同求解路径，但更依赖 Judge 的可靠性。建议先检查任务最终环境状态，再按需分析步骤、约束和异常行为；不要把工具路径完全相同作为通用成功条件。

## Critical Analysis

- 综述没有统一重跑所有 Benchmark，因此不能将不同论文、模型、预算、环境下的 Pass Rate 直接比较。
- §3.2 对 SWE-bench Pro 的早期 Pass@1 描述和 Appendix E.2 的较新 SOTA 描述反映不同结果快照；不能当作同一实验的冲突或当前排行榜，使用前应追溯具体版本和测评配置。
- Trace 中的异常可能是失败的症状而非原因；多个组件共同导致失败时，强制单标签分类会误导学习。
- Memory、Self-Reflection 的能力级评测不能单独证明持久资产更新具有长期收益。
- 评价本身会消耗计算资源。更长 Trace 与更多 Judge 调用并不自动提供更高诊断质量。
- 动态 Benchmark 有助于避免饱和，但更新后会削弱跨时间直接比较。应保留冻结的回归集合，同时维护独立新任务。
- RSI 资产晋升、负迁移和持续优化的预算分配不是本文已经解决的问题。

## Takeaways

以下为针对 groove 的研究建议，区别于论文的综述结论。

**A. 解耦模型与 Harness。** 在相同任务、可用工具语义、环境、总预算和固定 Grader 下，交叉比较多个 Model × Baseline Harness / groove / groove + RSI。记录实际成本，并报告模型与 Harness 的交互效应，而不只报告平均增益。

**B. 失败归因。** 将失败划分为可验证的候选假设，而不是直接写入长期记忆：

| 假设 | 建议验证 |
| --- | --- |
| Planner 选择错误方向 | 替换候选 Strategy 后受控重跑 |
| Executor 缺少方法 | 注入正确 Skill，对照结果 |
| KB 未被检索 | 用 gold retrieval 检查召回 |
| KB 已读但错误使用 | 固定正确 Context，检查实际决策 |
| Verifier 错误放行 | 回放已知错误产物和正确对照 |
| Runtime 故障 | 独立复现环境或工具错误 |

归因置信度不足时保留多个假设；验证失败不意味着对应资产一定应修改。通过 ablation 或 counterfactual replay 检查因果解释。

**C. 区分三类学习结果。** Self-correction 修正本次输出，reflection 形成经验候选，self-improvement 则要求持久化更新后在独立未来任务上取得可靠收益。Development、Validation 与 Final Test 应分离，避免重复筛选污染验收。

**D. 成本与正确性共同评价。** 对 GPU 优化记录正确性通过率、固定 workload 的性能增益、GPU-hours、Token cost、wall-clock 与评测开销。在正确性门槛之上比较性能收益与资源成本；可额外报告相对性能增益 / 总 GPU-hours，但比值不能替代原始指标或 Pareto 分析。

**E. 阅读关联。** [Demystifying Evals](../demystifying-evals-for-ai-agents/summary.md) 负责评测方法，[Hurdle](../hurdle-agent-eval-framework/summary.md) 提供实现参考，[Agent Memory](../components-of-agent-memory/summary.md) 讨论记忆机制，[Hillclimbing](../automating-eval-design-and-hillclimbing/summary.md) 讨论迭代优化，[Verification](../claude-code-verification/summary.md) 讨论验收可信度。本文作为跨主题的选型地图，不替代这些原始资料。

## Rating rationale

4.5/5：覆盖广、结构清晰，有明确文献检索方法、正式发表记录与实用选型建议，尤其值得长期参考其模型/Harness 解耦与轨迹评测研究问题；作为综述，没有统一复现实验或直接验证 RSI 方案，且评测工具与排行榜时效性较强。
