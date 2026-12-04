---
tags:
  - memory
  - evaluation
  - context-engineering
  - agent-harness
rating: 4.5
---

# Is trajectory search all you need for agent memory?

## TL;DR

Letta 用 FrontierMemory 比较现场检索历史轨迹与提前整理经验（dreaming）。作者报告：强模型生成的记忆能提高下游表现并降低每次任务费用，但弱模型的错误整理可能不如直接检索。该结论有模型、harness 与任务分布条件，不能解读为搜索已经没有价值。

来源：[作者 X 长文](https://x.com/i/article/2128698073576816640)，正文通过镜像读取；[官网原文](https://www.letta.com/blog/is-search-all-you-need/)直接访问失败，详见 [source.md](source.md)。

## Key Insights

文章强调：检索能力与经验学习不是同一件事。始终在上下文中的记忆和 skill 描述，既能影响行动，也能提示 agent 何时检索。作者在结尾建议实际系统结合 dreaming 与 search，而不是二选一。

以上对应原文 “Trajectory search requires more test-time compute…” 和 “Conclusion”；它不是“任何 RAG 都不如任何总结”的证明。

## Technical Details

原文实验设计与报告：

| 条件 | 可访问经验 |
| --- | --- |
| Trajectory search | 本地文件中的历史轨迹，提示 agent 搜索 |
| Dreaming | 由历史轨迹整理的记忆；移除原始轨迹搜索以区分机制 |

作者报告低推理强度下 search-only 收益有限，并将其部分归因于 agent 不知道何时搜索；高质量 dreaming 则改善任务表现。正文也明确指出 dreaming 尚未解决，效果取决于生成记忆的模型。

[FrontierMemory 官方说明](https://frontiermemory.com/)补充：通过下游任务评价生成记忆；部分任务经过修改，求解需要源轨迹中的知识。这是访问时的 benchmark 说明，不能将实时榜单自动当成本文全部图表的固定实验配置。

本笔记未独立复现，未从图中推断精确数据或显著性，也不把文章的单任务费用结论转述成包含 dreaming 的总成本优势。

## Critical Analysis

以下为本笔记分析。

### 成本需要按实际复用次数摊销

比较总费用应使用：

`C_total = C_memory_generation + C_memory_maintenance + N × C_online_task`

只有在线节省足以覆盖整理与维护，dreaming 才在总费用上划算。任务类型不断变化时，有效复用次数可能很低；因此应报告盈亏平衡点，而不是只展示单次任务费用。

### 实验同时改变了表示与访问方式

提前整理的记忆与按需检索原始轨迹，既有内容差异，也有获取时机和上下文位置差异。该对照可以比较完整方案，却不足以独立归因于“抽象规则更好”。应补充等长度历史摘要、固定检索提示和相同上下文预算等控制组。

### 有用的记忆不代表持续改进

一次整理后任务表现更好，不证明多轮更新会单调提升，更不证明编辑者越来越会改进自己。需要检查错误归纳、过时规则、相互冲突、来源丢失以及已有能力退化。

专门依赖历史知识的任务适合测经验使用，但其收益不能直接代表全部生产任务。也应测不相关历史、无可复用经验和任务分布改变时的结果。

## Takeaways

### Groove 对照实验提案（未实现、未运行）

固定执行模型、工具、推理预算与任务划分，先比较四组：

| 组别 | 配置 | 问题 |
| --- | --- | --- |
| A | 无记忆、无轨迹访问 | 基线 |
| B | 只有历史轨迹搜索 | 检索的收益 |
| C | 只有离线整理资产 | 整理的收益 |
| D | 整理资产 + 轨迹搜索 | 两者是否互补 |

B、C、D 使用同一批历史经验；训练或选择写入策略的任务与最终验收任务隔离。对每组重复运行，记录逐题成功率、负迁移、在线延迟、读取 token，以及整理和维护费用。

建议资产结构：

- KB：已验证现象、适用条件、反例和来源。
- Strategy：何时采用某种调查路径，何时切换。
- Skill：经过验证的可执行步骤或脚本。
- 原始轨迹：保留用于查证，不被摘要替代。

这是我们对 Groove 的设计建议，不是 Letta 已验证这套分类。D 是值得测试的生产候选，不能预先认定一定胜出。

例如 NaN 调试：strategy 提醒先建立复现频率，skill 执行重复测试，KB 保存已知条件；遇到矛盾时，回查原始日志。经验写入需经过未见任务检验后再晋升，并可回滚。

### 与现有阅读的关系

[NoteTaker 原论文](https://arxiv.org/abs/2612.06319)研究如何训练写入策略；对应笔记在 [PR #40](https://github.com/qhan2012/research-notes/pull/40)。本文关注整理与搜索的系统取舍，两者互补，但不能把一个工作的证据当成另一个工作的实验结果。

还可结合 [GEPA](../gepa/summary.md)探索 writer prompt 优化，并用 [Memory evolution failure modes](../memory-evolution-failure-modes/summary.md)中的退化问题设计验收。

## Rating rationale

4.5/5：把经验使用、记忆生成和在线成本放在同一实验问题中，具有较高工程参考价值。扣分在于博客呈现的实验细节有限、本文图表未独立复核、总成本与长期更新稳定性仍需验证。评分是阅读价值判断，不是对厂商结果的独立认证。
