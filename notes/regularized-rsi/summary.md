---
rating: 5.0
tags:
  - rsi
  - agent-harness
  - evaluation
  - strategy
  - verification
---

# RRSI: Regularized Recursive Self-Improvement of Agent Harnesses

**Authors:** Peng Xia, Rujun Han, Zifeng Wang et al.  
**Published:** 2026-09-21  
**Type:** Research  
**Source:** [arXiv](https://arxiv.org/abs/2609.24972v1) · [HTML](https://arxiv.org/html/2609.24972v1) · [Source record](source.md) · [Harness-level RSI topic](../topics/harness-level-rsi.md)

## TL;DR

将正则化引入离散 Harness 修改的提议与晋升，目标是泛化而非持续抬高 evolve-set 分数。

## Key Insights

- 小而可归因的更新、失败证据及多样化探索可限制适应性拟合。
- 复杂度和可迁移性需要独立于原始分数约束。

## Technical Details

§3：余弦退火的 atomic edit 数量上限；记录每个候选 diff、假设、得分、成本和验收；停滞时探索未覆盖组件。Selection 先筛泄漏，再要求 score ≥ 历史最佳 − 经验噪声带；显著增益须满足相对 token 成本增长界限（Eq. 7）。近期无正贡献的组件列为 pruning 候选。L0/L1/L2 是类比，不是直接优化模型参数正则项。

§4 Table 2（Workspace；OOD 为 JobBench、GDPval、APEX-Agents 均值）：

| Method | Evolve | ID held-out | OOD | Policy tokens/trial |
| --- | ---: | ---: | ---: | ---: |
| Seed | 89.4 | 86.9 | 39.7 | 1.56M |
| Unregularized | 92.8 | 88.9 | 40.3 | 3.80M |
| No proposal regularizers | 90.7 | 88.8 | 41.9 | 2.69M |
| No acceptance regularizers | 91.5 | 88.7 | 41.0 | 3.59M |
| RRSI | 90.5 | 89.2 | 43.6 | 2.42M |

冻结 Claude Opus 4.8；正文 §4.2 报告 evolve gains 6.0/4.9/1.1，OOD 最大 4.7（Frontier-Eng 4.3）。摘要另写 evolve 最大 14.1、OOD 最大 4.7；14.1 与正文所列最大值口径未厘清，不混用。

## Critical Analysis

以下为独立分析。

- **Adaptive selection:** 每轮使用同一反馈集，noise band 不能等价于对重复选择或多重比较的统计控制。独立 locked test 仍不可少。
- **Leakage critic:** 通过语言模型审查 diff 不是形式化的泄漏保证，需结合数据隔离、任务家族切分、内容审计和独立验收。
- **Credit assignment:** 多组件协同有交互效应，atomic edit 约束有助于归因但可能错过跨组件收益。应比较单改、组合改和移除的反事实。
- **Pruning:** 低频或尚未展示增益不意味着无用。罕见故障、强制权限、数值正确性和人类维护文档需要保护；token 减少也不能替代总体资源与成功率度量。
- Table 2 仅为一个 workspace 消融设置；不等于所有模型、任务流均不会退化。与 GUARD 的持续漂移评测需分别理解。

## Takeaways

建议 groove 先实现简单候选变更预算、edit ledger、失败证据去重及非补偿性 promotion gates。每个变更记录 scope、假设、支持证据、独立验收、资源代价和回滚引用。

利用 [harness-audit](../freehand/addons/harness-audit/SKILL.md) 比较 unrestricted、proposal-only、selection-only、combined 四组。冻结外层 oracle、模型与任务预算；记录 held-out/OOD score、false accept、cost per verified success、维护复杂度、重复修改和负迁移。禁止候选自行调整验收标准。

## Rating rationale

5.0/5：明确刻画 Harness 进化的过拟合与复杂度问题，给出可实现的约束以及 OOD/消融对照，是双向 Harness Evolution 的重要实验参考。
