---
rating: 5.0
tags:
  - rsi
  - evaluation
  - verification
  - agent-harness
  - strategy
---

# GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance

**Authors:** Minghe Zhang, Xuetao Kang, Yifei Ming et al.  
**Published:** 2026-11-17  
**Type:** Research  
**Source:** [arXiv](https://arxiv.org/abs/2611.23476v1) · [HTML](https://arxiv.org/html/2611.23476v1) · [Source record](source.md) · [Harness-level RSI topic](../topics/harness-level-rsi.md)

## TL;DR

把未解决缺口与修改引起的退化分开诊断；结合对比候选和晋升门禁，让持续进化能够拒绝不合适的更新。

## Key Insights

- 保护已经学会的能力与修复未解决问题应同时优化。
- 不晋升是有效决策，不应将每轮更新都视为进步。

## Technical Details

§4：执行前产生 checklist；确定性 sandbox 检查加语义逐项评价。Eq. 4–6：hurt=max(0, previous obedience−current obedience)，gap=1−current obedience，priority=gap+hurt。对比候选、pin 已掌握规则；Soft-HURT (Eq. 11–13) 要求平均净增益超过超噪声退化惩罚，并满足 hurt 数量和 margin；允许受限退化。孤立回归可尝试一次 scope repair，未通过记 rejection ledger。

§6 Table 2–4：Gemini 4 hosted Calendar 43 tasks，ACC 80.80%，25/43 solved；tokens/task 59,651 vs seed 131,032（−54.5%）。v2/v3 不晋升，FWT=0。Drift Gauntlet 四流 0/12 stream-mean drops、post-block forgetting 0，final mean 73.22%。19/19 execution-gated promotions 的 held-out 比较基于 seed W0 在当前 cohort 的成绩，并非每次相对前版本的全量独立检验。

## Critical Analysis

以下为独立分析。

- **Guarantee scope:** 数学保证针对门控 buffer、自评目标及所述假设；不能推出任意未见任务或真实语义正确性无退化。平均增益可掩盖局部失败，特别是罕见能力。
- **Reference-free is not oracle-free evidence:** 自建 checklist 可遗漏用户意图，语义判断仍有偏差。论文在适配之外使用官方 grader 衡量效果；不能将训练时 self-review 当作独立真值。
- **Abstention:** hosted 后两阶段的零 forward transfer 由拒绝更新产生。需要同时衡量稳定性与可塑性，防止冻结所有修改获得虚假安全指标。
- **Measurement:** 54.5% 是部署推理 tokens 相对 seed，不含所有 evolution/标注成本；hosted 对 Meta-Harness 的优势 p=0.11，单个小测试集不能过度外推。
- 相关机制依赖 replay buffer 的覆盖、可观察签名、评价一致性及重复试验；对高风险约束不得采用可补偿均值。

## Takeaways

建议 groove 的 trusted promotion gate 区分硬门禁（正确性、安全、预算）、任务级 regression budget、总体质量–成本收益和不确定性。为新旧候选保存配对 outcome 与 evidence refs；对 protected strata 不允许总体改善抵消回归。缺乏证据时保留 incumbent，并记录拒绝与待验证假设。

实验采用持续任务流（kernel 类型、模型、GPU/通信配置变化），比较 score-only、regularized、regret diagnosis only、regret + gate。按未见任务/任务家族分层，保留 source anchor、rare failures 与 locked tests。报告 checkpoint matrix、worst regression、forgetting、plasticity、abstention、成本和真实数值正确性。注意检验每次晋升相对 incumbent 与 seed 的区别。此为独立研究计划。

## Rating rationale

5.0/5：明确的缺口/伤害分解、受控晋升、漂移任务流及模块消融，提供持续 RSI 稳定性的可复用实验设计；仍需独立复现与真实任务验证。
