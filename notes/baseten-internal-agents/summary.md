---
tags:
  - agent-harness
  - context-engineering
  - evaluation
  - observability
rating: 4.0
---

# How we build (and build for) internal agents at Baseten

## TL;DR

Baseten 的一手经验将内部 agent 建设落在数据整理、可追溯摘要、共享 API 和业务 eval 上。它是具体的架构参考，没有提供足以证明通用生产率收益的对照实验。[原文](https://www.baseten.co/blog/how-we-build-and-build-for-internal-agents-at-baseten/)

## Key Insights

原文三条经验：把分散数据整理为可查询的共享来源；人类与 agent 共用 API、采用不同交互入口；把 prompt 与 eval 作为产品的一部分维护。数据 agent 生成结构化事件，报告与评估 agent 消费这些产物，信息应能逐层追溯到原始来源。

## Technical Details

- 数据层：ETL 进入 BigQuery，再生成可复用的客户事件时间线，减少重复读取与分析。
- 交互层：精简摘要、可追溯细节、统一 API；使用独立身份与最小权限。
- 质量层：从真实案例与团队反馈建立 eval，拆分复杂判断，更新时检查回归。文中示范指令明确是示意，并非真实生产配置。

## Critical Analysis

以下为我们的分析：

- 数据仓库不是天然的最新真值。需记录源版本、同步延迟、删除／权限变更及摘要更新规则。
- 摘要会丢信息；source link 能帮助审计，但不自动证明结论被来源支持。
- 预计算可能降低重复成本，也可能把一个抽取错误传播给多个下游任务。
- “所有非结构化数据都需要上游 agent”过强；可用确定性解析的任务应保留简单基线。
- 逐字审核提示词是作者的团队实践，不替代自动检查，也不是所有团队的唯一方式。
- 缺少公开任务、基线和成本报告，不能将采用经验当成部署收益证明。

## Takeaways

Groove 的候选实验（未实施）：同任务比较原始资料按需读取与版本化派生知识；同时统计最终质量、源引用支持率、数据陈旧造成的错误、生成与维护成本、人工复核时间。KB 发生更新时应测试失效与重建，而不只测首次召回。

与 [Workspace-first agents](../workspace-first-agents/summary.md) 互补：一个强调共享数据与人类接口，一个强调任务 workspace 与外部验收。二者结合仍需实际 A/B。

## Rating rationale

4.0/5：数据、来源追溯和业务验收的经验具体可复用；缺少受控实验与公开实现，不支持效果量外推。
