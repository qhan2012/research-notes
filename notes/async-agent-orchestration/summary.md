---
tags:
  - agent-runtime
  - orchestration
  - multi-agent
  - observability
  - verification
rating: 4.5
---

# Agents Are Going Async

## TL;DR

Sydney Runkle 介绍把用户交互与长时间后台工作分开的 agent 架构：前台保持可交互，后台任务独立执行，结果稍后交付。核心是提交与结果收集解耦，而非单纯增加 agent 数量。

[作者 X 长文](https://x.com/i/article/2118433978491269123)通过镜像读取；当前 [Deep Agents 官方文档](https://docs.langchain.com/oss/python/deepagents/async-subagents)用于核对 API 与生命周期。未运行示例。

## Key Insights

原文将响应用户与持续推进任务视为两个目标。Async subagent 提交后立即返回标识，主 agent 不必等待整个任务完成才能处理其他工作。用户还可以调整或取消后台任务。

必须区分并行与非阻塞：多个同步子任务可以并行，但调用方仍可能等待全部结果。异步也不保证前台始终即时响应，前台自身的模型调用或工具仍可能阻塞。

## Technical Details

以下依据访问时官方文档的 “Compare sync and async subagents” 与 “Understand the lifecycle”，不能默认文章发表时或示例仓库使用同一版本。

- 工具包括 start/check/update/cancel/list；启动立即返回 task ID。
- 后台任务在独立 thread 运行；update 在同一 thread 创建新 run。
- interrupt 中断旧 run 后带历史与新指令重新运行；enqueue 将跟进排在当前 run 后。
- 自动通知与 webhook 依赖 Agent Server；其他 Agent Protocol 实现可能需要查询。
- 忙碌 supervisor 在后续模型调用前收到通知；空闲唤醒有同部署、agent 类型等条件，不能泛化到所有运行方式。
- 更新等待输入的任务可能丢弃其待答请求；排队跟进也有与暂停请求交互的边界。部署前应验证具体版本的行为。

来源：[官方生命周期与通知说明](https://docs.langchain.com/oss/python/deepagents/async-subagents)。

[参考仓库](https://github.com/langchain-ai/async-deep-agents)展示 supervisor、researcher、coder 及任务追踪。其 README 使用的部分工具名、通知实现与当前文档不同，且把同步并发描述得过于接近串行。实施应锁定 SDK/Server 版本，以对应源码和测试确认，不能混用示例片段。

## Critical Analysis

以下为本笔记分析。

异步是运行时能力，不是效果保证。任务共享 GPU、文件、API 配额时，增加 worker 可能只增加争用和费用。应同时限制并发、排队长度与总预算。

取消 run 不等于撤销已经发生的动作，也不保证外部 GPU job 已停止。状态应区分取消请求、运行停止、外部资源释放；无法确认时保留 unknown。

异步通知也不是新的用户指令。结果与更新可能乱序或重复，运行时需要验证来源、task/run 版本与事件标识，防止过期结果覆盖新状态。

线程持久化不意味着每次模型调用需要拥有隐式内部状态。Groove 可保留无内部状态的 agent 调用，由外部任务状态重建输入。文章的面向用户 orchestrator 与 Groove 的确定性调度循环不是同一个概念。

本文提供产品架构与示例，没有证明吞吐随 worker 数量线性增长，也没有提供长期可靠性或成本收益的受控评估。

## Takeaways

### Groove 设计提案（未实现、未运行）

先区分逻辑职责，不要求新增固定数量的 agent：

| 层次 | 职责 | 建议保存的信息 |
| --- | --- | --- |
| 用户交互 agent | 接受目标与修改、解释进展 | 当前目标、任务摘要 |
| 调度运行时 | 排队、预算、事件、取消和恢复 | task ID、run ID、版本、执行权 |
| Worker | 执行任务并返回证据 | 输入快照、产物、外部 job ID |
| 状态与事件存储 | 持久化、去重、追溯 | 状态迁移、来源、时间与版本 |

### 中途调整语义

| 用户要求 | 建议动作 |
| --- | --- |
| “做完后再测 FP32” | 追加独立步骤，保留当前结果 |
| “配置错了，换另一组参数” | 请求中止、确认外部任务状态、创建新版本 |
| “取消整个实验” | 停止后续调度，核查运行中 job 和资源释放 |
| “告诉我现在进展” | 查询事实状态，不要求 worker 终止或总结全部上下文 |

这些是我们建议的业务语义，不是对 SDK 行为的直接照搬。尤其不能把 interrupt 当成对正在执行的任意代码做即时热修改。

### 结果接收与恢复

建议每次执行绑定 task_id、run_id、goal_version、代码版本、输入配置和 artifact 引用。结果晚到时，先判断它属于当前版本还是已替代版本。过期结果可保留供审计，但不自动改变当前结论。

对昂贵外部动作记录稳定操作标识，恢复时查询已有 job，再决定是否重试。Worker 返回“成功”后仍交给独立 verifier 检查产物；运行完成、任务正确与资产晋升是三个不同状态。

### 最小验证计划

1. 长任务执行时提交新用户请求，测响应延迟而不只测总完成时间。
2. 在提交 GPU job 后、记录结果前中断，验证恢复不会重复提交。
3. 更新目标后投递旧结果，验证旧版本不能覆盖当前状态。
4. 重复投递完成事件，验证不会重复汇报或触发重复写入。
5. 取消任务时模拟外部 job 无响应，验证系统报告未确认而非假定停止。
6. 队列超过资源预算时，验证限流、排队和公平性。

同时报告总成本、取消延迟、孤儿任务数、错误完成声明和恢复后重复动作。这些用例尚未执行，不能据此声称 Groove 已具备对应能力。

相关笔记：[Agent state lifecycle](../agent-state-lifecycle/summary.md)、[Scaling Managed Agents](../scaling-managed-agents/summary.md)、[Building always-on agents](../building-always-on-agents/summary.md)。异步调度本身不构成 RSI；跨任务学习仍需独立的资产更新与评估流程。

## Rating rationale

4.5/5：提供明确的非阻塞任务接口和生命周期，适合长时间实验、调试与交互式协调。其限制是接口仍在演进、参考仓库与当前文档存在差异，且没有独立验证性能与生产可靠性。评分是工程参考价值判断。
