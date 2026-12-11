---
rating: 4.0
tags:
  - multi-agent
  - agent-runtime
  - security
  - observability
  - memory
---

# The new set of problems for engineers to solve

**Author:** Katelyn Lesse  
**Source:** [Original article](https://x.com/i/article/2114537761030230016) · [Source record](source.md)

## TL;DR

作者认为，长期运行的多 agent 系统需要新的工程投入：运行基础设施、身份与授权、隔离，以及监控和停止机制。文章适合作为架构问题清单，没有提供多 agent 收益的受控实验或完整实现。

## Key Insights

- **运行时：** agent 会等待工具、推理、其他 agent 或人类输入，需要考虑状态持久化、恢复、启动与闲置成本。
- **身份与授权：** 必须区分人类与代其行动的 agent，并处理长期授权和 agent 间委派。
- **隔离：** 被注入的 agent 可能把恶意内容传给其他 agent，或存入后续运行会读取的记忆。
- **监控与停止：** 记录不应由被观察的 agent 篡改；停止机制还需控制凭据与整个任务体系。

以上对应原文 Infrastructure needs to evolve、Identity and access、Security and isolation、Monitoring and halting 小节。

## Technical Details

本文讨论需求而非已验证的系统规范。作者提出跨 agent tracing、短期身份凭据、执行隔离与停止机制，但没有给出性能指标、权限协议细节或恢复一致性方案。

作为原文链接的补充，[Secure agents: architecture and sandboxing](https://www.katelynlesse.com/blog/secure-agents-architecture-and-sandboxing) 建议将 harness、会话状态和凭据放在执行 sandbox 外，通过代理注入凭据，并在外部记录运行日志。该补充文章已读取正文；其安全主张不能替代对具体部署的审计。

## Critical Analysis

以下为独立分析：

1. **Kubernetes 的局限需要具体化。** 应明确缺少的是暂停恢复、持久化、调度策略还是租户隔离；本文不足以证明已有平台必须被替换。
2. **身份可追溯不等于授权正确。** 知道哪个 agent 执行了操作，仍需判断其授权主体、目标资源、允许动作、有效期及委派范围。
3. **执行隔离不等于上下文可信。** sandbox 可限制代码行为，但不能自动判断消息或 KB 中的指令是否应被遵循；跨 agent 与记忆的数据流仍需明确来源和信任级别。
4. **停止不是撤销。** 主循环停止后，子进程、队列任务和已发出的远端请求可能继续执行；已经发生的外部副作用需要另行处理。
5. **不可篡改日志需要外层实施。** agent 自己声称已记录，不等于证据完整。运行记录的存储、访问控制及关联标识应由可信基础设施维护。
6. **系统潜力不是实验证据。** 文中对大规模协作和科学发现的展望不能证明某个任务值得使用多 agent；仍需与单 agent 基线比较质量与成本。

## Takeaways

以下是对 Groove 的设计建议，不代表原文已实现或验证：

| 设计问题 | 建议 |
| --- | --- |
| KB 内容如何使用 | 把经验数据、项目约束和运行权限分开；检索到的条目不能自动提升为权限规则 |
| Agent 间消息 | 保留发送者、关联任务和来源；不能仅因来自另一 agent 就信任其指令 |
| Snapshot A/B | 分叉可执行状态，隔离工作目录与记忆写入；由外层保存可信日志及验收结果 |
| 任务停止 | 覆盖子任务、队列、环境和凭据，记录无法取消或已产生的副作用 |
| 运行恢复 | 使用稳定的 run / iteration / attempt 标识，明确重试与恢复是否会重复执行动作 |

对于 KB 更新，除效果 A/B 外，还应检查条目是否越过其适用范围、混入未经批准的操作指令或缺少来源。候选运行不应有权修改自己的评分标准或历史证据。

相关笔记：[Scaling Managed Agents](../scaling-managed-agents/summary.md) · [What Is Agent State?](../agent-state-lifecycle/summary.md) · [Components of Agent Memory](../components-of-agent-memory/summary.md)。

## Rating rationale

4.0/5：对多 agent 运行系统提出清晰、可复用的工程问题，尤其强调授权、记忆传播风险和外部监控。技术新意主要在问题组织，缺少实现、测量与对照证据，因此适合作为设计审查入口。
