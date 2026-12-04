---
rating: 4.5
tags:
  - product-strategy
  - multi-agent
  - orchestration
  - human-ai
  - agent-runtime
---

# We Raised $3B to Build the Best Video Game

**Author:** Walden Yan  
**Published:** 2026-12-03 (approximate local date)  
**Type:** Insight  
**Source:** [Original](https://x.com/walden_yan/status/2128579875783196872) · [English mirror](https://www.teapawt.org/walden_yan/article/2128579875783196872) · [Source record](source.md)

## TL;DR

Cognition 的产品愿景从一次性任务代理扩展到具有持续职责的 Agent，再到人类与 Agent 混合组成的组织。重点不再是个人管理更多会话，而是分配目标、责任和资源，并在需要时介入。

## Key Insights

- 产品形态需要适应模型可承担的自主工作范围。
- 作者更倾向共享组织结构而非每人独立的 Agent swarm。
- 工程师逐渐承担目标选择、资源分配和关键决策。

## Technical Details

### 1. Seven levels of autonomy

来源：原文 Entering Level 7；这是作者的产品演进框架，不是经验证的行业成熟度标准。

| Level | Product form |
| --- | --- |
| 1 | Inline autocomplete |
| 2 | Browser chat |
| 3 | IDE chat / edits |
| 4 | Local agents |
| 5 | Cloud agents |
| 6 | Persistent, proactive agents |
| 7 | Autonomous organizations |

Level 6 具备身份、跨时间记忆和主动沟通。Level 7 的构想强调组织归属、明确的权限与结果责任，以及受预算约束的自动化部门。

原文 Level 6 报告一个 Android App Devin Bot 在 44 天内合并 1,134 个 PR，约一半天数没有收到负责工程师的消息。该数字仅为作者提供的个案，不能证明质量、净生产率或普遍自主能力。

### 2. Human interaction loop

来源：The core game loop。作者将目标设定、资源配置、观察进展与选择继续或重启组织为循环；游戏界面是设计愿景。文末提到未来的研究预览，并未给出完整的 Level 7 技术实现。

## Critical Analysis

以下为独立分析。

- **Outcome metrics vs. proxy metrics:** PR 数量、任务完成数或低人工交互频率可能只反映活动。需要同时衡量正确性、用户价值、维护负担、回滚、事故和实际人工总投入，避免以产量替代效果。
- **Accountability:** 组织图只能表达责任与依赖，不能自行落实权限。需要可信身份、委托范围、预算核算、独立审计及撤销机制。最终责任和不可逆操作的批准边界不能因 Agent 自主运行而消失。
- **Observability:** 人类需要的是可解释的当前状态、决策依据和可操作异常，而非数百条会话的实时转播。区分模型声称完成、已独立验证、尚未核验以及被阻塞。
- **Coordination cost:** 并发 Agent 不必然提高有效产出。共享状态、跨部门依赖、重复实验与审批队列均可能形成新的瓶颈；应测量协调和恢复成本。
- **Failure and reversibility:** 重新启动 Agent 不会撤销已产生的外部副作用。需要隔离、幂等、明确的停止与补偿方案；不能将重试视为无成本。
- **Evidence boundary:** 原文为公司创始人愿景，缺少对照、长期质量统计和组织级系统实测；不能将 Level 7 当成已经成熟交付的功能。

## Takeaways

### A. Relay: from remote terminal to an agent control interface

这是独立产品假设，不是作者对 Relay 的建议，也不是对现有设备的验证。

以目标和需要人类处理的事件作为默认视图，而不是将桌面 Terminal 缩小到便携屏幕。保留终端作为深入调查的入口。优先考虑以下最小交互：

| Surface | Function |
| --- | --- |
| Mission overview | 目标、责任者、进度、资源预算、最后验证时间 |
| Attention queue | 待决策、失败、超时、预算或权限冲突 |
| Evidence drill-down | 可定位的日志、变更、实验和验收证据 |
| Bounded control | 查看、暂停或批准已明确范围的动作；请求状态与完成状态分开 |
| Terminal escape hatch | 进入需要复杂输入或调试的会话 |

Relay 可以是 Control Plane 的客户端，而不是在便携硬件上重建管理和安全系统。关键是验证专用交互是否比手机上的 Herdr 更低摩擦，而不是假定硬件形态天然更优。

先用同一后端的低成本原型比较手机与设备：固定任务事件流，记录发现待决策的延迟、完成决策的时间、交互次数、错误操作、上下文切换、网络恢复和用户主观负担。用实际工作场景测量重复使用意愿；若优势不成立，保留远程终端方向或调整产品定位。企业环境的访问控制和数据边界必须先满足，不能为方便绕过。

### B. Groove: mission as an optional upper-level abstraction

区分长期目标与单次优化：

| Level | Proposed responsibility |
| --- | --- |
| Mission | 目标、责任、资源和独立验收政策 |
| Campaign | 有界的优化或研究过程、候选策略、阶段结果 |
| Iteration | 单次假设、执行、评价与决策记录 |

优先验证现有 Campaign / Iteration 的稳定性，只有真实跨 Campaign 调度需求出现后才引入 Mission。不要为组织图而新增分布式服务或固定 Agent 数量。Mission 可以委托 Campaign，但不能越权增加资源或降低冻结的正确性要求；持续改进的经验与授权状态需要分别管理。

相关阅读：[Scaling Managed Agents](../scaling-managed-agents/summary.md)、[Building always-on agents](../building-always-on-agents/summary.md)、[Harness-level RSI](../topics/harness-level-rsi.md)。原文的组织愿景和本文的 Mission、Relay 交互、评测方案不是同一层面的技术贡献。

## Rating rationale

4.5/5：从个人 Agent 转向组织级目标与责任的产品视角，以及相应交互形态，对长期 Agent 系统设计具有参考价值。文章以愿景和公司个案为主，缺乏独立实证及实现细节，因此不评为 5.0。
