---
rating: 4.5
tags:
  - agent-harness
  - agent-runtime
  - context-engineering
  - orchestration
---

# Scaling Managed Agents: Decoupling the brain from the hands

**Author / publisher:** Anthropic Engineering  
**Published:** 2026-04-08  
**Source:** [Official article](https://www.anthropic.com/research/managed-agents) · [Source record](source.md)

## TL;DR
Anthropic 将 Session、Harness、Sandbox 从同一容器中拆开，以可替换接口组织运行时。核心不是固定某种 Agent loop，而是让状态与执行环境的生命周期独立。

## Key Insights
- Session 是持久化事件记录，不等于模型的 Context Window。
- Harness 负责模型调用和工具路由；执行环境按需创建，失败后可重新分配。
- 不应让当前模型能力的局限固化成永久的基础设施约束。

## Technical Details
| 接口（原文示例） | 用途 |
| --- | --- |
| `wake(sessionId)` / `getSession(id)` | 恢复执行 |
| `emitEvent(id, event)` / `getEvents()` | 持久化与读取历史 |
| `execute(name, input)` / `provision({resources})` | 路由动作与分配执行环境 |

原文 *Many brains, many hands* 报告：容器延迟创建之后，p50 TTFT 下降约 60%，p95 下降超过 90%。凭据由独立代理或资源绑定处理，不交给模型。

## Critical Analysis
- TTFT 结果不等于完整任务耗时、成本或成功率改善，缺少可复现的跨架构基准。
- Durable event log 是恢复的前提，不是 exactly-once 保证。若工具已成功产生外部副作用但 Harness 尚未保存结果就崩溃，重试仍可能重复执行。
- 进程状态可丢弃也不意味着所有 Sandbox 文件可丢弃；工作成果必须另有持久化或恢复方案。
- 恢复事件和选择上下文是两种不同职责。前者偏确定性，后者需要检索与判断。

## Takeaways
- 对 groove：保持 Orchestrator 可重启，run state 放在外部；将控制面、执行面和持久化状态分离。
- 建议先定义 ToolExecutor 与 EventStore 接口，再按真实故障场景决定是否引入远程 Sandbox。
- 设计故障注入实验：分别在派发、外部动作提交、记录结果三个边界中断，检查任务是否丢失或重复产生副作用。
- 对照阅读 [Multi-Agent Orchestrator](../multi-agent-orchestrator-from-scratch/summary.md)。以上实验和 groove 映射是本笔记建议，不是 Anthropic 已验证的结论。

## Rating rationale

4.5/5：控制面、状态和执行环境解耦的生产架构，有量化案例；外部复现与端到端对照有限。
