---
rating: 4.0
tags:
  - agent-harness
  - multi-agent
  - orchestration
  - verification
  - evaluation
---

# Anatomy of an AI Software Factory

**Author:** Akshay Pachaar (@akshay_pachaar)  
**Source:** [Original article](https://x.com/i/article/2129588860137230336) · [Source record](source.md)

## TL;DR

文章配套一个 Claude Code software factory 教学项目，把 ticket 转成 spec，经过独立构建、验收、审批和合并检查后交付。价值在于可检查的工程实现，以及验收证据、有限返工和集成检查的组合。静态代码检查也显示：部分“硬规则”仍依赖 agent 按流程调用，最终 merge 入口并未完整强制执行审批条件。不能把这个原型当成已经证明可靠的无人值守交付系统。

## Key Insights

- **先定义完成标准。** Spec 为每项 acceptance criterion 指定验证方式，减少 builder 与 evaluator 对任务的不同理解。
- **验收独立取证。** Evaluator 重新运行检查、观察截图并逐项判断，不直接接受 builder 的完成声明。独立上下文并不等于统计意义上的独立错误。
- **集成结果也要检查。** 两个分支各自通过不代表合并后正确；项目使用先合并、不提交，再检查的流程。
- **失败要有出口。** 有限返工后升级给人；ticket ledger 保存阶段结果，帮助定位反复出现的问题。

来源：[README 的 How the line works / Where the quality comes from](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/README.md#how-the-line-works)。

## Technical Details

### 原型流程

| 阶段 | 实现与交付 |
| --- | --- |
| Spec | spec-writer 将 ticket 写成可验收的 spec；歧义影响实现时请求人工处理 |
| Build | builder 在独立 worktree 中修改、测试并提交；返工使用新会话和反馈 |
| Inspect | evaluator 读取 spec 与 diff，运行 check/e2e，逐项给出证据和 JSON verdict |
| Approve | approver 调用 escalation-check，再判断范围、数据和安全风险 |
| Merge | CLI 执行 git merge --no-ff --no-commit，check 成功后提交，否则中止 |
| Record | ticket、spec、run events 和 kaizen backlog 保留在文件中 |

依据：[README](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/README.md)、[Evaluator](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/agents/evaluator.md)、[Approver](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/agents/approver.md)、[CLI](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/scripts/cli.ts)。代码检查固定到 commit `e7a7b67ea83b9aafd26537d243637f4b65628ef2`。

项目还提供修改后快速检查和 builder 结束前检查的 hooks。README 的 *Cost, limits and known issues* 明确指出，多阶段会话与返工消耗额外预算，平行测试需要隔离端口；worktree 本身不隔离运行时资源。示例应用是小型 Paper Tracker，README 将仓库定位为教学项目。

## Critical Analysis

以下为静态阅读发现，未运行插件，也不是完整安全审计。

1. **只读定义没有形成完整执行边界。** Evaluator 禁用 Edit、Write、NotebookEdit，但保留 Bash。仅凭该 agent 定义不能保证源码不可写；测试和 shell 也可能产生修改。合理实现应将源码保护与可写证据/临时目录分别处理。[Evaluator](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/agents/evaluator.md)
2. **最终合并入口没有强制核验审批。** CLI 的 merge() 检查当前分支、工作区和合并后的 check，但没有检查 ticket 必须为 approved、验收 verdict、审批对应的候选 SHA，也没有在入口重新执行 escalationCheck()。审批规则确实存在于 approver 指令及独立命令中；缺口在于最终执行仍依赖 supervisor 正确串联流程。[CLI：merge / escalationCheck](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/scripts/cli.ts)
3. **合并后检查不自动包含 e2e。** merge() 只运行 commands.check；示例 README 将它定义为类型检查与单元测试。Evaluator 在候选分支上跑过的 e2e 不等于合并结果已通过 e2e。用户可扩展 check，但原型没有独立强制重跑 e2e。[CLI](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/scripts/cli.ts) · [README：The workpiece](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/README.md#the-workpiece-paper-tracker)
4. **验收配置来自候选工作区。** Evaluator 被要求从 builder worktree 读取 factory/config.json 并执行其中命令。默认 protected paths 会把该文件变更升级给人，但审批位于验收之后；可信验收命令和候选代码的边界仍需明确。[Evaluator](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/plugins/factory/agents/evaluator.md) · [README：Settings](https://github.com/patchy631/ai-software-factory/blob/e7a7b67ea83b9aafd26537d243637f4b65628ef2/README.md#settings-you-can-change)
5. **改进记录不等于验证过的 RSI。** kaizen.md 记录失败与改进事项，README 建议修改规则和插件。它没有提供跨任务、held-out 的 harness 改进效果证明，也没有证明多阶段系统优于相同预算的单 agent。
6. **吞吐故事不能代替质量测量。** 不采用文章引用的其他公司的 PR 数量作为此原型的效果证据；应测量误验收、回归、人工负担和总成本。

## Takeaways

以下是给 Groove 的实施与实验建议，不是该项目已经验证的机制：

- **让确定性代码执行门禁。** Agent 负责提出候选与判断；最终接纳入口强制核验状态、风险规则和证据，而非仅要求 agent 按顺序调用。
- **绑定证据与版本。** 验收记录包含 candidate SHA、基线、spec 和 eval config 版本；候选改变后旧审批失效，集成到新基线后运行必要回归。
- **保护验收定义。** 从可信版本读取验收配置；保留源码保护、执行隔离及独立证据目录，避免候选通过修改测试入口改变验收含义。
- **优先补证据链，按需拆角色。** Groove 的 Verifier/Judger 可以承担验收与风险判断；先建立每项标准到证据的映射，再实验额外 approver 是否值得。
- **同预算对比。** 在未参与流程调优的任务上比较单 agent 与 factory；报告成功率、误验收率、返工、人工介入、时延及 token/GPU 总成本。GPU 实验还需隔离设备、作业和输出目录。
- **把 kaizen 变成可验证改进。** 规则更新先形成候选版本，通过固定回归与 held-out 任务后再接纳，保留回滚版本。

相关笔记：[HarnessTax](../harnesstax/summary.md) · [Harness design for long-running application development](../harness-design-long-running-apps/summary.md) · [Verification](../claude-code-verification/summary.md)。

## Rating rationale

4.0/5：有清晰的流程、可检查的实现和可复用的验收设计，工程参考价值较高。教学项目规模有限，缺少受控效果比较，且流程声明与最终代码约束之间存在缺口；评分代表阅读价值，不代表生产成熟度。
