---
rating: 5.0
tags:
  - rsi
  - strategy
  - agent-harness
  - evaluation
---

# Dream-RSI: Recursive Self-Improvement through Evolving Worlds

**Authors:** Tong Zheng, Xidong Wu, Zheng Zhang et al.  
**Published:** 2026-09-14; v2 2026-10-06  
**Type:** Research  
**Source:** [arXiv](https://arxiv.org/abs/2609.14858v2) · [HTML](https://arxiv.org/html/2609.14858v2) · [Source record](source.md) · [Harness-level RSI topic](../topics/harness-level-rsi.md)

## TL;DR

将实验路径本身变成可回放的数据，优化下一轮的探索决策，而不是每次修改策略都重新执行昂贵的 discovery workload。

## Key Insights

- Solver 与 Search Policy 分离；改变后者不要求重新训练前者。
- 历史树可以评估搜索顺序、预算、并发和停止决策。

## Technical Details

据 §3、Eq. 1、Figure 3/5（v2）。在线 policy 选择节点批次，固定 discovery agent 执行并评价候选。离线从根开始，仅揭示所选节点已记录的后继；不可生成未观测结果。扫描预算偏好，用质量–调用次数 Pareto hypervolume 减去顺序执行惩罚评分；候选包含 incumbent，选择历史平均分最高者后重新上线。

| Experiment | Reported result |
| --- | --- |
| KernelBench VGG16 / LayerNorm | 达到相近性能所需 generations 分别约为基线的 1/2.43、1/1.79 |
| ConvDiv / ConvMax | 相近预算下性能分别 2.09×、1.44× |
| TB2.1 (89 tasks × 2 runs) | Terminus-Kira 0.7247 → 0.8090；Claude Code 0.75，Meta-Harness 0.79 |

Kernel 使用 Gemini-3.1 Pro，与固定探索对照；TB2.1 使用 Claude Opus 4.8，反复用全量 suite 评价候选。§5 Table 2 的 ConvDiv 全历史与当前历史对照为 1.90 / 786 calls vs 1.59 / 430 calls。

## Critical Analysis

以下为独立分析。

- **Support limitation:** replay 只能观察历史采样支持范围内的路径，无法反事实预测新的 kernel、并行环境干扰或新的 solver 产出。历史树上的最优不保证在线最优；访问不到的 continuation 应标记 unavailable。
- **Adaptive overfitting:** 对相同历史树反复选择仍会过拟合。全量 TB2.1 被用于搜索，0.8090 不应称为独立 held-out 泛化结果。没有该 harness 实验的同预算固定探索对照，不能把全部收益归因于 replay。
- **Cost:** generation 次数不是 GPU-hours 或总费用。记录 policy development、回放、在线编译与运行、失败及并行资源占用；Table 2 的 compute 不同，不能单独归因给历史数量。
- **Scope:** 具体四个 kernel 的结果不证明所有 workload 或模型皆可迁移。

## Takeaways

对 groove 的独立研究建议：

1. 将候选 artifact revision、parent、direction、观察、资源成本和 verifier 结果绑定为 discovery node。历史分支需保存可恢复的初始状态，而非仅留摘要。
2. Search Policy 先作为可替换的确定性接口：输入可见节点与剩余预算；输出扩展、停止、重新分配资源的动作。真实执行与历史回放共用动作契约，回放不读取未来节点。
3. 比较固定策略、直接历史提示、离线 replay 优化及同预算在线策略优化。开发树与未见任务/硬件配置分离；在真实 GPU 试验独立验证性能和数值正确性。指标：time/GPU-hours per verified improvement、质量–成本 frontier、回放覆盖率和在线收益。
4. 先在可复现的小 workload 验证 policy 选择价值，再考虑昂贵分布式训练任务。

## Rating rationale

5.0/5：将昂贵探索反馈转化为可复用模拟器、给出明确决策接口和多个领域的实测对照，具有长期研究价值。历史支持限制、成本口径及 held-out 问题限制结论，并不削弱核心方法的参考价值。
