---
rating: 5.0
tags:
  - rsi
  - evaluation
  - skills
  - agent-harness
  - verification
---

# Automating eval design and hillclimbing with Claude

**Author:** Lance Martin  
**Published:** 2026-09-28  
**Source:** [Official article](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) · [Source record](source.md)

## TL;DR

文章将 Eval 构建和局部搜索优化封装成 Claude Code 的两个工作流。核心贡献是通过受约束的修改、可靠的评测反馈和版本回滚来优化 Agent 的可修改资产，而不只是求解一个任务。它仍需要人定义目标、审阅评测和批准修改范围。

## Key Insights

- Eval 要反映真实任务分布、能区分能力、保留可达的提升空间，并控制运行间方差。不要只采样当前模型的失败指纹。
- 优先选择成本低、易回滚、效果可归因的优化对象，例如 Skill 或 Prompt，而不是不受限制地重写 Harness。
- 正确知识已经存在但未被应用时，增加知识量不一定有效。需要诊断旧先验、信息位置和使用方式。
- 当分数停滞时，先区分真实能力不足与测量错误，而不是继续盲目搜索。

## Technical Details

### 1. Build-eval

命令 `/claude-api build-eval` 引导用户确认任务样本、评分器和运行规模。样本优先来自真实轨迹、缺陷报告、人工案例，最后才考虑合成数据。评测前校准程序化检查或独立 Judge，并检查基础设施异常、评分一致性和分数方差。若准确率接近饱和，可转向成本或延迟目标。

### 2. Hillclimb

命令 `/claude-api hillclimb` 在用户授权的修改范围内运行：

1. 明确优化目标和基线，随机划分开发与保留样本。
2. 检查测量噪声是否小于希望识别的收益。
3. 分析开发样本失败轨迹，提出单个可回滚修改。
4. 重跑评测；质量优化时，两组均改善则保留，退化或只改善开发组则回滚。
5. 连续停滞时归类剩余失败，核查任务定义、评分器与基础设施，再决定下一轮。
6. 输出最佳候选及相对基线的置信区间；收益无法与噪声区分时，不建议合并。

原文 Figure 6 描述的是质量优化路径；成本优化另有约束，不宜机械地要求准确率每轮都上升。

### 3. 作者报告的案例

| 案例 | 起点 | 最终结果 | 原文位置 |
| --- | --- | --- | --- |
| Claude API Skill | 66.1% | 87.9% | Figure 9 |
| 客服决策，保留样本 | 78.6% | 90.5%，成本约为原先五分之一 | Cost-focused hillclimbing / Figure 8 |

客服案例有 44 个工单，其中 30 个用于搜索、14 个用于保留评测；Prompt、模型及 Effort 均有变化。Skill 案例中，补齐八项功能后约为 74%，修正类型错误后约为 77%，调整旧 API 先验的指导方式后约为 80%；最终阶段同时修订评测缺陷及 Skill。

## Critical Analysis

- **Adaptive Overfitting：** 保留样本虽对分析器隐藏，但接受决策反复利用其分数，仍会间接泄露信息；它更像 Validation Set，而非完全独立的 Final Test Set。
- **测量变化：** Skill 案例最后阶段修改了评分器和任务。若要归因，应在同一修正版 Eval 上重测旧基线，并报告两个版本的结果。
- **统计与成本：** 小样本、重复选择候选以及多个同时变化的因素限制因果解释。噪声阈值也不能替代置信区间或多重比较控制。
- **局部最优：** 单个修改便于归因和回滚，但可能遗漏需要协调修改多个组件的解法。
- **自主性的边界：** 人仍设定目标、校准评测并约束搜索空间；文章并未证明无限递归、自主目标更新或跨领域能力持续提升。

## Takeaways

以下是面向 groove 的设计建议，并非原文已验证的结论：

- 区分 Inner Loop（优化当前任务产物）与 Outer Loop（改进可复用的 Skill、Strategy、KB 或 Harness）。
- Outer Loop 保存基线、候选版本、变更记录与可复查证据；评测器独立于候选资产的修改权限。
- 用 Development / Validation / Final Test 三组数据控制选择偏差；最终验收集合不参与日常候选筛选。按任务家族检查负迁移。
- 对昂贵的 GPU 优化实验，先校准基准噪声，再用廉价检查筛除无效候选，只对潜在收益足够的改动进行完整验证。
- 结合 [Agent Memory](../components-of-agent-memory/summary.md)、[Together AI evals](../together-ai-agent-evals/summary.md)、[Hurdle](../hurdle-agent-eval-framework/summary.md) 与 [Demystifying Evals](../demystifying-evals-for-ai-agents/summary.md) 阅读。

## Rating rationale

5.0/5：直接提供可操作的评测与资产改进流程，有实测案例及反过拟合机制；虽存在评测变更和泛化证据限制，仍是值得反复参考的 RSI 工程资料。
