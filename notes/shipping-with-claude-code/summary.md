---
tags:
  - agent-harness
  - orchestration
  - verification
  - skills
  - evaluation
rating: 4.5
---

# A practical guide to shipping with Claude Code

## TL;DR

Addy Osmani 将 PR 提交后的工作拆成审查、修复和审批策略，并说明如何把反复出现的反馈沉淀成仓库规则与验证 skills。文章适合参考工程流程，不是自主交付效果的受控实验。

[作者 X 长文](https://x.com/i/article/2125456204969512961)通过镜像读取；官方产品文档用于核对职责与命令边界，访问情况见 [source.md](source.md)。

## Key Insights

原文 “The post-PR process” 将发现问题、修复问题和决定审批要求分开。“In your repo” 建议把重复 review 意见转为规则、重复验证流程转为 skill，并维护和删除失效规则。“Monitoring and transitioning to enforcement” 建议先观察策略会作出什么决策，再决定是否强制执行。

这些是团队实践与产品设计，不应理解为角色越多就越可靠。本文对 Groove 的主要启发是：执行结果、验证证据与晋升决策应有明确接口。

## Technical Details

### 三个组件与合并边界

| 组件 | 官方职责 | 需要区分的边界 |
| --- | --- | --- |
| Code Review | 发现代码问题并给出审查意见 | 没有发现问题不等于证明正确 |
| PR Steward | 处理失败检查、冲突和反馈，推送修复 | 设计上不负责批准或合并 PR |
| Claude Approvals | 执行仓库中的审批策略 | 能否阻止合并取决于 GitHub required checks 等规则 |

[官方 Claude Ship 文档](https://code.claude.com/docs/en/claude-ship)说明，审批策略、分支保护和 auto-merge/merge queue 需要一起理解。Observe mode 通常只报告决策；它仍可能产生费用。不能将“Steward 不直接 merge”解读为修复永远不会触发自动合并。

### 本地命令与组织服务

[官方 /ship 和 /steward 文档](https://code.claude.com/docs/en/ship-command)将本地流程区分为：/ship 创建 PR（如需）、审查、持续处理反馈；/steward 跳过前面的创建与审查，进入 watch。它们运行于用户会话并计入用量，与组织级 Claude Ship 不同。

具体支持范围、版本、平台和计费以使用时文档为准。本笔记不把文章发布时的操作细节当成永久 API，也未运行上述命令。

### 规则沉淀

原文 “Repeat comments become review rules” 将至少两个 PR 中重复出现作为其团队考虑新增规则的门槛，并由人审查规则变更。这是经验性筛选条件，不是泛化有效性的证明。

原文还区分本地与云端工具读取规则的路径及版本。因此实施时必须先明确哪个组件读取哪个文件、从哪个分支读取；不能只创建一个规则文件就假设所有工具都会使用。

## Critical Analysis

以下为本笔记分析。

修复与评估即使分配给不同 agent，仍可能共享模型、提示词或测试集盲点。独立职责不等于统计独立；最终验收应有行为证据与确定性检查，并记录覆盖缺口。

Reviewer 的评论是待验证的问题陈述，不是自动正确的指令。修复前应检查其与代码、需求和复现证据是否一致，避免把误报变成回归。

规则积累也会过拟合：两次出现可能来自同一种偶发问题。晋升规则前需说明适用范围、失败案例、维护者与撤销条件；同时检查它是否增加无关任务的负担。

Observe mode 的价值来自后续分析。只记录日志却不核对真实结果，不能证明策略可靠；现有人工决定也不是绝对真值，需要结合缺陷、回滚与实际运行证据。

审批规则属于控制机制，候选变更不应通过更改自己的验收规则获得成功。需要将候选版本、规则版本、检查结果与审批决策绑定，代码更新后重新判断哪些证据仍有效。

文章包含产品推广和具体用法，未提供能量化证明效率、缺陷率或成本收益的受控对照。不能据此推断整个流程可无条件替代人工设计与审查。

## Takeaways

### Groove 迁移提案（未实现、未运行）

在现有逻辑角色中明确三类输出，无需因此新增固定数量的 agent：

| 功能 | 建议输出 |
| --- | --- |
| 发现与验证问题 | 问题、证据、适用版本、严重度、复现方式 |
| 修复或优化候选 | 修改、理由、执行结果、未解决项、回滚信息 |
| 判断是否晋升 | 策略版本、验收证据、决定与理由 |

将 repeated feedback → candidate rule/skill → independent evaluation → promotion 做成显式过程。规则变更与普通任务修复分开记录，避免某轮修复悄悄改写后续评分标准。

### 影子评估与验收

新晋升策略先只给出建议，保留当前决策机制，比较：

| 观察结果 | 后续检查 |
| --- | --- |
| 新策略允许，实际应拒绝 | 优先分析误放行原因和缺失证据 |
| 新策略拒绝，实际可接受 | 分析过严规则与额外成本 |
| 新旧策略一致 | 抽查共同盲点，不能直接当成正确 |
| 证据不足或版本不一致 | 明确标为未定，补证据后重评 |

建议统计错误晋升、回归、人工介入、修复循环次数、总耗时与总费用。为循环设置预算和退出条件，反复失败应重新诊断，而不是无限重试同一修改。

GPU 调试示例：agent 修复 reproducer 后，验收必须检查重复复现、输入覆盖和代码版本；将有用检查晋升为 skill 后，再在其他问题上测迁移效果。自动修复成功与技能泛化成功是两个独立结论。

相关笔记：[Code review](../claude-code-review/summary.md)、[Verification](../claude-code-verification/summary.md)、[Agent state lifecycle](../agent-state-lifecycle/summary.md)、[GEPA](../gepa/summary.md)。

## Rating rationale

4.5/5：将 post-PR 维护、规则沉淀和审批策略贯通，工程参考价值较强，并能与已有验证和状态管理笔记互补。局限是产品细节易变、经验建议未经受控对照，角色分工本身不保证正确性。评分不代表已验证产品效果。
