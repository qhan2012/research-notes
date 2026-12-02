---
rating: 5.0
tags:
  - strategy
  - memory
  - skills
  - context-engineering
  - rsi
---

# Unified Context Evolution for LLM Agents

**Authors:** Zixuan Zhu et al.  
**Version:** arXiv:2606.02304v2 (2026-10-24); EMNLP 2026  
**Source:** [Paper](https://arxiv.org/abs/2606.02304v2) · [Source record](source.md)

## TL;DR

UCE 将跨任务经验组织成可进化的 typed context，而不更新模型参数。最有价值的是为知识资产建立生成、检索、反馈和淘汰的完整生命周期，而不是仅积累反思文本。论文提供了 Strategy 与其他资产的操作性定义，但没有提出 STRATEGY.md 文件标准。

## Key Insights

- 区分资产的功能与生成证据，不必将所有经验放入同一个无类型 Memory 池。
- Strategy 在本文中是面向具体任务类型的条件式决策规则，而不必是贯穿整个 Campaign 的宏观策略。
- 将检索条件与注入内容分离；资产可用性与相关性、历史表现分别建模。
- 整体提升不代表每个组件都不可缺少；消融与控制实验是设计取舍的重要依据。

## Technical Details

### 1. Typed Evolvable Context Units (ECUs)

依据 Table 1、§3.2，四种资产的功能和生成证据如下：

| ECU | 功能 | 生成证据 |
| --- | --- | --- |
| Memory | 环境事实 | 单条轨迹 |
| Strategy | 条件分支的 IF–THEN 决策 | 同类型多条轨迹 |
| Workflow | 任务执行骨架 | 同类型成功轨迹 |
| Skill | 跨类型可复用操作 | 多种任务类型轨迹 |

一个 ECU 由 type、task_type、retrieval condition、content、fitness 五个字段构成。默认每类取 Top-3；非 Skill 资产受任务类型过滤，排序综合语义相似度、类型加分和历史质量（Eq. 1–2；Appendix B，Table 7）。Skill 为跨任务类型文本化操作方法，并非必然是可执行代码包。

### 2. Evolution cycle and fitness

每轮 Evaluate → Collect → Schedule → Generate → Cleanup。评测数据只读；不同的 collection 数据用于产生轨迹和更新分数。生成器按类型提炼候选、检查跨实例适用性，去重并淘汰低分条目。

Eq. 3: fitness = (累计 reward credit + 1) / (usage count + 2)。初始值为 0.5；成功给 1、失败给 0，连续奖励则给实际分数。条件统计充分时用任务类型对应的 fitness。该分数描述关联性，不是资产因果贡献。

Knowledge Yield Scheduling (KYS, §3.5) 根据可生成性、覆盖/质量缺口、历史收益分配生成预算，历史收益以 EMA 平滑。主实验每轮名义预算 B=6（Table 7），并非 GPU 时间预算。

### 3. 实验结果（作者报告）

134 个 ALFWorld 任务、100 个 WebShop 任务；分层双折、collection/evaluation 分离。Actor 为 gpt-4.1-mini，Generator 为 gpt-5.2；每任务每轮一次尝试，ALFWorld C0–C4，WebShop C0–C10。

| Configuration | ALFWorld success (%) | WebShop score (%) | WebShop success (%) |
| --- | ---: | ---: | ---: |
| ReAct | 75.4 | 45.1 | 30.0 |
| UCE initial | 86.6 | 51.0 | 29.0 |
| UCE peak | 96.3 | 61.3 | 42.0 |
| AWM | 95.5 | 52.6 | 33.0 |
| ACE | 93.3 | 53.6 | 36.0 |
| ReasoningBank | 85.8 | 44.9 | 26.0 |
| Reflexion (pass@3) | 64.9 | 69.0 | 45.0 |

来源 Table 2、§4.2。Reflexion 有多次尝试预算优势。Appendix C 报告相对 ReAct 的配对统计：ALFWorld +20.9pp，95% CI [13.4, 29.1]；WebShop task score +16.2pp，CI [7.3, 24.7]；WebShop success +12pp，CI [3, 21]。这些是基线与峰值轮次的比较，不是独立最终验收。

### 4. Single-type ablation（Table 3）

| Only one ECU type | ALFWorld peak success (%) | WebShop reported peak score (%) | WebShop reported peak success (%) |
| --- | ---: | ---: | ---: |
| Memory | 86.6 | 54.8 | 36.0 |
| Strategy | 91.0 | 50.6 | 32.0 |
| Workflow | 97.0 | 54.7 | 34.0 |
| Skill | 86.6 | 55.0 | 35.0 |
| Full UCE | 96.3 | 61.3 | 42.0 |

ALFWorld 的 Workflow-only 略优于 full UCE；WebShop 则是 full UCE 更好。单类 peak 行不应理解为各指标分别取最大值：Skill 初始 WebShop score 为 58.2，高于其 peak 行的 55.0。

Appendix B.3 / Table 8（B=8）的 ALFWorld 最终成功率：KYS 97.8%、uniform 97.8%、random 97.0%、no cleanup 96.3%。各自 C0 有波动，不能据此断言 KYS 有稳定优势。

## Critical Analysis

- **Credit assignment：** 使用的 ECU 共享任务级 reward；好资产可能因环境故障被降分，坏资产也可能因其他资产成功而获益。按结果打分不能证明哪个 Strategy 真正起作用。
- **Retrieval vs. application：** 资产出现在 prompt 不等于被正确使用；缺少对实际条件命中、决策改变及应用正确性的单独测量。
- **类型划分的必要性：** ALFWorld 的 Workflow-only 已超过 full UCE 的峰值，因此不应只用整体收益证明四类设计的必要性。需要同预算 leave-one-type-out、flat pool 与多类型组合作对照。
- **Scheduling：** KYS 按生成比例分配全局收益，难以识别各类资产边际效用；同预算 uniform 达到相同最终结果。学习预算应先通过简单基线验证。
- **适用性：** 论文 §6 明确限定于两类文本离散动作环境，类型与任务标签预先定义，未证明复杂长周期工程研究或未知任务类型上的收益。
- **评测边界：** evaluation 不参与内容及 fitness 更新是优点，但同一评测集跨轮报告峰值仍有选择偏差风险；应增加不参与选择的 final test。未独立复现统计结论。

## Takeaways

以下为对 Agent Harness / groove 的建议，并非论文声称已实现的功能。

### A. Strategy.md 的最小接口

建议以可独立检索和版本化的决策规则开始，而不是复杂 DSL：

```markdown
---
id: narrow-before-expensive-repro
task_types: [gpu-debugging]
when: nondeterministic failure under high load
---

# Decision rule
Prefer a cheap discriminating experiment before
launching another full-scale reproduction.

## Exceptions
Escalate if the small experiment cannot reproduce
the relevant interaction or changes the failure mode.

## Evidence
Link to validated trajectories and counterexamples.
```

将检索条件和决策内容分离；usage、fitness、provenance、版本等运行时统计可保存在 registry metadata，避免每次使用都改写策略正文。以上示例为新设计，不是 UCE 原文格式。

### B. 不急于增加 Workflow Registry

先将 Workflow 作为明确的逻辑类型或现有资产子类，观察它是否确实需要独立检索、评价和更新。Campaign-level Strategy 与 UCE 的条件式 Strategy 不是同一粒度：前者负责研究方向与资源取舍，后者更像局部决策规则。

### C. 最小实验

在固定 Model、环境、任务分布、预算、Grader 的条件下，比较无资产、flat pool、typed pool、typed pool + Strategy、typed pool + Workflow，并对完整库做去除单类型的消融。控制注入 token 量和生成预算。

单独测量检索命中、规则适用性、实际执行、决策收益；对同任务做有/无指定 Strategy 的配对 replay，在独立任务上检验跨任务迁移和负迁移。昂贵实验先用低成本 proxy，再通过真实 benchmark 验证。

### D. 先做最简单的学习调度

记录覆盖率、错误类型、任务级收益及验证成本；先使用固定或均匀预算，只有在控制实验显示更高的验证收益/成本时再引入自适应 scheduler。

相关笔记：[Components of Agent Memory](../components-of-agent-memory/summary.md) · [Automating Eval Design and Hillclimbing](../automating-eval-design-and-hillclimbing/summary.md) · [Agent Evaluation Survey](../survey-llm-agent-evaluation/summary.md)。

## Rating rationale

5.0/5：有清晰的知识功能边界、可实现的数据结构、完整生命周期，以及可用于反证架构取舍的消融和控制实验，适合作为长期技术参考。高分不意味着四类型或 KYS 已被证明普遍最优；复杂系统任务的外部有效性与因果归因仍有明显缺口。
