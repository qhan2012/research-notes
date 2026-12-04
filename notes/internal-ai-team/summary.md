---
rating: 4.0
tags:
  - human-ai
  - product-strategy
  - strategy
  - evaluation
---

# How to Build an Internal AI Team From Scratch

**Author:** Josh (@joshcons0)  
**Published:** 2026-12-02  
**Type:** Insight  
**Source:** [Original](https://x.com/joshcons0/status/2128205536097103969) · [English mirror](https://teapawt.org/joshcons0/article/2128205536097103969) · [Source record](source.md)

## TL;DR

企业内部 AI 团队的长期目标是建立发现、评估、交付、维护技术投资的能力，并独立验证实际业务收益，而不是追求部署 Agent 的数量。

## Key Insights

- 负责人必须同时理解业务流程、技术架构与资源投入的经济价值。小型交付团队应直接接触真实工作流程。
- 分开业务结果、资本配置、技术治理、系统交付的责任；由财务独立核验实际经济价值。
- 根据机会组合而非需求方声量分配资源。维护、共享基础设施和组织学习本身也是持续投入的对象。

## Technical Details

### 原文九节阅读索引

| Section | 主题 |
| --- | --- |
| 1 | Technical operator：首位负责人 |
| 2 | 独立预算、完整成本、价值账本 |
| 3 | 初期 2–3 人；逐步形成兼顾业务和技术责任的 pods |
| 4 | Department、CFO/COO、IT、AI team 的职责边界 |
| 5 | 项目组合和工程容量优先级 |
| 6 | 新交付、维护、共享基础设施、探索 |
| 7 | 外部伙伴：交付时间、专业能力、跨行业经验、内部能力建设 |
| 8 | 假设企业的季度建设路径；根据已观察到的瓶颈扩张 |
| 9 | 经济表现、交付速度、可靠性、技术杠杆、组织能力 |

### Section 5: Opportunity ranking

将作者的计算方法表达为公式（非原文编号公式）：

```text
Priority = (V * P - C) / E
V: annual gross economic value
P: probability of realizing value
C: annual operating cost
E: engineering weeks
```

原文假设案例与复算（美元）：

| Project | V | P | C | E | Annual expected net value / engineering week |
| --- | ---: | ---: | ---: | ---: | ---: |
| Freight auditing | 180,000 | 85% | 20,000 | 3 | 44,333 |
| AR deduction recovery | 300,000 | 80% | 30,000 | 6 | 35,000 |
| Procurement intelligence | 500,000 | 65% | 50,000 | 12 | 22,917 |

不能只按项目总价值排序。原文也指出公式未充分考虑建设成本、使用期限、依赖和现金流时点；共享能力可能改变投资顺序。

### Section 6: Capacity allocation

作者给成熟团队的初始分配建议：60% 新交付、20% 维护改进、15% 共享基础设施、5% 技术探索。比例随系统数量、复杂度及实际瓶颈变化，不是最优比例的实验证据。

## Critical Analysis

以下为独立分析。

- 简单排序适合作为初筛，不是完整 ROI 或 portfolio optimizer。估算应考虑概率校准、收益归因、前期资本、持续成本、时点和风险；若运行成本只在成功时发生，也需要调整期望成本。工程周与 GPU-hours 不是可直接相加的单位。
- 机会之间可能共享能力，也可能竞争同一资源；分别计算后排序可能遗漏依赖、联合收益和必要但难以货币化的正确性工作。安全、可靠性及合规的硬约束不能被高预期收益抵消。
- 复用率本身不是价值。应测量匹配任务难度下的净收益，计入资产发现、应用、维护、验证和负迁移成本。
- 财务收益、释放工程容量、减少延迟和工作资本变化应分别计量；理论节省时间不能直接算作现金利润。需要基线、归因证据和独立核验。
- 原文以规范性建议和假设案例为主，没有对组织结构、容量比例或 KPI 进行受控实证验证。

## Takeaways

### A. GPU / RSI campaign scheduling（独立建议）

将机会评估迁移到多个优化方向之间的选择，而不是直接用企业货币公式。为每个 candidate direction 记录预计端到端性能或稳定性收益、估计成功概率及其依据、预计工程时间、GPU-hours、共享依赖、验收证据和风险。保持不同成本单位；只有在组织确认换算口径后才合成统一经济指标。先满足正确性、权限和预算门禁，再比较边际预期收益与成本。用真实实验不断更新估计，并保留探索不确定方向的预算。

对 Groove，先实现可审计的方向选择记录，而不是立刻引入复杂 scheduler。可与 [Dream-RSI](../dream-rsi/summary.md) 的搜索策略优化及 [GUARD](../guard-rsi/summary.md) 的回归门禁结合研究；这只是设计假设。

### B. Technical leverage as an RSI metric（独立建议）

比较匹配难度的独立任务在无历史资产、继承资产和持续改进条件下的表现。关注每个 verified success 的总成本、GPU-hours、人工时间、失败率、跨任务迁移和维护成本。记录资产版本与实际使用；保留锁定评测集，并避免把评测任务知识泄漏给求解器。即使任务成功率不变，稳定降低经验证的求解成本也可能是重要收益。

### C. Executive communication（独立建议）

| Original evaluation dimension (Section 9) | Proposed engineering metric |
| --- | --- |
| Economic performance | 可归因的 GPU-hours / 工程投入节省；明确成本换算 |
| Deployment velocity | 从问题发现到验证修复的时间、time to root cause |
| System reliability | 稳定性、回归率、恢复和维护成本 |
| Technical leverage | Reproducer / profiler / skill 的跨任务复用净收益 |
| Organizational capability | 团队独立完成诊断和验证的能力 |

汇报应先给出已经验证的结果、对业务和资源的影响，再给出机制、证据、限制和下一步决策。没有对照或真实使用数据时标注为 pilot / proposal，不宣称已节省成本。

相关阅读：[Autonomous Agent Organization](../autonomous-agent-organization/summary.md)、[AI management](../ai-management/summary.md)、[pstack](../pstack/summary.md)。本文关注组织价值与资源分配，不是 Agent runtime 的技术实现。

## Rating rationale

4.0/5：项目选择、真实价值核验、维护与复用成本框架具有长期参考价值，且有可计算的示例；主要是管理实践建议，缺乏受控实验及技术实现细节。
