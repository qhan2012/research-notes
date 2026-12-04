---
rating: 4.5
tags:
  - observability
  - agent-harness
  - memory
  - context-engineering
  - evaluation
---

# TrajectoryStore: Agent data has a new form

**Authors:** Alan Zhang, Abhishek Govindarasu, Andrew Li (Judgment Labs)  
**Published:** 2026-12-02  
**Type:** Engineering  
**Source:** [Official article](https://www.judgmentlabs.ai/blogs/trajectorystore) · [Source record](source.md)

## TL;DR

将 Agent Trajectory 的重复内容与每次调用的上下文关系分离：按内容 hash 去重，按调用记录有序引用。既支持直接搜索消息，又保留 Compaction / Editing 前后的历史输入。核心价值不是 hash 算法本身，而是面向 Agent 的可重建、可查询数据模型。

## Key Insights

- 完整上下文重复保存会导致存储与搜索读放大。
- 只追加新消息不足以表示上下文删减、改写和顺序变化。
- 内容去重不应抹去实际发生的独立事件；这是进一步设计时必须考虑的问题。
- Trace 是 Evaluation、Learning 与 Debugging 的证据基础，不等同于工作记忆或经过验证的知识。

## Technical Details

### 1. Data model and exact context reconstruction

来源：原文 [What TrajectoryStore does](https://www.judgmentlabs.ai/blogs/trajectorystore#what-trajectorystore-does)（链接到正文标题，页面锚点以站点为准）。

普通 OTel 基线把完整消息数组放在每次 LLM span 的属性中。TrajectoryStore 将 message / tool call / tool result 独立存储，调用记录保留输入输出的有序 hash 引用。已有内容不被改写。

自拟简化示例（用于说明数据结构，不是原文测试记录）：

| Call | Input references | Change |
| --- | --- | --- |
| c1 | [a,b] | Initial context |
| c2 | [a,b,c,d] | Append |
| c3 | [a,e] | Compact b,c,d into e |
| c4 | [a,f] | Edit e into f |

历史引用不变，因此 c2 和 c4 可分别还原。仅保存新增 e、f 无法表达移除操作。按结构化 role、type、tool name 等字段搜索，避免反复解包嵌套历史。作者称可在 OTel / SDK 数据入库时转换。

### 2. Reported measurements

来源：原文 Results / Storage / Search。内部 Luna Coding Agent，Nov 14–21，1,494 sessions、79,360 LLM calls；三种存储方式使用同一批轨迹。

| Metric | Standard OTel | Deduplicated OTel* | TrajectoryStore |
| --- | ---: | ---: | ---: |
| Test-week storage | 92 GB | 2.3 GB | 1.5 GB |
| November storage | 265 GB | 7.2 GB | 4.5 GB |
| SQL data read | 406 GB | 70 GB | 41 GB |
| SQL time | 806 s | 127 s | 81 s |
| Exact input after compaction / edits | Yes | No | Yes |

*本文的 Deduplicated OTel 基线仅保存前一次调用中没有的消息，并不是所有可能的 OTel 去重实现。

Search 测试共 30 个问题，每个存储方案重复两次；SQL 时间不是端到端 Agent latency。相对于 Standard OTel，TrajectoryStore 约节省 60 倍存储、10 倍查询时间；相对于去重基线，SQL 时间约改善 1.6 倍。原文另报告 LLM-only 去重基线仅 0.76 GB；TrajectoryStore 的额外存储用于搜索副本和引用。不要把全轨迹对比与 LLM-only 对比混淆。

## Critical Analysis

以下为独立分析，并非厂商已验证的额外结果。

- **Complexity.** 假设 n 次调用且每次追加固定数量、固定平均大小的内容，完整 payload 的累积大小为 Θ(n²)。内容去重使唯一 payload 近似 Θ(n)，但每次保存完整有序 hash 数组仍可能需要 Θ(n²) 个引用。不能宣称总存储严格线性。只有在上下文长度有界或引入共享序列、快照加差分等机制时，才能进一步改善引用成本。
- **Fair baseline.** OTel 是标准及生态，不是固定数据库 schema。原文比较的是特定 ClickHouse exporter 布局及简单增量方案。结构化消息表、无损 delta、数据库压缩、content-addressed blobs 都可与 OTel 并存；需要同等保真度及索引配置的对照。
- **Reconstruction vs replay.** 重建消息列表不等于重放外部环境或保证模型响应复现。完整调用还需要 provider schema、tool definitions、model configuration、媒体与外部 artifact 的版本；实际 replay 还受随机性和环境变化影响。
- **Content identity vs event identity.** 同一个工具调用参数或结果可能在不同时间独立发生。应保留 occurrence identity 与顺序，不能从相同 hash 推断同一个因果事件。重复引用也必须保留。原文没有给出完整事件身份模型，以下方案是扩展建议。
- **Benchmark limitations.** 单一内部工作负载，未披露独立复现、完整硬件/索引配置、查询正确率及延迟分布。累计 SQL 时间不包括模型规划、网络和数据摄取；去重也有 hash 计算、索引更新及引用维护成本。应分开衡量 SQL 和端到端收益。
- **Multi-agent provenance.** 原文把多 Agent 的上下文来源和组合关系列为后续问题；不能把单 Agent 输入重建直接视为多 Agent 因果追踪已解决。
- **Security and retention.** 轨迹可能含源码、凭证或敏感数据。内容地址不构成访问控制；跨租户去重可能产生信息泄露。需要 scope、脱敏、加密、授权、保留期限与引用完整性检查。不可变应理解为正常运行时不可覆盖，不是禁止合规删除。

## Takeaways

以下为对 groove 的独立工程建议，不代表当前实现已经具备这些能力。

### A. Separate three persistence layers

| Layer | Responsibility |
| --- | --- |
| Trajectory Store | 可追溯的 model/tool 调用、消息和原始实验结果 |
| Run State | Campaign / Direction / Iteration、候选版本、状态转移及预算 |
| Learning Assets | 跨任务的 KB / Strategy / Skill，独立验证及版本管理 |

Run State 引用证据，Learning Assets 引用经验证的来源。可编辑 Working Context 与可信执行记录分离；Agent 不应通过修改自己的上下文改写历史证据。

### B. Minimal SQLite design

沿用现有 SQLite 路线，先增加简单可测的表，不引入专用数据库。逻辑 schema（proposal）：

```text
Content(content_hash, schema_version, payload, type)
Event(event_id, run_id, agent_id, iteration_id,
      sequence, parent_event_id, content_hash, timestamp)
ModelCall(call_id, run_id, agent_id, model_config,
          token_usage, latency, status)
CallItem(call_id, direction, ordinal, event_id)
```

Content 可按规范化编码去重；Event 表示独立发生的记录。CallItem 以 (call_id, direction, ordinal) 标识位置，允许同一 event 重复引用；输入输出完整顺序可还原。多 Agent 的 handoff、context derivation、tool result 与调用关系可用显式关联扩展，避免仅凭时间戳推测因果。

ModelCall 另需保存准确的请求配置、tool schema 和 artifact 版本引用；role、tool name 等字段可结构化索引。由 Runtime 捕获实际送往 provider 的可观测请求，不宣称可见 provider 内部隐藏上下文。写入事务保证引用完整，异常中断记录 incomplete 状态；不伪造缺失内容。查询接口应只读并受 run scope 与资源上限约束。

优先支持 reconstruct_call、list_events、search_events、get_event、read_event_window。原始 payload 与 FTS 搜索投影分离，并验证索引一致性。先保存完整有序引用；只有实际 profiling 显示引用成本明显时，才研究 snapshot / delta / shared sequence。

### C. Verification and benchmark plan

用相同采集数据，对比完整消息快照、仅追加新增消息（有损基线）、内容去重 + 完整引用、无损 checkpoint/delta（可选）。构造长上下文、重复工具调用、并行结果、compaction、局部改写、重排序、多 Agent handoff、崩溃恢复测试。对每次可见实际请求做结构化 round-trip 检查，独立验证 event multiplicity、scope isolation 与缺失引用的处理。

衡量 payload bytes、reference/index bytes、摄取吞吐、写入开销、查询准确率、SQL p50/p95、端到端分析时间与成本。先合成测试，再用真实且获授权的 GPU debugging trajectory 验证。数据源缺失时 evaluator 应保留 INCONCLUSIVE，而非默认成功。该方案尚未实施。

相关笔记：[Agentic Evaluation](../agentic-evaluation/summary.md) · [The Bitter Lesson for Agent Memory](../bitter-lesson-agent-memory/summary.md) · [Freehand](../freehand/summary.md) · [Practical Guide to Evaluating Agent Traces](../practical-guide-evaluating-agent-traces/summary.md)。

## Rating rationale

4.5/5：明确的 Agent-specific 数据模型、可重建上下文的设计原则及实际工作负载测量具有很高的工程参考价值。内容寻址与去重本身并非新算法，性能对照受基线选择影响，完整多 Agent provenance 仍待解决；因此不评为 5.0。评分是长期阅读价值，而非独立验证的性能保证。
