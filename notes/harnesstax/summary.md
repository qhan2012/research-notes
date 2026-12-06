---
rating: 4.5
tags:
  - agent-harness
  - evaluation
  - multi-agent
  - context-engineering
  - rsi
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

**Authors:** Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia  
**Source:** [Paper v1](https://arxiv.org/abs/2612.05657v1) · [Source record](source.md)

## TL;DR

固定模型后，生产 Harness 的复杂度需要用成本与任务收益共同验证；不能把“没有显著成功率差异”理解成效果相同，更不能推出 Harness 没有价值。

## Key Insights

论文比较 Claude Code、Codex、Pi，并进行组件消融。成功率相近的比较中，成本比中位数为 1.33×、最高 5.1×；Pi 在各 benchmark 的成本—成功率前沿上有配置。来源：[§3–4](https://arxiv.org/html/2612.05657v1#S3)。

## Technical Details

- 主比较：八个模型、四个 benchmark、7,092 次运行；其中 TB-Science 使用六个模型。短任务各采样 30 题、重复三次，TB4 使用 63 个 CPU 任务，Science 使用 70 题，各一次。
- 按任务配对分析；“相近”采用 ±10 个百分点的等效范围。部分比较检测真实 10 点差距的功效约一半。
- 成本按记录的 token 和统一价格表计算，排除 sandbox compute。
- Codex 开启 subagents 在 TB2 上成本增加 3×，成功率变化不显著；更早压缩上下文也可能增加成本或降低成功率。
- 更小工具集实验同时改变了调用方式；部分节省来自更便宜地失败，不能只归因于工具数量。

来源：[§3](https://arxiv.org/html/2612.05657v1#S3)、[§8](https://arxiv.org/html/2612.05657v1#S8)。

## Critical Analysis

- **统计功效有限。** 非显著不等于等效，±10 点也未必符合实际产品容忍度。
- **范围有限。** 公共 benchmark 可能受训练污染影响；真实交互、安全和体验未测量。见 [§9.3](https://arxiv.org/html/2612.05657v1#S9.SS3)。
- **均值掩盖失败类型。** 建议同时检查每题成败转换、尾部延迟和提前退出，避免把廉价失败当效率提升。
- **接口与配置也是变量。** 结果应绑定版本、模型、effort、适配层与任务集，不宜形成永久产品排名。
- **原始分数不是全部。** §7 讨论了子 Agent 获取 benchmark 材料及拒绝响应重试对分数的影响；不能把违规取材或绕过拒绝当能力收益。
- **泛化边界。** 通用编码结果不能直接否定领域策略、长期学习或昂贵 GPU 实验中的专用 Harness。

## Takeaways

以下是对 Groove 的实验建议，不是论文验证过的架构：

1. 建立单 Agent 最小基线，保留超时、持久化、权限和固定验收；可靠性机制不因“精简”而盲目删除。
2. 分别增加 strategy 检索、skill、reviewer 和并行研究者，一次改变一个因素；对明显交互的因素补充组合实验。
3. 同时报告成功率、模型费用、GPU 时间、墙钟时间和人工审核量。总尝试成本除以成功次数可作为指标之一，同时保留失败率和延迟分布。
4. 明确两种比较：同资源预算下谁完成更多，以及达到目标质量谁成本更低；不要混用。
5. RSI 允许删除无效组件。规则增多或流程变长不等于进步，移除、缩短和按需加载也可形成候选。
6. 采用独立未见任务、重复运行和预先定义的可接受退化范围。昂贵实验先小规模筛选，再对有希望的候选扩大评测。

相关笔记：[Multi-agent team harness](../multi-agent-team-harness/summary.md) · [Public evals](../public-evals/summary.md) · [Verification](../claude-code-verification/summary.md)。

## Rating rationale

4.5/5：将完整 Harness 比较、调用成本分析与组件消融结合，适合作为工程评估参考。样本规模、公共任务、等效范围和成本边界限制了外推；没有复现实验，不将本文结果视为普遍定律。
