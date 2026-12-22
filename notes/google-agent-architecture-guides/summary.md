---
tags:
  - agent-harness
  - orchestration
  - tools
  - security
  - evaluation
rating: 4.0
---

# Google Cloud Agent 架构参考：组件、设计模式与生产系统

## TL;DR

将三篇 Google Cloud 官方指南作为一组参考资料收录，各自回答组件选择、流程组织和生产运行问题。适合架构查漏补缺；不是经受控实验验证的统一最优方案。推文的七页“20 步课程”仅作发现入口，不是 Google 官方标准流程。

## Key Insights

- 组件指南将模型、工具、记忆与运行和治理组件一起讨论；工具集应清晰、可观测且容易调试。
- 模式指南区分固定调度与模型动态路由，并讨论 loop、critic、coordinator 等结构的成本和退出条件。
- 多 agent 参考架构将权限、故障处理、日志与持续评估纳入生产设计。

## Technical Details

| 官方来源 | 回答的问题 | 应保留的边界 |
| --- | --- | --- |
| [Choose your agentic AI architecture components](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components) | 如何选择工具、记忆、模型与运行组件？ | MCP 是工具集成选项之一；API 管理与协议承担不同职责 |
| [Choose a design pattern for your agentic AI system](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) | 如何按任务依赖、路由需求和预算组织流程？ | 模式可组合，不是必须逐级升级的成熟度阶梯 |
| [Multi-agent AI system in Google Cloud](https://docs.cloud.google.com/architecture/multiagent-ai-system) | 如何部署、治理、监测和评估多 agent 系统？ | 产品选型面向 Google Cloud；具体服务能力与版本须实施时复查 |

第一篇的 tool bloat 部分建议精简 schema、按需加载工具；“少于五个参数”属于设计启发，不是普遍有效的硬约束。第二篇明确讨论循环不收敛与额外模型调用代价。第三篇建议上线前模拟故障、上线后持续检查输出与轨迹。上述内容分别来自各指南的工具、设计模式、可靠性与运维章节。

## Critical Analysis

- **架构建议不是效果证明**：添加 critic 或增加 agent 数量不能保证正确，需比较真实任务上的收益和代价。
- **避免把口诀当协议要求**：多个 agent 共用工具不必使用 MCP；已有函数或服务也可满足需求。根据互操作与部署边界选择。
- **参考架构不等于完整实现**：参考图没有替代重试幂等性、状态恢复、数据隔离等应用层设计。
- **模型判断与可信执行分开**：模型评分可辅助复核，但不能独自证明测试通过、满足权限或业务操作成功。
- 本条目依据官方指南正文相关章节整理，没有执行部署示例、审计 ADK 源码或开展架构横评。第三方图文不作为独立实验依据。

## Takeaways

以下是本仓库对 Groove 的应用建议：

1. 固定编排由代码执行；确有动态路由需要时再引入模型决策。
2. 将最大轮数、超时、预算和取消处理放在外层执行；不要仅靠 critic 宣布完成来停止。
3. 用独立验收检查产物和环境状态，模型复核作为额外信号。记录实际工具行为与结果，不依赖不可获取的内部思维链。
4. 用同任务、同预算的 A/B 比较是否增加 reviewer 或 research subagent，同时观察成功率、成本和延迟。
5. 先修复已有流程的工具契约、错误处理和观测缺口，再通过实验决定是否增加架构复杂度。

相关：[Agent Eval 学习清单](../topics/agent-eval-testing-quality.md) · [Warp 配置比较案例](../warp-coding-agent-evals/summary.md)。

## Rating rationale

**4.0 / 5.0**：三篇指南作为一组架构参考，覆盖广、职责划分清楚、便于查阅；缺少统一实证比较且带有云平台选型背景。该评分针对整组参考价值，不是对每种模式的效果评价，也不是第三方图文的评分。
