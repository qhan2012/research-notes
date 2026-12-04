---
rating: 5.0
tags:
  - rsi
  - memory
  - agent-harness
  - strategy
  - evaluation
---

# Self-Improvement Memory Enables Continual Recursive Self-Improvement

**Authors:** Xin Yu, Fei Xia, Jiaqi Pan et al.  
**Published:** 2026-11-13  
**Type:** Research  
**Source:** [arXiv](https://arxiv.org/abs/2611.18856v1) · [HTML](https://arxiv.org/html/2611.18856v1) · [Source record](source.md) · [Harness-level RSI topic](../topics/harness-level-rsi.md)

## TL;DR

Harness 迁移时，继承代码不等于继承修改背后的推理。SIM 将优化历史交给 proposer/selector，而不是普通 task solver。

## Key Insights

- 迁移对象包括修改目的及其验证环境，而非只包含最终实现。
- 保留旧诊断可以支持修订或撤销原先有效的机制。

## Technical Details

§3.2：按 root-cause hypothesis 组织有序 attempts，记录 edit/rationale、事前预测与观测结果、domain/benchmark/policy/round。完整 SIM 进入 proposer 与 selector；仅记录被选中的修改，若无接受则不更新；相同原因文本合并。三种 transfer 使用同一个 evolved harness、目标预算相同；Fresh RSI 则从 seed 开始。

Table 6 Workspace Opus 5.5 → Gemini 3.8 Flash：

| Condition | Initial | Final |
| --- | ---: | ---: |
| Fresh RSI | 73.89 | 82.98 |
| Harness Transfer | 68.41 | 73.42 |
| Problem-only | 68.41 | 79.22 |
| Full SIM | 68.41 | 84.75 |

§4.4 Table 3：10 个独立 Terminus-2 TB2.1 source runs，各配对进行 TB4 10 轮继续优化，SIM 胜 9/10；平均 +2.36 points，95% CI [1.05,3.68]，paired p=0.003。其他领域每条件一次运行。共享可执行接口是迁移前提。

## Critical Analysis

以下为独立分析。

- **Optimizer memory vs solver memory:** 记忆的消费者和目标不同。应避免把所有改进诊断直接注入 Solver prompt；其中可能包含训练任务特例、无效修改或已失效的假设。
- **Selection bias:** 原方法只更新被选中的修改，不保存所有被拒候选；不应宣称具有完整的负面经验账本。可独立研究纳入拒绝原因是否改善搜索。
- **Scaling:** 完整注入、文本等同匹配可能随着 campaign 增长产生 context 成本、重复和冲突；尚无证据表明任意规模的 memory 持续增益。
- **Attribution:** Full SIM 同时包含源记忆和目标阶段持续更新；需要独立消融分离贡献。迁移得分并非源任务无遗忘保证，模型变化也不必意味着必然受益。

## Takeaways

对 groove，逻辑上区分 Task-solving Memory 与 Self-improvement Memory。初期无需额外数据库；在现有持久化方案上记录 problem_id、hypothesis、candidate revision、predicted effect、observed outcomes、model/environment version、evaluation ref、accepted/rejected、scope 和 supersedes。原始 trace 保持独立；结构化 SIM 是派生数据。

迁移实验：固定新模型或任务与评测预算，比较 fresh、harness-only、diagnosis-only、full SIM；再独立消融 source-memory、target-update、rejected ledger 与 selective retrieval。评价 target gain、source retention、cost、错误迁移与恢复。以授权的 GPU 任务及可重现小任务检验，不依赖历史模型表现推断 Instella 或其他模型的收益。

## Rating rationale

5.0/5：清晰定义优化器记忆，提供共享起点和匹配预算的迁移比较及独立配对统计，补足普通 Agent Memory 的研究视角；长期扩展、跨域重复和完整负例记录仍是开放问题。
