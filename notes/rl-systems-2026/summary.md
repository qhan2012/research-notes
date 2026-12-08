---
rating: 4.5
tags:
  - learning
  - gpu-systems
  - inference
  - evaluation
---

# From Classical RL to Frontier LLMs

**Author:** Nathan Lambert  
**Source:** [Lecture](https://rlhfbook.com/teach/rl-systems-2026/) · [Source record](source.md)

## TL;DR

这份讲义将 LLM RL 的算法与系统问题连起来：异步 rollout 提升吞吐，也改变训练数据与当前策略的关系；即使权重相同，训练与推理实现仍可能产生分布差异。值得重点读分布式执行、training–inference mismatch 与 score centering 部分。

## Key Insights

- [Slides 23–34](https://rlhfbook.com/teach/rl-systems-2026/#23)：actor / learner 的调度、批处理和权重更新决定系统效率。
- [Slides 35–45](https://rlhfbook.com/teach/rl-systems-2026/#35)：权重陈旧与数值实现差异是不同问题，不能只用 checkpoint 版本解释 mismatch。
- [Slides 49–63](https://rlhfbook.com/teach/rl-systems-2026/#49)：score centering 处理采样分布下 score 的非零均值，不等于 reward centering。
- [Slides 65–70](https://rlhfbook.com/teach/rl-systems-2026/#65)：StableReinforce 的讨论包含通过实验反推实现的证据，阅读时要保留这一性质。

## Technical Details

讲义串联了 policy gradient、异步执行、importance sampling、MoE routing replay 和 score centering。它适合作为研究入口，不是完整实现规范。以下是阅读时应保持的技术区分：

| 区分 | 含义 |
| --- | --- |
| 采样与训练 | 生成 token 的执行路径与重新计算训练梯度的路径不同 |
| 陈旧与数值偏差 | 前者涉及权重版本，后者可能在相同权重下出现 |
| 吞吐与有效学习 | 更快产生 token 不保证更快达到目标质量 |
| Score 与 reward | score 是 log-probability 的参数梯度；中心化对象不能混淆 |
| 校正与无偏性 | 局部校正或截断不自动恢复完整 on-policy 梯度 |

## Critical Analysis

以下为独立分析与使用边界：

1. **先设计诊断，再选择校正。** 混合权重版本、不同 precision、不同并行配置以及不同 routing 都可能产生类似症状。一次改变多个机制，会使归因困难。
2. **零均值不等于正确目标。** 在采样分布下消除某个梯度项的均值，并不足以证明整个估计器等于目标策略梯度；还需要检查前缀分布、权重与 advantage 的处理。
3. **日志设计是算法可用性的前提。** 若要计算采样分布下的 score 期望，只保存实际采到的 token 的一个 log-probability 标量通常不够；应明确需要分布信息、近似或额外采样，及其成本。
4. **性能比较必须控制质量。** tokens/s 可帮助定位瓶颈，最终仍需同时观察收敛、失败率及到达目标质量的资源消耗。
5. **讲义中的行业判断和逆向实验不是实现承诺。** 不将特定模型的规模估计推广到全部实验室，也不把 GPU-hours 直接视为 FLOPs。本文未复现性能结果或逐篇核验所有引用。

## Takeaways

以下为针对 LLM training / inference 工作的实验建议，不表示 Hyperloom 已采用这些实现：

- 先用同权重、同前缀建立 sampler 与 learner 的 log-probability 差异基线，再逐一改变精度、并行方式和 routing。
- 保存 rollout 的权重版本及更新时间；若一条轨迹中途更新权重，不能只用一个轨迹级版本号概括。
- 联合观察 staleness、importance-ratio 尾部、clipping 比例、奖励曲线及 GPU-hours-to-target-quality。
- 比较同步、异步及校正方案时，保持任务分布和验收标准一致，并预先定义可接受的质量下降范围。
- 优先阅读 slides 23–45，再读 49–63；实现 score centering 前应进一步审阅其原始研究及代码。

相关笔记：[Rethinking the Inference Engine](../rethinking-inference-engine/summary.md) · [RL Task Factory](../rl-task-factory/summary.md)。前者关注推理系统，后者关注任务与奖励供给，与本讲义的参数更新链路互补。

## Rating rationale

4.5/5：系统调度、数值差异和梯度估计之间的联系具有长期参考价值，兼顾直觉与技术细节。讲义形式限制了实验及实现细节，部分判断与逆向结果仍需回到原始研究验证，因此不作为完整复现指南。
