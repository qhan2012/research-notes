---
tags:
  - evaluation
  - agent-harness
  - verification
  - observability
rating: 4.0
---

# How to eval your coding agents

## TL;DR

Ben Holmes 分享 Warp 从 merged PR 与 agent transcripts 构建内部评测、比较 agent pipeline 配置的经验。实用增量是把真实工作转为可重跑任务，并同时衡量质量、成本与延迟。小规模内部实验不能证明某种审查或多 agent 架构普遍更好。

## Key Insights

- PR 提供已交付产物，transcripts 补充初始需求和中途人工纠正；跨仓库任务还需多个仓库的起始状态。
- 按领域和难度组织候选，再人工挑选 10–20 个代表任务，适合作为初始开发集。
- 评测配置包括 prompt、固定起始 commit 和验收规则；环境隔离与后续代码访问限制用于减少答案泄漏。
- 不只评实现结果，也应比较 review、research、spec 等阶段对最终质量、成本和延迟的影响。

## Technical Details

来源：[原文](https://www.warp.dev/blog/how-to-eval-your-coding-agents)的 Building your eval suite、Turning agent tasks into evals、Evaling code review 和 Evaling a research subagent。

| 实验 | 作者报告 | 证据边界 |
| --- | --- | --- |
| 自审 vs 独立对抗式审查 | 7 个困难任务，每题重复 2 次；作者判断自审质量接近，独立审查成本超过两倍 | correctness 是 LLM judge 分数；不是等效性检验或真实缺陷率 |
| inline 调研 vs 较小模型 research subagent | 后者评分提高、token 成本下降，正文报告平均延迟由 2m30s 增至 5m50s | 同时改变模型与执行结构，不能单独归因于上下文隔离；正文未清楚给出样本规模 |

文章提出用静态分析、build/test 等可执行检查与 LLM judge 组合验收。严格说，执行测试不是静态检查。原文研究子代理图像替代文本与正文的具体延迟数值存在差异；这里明确采用正文数字，只将方向性结论视为作者报告，未独立复现实验。

三类 review 模式中，独立 refiner 被介绍为候选方案，但本次报告的比较仅涉及自审和独立对抗式审查，不能把 refiner 当作已完成比较的第三组。

## Critical Analysis

- **合并不等于正确**：应检查后续修复、事故和回滚。仅抽已完成 PR 会遗漏放弃任务与系统性失败。
- **重构 prompt 会改变任务**：把所有人工 steers 提前写入，会测到需求已澄清后的执行能力；若包含解法还可能泄漏答案。应区分原始请求、补全需求与交互回放协议。
- **固定 commit 不等于完整 snapshot**：仍需固定依赖、工具、权限、外部数据、KB 和预算。仅提示模型别看后续提交不是强隔离。
- **judge 与统计不足**：两次重复与少量任务不足以证明架构等效；需要人工校准、逐题回归分析和不确定性估计。LLM 推断的难度、人工作者标签也须复核。
- **重试需计入预算**：基础设施故障与 agent 失败要分开记录，不能通过静默重跑抹掉失败成本。
- **产品案例属性**：文章展示 Warp 自身工作流与产品，有可迁移方法，但不是独立平台横评。

## Takeaways

以下是本仓库针对 Groove 的延伸设计，不是文中已经验证的方案：

1. 从 PR 与 trace 挖掘小型开发任务集，同时补入失败、放弃和后续修复案例；最终测试按任务族或时间隔离。
2. 每题记录原始 prompt、补全需求来源、起始环境、验收规则和版本；judge 不强制复制参考 diff。
3. KB 更新先从同一 iteration snapshot 做配对 A/B，保留 unchanged-system 对照；检查逐题修复与回归、成本及耗时。
4. 快测筛选后，从原始任务起点验证完整 loop 和未参与调优任务。局部 iteration 进步不等于整体成功率提升。
5. 比较研究子代理时，尽可能分开模型选择与执行结构的作用；同时报告质量、成本、延迟。

相关：[Agent Eval 学习清单](../topics/agent-eval-testing-quality.md) · [实践路线](../../plans/agent-eval-project-roadmap.md)。

## Rating rationale

**4.0 / 5.0**：PR＋trace 构建评测集的流程具体，配置取舍有实际案例，适合工程复用；样本、judge 校准和统计证据有限，不能据此推导通用架构优劣。
