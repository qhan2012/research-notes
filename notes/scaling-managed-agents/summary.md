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

### Supplementary reading: Agent Control Plane Engineering

Katelyn Lesse, [The new set of problems for engineers to solve](https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve) (2026-10-25). [X 帖子](https://x.com/katelyn_lesse/status/2114542280535318557) · [中文译文](https://blog.distinctive.fun/posts/new-problems-for-engineers/)。建议阅读价值 4.0/5；作为补充参考，不改变主文献的评分或索引。

#### Source insights

原文 The problems 提出四类挑战：

| Problem | Author's focus |
| --- | --- |
| Infrastructure | 独立、有状态、间歇执行的 Agent workload；启动速度、等待和资源利用率 |
| Identity and access | 短期 workload identity、代理人类行动的 consent、Agent 间信任 |
| Security and isolation | 不可信代码与内容的隔离，跨 Agent prompt injection 和 memory 污染的 blast radius |
| Monitoring and halting | 跨 Agent 的 OTel trace、独立保护的记录、全局停止与凭据撤销 |

作者指出，正常的持续探索与恶意行为可能具有相似的可观测模式。文章定义了工程问题，没有给出新的实现、系统规模测试或受控实验；关于数千 Agent 的场景属于方向性讨论。

#### Independent design proposal for groove

将上述问题与主文献的 Session / Harness / Sandbox 解耦结合，进一步区分 **Control Plane**（可信管理）与 **Execution Plane**（自主求解）。这是本笔记的架构建议，不是作者已经实现的产品；初期采用逻辑模块分离即可，不要求拆成独立服务。

| Control function | Proposed contract |
| --- | --- |
| Identity | 由可信 Runtime 分配 agent_id、run_id、parent_agent_id；区分实际执行者与委托者 |
| Delegation | 绑定 principal、scope、resource、expiry 和授权版本；子任务不得自行扩大父任务授权 |
| Resource management | 原子预留并结算预算，区分等待状态与实际资源占用；限制并发、运行时间和实验资源 |
| Isolation | 隔离工作区及外部动作；凭据由可信执行边界管理，不写入模型上下文或日志 |
| Audit | 记录授权判断、工具调用、结果、状态变更及证据引用；执行 Agent 无权改写可信 trace |
| Halting | 可信控制端阻止新派发，传播取消、撤销有效授权并核对仍在运行的工作；明确未停止的残余活动 |

认证不等于授权：可信身份并不能使 Agent 生成的指令或摘要自动可信。跨 Agent 消息应按来源、用途和权限解释；外部内容及共享记忆中的指令不能取得更高权限。Learning Assets 应保留来源、版本和验证证据，在独立验收后才晋升。

Execution Plane 可提出 KB / Strategy / Skill、工作流或 evaluator 的修改建议，但不能自行降低冻结的外层验收标准、扩大预算或改变强制权限。独立 verifier 的可信程度取决于实际执行边界，而不是是否由另一个 Agent 担任。

#### Validation plan and open questions

以下为待验证方案，而非实验结果：

1. **Identity / delegation:** 测试过期、撤销、重放、跨 run 和越权委托；检查合法任务仍可完成。
2. **Cross-agent trust:** 使用无害的模拟注入内容，检查不可信消息是否越过授权边界，以及未经验证的候选记忆是否能进入正式 Registry。
3. **Resource accounting:** 并发申请与取消、进程崩溃、等待人类输入及恢复场景；检查预算超支、重复扣费和资源释放。
4. **Halting:** 分别测试排队、正在调用模型、运行工具、外部动作已提交时的停止；记录停止确认延迟、未结束工作、撤销失败与不可逆副作用。不能将 kill 请求已发送等同于任务已停止，也不能假定撤销凭据能撤回已经完成的外部动作。
5. **Monitoring quality:** 对照合法的高强度探索与异常行为，评估误报、漏报、干预成本和恢复能力；不以反复尝试本身认定恶意。硬性越权和预算检查独立于概率性异常判断。

优先落实可信身份、最小权限、预算及不可由 Agent 修改的记录；只有真实运行需求支持时，再引入独立调度服务和复杂的多 Agent 信任协议。尚未审计 groove 最新实现，也未执行上述验证。

相关笔记：[Freehand](../freehand/summary.md) · [TrajectoryStore](../trajectory-store/summary.md) · [Agentic Evaluation](../agentic-evaluation/summary.md)。

## Rating rationale

4.5/5：控制面、状态和执行环境解耦的生产架构，有量化案例；外部复现与端到端对照有限。
