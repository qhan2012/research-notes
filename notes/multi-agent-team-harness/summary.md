---
rating: 4.0
tags:
  - multi-agent
  - agent-harness
  - orchestration
  - verification
  - context-engineering
---

# Harness Engineering: How to Build AI Agent Teams That Actually Work

**Author:** @0xPontiuz  
**Source:** [Original article](https://x.com/i/article/2129200852183207937) · [Source record](source.md)

## TL;DR

这篇实践综述将多 Agent 协作问题拆成写入归属、委派约定、共享状态、独立审阅、运行验证和预算。适合作为设计检查表；不是受控实验，也不能据此断言所有失败都来自 Harness，或并行写入永远无效。

## Key Insights

- 在增加 Agent 之前，先明确每个角色的修改权限、输入输出与完成标准。
- 委派需要目标、输出格式、工具与来源、边界和完成条件，避免得到“正确但无用”的结果。
- Reviewer 避免直接继承作者的全部对话，Verifier 提供可检查的运行证据。
- 将失败转成候选规则、测试或工具修复；规则本身仍需验证和维护。

以上来自原文 *How to fix the seven failures*、*The org chart is the harness* 和 *The agent team checklist*。

## Technical Details

### 原文的角色与交接设计

| 职责 | 原文建议 |
| --- | --- |
| Lead | 规划、拆分、编写任务约定、整合结果 |
| Reader | 只读研究一个明确范围 |
| Builder | 在负责区域修改代码 |
| Reviewer | 用独立上下文审查变更 |
| Verifier | 运行检查，控制完成判定 |

原文用 PLAN.md、DECISIONS.md、PROGRESS.md 保存计划、决策和状态；任务约定包含 task、output、tools、boundary、done-when。这是示例组织方式，不是必须部署五个独立 Agent 的接口标准。

### 一手来源核对

- [Cognition: Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working)，*The Code-Review-Loop* 与 *What We Know Today*：报告单写入者配合其他分析 Agent、独立上下文审阅的实践。Reviewer 可以重新读取所需代码上下文，审阅结果也需结合整体任务处理。
- [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system)，*Benefits of a multi-agent system*：内部研究评测报告相对单 Agent 的 90.2% 提升，且多 Agent 系统约使用聊天交互的 15 倍 token。这不是提高 90.2 个百分点，也不是所有编码任务的通用成本系数；原文强调编码任务通常更难并行化。

## Critical Analysis

- **单写入者是默认策略，不是普遍定律。** 一处写“每个区域一个 writer”，另一处主张所有动作串行，适用范围并不完全一致。应区分共享状态上的竞争写入与隔离候选的并行实验。
- **干净上下文不等于信息越少越好。** 不继承作者推理可减少锚定，但 Reviewer 仍需代码、依赖、接口与规范；不同上下文也不能消除模型相关性错误。
- **文件不自动提供一致性。** 共享 Markdown 仍会发生覆盖、过期读取和冲突；需要版本、写入归属或原子更新机制。
- **证据形式不等于证据充分。** 修改 docs 文件不能证明文档正确，截图不能证明交互功能正常。测试日志需关联候选版本、运行条件、检查版本与退出状态。
- **不能把所有问题归咎于 Harness。** 模型能力与任务分解质量仍可能限制结果。文中失败场景多数是教学例子，并非同模型、同预算的受控比较。
- **“不再犯同样错误”是目标而非保证。** 新规则可能误报、冲突、过期或对旧案例过拟合；需要独立回归集及退役机制。

## Takeaways

以下是对 Groove 的建议，不是原文验证过的实现：

1. 并行分析、隔离候选、统一验收：研究者并行调查，候选修改放在独立 worktree 或实验目录，最终按相同标准比较。
2. 任务约定除目标和范围外，记录输入版本、资源预算、停止条件、输出证据及允许修改的资产。
3. Reviewer 与 Verifier 是两种职责，可以合并部署；运行验收不可只依赖作者自述。
4. 对 GPU 调试，检查不同实验是否争用设备、修改公共环境或污染缓存。文件没有冲突不代表实验互不影响。
5. 以单 Agent 为基线，比较增加 reviewer、只读研究者和并行候选后，成功率、总成本、墙钟时间及人工处理量的变化。
6. 失败形成的候选规则经反例与独立任务验证后再推广，保留来源、适用范围和撤回路径。

相关笔记：[Verification](../claude-code-verification/summary.md) · [Agent state](../agent-state-lifecycle/summary.md) · [Multi-agent orchestrator](../multi-agent-orchestrator-from-scratch/summary.md)。

## Rating rationale

4.0/5：可复用的协作设计检查表，能将常见失败映射到具体工程机制；主要贡献是组织已有实践，缺少自己的受控实验，且单写入者、最少上下文和永久避免错误等表述需要限定。
