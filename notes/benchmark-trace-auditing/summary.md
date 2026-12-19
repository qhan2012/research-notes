---
tags:
  - evaluation
  - verification
  - observability
  - agent-harness
rating: 4.5
---

# Lies, Damned Lies, and AI Benchmarks

**Authors:** Hamel Husain, Antaripa Saha  
**Published:** 2026-12-17  
**Source:** [Author blog](https://hamel.dev/blog/posts/benchmarks/) · [Source record](source.md)

## TL;DR

公共榜单适合初筛模型，不能替代产品任务上的评测。文章通过轨迹审查说明：任务定义、评分器与结果汇总都可能改变分数的意义。

## Key Insights

原文建议优先检查失败、高方差、模型分歧大、调用异常及触及预算上限的轨迹。阅读少量 trace 是快速诊断，不是对整个 benchmark 的统计认证。

## Technical Details

见原文 *How To Understand Benchmarks By Reading Traces* 与 *Examples*：

- DeepSWE 案例：未声明的关键词要求拒绝合理输出；评分过程覆盖文件，破坏 agent 测试依赖。
- RTEB 案例：重复内容的相关性标注不一致，或参考答案有误。
- OSWorld 案例：存在读取公开答案材料的轨迹。
- GDPx 案例：退出原因和多次运行的分布被汇总信息掩盖。

这些是作者报告的选定案例，本次没有独立复跑。结论适用于对应版本与实例，不能直接视为当前所有版本的缺陷。

## Critical Analysis

以下为本笔记分析：

- 定向挑选异常能发现问题，但不能估计缺陷率；作者的样本选择也不是随机抽样。
- 完全明确的接口规范有时符合真实工作，不应只凭提示长就判定 benchmark 无效；关键是它是否测量所声称的能力。
- 修订 grader 后必须在同一版本重评基线和候选，不能把评分规则变化当作能力提升。
- 人工审查、AI 辅助扫描和 trace viewer 都可能漏检。未发现缺陷不等于已经验证正确。
- 总平均分可作为摘要，但必须配合逐题结果、终止原因和重复运行分布。榜单差异需要资源与配置可比。
- 公共 benchmark 仍可支持研究与初筛；文章不证明所有公共评测无用。

## Takeaways

以下为 Groove / 多 benchmark 学习的设计建议，尚未实现，不是原文已有实验。

| 接入前检查 | 应保存的证据 |
| --- | --- |
| 任务可解、要求完整 | 参考解、环境前提、任务版本 |
| Grader 能区分对错 | 已知正确与错误样本、允许的等价答案 |
| 无意外信息泄漏 | 可访问文件、网络与参考材料边界 |
| A/B 条件可比 | 模型、harness、prompt、工具、资源及预算版本 |
| 波动可估计 | 未修改版本重复运行、评分器复测、逐题分布 |
| 接入后的适用范围 | 可用于训练/开发/验收的划分及已知局限 |

先做有针对性的 trace 抽查，再用随机或分层样本估计问题范围；两组结果分开报告。可将 benchmark 标记为“初筛通过”“需修订”“不适合当前目的”或“证据不足”，避免二元好坏标签。

RL 使用错误 grader 会提供错误奖励，harness RSI 则可能选中错误候选。验收前审查测量系统，训练后再以独立任务和可信 oracle 验证，不能只追逐原榜单分数。

串读：[Public Evals](../public-evals/summary.md) · [Testing for coding agents](../testing-for-coding-agents/summary.md) · [学习清单](../topics/agent-eval-testing-quality.md)。

## Rating rationale

4.5/5：提供可操作的 trace 审查方法和具体故障案例，对评测选型与训练奖励审查有长期价值；定向案例、版本依赖和缺少整体缺陷率估计限制了外推。
