---
rating: 4.5
tags:
  - agent-harness
  - agent-runtime
  - memory
  - skills
  - context-engineering
---

# A Visual Guide to Agent Harnesses

**Author:** Maarten Grootendorst  
**Published:** 2026-11-30  
**Type:** Engineering  
**Source:** [Original](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) · [Pinned source snapshots](source.md)

## TL;DR

五个开源实现展示了共同 Agent Loop 如何演化成不同产品形态。其价值是带版本的架构阅读地图，而不是证明某个 Harness 性能最好。

## Key Insights

- Loop、运行时、持久化与学习机制可以分别设计。
- 交互时机和上下文组织是独立的工程问题。
- 自动记录经验不等同于可靠的自我改进。

## Technical Details

### 1. Architecture map

据原文各框架章节；具体 revision 链接见 [source.md](source.md)。

| Framework | Snapshot | Representative mechanism |
| --- | --- | --- |
| TinyAgent | v0.1.1 | 教学用 ReAct loop |
| Pi | v1.2.0 | 终端执行、JSONL 分支、Steering / Follow-up |
| OpenCode | v2.0.29 | HTTP server、SQLite、Code Mode、Plan / Build |
| Hermes | 0e427d7 | MEMORY.md / USER.md、Skill Review、并行 Subagents |
| OpenClaw | v2026.10.3 | 多渠道 Gateway、Heartbeat、Memory Flush / Dreaming |

### 2. Pi: interaction and context

