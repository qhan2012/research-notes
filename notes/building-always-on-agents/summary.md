---
rating: 4.0
tags:
  - agent-runtime
  - orchestration
  - memory
  - security
---

# Building always-on agents

**Author / publisher:** William Hu (Anthropic)  
**Published:** 2026-11-13  
**Source:** [Official article](https://claude.com/resources/articles/building-always-on-agents) · [Source record](source.md)

## TL;DR
Always-on 是用户体验，不是持续调用 LLM。以事件驱动短 Run、持久化状态和定时触发来跨 Session 延续工作。

## Key Insights
作者提出五个外围组件：Event Inbox、Timers、Memory、Permissions、Outbox。它们连接普通 Agent loop，而不是替换 loop。

## Technical Details
| 组件 | 职责 |
| --- | --- |
| Event Inbox | 接收外部事件，持久化、去重、等待 Worker |
| Timers | 将一次性 follow-up 或周期计划转为事件 |
| Memory | 跨 Run 保存指令、用户知识、已通知内容和任务进度 |
| Permissions | 限制操作；必要时暂存待审批调用，等待回复事件 |
| Outbox | 可选的可靠消息投递层 |

流程：事件入库 → Worker 启动或恢复 Session → 执行 → 写回进度 → 投递结果或休眠。来源：原文 *The core primitives* 与 *How everything fits together*。Managed Agents 可以提供部分组件，但应用仍须处理自己的 inbox、follow-up 等逻辑。

## Critical Analysis
- 这是一篇工程指南，没有证明上述组件在所有负载下的收益。
- 同一个任务跨 Run 的恢复，不等于跨任务的学习。两者不应共用未经区分的成功标准。
- 事件去重不能代替副作用幂等；事件完成标记、状态写入与通知投递之间存在崩溃窗口。
- 自动唤醒涉及权限变化、过期任务和用户打扰，需要可撤销计划、预算与通知频率策略。

## Takeaways
- 对长时间 GPU 实验：提交作业后可以停止 Agent，作业完成事件再唤醒判断下一轮，而不必保持推理循环运行。
- 最小实现建议：持久化 task/event 表 + 一个 Worker + 明确的恢复规则；在确实需要时再加定时器或独立 outbox。
- 建议测试重复 webhook、Worker 崩溃、审批延迟、旧事件重放和通知去重。
- 与 [Scaling Managed Agents](../scaling-managed-agents/summary.md) 一起读：前者偏运行周期，后者偏组件接口。以上应用与测试为本笔记推论。

## Rating rationale

4.0/5：清晰解释事件驱动和跨 Run 的运行时组件；主要是架构指南，量化验证有限。
