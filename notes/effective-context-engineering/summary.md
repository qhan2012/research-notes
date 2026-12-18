---
tags:
  - context-engineering
  - memory
  - tools
  - agent-harness
rating: 4.5
---

# Effective context engineering for AI agents

## TL;DR

Context engineering 是每一步决定模型看到什么，而不只是修改 system prompt。

## Key Insights

原文把上下文看成有限资源，提倡按需检索，也允许预取与自主搜索混合。长任务可使用压缩、持久笔记和子任务上下文隔离。

## Technical Details

见原文 “Context retrieval and agentic search”：先保留路径等轻量引用，需要时读取内容。见 “Context engineering for long-horizon tasks”：压缩历史须保留关键状态；过度压缩可能丢失稍后才有用的信息。

## Critical Analysis

这是工程经验综合，不是完整的策略对照实验。本文分析：不能把“更短”作为优化目标本身；检索耗时、信息遗漏和下游失败都要计入。

## Takeaways

以下是 Groove 实验建议，尚未实现：

- 每个 iteration 记录实际注入的 KB/strategy/skill 条目及版本，区分“库里存在”和“模型实际看到”。
- 分开测试召回、排序、裁剪和呈现策略，保持其余组件固定。
- 比较直接注入、摘要加引用、按需读取三种方案；统计总成本与最终成功率。
- 单 iteration 改善只支持局部判断，仍需验证后续 loop 的累积影响。

## Rating rationale

4.5/5：建立了清晰且可复用的设计框架；缺少统一量化消融，具体策略必须由任务评测决定。

[原文与来源记录](source.md)
