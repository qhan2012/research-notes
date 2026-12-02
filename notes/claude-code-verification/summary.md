---
rating: 5.0
tags:
  - verification
  - evaluation
  - agent-harness
  - skills
  - rsi
---

# How the Claude Code team thinks about verification

**Author:** Addy Osmani  
**Published:** 2026-11-16  
**Source:** [Official article](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) · [Source record](source.md)

## TL;DR

Agent 的产出需要可执行证据；验证系统也需要独立保护、评估和维护。本文最值得借鉴的不是某一种测试，而是将 Verification 作为独立工程系统来建设，再从真实失败中更新它。

## Key Insights

- E2E、Property、Differential Testing 分别覆盖实际行为、不变量和实现差异；可互补而非互相替代。
- 验证的可靠性与成本直接影响 Agent 迭代效率。
- 候选变更与其验收规则应隔离；验证结果必须关联具体版本。
- Verifier 的错误也需要被测量，历史漏检应成为改进的输入。

## Technical Details

### 1. 原文的生产实践

| 机制 | 作者报告的做法 |
| --- | --- |
| Verification Skill | 封装实际运行与检查应用的流程 |
| Diff-triggered checks | 39 项可靠性检查，通常每次触发 3–10 项 |
| Failure escalation | 三轮修复仍失败则交给人 |
| Protected review | 从 base/default branch 读取 REVIEW.md；审查绑定 commit |
| Commit gate | Off / Observe / Enforce；存在例外放行 |
| Reviewer eval | 分阶段测量 raw findings、验证后 findings 和最终 review 的 recall |

来源：原文 *Verification means running the change* 至 *Test your checks on what actually matters*。这些是团队实践，不是独立对照实验的结果。

在 *Turn misses into rules* 中，作者报告两条规则形成路径：从至少两个 PR 提取可由 diff 识别的重复模式，交由三个 Agent 尝试反驳，再由人审批；或重放三个 Bug Finder，至少两个能识别历史故障时判断其可检测性，再调查漏检原因。

### 2. 三类测试的工程映射（本笔记推论）

| Test | 适合检查什么 | GPU / Agent 系统示例 | 局限 |
| --- | --- | --- | --- |
| E2E | 实际用户或任务工作流 | 完整推理服务请求、训练恢复 | 执行成本、覆盖范围 |
| Property | 应始终成立的约束 | 数值有限性、序列化往返、重试幂等性 | 属性可能定义不全 |
| Differential | 在同一输入下比较行为 | 优化 kernel 与参考实现对照 | 参考实现可能也有缺陷 |

对于性能优化，先验证正确性，再测延迟、吞吐和资源占用。不同浮点运算顺序可能产生合理误差；应在评测前规定 dtype、shape、容差、基线与可接受的非确定性，而不是看到结果后放宽阈值。

### 3. Verification Contract（建议设计，非原文接口）

一次验收记录至少关联：

- Candidate：代码 commit、资产版本与配置。
- Oracle：评测数据、检查规则及评分器版本。
- Environment：设备、依赖、随机种子、运行参数。
- Evidence：日志、结果文件、运行状态与失败原因。
- Decision：通过、失败或证据不足，以及对应原因。

只有候选版本、验收规则和关键运行条件仍匹配，旧的通过记录才可复用。若规则更新，需明确是否重新评估基线和候选，而不是将不同规则下的分数直接比较。

## Critical Analysis

- **隔离不等于正确。** 受保护的评分器仍可能具有错误 oracle、遗漏关键边界或依赖过时行为。权限保护解决篡改问题，独立评估解决测量质量问题。
- **触发器存在漏检。** 静态 diff 未必能识别间接依赖、配置变化与跨服务影响。按风险补充全量周期性回归，并统计触发覆盖率。
- **多模型不等于独立证据。** 多个 Agent 可能共享训练先验或相同上下文，产生相关性错误。程序化检查、真实事故回放和人工确认仍重要。
- **Gate 并非绝对安全边界。** 原文的 commit gate 有例外及重复阻塞后的放行策略。对高风险操作，应另外使用 fail-closed 权限或 CI 门槛，审计例外。
- **失败修复预算需因任务而异。** 三轮规则是经验设置；昂贵实验可能需要提前终止，廉价实验可能适合更多轮。不能用该阈值替代预期收益与成本判断。
- **规则累积也可能降低质量。** 规则应有来源、适用条件、反例和退役标准。用独立样本测误报、漏报、运行成本与泛化收益，而不是只重放产生规则的历史失败。

## Takeaways

以下是对 groove / RSI 的设计建议，并非原文已验证的架构：

1. **Verification as a Skill：** 将可复用的验证流程与任务目标分离。Skill 可以帮助 Agent 执行检查，但不可自行修改固定验收标准。
2. **Protected Evaluator：** Candidate 的修改权限与评测资产隔离；将证据绑定候选与评测版本。允许提出评分器修改建议，但走单独审批与重新校准流程。
3. **Evaluate the Evaluator：** 建立已知错误、正确对照及边界条件的数据集，测量各阶段召回率、误报率、重复性、成本，并保留未参与调优的最终验收集。
4. **Failure-driven Learning：** 从失败轨迹提取候选规则，尝试证伪，在 held-out tasks 验证，批准后再晋升为持久化资产。定期检查失效规则与负迁移。
5. **Cost-aware Verification：** 对昂贵 GPU 任务，先做低成本静态或数值检查，再按风险触发局部和完整 benchmark。持续记录漏检，而不是只优化验证耗时。

相关笔记：[Code Review](../claude-code-review/summary.md) · [Demystifying Evals](../demystifying-evals-for-ai-agents/summary.md) · [Automating Eval Design and Hillclimbing](../automating-eval-design-and-hillclimbing/summary.md)。

## Rating rationale

5.0/5：具有长期参考价值的生产级 Verification 方法论，将测试、权限隔离、Evaluator 评估和失败驱动的规则改进联系起来；具体工程经验丰富，但不代表所有机制均有独立消融或复现实验支持。
