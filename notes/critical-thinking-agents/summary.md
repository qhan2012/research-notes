---
rating: 4.0
tags:
  - human-ai
  - verification
---

# Critical thinking when agents do the work

**Type:** Opinion / engineering insight  
**Author:** Addy Osmani  
**Published:** 2026-11-03  
**Source:** [Original X article](https://x.com/addyosmani/status/2117512471930167377) · [Readable article](https://threadnavigator.com/thread/2117512471930167377/) · [Source record](source.md)

## TL;DR

Agent 让执行、写作和编码越来越便宜，且输出通常流畅、基本正确，这反而降低了人类主动质疑结果的动力。作者主张继续大量使用 Agent，但必须刻意保留独立判断：先形成假设、定义验证标准、检查真实证据和隐藏决策，并对最终交付负责。本文是基于工程体验与相关研究的观点文章，不是对某套 Agent 系统的量化 Benchmark。

## Key Insights

1. **Cognitive Offloading → Deferral → Surrender。** Offloading 是委托工作但保留判断；Deferral 是把工具输出直接用作后续前提；Surrender 是不再感到有必要审查，甚至将模型观点不自觉地视为自己的观点。
2. **理解债务（Comprehension Debt）。** 代码和测试可能表面正常，直到下次需要修改时才发现没人能重建关键系统逻辑。无需记住整个代码库，但应知道自己不知道什么，并能够按需恢复局部理解。
3. **验证不等于看到绿色勾选。** 测试通过只证明它所覆盖的性质；Agent 可能同时在实现与测试中嵌入同一个错误假设。必须问“它证明了什么、没有证明什么”。
4. **Intent Debt。** 如果目标、边界和理由含糊，Agent 往往会替人补全隐藏决策，交付看似完成的产物。人应在开始时说明受众、非目标和 Definition of Done。
5. **Orchestration Tax。** 多个并行 Agent 产生结果的速度可能超过人类认真审核和承担责任的速度；再加 Agent 不是解法，应改进验证或降低并发。

## Technical Details

### 可操作的判断清单

在启动重要任务前：

- 自己先写一个初步 Hypothesis，避免阅读模型结论后难以想到其他可能。
- 明确询问是“让 AI 帮我思考”还是“让 AI 代替我思考”。
- 提前定义成功标准；不要在结果出来后再调整目标。

在执行和验证阶段：

- 要求 Test Output、命令、截图、日志或 Trace 等可检查证据。
- 为重要判断设计反证：什么事实一旦成立就说明当前结论是错的？
- 使用独立视角或模型提出 Counterarguments。
- 让 Agent 列出其自行决定的 Assumptions、Defaults、Trade-offs 和 Scope Changes。

在交付阶段：

- 先查看关键证据，再看流畅的 Summary。
- 选择若干关键代码行、数据或假设抽查，确保自己能解释。
- 根据错误代价决定验证深度；低风险任务可以充分委托，高风险决策保留判断和责任。
- 对不符合标准的输出，记录具体原因并转化为共享规则、Hook 或测试。

### 需要维持的能力

作者建议定期亲手做一点重要工作，以及检查自己有哪些技能因长期委托而不再练习。重点不是禁止 AI，而是有意识地选择哪些能力必须保留。

## Critical Analysis

- Cognitive Surrender 是有用的风险框架，但文中大量判断来自经验观察；不能直接推断所有重度 Agent 用户都会发生同样程度的能力退化。
- 人类也会疲劳、遗漏问题，因此“Human in the Loop”本身不是可靠保证。应该依赖风险分级、独立证据和抽查，而不是形式化批准。
- 即使有独立 Reviewer，如果多个 Agent 只继承彼此的摘要而不检查原始材料，错误仍可能在链条中传播。
- 不应该把所有任务强制增加相同审查成本；作者明确支持在错误代价较低时完全委托。

## Takeaways

- **Before:** 先形成 Hypothesis，定义 Done / Verification Criteria。
- **During:** 保存原始证据和 Agent 自主决策；主动寻求反证。
- **After:** 问“证据支持什么、尚未证明什么”，并能解释关键结果。
- **For Agent systems:** 对 Claim 保留假设/观测/验证状态与来源，避免未经确认的总结自动升级为事实；这是对文章观点的工程化延伸。
- **For groove:** 让 Planner 显式记录目标和关键假设，让 Verifier 使用独立证据，并通过 Risk-based Escalation 把人的注意力集中在高风险判断上。

## Rating rationale

4.0/5：认知委托与独立判断的框架清晰，实践启发强；主要为观点论述，缺少系统实证。
