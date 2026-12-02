---
rating: 4.5
tags:
  - agent-harness
  - multi-agent
  - orchestration
  - evaluation
  - verification
---

# Harness design for long-running application development

**Author / publisher:** Prithvi Rajasekaran (Anthropic Labs)  
**Published:** 2026-03-24  
**Source:** [Official article](https://www.anthropic.com/research/harness-design-long-running-apps) · [Source record](source.md)

## TL;DR
作者用 Planner、Generator、Evaluator 架构改善自主开发，重点是将主观质量拆成明确评分项、使用独立评估，以及随模型能力提升删除不再必要的 Scaffold。

## Key Insights
- 生成者自评容易偏乐观；单独调校 Evaluator 更容易得到有效反馈。
- Planner 负责产品范围和交付物，而不是提前规定所有实现。
- Context Reset 与 Compaction 不同，前者依赖结构化交接，后者延续压缩后的上下文。

## Technical Details
初版采用 Sprint Contract：Generator 与 Evaluator 在实现前达成可测试的完成条件；通过文件交接，Evaluator 用 Playwright 检查实际应用并按阈值评分。Opus 4.6 版本移除 sprint 分解，保留 Planner 和按需多轮 QA。

| 作者报告的案例 | 时间 | 成本 |
| --- | --- | --- |
| 游戏制作器，Solo Opus 4.5 | 20 min | $9 |
| 同一提示，完整 Harness | 6 hr | $200 |
| DAW，V2 Harness | 3 hr 50 min | $124.70 |

来源：*Running the harness*、*Results from the updated harness*。游戏制作器的单 Agent 版本有功能故障；DAW 的 QA 也发现了未实现的核心交互。

## Critical Analysis
- 多 Agent 的质量收益必须与成本比较；同一提示不代表两组实现范围相同。
- DAW 与游戏制作器是不同任务，不能将两次成本相减作为 V2 架构的因果收益。
- 分离 Evaluator 不会消除模型之间的共性错误。主观评分仍需专家校准，客观正确性应以真实测试为主。
- 如果 Evaluator 评分持续上升但应用变得更复杂，系统可能在优化 rubric 而非用户价值。应保留最佳经过独立验证的候选，而非默认选择最后一轮。

## Takeaways
- groove 可采用任务开始前的 Verification Contract：目标、约束、证据和停止条件。
- 建议用相同模型、任务、预算做单组件 ablation，分别关闭 Planner、独立 Verifier、上下文重置，判断哪些真正必要。
- 昂贵 GPU 优化实验可先做低成本检查，再对最有希望的候选执行完整 benchmark；这是延伸建议。
- 该架构改善一次任务内的迭代，不自动证明跨任务 RSI。

## Rating rationale

4.5/5：提供独立评估、结构化交接与简化 Harness 的实际案例；控制变量和成本对照有限。
