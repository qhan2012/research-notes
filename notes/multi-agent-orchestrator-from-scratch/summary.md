---
rating: 4.0
tags:
  - multi-agent
  - orchestration
  - agent-runtime
  - agent-harness
---

# How to Build a Multi-Agent Orchestrator from Scratch

**Type:** Engineering architecture / design analysis  
**Author:** Erwin (@ErwinWu000)  
**Published:** 2026-11-30  
**Source:** [Original X article](https://x.com/ErwinWu000/status/2127418399672463751) · [Readable collected edition](https://robot.agientry.com/en/articles/multi-agent-orchestrator-from-scratch) · [Source record](source.md)

## TL;DR

Multi-Agent Orchestrator 不是“同时启动多个 LLM”，而是协调**相互隔离的 Agent Harness**（如 Claude Code 与 Codex）。作者从 T3 Code 和 Orca 的设计中抽象出四个工程层次：**Capability Injection → Communication → State & Fault Tolerance → Context Handoff**。重点已从 Prompt 转向接口、消息传递、持久化、故障恢复与跨 Harness 会话管理。

| Layer | Problem | Trade-off |
| --- | --- | --- |
| Capability Injection | 模型如何知道自己可以委派任务？ | MCP tools vs. CLI + Skill |
| Communication | Agent 之间如何交换问题、进度与结果？ | RPC execution tree vs. persistent mailbox |
| State & Fault Tolerance | 崩溃、重复派发、旧 Worker 回报怎么处理？ | Transactional Outbox + Task/Dispatch fencing |
| Context Handoff | 切换模型时如何复用已有会话？ | AppThread / ProviderThread + delta sync |

这是**架构解析与取舍分析**，不是基于实验数据证明某个系统性能或成功率更优的 Benchmark。

## Key Insights

1. **Harness 和 Orchestrator 不同。** Harness 管理单个 Agent 的模型、工具与执行循环；Orchestrator 在多个彼此独立的 Harness 之上建立协作能力。多个模型共享一个 Harness，不等于跨 Harness 编排。（原文：*Orchestration Tools vs. Agent Harnesses*）
2. **Capability Injection 是入口。** MCP 把 `delegate_task` 等能力作为带 JSON schema 的原生工具暴露给 Agent；CLI + Skill 则按需向 Agent 介绍命令行协议，由 Agent 在终端组合调用。前者更结构化，后者适合可组合的 Shell 工作流及延迟加载使用说明。（原文：*Step One*）
3. **通信模型决定协作方式。** RPC Tree 中 Coordinator 发起委派，Worker 完成后返回；Persistent Mailbox 中每个 Agent 有可寻址的收件箱，Worker 可以询问队友、等待、接收回复后继续，不必让 Coordinator 转发每个细节。Mailboxes 带来队列、生命周期、唤醒与恢复成本。（原文：*The Core Problem*）
4. **可靠派发和防止陈旧写入是两类故障。** Transactional Outbox 原子提交状态变更及待派发命令，防止提交状态后、启动进程前崩溃而丢失任务；Task/Dispatch 分离用每次执行尝试的 Dispatch ID 拒绝过期 Worker 结果。两者互补。（原文：*State Persistence & Fault Tolerance*）
5. **上下文切换应复用原生 Session。** AppThread 保存用户可见的全局对话；ProviderThread 记录每个 Harness 的 Session ID 与同步游标。切换回旧模型时，仅补齐它遗漏的 turns，而非创建全新 Session 并回放全部历史。（原文：*Context Handoff*）

## Technical Details

### 1. MCP vs. CLI + Skill

- **MCP（作者以 T3 Code 为例）：** 通过 MCP Server 暴露标准工具、结构化参数及调用结果；适合严格的工具接口和权限检查。需要考虑 Tool schema 的上下文成本与多次工具调用的往返开销。
- **CLI + Skill（作者以 Orca 为例）：** Skill 教 Agent 使用 Orchestrator CLI；通过 Bash 可把多个命令组合为一个脚本或 pipeline。需要自行处理 CLI 的输入输出规范、错误分类及授权边界。
- 两者并不必然互斥：Skill 也可以介绍 MCP 工具，CLI 后端也可以复用结构化 API。性能与上下文收益取决于具体实现，文章未提供量化对照。

### 2. RPC Execution Tree vs. Persistent Mailbox

**RPC Tree：**
`Coordinator → delegate(Worker A/B) → await result`。

简单、易于理解，适合独立、短生命周期的子任务；但 Worker 在执行中需要向其他 Worker 获取信息时，Coordinator 容易变成通信中转点。

**Persistent Mailbox：**
`Worker A → mailbox(B) → B replies → wake A`。

Agent 作为有身份、有 inbox 的长期运行实体。若 B 忙，消息入队；A 可暂停，随后收到回复并恢复工作。这里的 “peer-to-peer” 是**逻辑上的 Agent-to-Agent messaging**，底层仍由 Orchestrator 路由。

作者举出的存储方式：Claude Code Agent Teams 使用本地 JSON inbox、Codex Multi-Agent V2 使用进程内队列、Orca 使用 SQLite。它们分别有不同的持久性、进程恢复和部署边界；这些是作者报告的实现细节，未在本笔记中逐一审计源码。

### 3. Transactional Outbox + Dispatch Fencing

**Transactional Outbox：** 同一 DB transaction 写入任务状态变更与待派发命令；后台 Dispatcher 扫描 outbox 并真正拉起 Worker。进程崩溃后可继续读取待办命令。

**Task / Dispatch：** Task 是逻辑目标，Dispatch 是一次执行尝试。例如 A 被分配 `d1` 后超时，任务转交 B 并生成 `d2`；A 之后回报 `d1`，Orchestrator 因其不再是 active dispatch 而拒收。

两点重要的工程延伸：

- Outbox 重试通常意味着 **at-least-once delivery**；不能假定 Worker 只启动一次。需要 idempotency key、去重或 fencing。
- 拒绝旧 Worker 的**结果提交**，不等于防止旧 Worker **直接写共享文件**。若多个 Agent 并行修改仓库，应结合独立 worktree、文件所有权、受控合并或写入隔离。

### 4. AppThread / ProviderThread + Delta Sync

示例：Codex 执行 turns 1–3，Claude Code 执行 turns 4–5，随后切回 Codex。

- **AppThread：** 全部 turns 的统一记录。
- **ProviderThread：** `(provider, native_session_id, synced_through_turn)`。
- **Handoff：** 找到既有 Codex Session，并补充 turns 4–5，然后继续执行 turn 6。

目标是保留原生 Agent Session 已读取文件的工具上下文，并在提供商缓存仍有效时利用 prompt cache；但缓存有 TTL，并非永久可用。

Delta Sync 只能同步可序列化的对话历史/摘要，并**不能自动复制另一个 Harness 的隐藏推理或私有工具状态**。

## Critical Analysis

- **缺少端到端实验：** 作者提供良好的系统概念模型，但没有在同一任务集上比较 RPC 与 Mailbox 的完成率、等待时间、Coordinator 负载和 token 成本。系统“更灵活”不能直接推出“完成率更高”。
- **异步 Mailbox 的复杂度不能忽略：** 需要定义消息至少一次/至多一次投递、顺序、超时、接收确认、重启恢复、重复响应和死锁检测；对于独立子任务，RPC 更容易做对。
- **Fencing 边界必须落实在所有副作用上：** 任务结果表中的 Dispatch ID 检查，不足以保护外部文件、数据库或服务调用。
- **Context transfer ≠ context application：** 同步历史只是让信息可见；新的 Agent 是否正确应用先前决定的约束，需要单独评测。类似 Memory Retrieval 与 Memory Application 的区别。
- **实现归因有待源码级核对：** 文中的 T3 Code / Orca / Claude Code / Codex 细节反映作者在 2026-11-30 的观察；具体产品实现可能变化。

### Suggested Evaluation（本文延伸）

- **Communication:** 相同任务在 RPC 与 Mailbox 下的成功率、Coordinator 中转消息数、平均等待时长、token/时间开销。
- **Fault Injection:** 在提交状态、派发前后注入 crash；模拟 Worker timeout、重试、过期回报和并发文件写入，验证无任务丢失和无陈旧覆盖。
- **Handoff:** 比较全量 replay vs. delta sync 的成本、上下文正确性、信息遗漏及最终任务成功率；将“消息已送达”和“约束被正确使用”分开测量。

## Takeaways

- **Minimum viable orchestrator:** 先做 Coordinator + RPC delegation + durable task records，避免为了多 Agent 过早引入完整 Actor system。
- **When retry matters:** 为任务设置 attempt/Dispatch ID，确保旧结果不被接受；若跨 DB 更新与进程启动，考虑 Transactional Outbox。
- **When agents truly collaborate:** 只有出现频繁的 Worker-to-Worker 交流、长期会话与等待恢复需求时，再增加 Persistent Mailbox。
- **When switching harnesses:** 显式记录全局 AppThread、各 ProviderThread 的原生 Session ID 和同步 cursor，再实现 Delta Sync。
- **For groove / RSI（工程推论）：** 保持 Stateless Orchestrator loop；将 run state 持久化，并把 Conversation State、Execution State（Task/Dispatch）与 Knowledge State（已验证结论、策略、KB）分开。是否需要 Mailbox 由实验中的协作依赖决定，不应成为默认基础设施。

## Rating rationale

4.0/5：有明确的通信、持久化及恢复架构讨论；缺少可复现的比较实验。
