---
tags:
  - agent-runtime
  - memory
  - verification
  - security
  - observability
rating: 4.0
---

# What Is Agent State?

## TL;DR

Arnav 将 agent 周围的状态分成八类，用生命周期和失效方式解释常见问题：上下文丢失、规则冲突、过时记忆、恢复时环境变化和重复外部操作。适合作为工程检查表，不是新的学习算法或经过系统验证的完备分类。

[作者原文](https://x.com/i/article/2128908564970520577)通过 FxTwitter 镜像读取；详见 [source.md](source.md)。

## Key Insights

原文的八类是 context、instructions、working state、memory、environment、identity、side effects 和 record。它把当前输入、单任务进度、长期经验与外部世界分开，并强调保存、恢复、分叉和交接时应重新检查状态。

作者的实践建议包括：重要信息可重新读取、规则变更可审查、记忆带日期与理由、恢复时核对环境、外部操作避免重复、日志可追溯。这里的重点是各类状态的有效期与写入边界，而非统一存入一个“memory”。

## Technical Details

### 正文的工程案例与证据边界

- Instructions 部分报告不同 coding agent 对聊天与规则文件冲突的处理不同；缺少足以支持产品普遍结论的完整实验信息，不将其当成稳定规格。
- Working state 部分指出交接摘要可能遗漏测试跳过等信息；Environment 部分提醒恢复时状态可能已经变化。
- Side effects 部分讨论操作完成但尚未记账就崩溃，重试可能重复执行。
- Memory 部分同时引用记忆投毒和后续限定性研究，没有将单次实验攻击率直接外推到所有部署。

来源：[原文对应编号段落及 Save, resume, fork](https://x.com/i/article/2128908564970520577)。

[LangGraph 官方 interrupts 文档](https://docs.langchain.com/oss/python/langgraph/interrupts)明确要求 interrupt 前的副作用幂等：恢复会从节点开始重新执行。这支持上述恢复风险，但不是所有 agent runtime 都有相同重放粒度的证明。

[Memory Poisoning Attack and Defense on Memory Based LLM-Agents](https://arxiv.org/abs/2601.05504v2)在其 EHR 实验中发现，已有合法记忆会显著降低攻击效果。本笔记仅核对其摘要，不复述原文引用的精确攻击率，也不据此断言生产环境安全。

## Critical Analysis

以下为本笔记分析。

八类是有用的视角，但并非互斥：skill 可同时是长期资产与执行指令，record 也可能长期保留。无需因此建立八个存储系统。

“模型 API 调用无状态”也需区分层次：裸推理不自动继承会话，服务端会话 API 却可以保存状态。Groove 的无内部状态 agent 与有持久状态的系统不矛盾，关键是状态显式传入、输出显式写回。

作者把 agent 修改规则文件列为危险信号。对 RSI 更合适的解释是区分候选编辑与正式启用：允许生成修改，但保护独立评估器、权限边界及晋升流程，不能将所有自修改一概禁止。

“每步保存”不能消除外部动作和记账之间的崩溃窗口。要结合服务端幂等机制、结果查询和恢复协调；单独添加一个 operation ID 并不保证 exactly-once。

文末推广作者产品 Prismor。此笔记收录状态管理思路，不代表审查或推荐该产品，也未验证其安全效果。

## Takeaways

### Groove 状态检查表（设计提案，未实现）

下表是我们的映射，不是对 Groove 当前代码的审计。逻辑写入者可以由同一组件实现。

| 状态 | 逻辑写入者 | 建议位置 | 失效或更新条件 | 恢复检查 |
| --- | --- | --- | --- | --- |
| Context | Context builder | 每轮输入及其来源版本 | 新一轮或来源改变 | 从权威状态重建关键约束 |
| Instructions | 维护者／候选晋升流程 | 版本化配置和规则 | 新版本获准启用 | 锁定运行版本，识别冲突 |
| Working state | 执行协调层 | run store | 步骤完成或状态迁移 | 计划与实际产物是否一致 |
| Memory | Writer 提议、晋升流程写入 | KB/strategy/skill registry | 证据失效、被替代或需复核 | 来源、适用范围与版本 |
| Environment | 工具、用户、其他进程 | 文件系统和外部服务 | 外部世界随时可能改变 | commit、文件、job 状态重查 |
| Identity | 凭据与授权管理层 | secret store／授权服务 | 到期、撤销或任务结束 | 当前作用域是否仍有效 |
| Side effects | 动作执行层 | 操作台账及外部系统 | 动作状态改变 | 用幂等键或查询确认已有结果 |
| Record | 事件记录层 | 脱敏事件日志 | 保留策略到期 | 顺序、缺口与篡改迹象 |

### 最小恢复协议

1. 读取 run ID、状态版本、目标、完成条件和待办；恢复前核对环境与授权。
2. 对尚无明确结果的外部动作查询实际状态；无法确认时标记 unknown，不能简单视为失败并重试。
3. 将测试证据绑定到代码版本、输入、配置与产物；旧版本的 pass 不能为新版本背书。
4. 用版本检查或单写者机制避免旧 worker 覆盖新状态；执行权过期后阻止继续写入。
5. 交接输出目标、已做工作、未完成项和证据链接，并明确失败、跳过及未知项。
6. 多分支修改使用隔离工作区；worktree 只隔离代码，数据库、GPU job 和其他外部资源仍需单独隔离。

### 建议验证场景

| 注入故障 | 期望行为 |
| --- | --- |
| GPU job 已提交，job ID 尚未保存就崩溃 | 先查已有提交，避免重复消耗 GPU |
| 恢复前代码或配置发生变化 | 旧测试结果失效或触发重新验证 |
| 旧 worker 延迟返回 | 不能覆盖更新后的状态版本 |
| 总结省略 skipped tests | 验收能从结构化测试记录发现缺口 |
| 外部文本被整理为 KB | 保留来源与可信度，不自动升级为指令 |

这些是建议的工程验收用例，尚未执行。优先观察重复动作、错误完成声明和恢复后状态分歧，而非仅统计任务成功率。

相关笔记：[Letta search vs dreaming](../letta-trajectory-search-vs-dreaming/summary.md)、[NoteTaker](../notetaker/summary.md)、[Claude Code verification](../claude-code-verification/summary.md)。学习机制负责产生有用经验，状态协议负责让经验与执行记录保持有效、可追溯。

## Rating rationale

4.0/5：分类直观，恢复、副作用与长期记忆的联系具有工程参考价值。原创机制和系统性实验有限，部分建议需要补充并发与事务语义，产品推广不构成有效性证据。评分不表示完成实现或安全验证。
