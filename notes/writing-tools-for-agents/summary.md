---
tags:
  - tools
  - evaluation
  - context-engineering
  - agent-harness
rating: 4.5
---

# Writing effective tools for agents — with agents

## TL;DR

工具设计可以通过真实任务评测持续改进，包括接口、描述和返回内容。

## Key Insights

原文建议围绕任务组织工具，减少功能重叠，并提供高信号、可控制长度的结果。正确解法可能有多条，评分不应强制唯一调用序列。

## Technical Details

见原文 “How to write tools” 与 “Principles for writing effective tools”：先建原型，再评测并分析调用记录，让 agent 提出修改，用 held-out tasks 验证。指标覆盖完成率、耗时、token、调用次数和错误；响应可提供 concise/detailed 两种模式。

## Critical Analysis

内部工作流结果不代表所有模型和工具集都会同样受益。本文分析：接口合并还需检查权限、事务边界和部分失败语义；更少调用不自动意味着更可靠。

## Takeaways

以下是 Groove 实验建议，尚未实现：

- 固定 KB 内容，只比较查询接口与返回字段，避免同时改数据和接口。
- 结果保留来源、版本和继续读取入口。
- 针对错误参数、遗漏证据及重复调用分别设计任务，用独立任务集验收。
- 根据可观察的动作、返回值和最终状态评判，不要求访问模型私有推理。

## Rating rationale

4.5/5：给出了可执行的评测与工具迭代流程；内部案例的效果仍需外部复现。

[原文与来源记录](source.md)
