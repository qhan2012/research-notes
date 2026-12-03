---
rating: 5.0
tags:
  - evaluation
  - observability
  - agent-harness
  - verification
  - context-engineering
---

# Beyond 1M+ Tokens: New Ways to Evaluate Long-Horizon Agents

**Authors:** Abi Rao, Andrew Li (Judgment Labs)  
**Published:** 2026-11-17  
**Type:** Engineering  
**Source:** [Primary article](https://www.judgmentlabs.ai/blogs/evaluating-long-horizon-agents) · [Supplementary study, 2026-11-23](https://www.judgmentlabs.ai/blogs/system-one-evals) · [Source record](source.md)

## TL;DR

将 Evidence Acquisition 与 Judgment 解耦：对于证据位置未知且跨越大量步骤的长轨迹，让 Judge 主动查询原始事件；对于证据位置明确、范围有限的问题，通过预处理缩小输入，再使用轻量分类模型。两者解决不同类型的评测问题，不应将其中任一种作为通用方案。

## Key Insights

- 长轨迹评测的难点不仅是 reasoning，还包括跨事件寻找和关联证据。
- 局部切块过滤可能破坏全局证据关系。
- 证据充分性比压缩率更重要。
- 可按 rubric 的证据需求分配评测预算，而非给所有问题使用同一个模型和上下文。

## Technical Details

### A. Agent-as-a-Judge — 主文献

来源：[How to find the evidence / Benchmarking / Results / Analysis](https://www.judgmentlabs.ai/blogs/evaluating-long-horizon-agents)。

作者按证据分布区分单轮、邻近轮次和全局分散三类。对比：

| Configuration | Evidence acquisition |
| --- | --- |
| LLM-as-a-Judge | 窗口内直接读取；超窗后分块提取 |
| Jev → LLM-as-a-Judge | 重叠分块，分类筛选，再交给 LLM |
| Agent-as-a-Judge | 自适应查询 SQL spans、全文检索、无状态 Code Mode；KV 保存中间信息 |

基于内部流量合成增强 100 条轨迹：100K、500K、1M、1.5M、2M tokens，各 20 条。Sonnet 5.5 oracle 与人工复核构造参考证据，加入干扰项。两类 rubric 检查工具证据不支持的陈述和遗漏的 skill 步骤。按 span 引用计算 evidence precision、recall、F1。

四个非 oracle 模型平均结果（原文 Results）：

| Scope | Agent Judge F1 | LLM Judge F1 | Jev filter F1 | Agent Judge relative cost |
| --- | ---: | ---: | ---: | --- |
| ≤1M | 0.85 | 0.70 | 0.66 | 低 42% |
| >1M | 高于 LLM 0.21 | baseline | 低于 Agent 0.27 | 低 62% |
| 2M | 0.80 | 0.60 | — | $0.49 vs $1.48 |

原文 Analysis 指出 Jev 筛选后有 42% 的失败证据对仅剩一半。短轨迹上直接 LLM 仍可能更优；Agent Judge 自身有额外调度开销。

### B. Cost-efficient Evaluation — 补充研究

来源：Sailesh Polavarapu、Andrew Li, [Long-Horizon Trajectories, Small Questions](https://www.judgmentlabs.ai/blogs/system-one-evals)（2026-11-23），How we do preprocessing / Results。

预处理适用于证据 addressable、bounded、sufficient 的 rubric。生成受限查询代码，经样本复核后启用；结构异常、超长或低置信度时回退 Agent Judge。版本更新需重新检查，并定期抽样复核。执行环境隔离网络，可信服务限定数据访问范围。

SWE-chat 中选择 256 条轨迹、6 个符合条件的 rubric，共 1536 次 rubric 评测；输入中位数约 117K → 不足 500 tokens。

| Method | Agreement with Opus 5.5 labels | Median latency |
| --- | ---: | ---: |
| GPT-6 Luna full trace | 79.8% | 6.9s |
| GPT-6 Luna extracted evidence | 81.4% | 1.7s |
| Jev 1.13 extracted evidence | 82.5% | 0.15s |

作者报告最后一组相对第一组模型成本约缩小 600 倍、延迟约缩小 47 倍（原文舍入），不含全部基础设施费用。

## Critical Analysis

以下是独立分析，不是两篇文章已经验证的结论。

- **Evidence retrieval ≠ semantic correctness.** 第一篇的 F1 测量证据定位，不直接衡量最终任务正确性或根因归属。即使找到正确 span，Judge 也可能错误地解释它。需要分别测试 retrieval quality、verdict accuracy 和 downstream decision quality。
- **Locality determines method.** 若关键信息分散，局部筛选无法可靠排除另一段证据的必要性；反过来，已知字段的确定性检查没有必要启动一个完整 Agent。评测路由应以 rubric 和数据可观测性为依据，而不是仅按 trace 长度。
- **Benchmark selection.** 第一篇只测试两种 rubric，合成增强且故障密度较高；第二篇筛掉证据提取不充分的 rubric。不能将其平均增益外推到任意生产任务。应公布筛选前的覆盖率及 fallback 代价，并加入真实失败、正常轨迹、无证据和相互矛盾的证据。
- **Reference quality.** 第二篇的大规模对照以 Opus 标签为参照，一致率不等于独立真值准确率；三种设置也不是同一能力模型的纯消融。需要人类校准、真实环境 oracle、同模型对照以及分 rubric 指标。
- **Completeness.** 只有找到失败的正例不足以证明全局不存在失败。搜索预算耗尽、缺失事件、采集断层、不可见环境状态应导致 INCONCLUSIVE，而不是直接 PASS。置信度高不表示证据充分。
- **Cost accounting.** 全链路成本应包括数据摄取、索引、代码执行、查询、模型输入输出、重试、复核和人工介入。短轨迹的调用开销可能大于节省的 token；长轨迹的检索也不保证固定成本。
- **Security.** 评测代码与检索到的文本均不可信。需要可信服务端实施只读及 run-level scope、执行预算、沙箱和数据访问限制；无状态不等同于安全隔离。禁止 Judge 改写被评估的证据或自行扩大权限。

## Takeaways

以下为针对 groove / RSI 的工程建议，不是 Judgment Labs 已实现的系统。

### A. Rubric-aware Evaluation Router

| Level | Method | When to use |
| --- | --- | --- |
| L0 | Deterministic verifier | 测试结果、数值正确性、明确预算或状态约束 |
| L1 | Preprocessor + small judge | 证据位置固定、范围可控、语义判断简单 |
| L2 | Agent-as-a-Judge | 需要跨步骤搜索与关联证据 |
| L3 | Human expert / independent oracle | 高风险、开放性归因或机器证据不足 |

路由不要求逐级经过所有层。硬性不变量必须由可信 Runtime 或独立 verifier 检查；语义 Judge 的 PASS 不能覆盖硬门禁。L1 证据提取需要通过独立抽样验证，失败则升级；L2 搜索不足时保留 INCONCLUSIVE，而非隐式接受。L3 不可用时仍保留未决状态。

### B. Minimal trace and evidence contract

优先在现有 SQLite Store 上增加只读事件检索，避免过早引入专用向量数据库。保留 run_id、iteration、event_id、parent_id、tool_name、时间顺序、artifact ref、source revision；stage-level 记录不足以代表完整 tool trajectory，需要按实际采集能力逐步补全。

建议最小接口：list_events、search_events、get_event、read_event_window、query_artifact_metadata；由可信服务提供 scope，限制结果数量、查询时间和预算。允许 Agent 按当前 rubric 自主扩展搜索，但不允许变更源证据。

Judgment 应关联 rubric version、candidate revision、supporting / contradicting evidence IDs、verdict、uncertainty reason、搜索覆盖说明及资源消耗。独立 verifier 的结果需区分已执行检查与 LLM 推断。

### C. Evaluation experiment

比较 full trace、chunk screening、固定 preprocessing、agentic search 与 routing hybrid。按局部、跨轮、全局证据三类组织 rubric，控制模型、原始轨迹、候选及 token/时间上限。用开发集设计查询，未见轨迹测试泛化；保留负例和对抗干扰。

报告 evidence precision/recall/F1、正确率、false accept/reject、INCONCLUSIVE、fallback rate、coverage、p50/p95 latency、total cost。对包含真实环境结果的 GPU 任务另测数值 verifier 的正确性；区分 trace analysis 成本与实际 GPU 实验成本。该方案尚未实施。

相关笔记：[Practical Guide to Evaluating Agent Traces](../practical-guide-evaluating-agent-traces/summary.md) · [The Bitter Lesson for Agent Memory](../bitter-lesson-agent-memory/summary.md) · [CALM](../calm-judge-bias/summary.md) · [Anthropic eval webinar](../anthropic-agent-evals-webinar/summary.md)。

## Rating rationale

5.0/5（主文献）：提供跨轨迹 evidence search 的明确技术设计、可比较的三种基线、长度扩展实验和具体失败分析，具有长期复用价值。补充研究此前推荐 4.5，作为同一条目的成本优化参考，不单独索引或评分。商业团队自报结果、rubric 选择、模型参考标签与缺少独立复现均限制外部有效性；评分不代表所有结论已被独立验证。
