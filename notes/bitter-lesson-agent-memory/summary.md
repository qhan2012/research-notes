---
rating: 5.0
tags:
  - memory
  - context-engineering
  - rsi
  - evaluation
  - observability
---

# The bitter lesson for agent memory

**Author:** Arjun Kumar (Hatchery)  
**Published:** 2026-12-02  
**Source:** [Original](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [Source record](source.md)

## TL;DR

先保存可查询的原始事件，再根据任务需要提取信息。作者用多个 memory benchmark 比较 agentic search 与已有方案，并测试额外 wiki consolidation 的收益随模型变化的情况。对 Agent Harness 而言，这是检验复杂 Memory Pipeline 是否必要的强 baseline，而不是删除所有 Learning Assets 的证明。

## Key Insights

- 未来的任务不可预测，提前提炼历史可能丢失关键条件。
- 检索本身可以是由模型控制的多步过程，而不是固定的 top-k 注入。
- Memory 的检索效率、模型能力和跨任务经验迁移应分别测量。
- 保留原始证据；缓存和索引的作用是减少定位成本。

## Technical Details

### 1. Experimental setup

原文 [Memory system](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#memory-system) 使用 SQLite FTS5 和只读 SQL，单会话提供 describe/search/query；跨会话提供 sessions_list/search/read/query。对照 dreaming arm 在任务之间增加 wiki 更新步骤。测试范围：DolphinBench（600 tasks）、LongMemEval V1（S/M）、V2（small）、BEAM（100K–10M tokens）和 CL-Bench database_exploration（40 episodes）。

### 2. Author-reported benchmark results

来源：[Results](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#results)，DolphinBench leaderboard 对照，GPT-5.6 Luna high effort，GPT-5.6 Sol judge（原文模型标签）。

| Method | Accuracy | Reported benchmark cost |
| --- | ---: | ---: |
| Mem0 | 70.7% | $96.21 |
| Graphon V1 | 84.0% | $11.84 |
| Raw log | 85.7% | $4.73 |

Graphon V1 为自报结果；不能视为统一环境重新测量的因果比较。原文还报告 raw log 在 LongMemEval V1-S/M 得分 94.6%/92.2%；V2 为 79.8%，低于 AgentRunbook-C 的 81.2%。BEAM 提示在 100K 样本中使用 20 道题调优。

### 3. Dreaming ablation

来源：[Dreaming adds no gain over logs on strong models](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#dreaming-adds-no-gain-over-logs-on-strong-models)。CL-Bench database_exploration，40 个 SQL episodes，中途 schema migration，medium effort；5 次运行均值（Sonnet raw-log 为 3 次），误差线为 min–max。

| Model (author label) | Mean reward delta: log + wiki vs log |
| --- | ---: |
| Sonnet 5.5 | +0.227 |
| Haiku 5.5 | +0.134 |
| GPT-6 Luna | +0.118 |
| GPT-6.1 Sol | +0.039 |
| GPT-6.1 Terra | -0.004 |
| Opus 5.5 | -0.011 |

Opus 的 stateless → raw log 为 0.422 → 0.768；Terra 为 0.282 → 0.727。接近零的差值不是严格等效性检验，也不能证明所有强模型不需要 consolidation。

### 4. Proposed hierarchy

原文 [Discussion](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#discussion) 提出 L0 Hot Cache、L1 Index、L2 Event Log。作者明确尚未实现并评测该完整三层方案。

## Critical Analysis

以下为独立分析，不是作者报告的实验结果。

- **Recall vs. learning:** 找到过去的数据库字段或用户偏好，并不等同于学到能够迁移到未见系统的调试策略。CL-Bench 确实包含 transfer，但这里仅测试 database_exploration 子集；不能外推到跨 GPU、框架和工作负载的长周期研究。
- **Search vs. write-time computation:** Raw log 把处理成本转移到查询阶段。若多个任务反复询问类似问题，预先整理可能节省总成本；若任务不断变化，保留细节更重要。需要比较完整生命周期成本，而非单个 query 或只看写入费用。
- **公平对照：** 外部 leaderboard 数据可能受不同提示、模型版本、judge、运行环境和成本口径影响。应在统一模型、任务、工具权限、资源预算下重跑各方案；将索引构建、离线反思、在线查询、失败重试及存储成本纳入统计。
- **Model scaling：** Dreaming 效果与模型有关的观察值得研究，但模型家族、任务难度、检索熟练度、prompt 和计算预算都是潜在混杂因素。需要更大任务集、重复运行与配对置信区间。
- **Prompt tuning and leakage：** BEAM 调优样本是否排除于最终评分之外需要进一步核实；未知分割策略不能视为独立 held-out test。
- **Raw log 不等于 ground truth：** 工具错误、Agent 自述、过期知识和错误假设都会出现在日志中。检索到旧结论还要检查环境、版本和可信证据。数据保留需服从权限、脱敏、删除与组织政策，不能真的无限保存。
- **SQL safety：** 即便只读 SQL，也需要表/行级访问控制、查询时间和结果大小限制；禁止任意文件访问，防止跨任务或跨用户泄露。
- **Evidence limits：** 作者为商业工具供应方；本文有有价值的实证比较，但代码和全部基线尚未独立审计，不能把 SOTA 声明当作对所有 memory architecture 的定论。

## Takeaways

以下为针对 Groove / RSI 的建议，不是原文已实现的方法。

### A. Distinguish experience from learning assets

| Object | Purpose | Update policy |
| --- | --- | --- |
| Raw experience | 恢复历史事件与事实证据 | 追加记录，按政策保留 |
| Derived index / cache | 降低访问历史的成本 | 可重建、带版本和失效条件 |
| KB / Strategy / Skill | 提供可迁移的知识、决策和操作 | 候选生成、独立验证、版本晋升 |

不要把 Strategy Registry 直接等同于一种检索缓存。若 Strategy 能改变决策、Skill 能提供新增可执行能力，它们是可独立干预的学习资产，价值必须通过行为结果证明，而不是通过检索命中率证明。

### B. Minimal implementation

Groove 已有 SQLite Store、事件和 artifact 持久化。先增加只读跨 run 查询能力，不替换已有 schema，也不立即引入向量数据库。

- L0：当前 RunContext 和已激活的资产；附版本与证据来源。
- L1：任务、故障、实验、结果等索引，以及可选的学习资产 Registry；后者与检索缓存分开治理。
- L2：原始事件及 artifact refs；大文件独立存储。当前 stage events 尚不等价于完整 tool-level trace，需要逐步补齐。

建议最小工具接口（proposal）：list_runs / search_events / read_event_window / query_events。先用受控参数化查询和 FTS5，必要时再开放受限 SQL。与 [Trace evaluation](../practical-guide-evaluating-agent-traces/summary.md) 的 compact view 互补：前者跨 run 定位证据，后者保留单次执行顺序、按需展开细节。

### C. Controlled RSI experiment

在强模型和较小模型上分别做相同预算的四组比较：

| Arm | Historical event search | Validated learning assets |
| --- | --- | --- |
| A | No | No |
| B | Yes | No |
| C | No | Yes |
| D | Yes | Yes |

四组保留相同当前任务状态、工具能力、verifier、环境和初始条件。C/D 使用固定版本资产，避免各组不断变化导致无法归因。先在固定历史库做检索与迁移实验，再单独测试动态更新闭环。分离用于提炼资产的 development tasks 与未见测试任务；至少比较近邻任务和跨领域迁移任务。

指标：verified task success、regression pass rate、cost per verified success、query hops、input/output tokens、offline consolidation cost、time to solution、GPU-hours，以及 negative transfer。记录哪些历史证据被获取、哪些规则改变实际决策；不要把 LLM 自述直接当因果证据。

关键对照：在相同检索接口与预算下增加经过验证的 Strategy，是否带来稳定行为收益？增加搜索预算能否达到相同收益？若不能，才有较强证据支持独立 Strategy Learning 的价值。先用便宜可重复的任务，再用真实 GPU 实验确认外部有效性。

相关笔记：[Components of Agent Memory](../components-of-agent-memory/summary.md) · [Unified Context Evolution](../unified-context-evolution/summary.md) · [Agent trace evaluation](../practical-guide-evaluating-agent-traces/summary.md) · [Anthropic eval webinar](../anthropic-agent-evals-webinar/summary.md)。

## Rating rationale

5.0/5：提供可以挑战复杂 Memory Architecture 的简单 baseline，以多种 benchmark、成本对照和 dreaming ablation 支持有实质意义的研究问题；原始证据与派生索引分离具有长期工程参考价值。高分不是对商业 SOTA 声明、所有模型排名或未验证三层架构的认可；对照公平性、样本覆盖与代码复现仍有明确限制。