原文 Pi / Compaction、Tools、Steering：保留近期上下文、压缩旧消息；会话记录通过父子关系分支，大输出可落盘。已核对固定版本 [agent-loop.ts](https://github.com/earendil-works/pi/blob/381a2d8eb62b9f7e4c710cf66aa516f8a92cb9bd/packages/agent/src/agent-loop.ts#L294-L308)：内层循环读取 steering，正常结束前检查 follow-up；显式 end、error、aborted 分支可直接返回。因此 steering 不是保证立即中断正在执行的工具。

### 3. OpenCode: execution and clients

据原文 OpenCode / Server、Code Mode、Planning、Subagents：共享服务管理会话；脚本编排工具；Plan 与 Build 共享 Loop，但限制编辑范围；子任务总结缩小主上下文。未独立核实其他写入路径或重启恢复语义。

### 4. Hermes: learning

据原文 Hermes / Memory、Skills、Skill Learning、Subagents：区分技术经验与用户偏好，按需加载 Skill；会话结束且工具调用超过 10 次时触发 Review，提炼或更新操作模式。原文未展示独立的晋升评测协议。

### 5. OpenClaw: temporal memory

据原文 OpenClaw / Multi-Channel Gateway、Heartbeat、Memory：区分个人与群组会话；周期唤醒；压缩前保存记忆，结合关键词与向量搜索；定期 Dreaming 整理日志并沉淀长期记忆。原文描述的参数和行为均限于作者选取的快照。

## Critical Analysis

以下为独立分析，不是文章报告的对照实验。

- **Scope before complexity.** CLI coding agent 与 always-on assistant 面向不同需求。代码量不能作为性能、自治能力或工程质量的代理指标。应按目标 workload 比较必要组件。
- **Loop vs. role.** Plan / Build 的权限变化说明角色不一定需要独立的模型会话。但权限范围必须覆盖所有可产生副作用的接口，而不只是 edit tool。允许 Shell 或脚本时尤其需要验证真实边界。
- **Durability vs. liveness.** 会话历史保存在数据库，不代表进程崩溃后能从任意中间点恢复。需要单独验证运行中的工具、取消、幂等、超时、重连以及恢复时的副作用。
- **Steering vs. interruption.** 对活跃任务提出新指令与强制终止执行不是同一操作。多客户端需要对命令排序、确认、撤销、权限和重复提交作出约定。将排队状态暴露给用户，避免误以为干预已生效。
- **Summary vs. evidence.** Subagent 的摘要可减少主模型 token，但不应成为唯一证据。对调试、科学实验和审计场景，需要保留原始执行结果及引用，并允许独立 verifier 查询。
- **Learning vs. extraction.** 工具调用次数只是一种成本较低的触发启发式；短任务也可能产生关键知识，长任务也可能没有可复用经验。自动 Skill 创建不能证明性能提升、迁移或安全性。
- **Memory decay and consolidation.** 时间衰减适合短期偏好或事件，不一定适合长期有效的硬件限制。反复总结可能丢失适用条件和失败证据；应保留来源、有效范围、失效机制与原始事件。
- **Evidence limits.** 这是作者的源码导读，不是 matched-budget benchmark。本文独立核对了 Pi 的队列控制片段，其余源码树未能打开；不能把作者的描述视为全面代码审计，亦不能据此保证安全或生产稳定性。

## Takeaways

以下为面向 groove 和 Relay 的独立工程建议，尚未实施或验证。

### A. Separate execution from presentation

考虑统一 runtime API，使 TUI、远程客户端及设备只负责呈现和授权交互。可信 runtime 管理 run ID、执行状态、权限、资源与证据，客户端断开不应隐式改变执行策略。先明确 detach、reconnect、cancel 和 process restart 的不同语义，再决定是否引入常驻 server。SQLite 足以作为初期候选，不必因为使用数据库就引入复杂消息系统。

### B. Explicit intervention contract

| Command | Intended semantics |
| --- | --- |
| STEER | 在安全执行边界改变后续任务方向 |
| FOLLOW_UP | 正常完成当前任务后才启动追加工作 |
| CANCEL | 请求停止当前执行，报告是否已实际停止 |
| APPROVE / REJECT | 针对明确版本及操作范围的授权决定 |

命令带 run_id、command_id、expected_revision 和实际确认状态。由 runtime 保证权限和防重复执行。已经产生的外部副作用不应假设可自动回滚。Relay 可把四种交互与物理按键或 UI 操作映射做成用户测试，而非仅复制聊天输入框。

### C. Role and context experiment

保留现有独立 Planner / Executor / Judger 作为基线，与单一 Loop + 可变 Capability Set 比较。两组使用相同工具实际能力、初始任务、预算、外层验收、模型及环境。必要时使用独立只读 verifier；避免把减少角色数与取消验收混为一谈。

对 subagent 采用 summary + evidence refs，主 Agent 选择何时展开；比较全量上下文、摘要、摘要加证据检索。记录 verified success、上下文成本、证据漏检、干预延迟及恢复正确性。与 [Freehand](../freehand/summary.md) 的模型能力交互假设一起评估，而不是默认越复杂越好。

### D. Learning pipeline

把即时 run state 与跨 run asset lifecycle 分开。Review 可在完成、失败、重复纠错或成本异常时触发；产生候选 Skill、KB 或 Strategy，而不是直接永久修改正式资产。记录适用条件、来源和候选版本；冻结验收标准，在未见任务及回归集测试，通过后独立晋升，失败保留诊断。学习触发阈值应作为待评估参数。

### E. Source-review priorities

| Priority | Framework | Next code-review question |
| --- | --- | --- |
| P0 | Pi | 队列消费、取消、会话分支与 tool side effect 如何协调？ |
| P0 | Hermes | Review trigger、Skill 写入/更新、验证与回滚是否存在独立门禁？ |
| P1 | OpenCode | Server ownership、断线与进程崩溃后的执行恢复有何区别？ |
| P1 | OpenClaw | 调度、权限隔离、记忆更新和 provenance 如何实现？ |
| P2 | TinyAgent | 哪些最小 Loop 契约可以作为测试基线？ |

该优先级仅针对 groove 的研究需求，不是框架质量排名。后续审计应固定 commit、追踪调用链、定位测试及执行可复现用例。

相关笔记：[Freehand](../freehand/summary.md) · [TrajectoryStore](../trajectory-store/summary.md) · [Agentic Evaluation](../agentic-evaluation/summary.md) · [Bitter Lesson for Agent Memory](../bitter-lesson-agent-memory/summary.md)。

## Rating rationale

4.5/5：带版本的横向架构综述提供了从最小 Loop 到持久运行及学习机制的源码阅读路线，补充现有偏实验与方法论的研究。不同框架的性能和学习收益未经受控对照，且本次未完整审计源码，因此不评为 5.0。
