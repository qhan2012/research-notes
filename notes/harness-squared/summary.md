---
rating: 4.5
tags:
  - rsi
  - agent-harness
  - strategy
  - memory
  - evaluation
---

# Harness²: Recursive Agent Harnessing for an Open World

**Authors:** Ruiyao Xu, Yanfei Chen, Zhongying CuiZhu et al.  
**Published:** 2026-10-09  
**Type:** Research  
**Source:** [arXiv](https://arxiv.org/abs/2610.14224v1) · [HTML](https://arxiv.org/html/2610.14224v1) · [Source record](source.md) · [Harness-level RSI topic](../topics/harness-level-rsi.md)

## TL;DR

面向任务新颖且缺少标准答案的环境，在当前任务内对比候选行为，再把经对比支持的经验用于下一次 Harness 改进。

## Key Insights

- 区分通用机制与任务领域特化。
- 学习如何改进 Harness，不只是积累解题方法。

## Technical Details

§2.2：先运行 reference；Propose 产生 invariant 与 domain-specific 两种可执行候选；Probe 同配置执行；Compose 根据 trace/diff 选择、合并、修订或保留旧版，再执行组合版本。可并行或串行递归。§2.3：保留 adopted harness 和 EXPERIENCE.md（适用情景、证据、经验）；无支持证据则不新增经验。后续任务从共同 seed 出发，按需复用；stage instructions、decision rule、模型权重不变。

§3–4：三次打乱任务顺序的运行；GLM-5 / Gemini 3.5 Flash × OpenCode / Codex；单步 WorkBuddy 最大 +11.5 points（GLM-5 + OpenCode），JobBench +4.5，LAB Partial +11.8 pp。并行 k=5 相比单步 WorkBuddy 另增 2.9–3.9 points；并非每个设置均优于所有基线（LAB Gemini/Codex 上 Meta-Harness 领先）。

## Critical Analysis

以下为独立分析。

- **No oracle ≠ verified:** 对比两条轨迹能揭示行为变化，但不保证变更修复真正问题，尤其当候选与比较者共享偏见。没有足够证据时应输出未决，而非用相对偏好替代正确性。
- **Recursion scope:** 该论文的 meta-level improvement 主要体现为 library 更新，不是已验证的任意 optimizer control flow 自修改；固定阶段和决策规则应明确保留。
- **Test-time computation:** reference、probes、compose 和再次执行都增加推理成本。并行可减 wall time，但不消除总 token 或 GPU 资源。单次改进分数应与相同执行预算的其他方法比较。
- 任务内编辑可能直接针对输入，需要分别衡量当前任务收益、未见任务泛化、资产污染及部署时的固定成本。

## Takeaways

对 groove 可将 contrastive probing 用于难以自动归因的 Direction：预先记录机制假设，分别提出通用机制候选与领域候选，使用受控实验对比。组合后必须重新验收，不能推断两个有效修改的组合一定有效。

Meta-optimizer 维护证据驱动的 improvement library，与 Solver 的技能和 KB 分开。参考 [Self-Improvement Memory](../self-improvement-memory/summary.md) 的修改历史及 [GUARD](../guard-rsi/summary.md) 的回归约束。GPU 工作优先使用独立数值、性能 oracle；无真值任务由人工或校准评价辅助决策。

实验设计：equal-compute baseline、reference-only、contrastive candidates、composition、跨任务 library；比较有效成功、成本、回归、复用和迁移。该方案尚未实施。

## Rating rationale

4.5/5：双层递归和对比执行为开放式任务提供了具体设计，且有多配置实证。行为对照不等价于可靠验收，额外计算和 library-only meta evolution 限制了其结论。
