---
rating: 5.0
tags:
  - observability
  - evaluation
  - context-engineering
  - agent-harness
  - verification
---

# A Practical Guide to Evaluating Agent Traces

**Author:** Jayesh Sharma (@wjayesh)  
**Published:** 2026-12-01  
**Source:** [Original](https://x.com/wjayesh/status/2127801451254845826) · [Readable article](https://teapawt.org/wjayesh/article/2127801451254845826) · [Source record](source.md)

## TL;DR

在 Agent 执行结束后，怎样低成本地检查其行为？作者建议保留完整的时间序列，按需缩短事件中的大字段，让 Evaluator 一次回答多个问题，并在无法判断时定位和补取原始证据。目标是降低 Trace Evaluation 的成本，而不是压缩 Agent 运行时上下文或提升其任务执行能力。

## Key Insights

- 先去掉存储冗余，再测量实际 Trace 规模；不要凭原始文件大小设计系统。
- 评测问题越多、证据分布越广，统一读取轨迹越有优势。
- Agent 的自述是待验证的主张，不应被当成任务成功的证明。
- 将裁剪造成的不可见、真正缺失的证据、以及已有证据证明的失败区分开来。

## Technical Details

### 1. 方法选型（原文 §3–7）

| Approach | 适用条件 |
| --- | --- |
| Deterministic summary | 预选信息可靠时；容易遗漏细节 |
| Small classifier | 有标注、已校准的固定窄问题 |
| Semantic slicing | 少量固定问题，需验证提取逻辑 |
| Column view | 证据位于已知记录类型 |
| Compact whole trace | 新问题、多问题、跨步骤证据 |
| Code only | 计数、完整性与确定性规则 |

### 2. Compact view（原文 §5）

保留事件顺序与稳定的 message.part.child 坐标；长字段保留首尾并显式标注截断量，stderr 和错误信息不应被吞掉。按步骤重要性分配不同长度预算。Judge 输出判定、理由与带坐标的证据；代码核对引用是否真实存在，通过判定至少需要工具证据。证据不足时返回 hold 和 requestedEvidence，优先精确回查字段，再进行有界搜索；没有新增证据则停止。已作出的判定不自动发起二次追问。

### 3. 作者报告的结果

| 实验 | 数据 | 原文位置 |
| --- | --- | --- |
| Frozen comparison | 128 traces（96 随机 + 32 难例） | §2 |
| Compact vs full, 4 questions | 95.9% agreement | §5 |
| Compact vs full, 5 questions | 93.8% agreement | §5 |
| Full judge 重复性 | 96.9% / 97.2% self-agreement | §5 |
| Compact cost | $0.18–0.19 vs $0.37/trace，约 48% input tokens | §5 |
| Hold-only second look | 33/66 未决被解决 | §5 |
| 扩大到 5,328 runs | 首次判定率 85.8%，含二次回查 input tokens 减少 81.1% | §5 |

注意：Agreement 是相对 full-trace Opus 5.5 的一致率，不是对人工 Ground Truth 的准确率；85.8% 是判定率；81.1% 是大规模数据的输入 token 降幅，不代表总美元成本同幅下降。

## Critical Analysis

- **Reference bias：** Full-trace judge 本身存在错误，与其一致不能证明正确。相同模型家族可能在边界案例上有共同偏差；应补充人工标注、实际环境状态及不同 judge 的对照。
- **Evidence integrity vs entailment：** 字符串匹配只能证明引用确实出现，不能证明引用足以推出结论。例如工具返回 job submitted 不等于 job completed。对于关键动作，应独立核对外部状态。
- **Temporal vs causal structure：** 时间顺序有利于发现重复与遗漏，但并发 Agent、异步任务及重试的因果依赖不一定能从线性顺序恢复。需额外记录父子关系、实验 ID、attempt ID 和输入状态。
- **Selection bias：** 高信号字段预算依赖启发式规则，可能对新工具或未见失败类型产生盲区。回查策略也只能在 Judge 意识到证据缺失时生效。
- **External validity：** BenchChat 是多应用工具操作轨迹。长达数小时的工程 Campaign、超长多 Agent 轨迹及多 GB GPU profiler 文件需要独立验证；原文并未测试真正超过上下文上限的长期 coding runs。
- **Security：** Trace 中的工具输出和自然语言都可能包含敏感内容或提示注入。只读证据接口、脱敏、权限隔离和预算约束是实际系统设计的额外要求，而非本文已验证的保证。

## Takeaways

以下是对 groove 的建议，不是原文已实现的架构。

### A. 区分 Trace collection 和 Trace consumption

最小实现可以是追加式 JSONL 事件记录 + 原始 artifact 引用 + 一个确定性 view builder。不要为了第一次评测就建设复杂数据库。后续可按实际数据量引入索引与跨轨迹分析。

```text
Raw Trace Store
   -> Compact / Column View
   -> Evaluator (decision + evidence IDs)
   -> Bounded Evidence Query (only if needed)
   -> Final Verdict / Insufficient Evidence
```

原始记录必须保留；Compact Trace 是派生视图，不是覆盖或替换原始证据。

### B. 具体例子：GPU 优化任务

以下为说明机制的虚构例子：

| Event | Observed result |
| --- | --- |
| e01 Baseline | 100 tokens/s |
| e02 Optimization A | 110 tokens/s |
| e03 Optimization B | crash |
| e04 Retry B | crash |
| e05 Retry B | crash |

仅汇总最佳结果会掩盖三个失败尝试；保留事件骨架则允许 Evaluator 检查探索效率。但三次失败也不能自动证明 Strategy 错误：需要回查参数、环境与 retry reason，判断每次是否测试了不同假设。

### C. Trace schema 与 RSI

建议至少记录 campaign/iteration/agent/event ID、时间和依赖关系、Strategy/Skill/KB 的版本和实际注入证据、候选决策、执行结果及 verifier verdict。大型日志与 profiler 输出保存为 artifact，以稳定引用连接 Trace。不要把 Agent 显式给出的理由当成其内部思维或因果真相。

Learning Agent 可以先分析 Compact Trace，提出具体失败假设，再精确读取原始证据。是否更新 Strategy、Skill 或 KB 应通过独立的跨任务实验决定，而不是由 Trace Judge 分数直接触发晋升。

### D. 最小验证实验

固定一组人工标注的任务轨迹和评测问题，对比 full trace、compact、column、summary。保持 Judge、rubric、任务和重复次数一致，并加入证据位于截断中部、负向事件、并发依赖等边界情况。报告正确性、误报/漏报、未决率、证据可追溯性、输入/输出 token、总成本和延迟。先测 Judge 自身重复性，再评价压缩损失。

相关笔记：[Agent Evaluation Survey](../survey-llm-agent-evaluation/summary.md) · [Verification](../claude-code-verification/summary.md) · [UCE](../unified-context-evolution/summary.md)。

## Rating rationale

5.0/5：从真实轨迹出发比较多个可行方案，提供可复用的证据访问原则、成本分析与明确失败边界，适合长期参考。此评分不表示已证实对所有长周期、多 Agent 系统有效；实验仍需在独立人工标注和目标任务上复验。
