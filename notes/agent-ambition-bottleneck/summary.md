---
rating: 4.5
tags:
  - human-ai
  - strategy
  - verification
  - orchestration
  - rsi
---

# Your Ambition is your Agent's Bottleneck

**Author:** Addy Osmani  
**Published:** 2026-12-02  
**Type:** Insight  
**Source:** [Original](https://x.com/addyosmani/status/2128026328871952420) · [English mirror](https://www.techtwitter.com/articles/your-ambition-is-your-agent-s-bottleneck-2128026328871952420) · [Chinese translation](https://www.hubwiz.com/blog/your-ambition-is-your-agents-bottleneck/) · [Source record](source.md)

## TL;DR

Agent 降低实现成本以后，生产系统的限制可能转移到验证、决策和及时停止无价值的尝试。目标应从生成更多产物转向获得更多经过验证的成果。作者以组织流程和产品决策为中心，并没有证明 Agent 普遍具备 10–100 倍的实际生产力。

## Key Insights

- 不要用过去的人力成本直接推断今天可探索的任务范围；给出目标、护栏和可检查的完成定义，而不是预设所有步骤。
- 生成能力与验证能力必须共同扩展，否则只会增加待审查的库存。
- 将探索性实现和长期维护承诺分开，预先定义保留阈值及停止日期。
- 失败任务也是能力边界的测量样本，值得在条件变化后重新测试。

## Technical Details

### 1. Bottleneck migration

原文 *The ladder: 2x, 5x, 10x, 100x*（图表见中文翻译）是思考实验，而非 benchmark。

| 假设成本改善 | 需要重构的层次 | 下一瓶颈 |
| --- | --- | --- |
| 2x | Tool | Review |
| 5x | Process | Coordination |
| 10x | Verification | Checking |
| 100x | Decision | Judgment |

### 2. Constraints and verification

原文 *Why not tomorrow?* 建议通过大幅缩短假设工期，区分不可消除的约束、历史流程遗留和验证缺口。不是交付承诺。

原文 *Slop also scales* 提及自动检查、安全发布、真实反馈及事前质量定义。*Product ambition 1* 按风险和验证难度决定自动化及人工审查程度。

### 3. Experiment funnel and kill criteria

原文 *Product ambition 2–3* 建议通过内部试用、用户测试和小范围试验逐步筛选原型，再对少量候选使用昂贵的最终测试。探索功能应在开始前设定指标、截止日期和可控影响范围；未达标准则默认停止。

### 4. Operational signals

原文 *Earning each zero* 提出三个可观察信号：

- Verification: revert rate。
- Decision: evidence-to-decision latency。
- Kill: 未达预设阈值的实验中按时终止的比例。

原文 *Keep an impossible list* 建议以 IMPOSSIBLE.md 记录失败任务、prompt、context 和未通过的 check，并随模型及验证方法改善而重试。

## Critical Analysis

以下为本笔记的独立分析。

- **生成速度不是端到端吞吐量。** 可以把 Agent 生产看成流水线：经过验证的产出受最慢阶段的处理能力限制。提升 generation concurrency 而不增加 verification capacity 会累积队列，并可能增加过时工作和集成冲突。
- **能力探测不等于可靠交付。** 一次成功的高难任务不能证明相同策略在不同任务上可靠。需要固定任务分布、重复试验、失败分类和资源预算。不能将 2x/5x/10x/100x 当成已证实的量化增益。
- **瓶颈未必在人类。** GPU 系统研究仍受模型推理能力、实验时长、资源、环境稳定性和领域知识约束。对无法低成本验证的研究方向，生成更多代码不一定提高研究速率。
- **Proxy evaluation 有选择偏差。** 逐层筛选只有在低成本指标对最终目标有足够预测能力时才有效。需要抽样复查被淘汰的候选，估计 false-negative rate。
- **Revert rate 并非 correctness 的充分代理。** 未被发现的错误不会产生回滚；回滚也可能来自需求改变。还应追踪 escaped defects、correctness regression、decision queue age 和维护成本。
- **Kill 不等于删除知识。** 停止一个实验、回滚代码和判定某种 Strategy 永久失效是不同决定。应保留证据和重试条件，避免损失负向经验。
- **人类责任与自动化边界。** 可以自动执行明确的预算和安全阈值，但不能把 LLM 的主观置信度作为高风险业务或实验授权。

## Takeaways

以下为针对研究型 Agent / groove 的建议，而非原文已实现或验证的机制。

### A. Budget-aware experiment funnel

用固定 GPU-hours 下的 verified improvement 衡量研究效率，而非 Iteration 数或产出的 patch 数。示意：

| Gate | 方法 | 目的 |
| --- | --- | --- |
| G0 | 代码与理论分析 | 排除明显不可行的假设 |
| G1 | Microbenchmark / mini reproducer | 低成本区分候选 |
| G2 | Reduced workload | 检查真实系统交互与趋势 |
| G3 | Full benchmark | 验证性能、正确性与稳定性 |

预先设定每级成本上限、通过条件及不确定结果的处理方式。随机复查部分被早期拒绝的候选，评估代理指标误杀情况。保留 baseline 与环境版本，避免把噪声当作改进。

### B. Kill Decision as a first-class operation

将停止条件写入 Campaign State 或 Strategy，而不是每轮重新由 LLM 临时决定。例如定义 budget exhausted、hypothesis falsified、no progress、environment invalid、human stop 五类原因。

Judger 输出带证据的 continue / pivot / stop / inconclusive 建议；Orchestrator 强制执行硬预算和权限约束；Recorder 持久化决定与失败证据。环境故障不自动算作 Strategy 失败，停止也不意味着任务不可解决。

### C. Capability regression benchmark

把 IMPOSSIBLE.md 进一步组织为可复现的失败任务集。以下是示意记录，不是真实实验：

```yaml
task_id: intermittent-nan-reproducer
goal: isolate a minimal reproducer
model_version: example-model
harness_version: example-harness
strategy_version: example-strategy
budget_gpu_hours: 8
outcome: unresolved
failed_check: reproduces original failure
evidence: trace-and-artifact-reference
suspected_failure_mode: insufficient-discriminating-experiments
retest_on:
  - model-change
  - strategy-change
  - verifier-change
```

区分两种重试：固定原始任务、环境与 verifier 来测量模型或 harness 的能力变化；允许改进规格、检查与工具来测量整个系统的演进。后者不能直接归因为模型能力提升。保留未用于资产更新的独立任务集，防止针对失败清单过拟合。

### D. Minimal experiment

比较固定预算下的全量评测、分层评测、分层评测加预定义停止规则。记录经过验证的性能收益、GPU-hours、误淘汰率、失败类别、验证与决策等待时间。先检验简单策略，再决定是否引入自动化预算分配和复杂的 learning scheduler。

相关笔记：[Verification](../claude-code-verification/summary.md) · [Automating eval design and hillclimbing](../automating-eval-design-and-hillclimbing/summary.md) · [UCE](../unified-context-evolution/summary.md) · [Trace evaluation](../practical-guide-evaluating-agent-traces/summary.md)。

## Rating rationale

4.5/5：将生产瓶颈迁移、验证基础设施、实验筛选、停止规则与能力重测串联成可操作的组织设计思路，长期参考价值较高。主要依据经验、类比和概念框架，缺少受控的生产力或 Agent 能力实验；不因作者身份或对特定项目的相关性而给满分。
