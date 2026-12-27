---
tags:
  - rsi
  - model-editing
  - evaluation
  - learning
rating: 4.0
---

# R³ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver

## TL;DR

R³ 区分 solver、editor、improver，用修复目标模型的表现选择自修改后的 editor。它提供有价值的角色分离实验，但有限开发面板上的进步不等于长期复利式 RSI。[论文 v2](https://arxiv.org/html/2612.35479v2)

## Key Insights

直接解题能力、修改 solver 的能力、生成更好 editor 的能力，是三个不同的测量对象。阅读时应分别追踪它们的目标、数据与预算，而非用一条增长曲线代表全部能力。

## Technical Details

论文 §3 的外层用受限低秩权重更新产生 editor 候选，内层评价其修复 solver 的效果；下一代继承选中的 editor 权重。它不是固定权重的 harness 优化。

关键证据定位：

| 位置 | 作者报告 | 解读边界 |
| --- | --- | --- |
| §4.3 / Table 1 | 同模型三角色中，选择分相对增长 56.8%，fresh-seed 增长 8.3% | 新采样种子仍使用同一批问题，不是全新的任务分布 |
| §4.4 / Table 2 | 新 proposer 产生的 editor 得分 0.1824，旧 proposer 为 0.1763 | 一步、开发面板比较，未证明多轮持续增益 |
| §4.2 | 修复分增长可伴随总通过数下降 | recovery 与 degradation 的归一化分母不同，score 不等同实际净正确数 |

## Critical Analysis

以下为本库分析：

- 只接受开发分更高的候选，选择曲线自然不下降；要用独立任务验证，不能把曲线形状当作递归加速。
- Fresh seeds 可以暴露采样选择偏差，但不能替代按问题家族、环境、目标模型切分。
- 更高编辑分可能来自按时提交有效 patch，而不只是 patch 质量。应分开报告提交成功、实际修复、退化与资源成本。
- 外层 proposer 比较需要重复独立搜索，并与冻结 proposer、匹配约束的随机候选在同预算下比较。
- 控制任务、数学和代码的指标不同，不能直接横比相对增长；局部权重改动也需检查更广的能力退化。
- §6 坦承选择偏差、有限面板及持续多轮改进未获证明。这些限制应与标题一起引用。

## Takeaways

对 Groove 最值得借鉴的是实验设计，未建议直接部署自改权重：

1. 固定同一个 target，把旧／新 improver 放在相同工具、任务和总预算下。
2. 分开控制历史访问与 improver 版本，避免把新 KB 的信息收益当成优化器能力提升。
3. 报告净修复、回归、完整 loop 成功及费用，并以独立任务确认。
4. 先检验一步收益，再研究多轮是否持续；沿用 [RSI 专题](../topics/harness-level-rsi.md) 与 [实践路线](../../plans/agent-eval-project-roadmap.md)。

本库没有复现实验、执行权重编辑或验证作者 checkpoint。

## Rating rationale

4.0/5：角色区分与复测边界具有研究价值，也公开呈现不稳定与指标错位；样本和搜索规模有限，尚不足以建立通用、持续的 RSI 结论。
