---
tags:
  - inference
  - gpu-systems
  - evaluation
  - learning
rating: 4.5
---

# Defeating Nondeterminism in LLM Inference

## TL;DR

这是一篇技术博客。它区分重复执行确定性与 batch invariance：相同 kernel 输入重跑可保持一致，但请求所在 batch 改变后，归约顺序可能变化，最终导致同一请求生成不同结果。文中给出 batch-invariant kernels 及推理、RL 实验。

## Key Insights

“Batch invariance and determinism” 将浮点非结合性、batch 依赖的实现策略与服务负载变化串起来。问题不能笼统归因于 GPU 并发；固定完整输入下可确定的计算，组合进动态 batching 服务后，对单个用户仍可能表现为非确定。

## Technical Details

“How do we make kernels batch-invariant?” 讨论 RMSNorm、矩阵乘法和 attention 的归约顺序；attention 还需处理 KV cache、prefill/decode 分块和固定 split-size。“Experiments” 报告在指定 Qwen3-235B 配置、单个 prompt、temperature=0 的 1000 次生成中，默认得到 80 种 completion，启用其 kernels 后全部一致。这是特定配置的作者实验，不是跨平台保证。“True on-policy RL” 还研究采样端与训练端数值一致性及 importance weighting 对照。代码链接见 source.md，未在本次收录中运行。

## Critical Analysis

机制解释与实现示例很有价值，但不能把文中对 forward kernels 的概括外推到全部架构、量化和分布式实现。作者明确把并行归约留在讨论范围外，部分 attention 改动在文章发布时未包含于代码释放。其性能实验显示额外开销；确定性不是免费，也不等于正确性。推理端一致性本身不足以保证训练端 logprob 完全一致。

## Takeaways

以下为本笔记建议：自托管推理先固定版本、硬件、模型和 prompt，分开测试相同 batch 重跑与不同 batch/背景负载；检查 logits（若可得）、token 序列、解析答案和任务结果。Groove 可用其定位服务噪声，不能因此省掉环境隔离和重复试验。使用第三方 API 时应记录可见条件并承认无法控制 batching，不能把所有差异归咎于 KB。

## Rating rationale

4.5/5：从系统机制、kernel 设计到实验形成完整解释，对推理与 RL 工程有直接参考价值；适用配置、性能代价和跨平台边界仍需自行验证。
