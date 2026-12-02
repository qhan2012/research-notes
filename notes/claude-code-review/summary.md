---
rating: 4.5
tags:
  - verification
  - evaluation
  - agent-harness
---

# How the Claude Code team does code review

**Type:** Engineering article  
**Authors:** Addy Osmani, Morgan Westlee Lunt, Qing Wang  
**Published:** 2026-10-15  
**Source:** [Official Claude engineering article](https://claude.dev/blog/solving-code-review-at-anthropic/) · [Source record](source.md)

## TL;DR

当 Claude Code 的大部分代码由 AI 生成，逐行人工审查不再能随着产出线性扩展。团队将 Review 变为贯穿开发、PR、合并和发布的多层验证系统，把人的注意力留给风险、架构、产品方向与最终责任。文章报告：2026 年 6–9 月 Claude Code 合入 PR 数量增加超过一倍，同时需要回滚的 PR 比例下降超过 40%；这是同期观察，不能据此单独归因于某个 AI Review 组件。

## Key Insights

1. **优化目标是有效的人类时间，而不是“有没有人读过每一行”。** 既要计算审查成本，也要计算漏检造成的修复与事故成本；以回滚率和事故率作为护栏。
2. **Verification 前移。** 作者在创建 PR 前要求 Agent 运行测试、构建或实际交互并展示证据，再让拥有新上下文的 Agent 独立审查 diff。
3. **分层防御优于单一 Reviewer。** 多 Agent 查找与复核问题、独立安全检查、确定性 CI、按风险划分人工审批、Merge Queue、分阶段发布和快速回滚各自承担不同的防线。
4. **Reviewer 自身需要 Eval。** 使用真实事故、回滚和已知干净的 PR 作为回归数据；同时衡量真实 bug 检出与误报成本。
5. **自动化 Review 必须收敛。** 曾出现作者 Agent 与 Reviewer Agent 夜间往返超过 50 轮的案例；团队后来引入轮次上限、增量 diff Review、按 bug 类别修复及去重。

## Technical Details

### 一次变更经过的防线

1. **Pre-PR:** 可执行验证、独立上下文 Review、内部 bug-hunting / end-to-end 等 Skills。
2. **AI PR Review:** 并行寻找潜在 bug，其他 Agent 进行有效性复核与过滤，并按严重程度报告。
3. **Security:** 安全发现单独处理；未解决问题需要修复或给出关闭理由。
4. **CI:** Lint、类型检查、跨平台测试和 Build。
5. **Risk-based approval:** 低风险变更可减少人工审批，高风险及敏感路径必须获得适当的人类审批；Agent 的批准不能冒充人的批准。
6. **Merge / release:** Merge Queue 重测、Feature Flags、内部使用和渐进发布。
7. **Fallback:** 遥测、On-call、事故分析及快速回滚。

### 对 Reviewer 的规则文件

- **CLAUDE.md:** 项目背景、约定、目标和非目标。
- **REVIEW.md:** 代码负责人描述本区域什么构成失败、哪些路径忽略、Nit 的限制，以及发现所需的文件和行号证据。
- **Skills / Lint:** 当同一类问题反复出现，将经验转为可复用检查，而不是每次重新提醒模型。

### 文中关键数据

- Claude 编写约 **90%** 的 Claude Code 代码（作者报告）。
- 内部 PR 获得实质性 Review 评论的比例从 **16%** 提高到 **54%**。
- 曾有 PR 在 Agent 作者与 Reviewer 之间循环 **50+** 次；追查反复报告的问题时，约 **59%** 对应第一轮就已存在的代码。
- 团队在三轮后要求重新考虑做法，并在后续 Review 中更侧重新增 Diff。

上述数据来自原文 “Rethinking the purpose of code review,” “Layer by layer” 和 “How we make the reviewer better” 等章节；不是独立复现实验结果。

## Critical Analysis

- 这主要是 **Anthropic 的内部工程经验**，而非控制变量的科学实验；PR 增长与回滚下降不能直接证明某一个 Review 机制的因果效果。
- 多 Agent 投票有助于过滤噪声，但相关模型也可能共享盲点；独立测试、真实运行证据和事故反馈仍然必要。
- 无人逐行 Review 会削弱团队共享代码上下文，需要以按需解释、文档和架构审查补足。
- 减少人工审批依赖可靠 CI、风险分类和快速回滚；不应脱离这些护栏照搬。

## Takeaways

- 为重要变更定义**可执行的验证证据**，并用独立 Reviewer 核对。
- 将反复漏检的问题写入规则文件、Skill 或测试。
- 同时度量 **Bug Recall、False Positives、Review Rounds、Human Time 与 Revert Rate**。
- Agent–Reviewer Loop 应设收敛条件，出现停滞时转向重新规划，而非无限修补。
- 对 groove 等自主 Agent 框架，可借鉴“执行者与验证者分离、证据优先、风险升级和收敛控制”；这是延伸应用，不是原文对 groove 的评估结论。

## Rating rationale

4.5/5：具体的多层审查机制与内部交付数据，工程参考价值高；各机制独立贡献尚不明确。
