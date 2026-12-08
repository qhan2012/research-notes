---
rating: 4.5
tags:
  - agent-harness
  - evaluation
  - verification
  - context-engineering
  - multi-agent
---

# Unhobbling agent harnesses

**Author:** Lance Martin (@rlancemartin)  
**Source:** [X article](https://x.com/i/article/2128913265174716416) · [Official blog](https://claude.dev/blog/unhobbling-agent-harnesses/) · [Source record](source.md)

## TL;DR

模型升级后，应重新检验为旧模型补短板的流程。作者通过小型客服 benchmark 展示强制检查、逐步 review 与强制委派可能增加成本而不改善表现。工程价值在于可测试的消融候选，而不是普遍删除 harness 结构的结论。

## Key Insights

- 重复验证提醒、固定推理流程和强制角色拆分可能不再有益。
- 通用工具、可选委派及清晰完成条件可以给模型更多求解空间。
- 预算提示本身会影响行为，应反映真实可用资源。
- 完成验收、必要审批和硬预算仍有作用。
- 无人值守 agent 可以报告环境故障，为 harness 改进提供线索。

对应[原文](https://x.com/i/article/2128913265174716416)的 Patching a gap、Telling Claude how to solve problems、Hiding or distorting resource signals、Adding and removing structure 与 Applying this guidance 小节。

## Technical Details

作者在 toy support-desk benchmark 中报告以下结果，本文未独立复现：

| 机制 | 作者报告 | 原文位置 |
| --- | --- | --- |
| 退款或升级处理后强制再次查询订单 | 成本约 +23%，表现未改善 | Verification rituals / Figure 2 |
| 每次工具调用都经过 reviewer | 每单成本约 +89%，准确率未改善 | Redundant review steps / Figure 3 |
| 强制 specialist 查找事实 | 每单成本约 +55%，有重复查询 | Mis-calibrated sub-agents / Figure 6 |

这些数字来自特定模型和任务设置。作者还明确指出，audit 示例中的反模式是人为植入的，不能把修复效果直接视为生产部署收益。本文未检查图像原始数据、置信区间或实验代码。

## Critical Analysis

以下为独立分析：

1. **减少提醒与减少验收不是同一件事。** 删除重复提示，仍应保留实际测试、可信结果检查和完成条件。某些中间检查用于尽早发现昂贵错误，不能仅凭客服任务结果删除。
2. **职责与独立调用应分开。** Planner、Executor、Verifier 表达职责；是否每轮都需要独立会话，应由目标任务实验决定。
3. **比较成本须先检查质量。** 一次样本中准确率相同不等于统计上等效。还要观察误验收、长尾失败和失败尝试成本。
4. **单项消融不能保证组合效果。** 两个机制可能相互补偿，分别删除有效，合并删除仍可能退化。
5. **预算信息属于实验变量。** 相同硬上限下，提示剩余时间或 token 也可能改变行动；不要将提示差异与模型或 KB 效果混在一起。
6. **环境报告是待核验线索。** agent 声称工具损坏，不代表故障已被证实，更不自动授权绕过权限或修改系统。
7. **模型与任务迁移需要验证。** 文中针对 Claude 的指导，不能未经测试推广到其他模型、较弱模型或不同领域。

## Takeaways

以下是针对 Groove 的实验建议，不表示仓库已有对应实现：

| 消融候选 | A | B |
| --- | --- | --- |
| 中间 review | 每轮固定触发 | 按预先定义的条件触发 |
| 规划调用 | 独立 Planner 会话 | 同一 agent 内完成规划 |
| 委派 | 强制 specialist | 允许模型自行选择 |
| 流程提示 | 历史累积规则 | 保留目标、适用条件、原因和完成标准 |

从首次受改动影响之前的 checkpoint 分叉，固定模型、KB、skills、任务及预算，每次只改一项。checkpoint 要恢复工作目录、上下文、工具状态等必要条件，两路写入互相隔离。

先跑单 iteration，比实际产物、测试结果、成本和回归；通过后再跑完整任务。单轮只能证明该起点的局部效果，不能代表全部 loop。关键案例应重复运行，并在未用于调优的任务及最终组合上确认。

若评估 KB，则固定上述流程，只切换 KB 版本，并记录检索条目、后续行动和 verifier 结果。不要同时更改 KB 和 review 策略，否则难以归因。

相关笔记：[Leaner Harnesses](../leaner-harnesses/summary.md) · [HarnessTax](../harnesstax/summary.md) · [Claude Code Verification](../claude-code-verification/summary.md)。

## Rating rationale

4.5/5：提供具体、可消融的反模式，将成本、执行方式和资源提示联系起来，适合指导 harness 审查。实验规模与人为植入设置限制外推，且本文未复现结果；价值在于形成待验证假设，而非提供通用架构定律。
