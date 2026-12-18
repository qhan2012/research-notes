---
tags:
  - evaluation
  - agent-harness
  - agent-runtime
rating: 4.5
---

# Quantifying infrastructure noise in agentic coding evals

## TL;DR

Agent 评测包含运行环境；固定模型和任务仍不足以保证公平比较。

## Key Insights

原文区分保障资源与硬性上限。放宽限制既可能减少基础设施故障，也可能让 agent 使用原本不可行的策略。

## Technical Details

见原文 “How we got here”：同一 Claude、harness、任务集，比较六种资源配置。Terminal-Bench 2.0 从严格限制到无上限，成功率相差 6 个百分点（p < 0.01）。约 3x 余量是该实验的校准结果，不是通用配置。

## Critical Analysis

作者对其他模型的泛化证据有限。本文分析：不能把资源导致的失败全部剔除；若目标是生产约束下的成功率，它们也是产品结果的一部分。

## Takeaways

以下是 Groove 实验建议，尚未实现：

- snapshot 外另存环境 manifest：镜像、CPU/RAM request 与 limit、并发、超时和网络策略。
- A/B 交错运行；分别报告任务失败、基础设施失败与总成功率。
- 先做 A/A 检查噪声；若新 KB 触发更重的工具操作，记录资源消耗。

## Rating rationale

4.5/5：以受控实验揭示重要混杂因素，适合长期参考；具体余量与效应大小仍需按工作负载复测。

[原文与来源记录](source.md)
