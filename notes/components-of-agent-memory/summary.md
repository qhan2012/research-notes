---
rating: 4.5
tags:
  - memory
  - context-engineering
  - evaluation
  - rsi
---

# The components of agent memory

**Author / publisher:** Lance Martin (Anthropic)  
**Published:** 2026-11-06  
**Source:** [Official article](https://www.anthropic.com/research/components-of-agent-memory) · [Source record](source.md)

## TL;DR
Memory 是跨 Session 保留的经验。Dreaming 使 Agent 在任务之外回看原始记录，纠正笔记并构造更可用的知识表示。价值不在记录数量，而在能否形成并应用可靠规则。

## Key Insights
- 原始 Transcript、Memory Notes、Wiki、启动时注入的 Context 是不同的信息层。
- 更强模型更善于判断什么值得记；重复保存可从环境直接读取的状态会增加维护成本。
- Dreaming 能跨会话纠错、补充关联，但同样会消耗计算资源。

## Technical Details
作者在 CL-Bench 数据库任务中为每个问题开启新 Session，保留可读写 Memory 文件并提供答题反馈。

| Sonnet 4.6 条件（Figure 5） | Mean reward |
| --- | --- |
| 无 Memory | 0.330 |
| 有 Memory | 0.364 |
| Memory + 指导读取和检验假设 | 0.641 |

原文另报告 Opus 5 使用 Memory 为 0.828；更强模型能形成带依据的规则。Wiki 实验（Figure 10）中，Search-only 得分 53%，Wiki + Search 从 54% 增至 61%，Wiki-only 最好 48%。跨文档任务受益更明显，并非所有任务如此。来源：*Memory can be a prediction*、*Claude has learned to judge salience*、Wiki 评测段落。

## Critical Analysis
- 指导读取与检验假设同时改变了多个变量，不能将 0.364 → 0.641 全部归因于 Retrieval 或 Application。
- 模型跨代比较也混入底层能力差异；应在同一模型内做消融。
- Wiki 可能产生错误聚合、重复和过时知识。任何总结都应指回可复查证据，而不是替代原始记录。
- 单个 benchmark 的改善并不能证明长期跨领域迁移。还需要防止测试答案泄漏到 Memory。

## Takeaways
- 对 groove：保存不可重新观察的经验，优先形成带适用范围、验证记录与来源的规则，而不是堆日志。
- 建议拆分 Memory Writing、Retrieval、Application、Utility 四类评价：无 Memory、Gold Memory、实际 Retrieval、反事实 Memory 四组；测试中固定模型与任务。
- 建议让离线 consolidation 产生候选资产，先通过回归及 held-out task 再晋升为正式 Skill/Strategy/KB；记录负迁移和更新成本。
- 以上评估与 RSI 资产晋升是本笔记提出的研究方案，不是原文已执行的实验。

## Rating rationale

4.5/5：有跨 Session 的记忆形成与应用实验，能启发系统设计；模型与多项干预的归因仍有限。
