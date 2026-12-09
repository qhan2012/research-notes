---
rating: 4.0
tags:
  - verification
  - evaluation
  - human-ai
  - observability
---

# Our PRs doubled every 45 days

**Author:** Mohamed Hegazy (Anthropic)  
**Published:** 2026-12-08  
**Type:** Engineering  
**Source:** [Original](https://claude.dev/blog/our-prs-doubled-every-45-days/) · [Source record](source.md)

## TL;DR

Claude Code 与 Claude 各端 app 的变更量在 23 周内涨了 12 倍以上（约每 45 天翻倍），人工 review 成为瓶颈。团队的解法是让审批“可调”：以真实结果（事故、revert、fix-forward、canary 拦截）而非 review 评论作为 ground truth，调优 AI Code Review，用一个简单的风险分类器决定每个变更需要 0、1 还是 2 个人审，并用每日 outer loop 监控质量。作者报告：96% 的变更只需 ≤1 人审，约三分之一无人审；revert 率在合并量增长 7 倍多的同时下降约三分之二。全部为自报数据，无对照。

## Key Insights

- **用 outcome 建 eval。** Review 评论太主观；改用 12 个月的影响用户事故、公开 issue 趋势、revert、fix-forward、canary 拦截作为标注（*Identifying Safe Changes by Looking at Outcomes*）。
- **简单分类器胜过规则树。** “描述产品与风险，直接问模型”比多因素决策树更好，后者太严（*Deciding What Needs Human Review*）。
- **通过设计缩小风险面。** 计费、用户数据、安全、认证、凭证等固有高风险区仍需人审；重新设计启动路径让崩溃可被隔离，从而让更多变更可以降级审查（*From one to zero*）。
- **吞吐提升必须配 outer loop。** 每日回看结果、检查 eval 基线、更新分类器（*The Outer Loop*）。
- **策略由团队拥有。** 默认策略 + 按目录 / 产品 / 团队覆盖，支持嵌套策略文件；安全团队用变体快速落地漏洞修复（*Letting Teams Write Their Own Policies*）。

## Technical Details

### 作者报告的数据

| 指标 | 之前 | 之后 | 出处 |
| --- | --- | --- | --- |
| 每周合并变更 | 3,099（6/1） | 38,876（11/9） | Fig A |
| 每千次合并 revert | 4.9（6 月，13,362 次合并） | 1.6（10 月，100,788 次合并） | Fig E；fix-forward 不计入 |
| Claude chat API 可用性 | 99.76% | 99.988% | 作者称并非全归功于此项工作 |
| Claude Code API 可用性 | 99.82% | 99.985% | 同上 |
| ≤1 人审的变更占比 | — | 96%（11 月初），约 1/3 零人审 | Fig C，日数为近似值 |
| Code Review 事故捕获率 | — | 近 80%（9 月底，自有 eval 集） | — |

claude.ai web 中位时间（约三个月前 → 11 月初）：等待审批 5h → 2h；落地到生产 11h → 4h；首次 push 到生产 21h → 8h。

验算：12.5 倍对应 log2 ≈ 3.65 次翻倍 / 161 天 ≈ 44 天，与标题一致（本笔记计算，原文未给出）。

### 系统组成

- **Claude Approvals（beta）：** 确定性系统，对每个变更跑检查并决定审批人；只在 PR 意图或形态改变时要求重新审批。
- **Code Review：** 基于结果数据调优，跳过 draft、只报重要问题。
- **风险分类器：** 低风险 1 人，高风险 2 人，政策允许时 0 人；首版 recall 好、precision 差。
- **PR Steward（beta）：** 处理 merge conflict 与失败测试，main 坏掉时等待修复后再更新分支；不审批、不合并。
- 配套：canary、持续部署、安全扫描、用历史数据 held-out 回测、收紧编码规范让 Claude 一次写对。

## Critical Analysis

- **无对照、多重混杂。** 同期有大量其他改进；作者自己承认可用性提升不能单独归因。revert 率下降也可能部分来自变更更小、更多 fix-forward（不计入 revert）。
- **80% 捕获率是自有 eval 集上的数字。** 作者明确“green 不等于无 bug”；eval 集的构成与时间泄漏风险未说明。
- **成本缺失。** 没有 review / 分类器 / agent 的 token 与算力成本，无法评估 ROI。
- **可迁移性有限。** 依赖 Anthropic 内部的 canary、持续部署与成熟的事故数据；缺少这些基础设施的团队难以复现 outcome-based eval。
- **利益相关。** Claude Approvals、PR Steward 是作者公司的产品。
- 尽管如此，作者给出了 revert 归一化指标、图表数据缺口说明（7/27 周插值）和分类器失败经历，透明度高于一般厂商博客。

## Takeaways

1. **把真实结果当作 review / eval 的 ground truth**，而不是 reviewer 的主观评论。
2. **审查强度按风险分级，并持续回测**：用简单模型分类，配合 held-out 历史数据与每日基线检查。
3. **用架构降低风险面**（隔离崩溃、缩小关键路径），比无限加审查更可扩展。
4. **策略放在代码旁、由团队覆盖**，与 [BugFixAgent](../bugfixagent/summary.md) 的 repository bindings 同一思路。
5. **吞吐与质量要用归一化指标一起看**（每千次合并 revert、中位时延），并记录 fix-forward 以免指标被转移。

相关笔记：[How the Claude Code team does code review](../claude-code-review/summary.md) · [Unhobbling agent harnesses](../unhobbling-agent-harnesses/summary.md)。

## Rating rationale

4.0/5：一线团队给出了少见的规模化数据与可复用方法（outcome-based eval、风险分级审批、outer loop、嵌套策略），并坦白了多处数据局限；但全部为自报、无对照与成本数据，且涉及自家产品，因此不给更高分。
