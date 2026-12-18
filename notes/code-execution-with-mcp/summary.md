---
tags:
  - tools
  - context-engineering
  - agent-runtime
  - security
rating: 4.5
---

# Code execution with MCP: Building more efficient agents

## TL;DR

让 agent 写代码组合 MCP 工具，在执行环境处理数据，只把必要结果送回模型。

## Key Insights

原文将按需发现工具和执行环境内的数据处理结合，避免模型反复搬运中间结果。

## Technical Details

见原文 “Code execution with MCP improves context efficiency”：通过工具文件/API 按需加载定义，文中报告 150,000 → 2,000 tokens（98.7% 减少）。这是该场景的 token 数变化，不能等同于所有任务的成本或延迟降幅。循环、过滤和状态持久化可在代码内完成。

## Critical Analysis

原文明确要求安全执行环境、资源限制和监控。本文分析：数据不进入模型并不自动保证保密，仍需限制外发、日志及调用权限；代码生成失败和运行成本也要计入。

## Takeaways

以下是 Groove 实验建议，尚未实现：

- 选择大结果集的只读任务，对比直接工具调用与代码组合。
- 固定任务、模型、权限和预算，统计总 token、运行费、延迟及成功率。
- 保存每次实际工具操作的 trace，避免把多个动作藏在一次代码调用后无法审计。
- 加入部分失败、重试和重复执行测试，再考虑开放有副作用的工具。

## Rating rationale

4.5/5：架构简单、适用问题明确，且讨论实施成本；示例数字不是跨任务基准结论。

[原文与来源记录](source.md)
