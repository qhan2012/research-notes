---
rating: 4.0
tags:
  - agent-harness
  - orchestration
  - evaluation
  - verification
  - rsi
---

# Harness, Loop and Graph: The Three Layers Every AI Agent Runs On

**Author:** @akarixbt  
**Source:** [Original article](https://x.com/i/article/2129790390777548800) · [Source record](source.md)

## TL;DR

文章以 harness、loop、graph 三个职责视角组织 agent 工程问题，并用假想的客服修复系统 Relay 串联工具、验证、状态、路由和改进流程。适合作为排查清单；不是统一架构标准，也不是已运行验证的生产模板。

## Key Insights

- Harness 关注工作环境与约束，loop 关注反馈和退出，graph 关注步骤依赖与路由。
- 完成条件应关联实际证据，不能只依赖模型宣布完成。
- 运行状态需要跨上下文保存；改进流程应接受回归评估。
- 模型升级后应重新检验旧机制，而非不断叠加结构。

对应原文 §2–5、§9–10。作者明确说明引用实验未复现，Relay 示例未在真实仓库验证。

## Technical Details

原文 §3 提出成功、预算耗尽、停滞三种退出；§4 讨论类型化边、并行汇合与恢复；§7 给出渐进式构建草图。

这些内容属于工程组织方法。本文不将 §6 的产品功能、CLI 参数或第三方成本数字视为独立核验事实，也未执行示例脚本。

## Critical Analysis

以下为独立分析：

1. **三个视角并不互斥。** Loop 和 graph 通常都包含在广义 harness 内；用于定位职责比强制拆成三个模块更有价值。
2. **停滞阈值需要任务校准。** 连续两轮通过测试数不增加，可能是停滞，也可能是必要探索。应结合重复动作、错误、新证据及剩余预算判断。
3. **没有输出依赖不等于可并行。** 步骤还可能共享可写文件、外部资源或 GPU；应检查写冲突、顺序约束和资源竞争。
4. **先检查再创建不保证幂等。** 并发与崩溃窗口仍可造成重复 PR 或消息。审批移到副作用之前，也不能单独保证恢复后不重做；需持久化操作身份与目标系统支持的幂等或去重机制。
5. **验收可信性取决于完整执行链。** 保护测试文件不够；测试配置、runner、依赖和结果记录也可能改变。代码检查应验证实际产物，不能只接受 agent 自报结果。
6. **旧失败重放只能用于初筛。** 改进后还需成功回归集、未用于调优的新案例及重复运行。较小 eval 集能发现大问题，不能自动证明细微提升。
7. **不能排除模型瓶颈。** “模型很少是瓶颈”是文章判断，缺乏普遍证据。模型、工具、上下文与流程都应保留为可测试变量。

## Takeaways

以下为 Groove 实践建议，不代表已有实现：

| 排查维度 | 优先问题 |
| --- | --- |
| Harness | 是否给了正确工具与上下文？状态及验证证据是否完整？ |
| Loop | 失败反馈是否具体？重试是否产生新证据？退出条件是什么？ |
| Graph | 依赖是否真实？并行写入是否冲突？汇合和恢复规则是否明确？ |

从首次受改动影响前的 snapshot 分叉，每次只改变 KB、反馈策略或路由中的一个变量。单 iteration A/B 观察局部结果；完整 loop 和 held-out 任务确认长期影响。保留固定预算、可信 verifier、隔离工作区和版本化证据。

项目约束应由可信外层执行。Agent 生成候选测试与建议是有用的，但不能让候选自由重写最终验收标准。示例代码可作为讨论材料，不直接当作权限或幂等保证。

相关笔记：[Unhobbling Agent Harnesses](../unhobbling-agent-harnesses/summary.md) · [Demystifying Evals](../demystifying-evals-for-ai-agents/summary.md) · [What Is Agent State?](../agent-state-lifecycle/summary.md)。

## Rating rationale

4.0/5：将已有工程实践整理成易于应用的职责划分和故障排查框架。新增价值主要在综合组织，产品映射与示例未经本笔记独立验证，部分停止、并行和恢复建议需补充条件。
