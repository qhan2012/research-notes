---
rating: 3.5
tags:
  - security
  - verification
  - multi-agent
  - agent-harness
---

# Changing the game: Using agentic AI to secure infrastructure code

**Authors:** Andrés Lagar-Cavilla, Stella Voutsina, Parthasarathy Ranganathan (Google AI Infrastructure)  
**Published:** 2026-09-19  
**Type:** Engineering  
**Source:** [Official article](https://cloud.google.com/blog/topics/systems/using-ai-agents-to-secure-google-infrastructure) · [Source record](source.md)

## TL;DR

Google 把基于 Mantis 的多 Agent 安全扫描放进 **pre-submit**：每次 check-in 都实时扫描，由专门的 triage agent 用 AST、call graph 与预索引规则证明漏洞路径对攻击者可达，再由 bug-fix agent 生成修复交给原 review。核心论点是：扫描单个变更所需的上下文远小于一次性全仓扫描，因此更准；以及 harness 设计可能比模型选择更重要。文章偏概述，方法细节和对照数据很少。

## Key Insights

- **Shift-left 到 pre-submit。** 传统一次性安全扫描慢、缺上下文、发现太晚；改为每次变更实时扫描，像 lint / readability review 一样嵌入开发工具。
- **生成与判断分离。** 开发、扫描、triage agent 的 harness、规则与上下文相互隔离，以避免偏差；轻量 AI 扫描配合确定性的结构化验证。
- **可达性证明作为 triage 标准。** Triage agent 用 AST 解析、跨包 call graph 遍历和预索引的领域安全规则，判断漏洞路径是否对攻击者可达。
- **两层防线。** Pre-submit 扫描之外，每晚在集成测试中做 post-submit 扫描，捕捉跨多个变更的漏洞。
- **修复走原有 review。** Bug-fix agent 用扫描结果和 proof（演示漏洞如何触发的代码片段）生成修复，在原 change request 的 review 中交给人审。

## Technical Details

### 作者报告的规模与指标

| 指标 | 原文数据 | 备注 |
| --- | --- | --- |
| 覆盖范围 | 数亿行部署到基础设施的代码 | — |
| 拦截量 | 每月数百个漏洞未进入代码库或生产 | 未给基线 |
| False-positive rate | “in some cases” 低至 3% | 仅部分场景 |
| Triage precision | 超过 92% | 未定义测量集 |
| Triage latency | 少于 1 分钟 | — |

未披露：成本、引入前的基线、整体 true-positive rate、模型与 Agent 数量、reviewer 推翻 Agent 结论的比例。

### 上下文

- Threat model 是“局部化”的，来自实时代码库元数据而非静态文档。
- 扫描 Agent 用跨包和库的依赖 call graph 细化上下文。

### 四条经验（原文 lessons）

1. 开发 / 扫描 / triage 的 harness、规则与上下文分离；AI 扫描配合确定性结构验证。
2. 善用上下文：喂入已有 threat model，精确上下文降低误报。
3. 做好 harness：多 Agent harness 可以比模型选择更重要，能弥补模型差异。
4. 自动修复，但保留 human-in-the-loop。

## Critical Analysis

- **指标定义不清。** 3% FP 只适用于“部分场景”，92% precision 的测量集、时间窗、样本量都未说明；两者不能合起来推导整体精度。
- **“harness 比模型重要”没有对照实验支持。** 这是有价值的经验判断，但文中没有同 harness 换模型或同模型换 harness 的数据。
- **Pre-submit 的盲区。** 文章承认需要 nightly post-submit 扫描来捕获跨变更漏洞，但没有给出两层各自的检出比例。
- **漏报未讨论。** 只报告拦截数和精度，没有 recall 或漏检分析，而 shift-left 的价值主要取决于漏报。
- **方法细节少。** 具体流水线阶段需参考开源仓库，内部版本与开源版本的差异未知。

## Takeaways

1. **把“可达性/可复现”作为 finding 的准入门槛**，而不是让模型直接输出漏洞列表；这是压低误报的关键。
2. **变更级（diff-level）分析比全量分析更省上下文、更准**，适合挂在 CI / presubmit。
3. **生成者与评审者使用不同 harness、规则与上下文**，与 BugFixAgent 的 clean-context critic 一致。
4. **漏报需要第二层兜底**（nightly / 集成测试），并应分别统计各层的检出贡献。

相关笔记：[BugFixAgent](../bugfixagent/summary.md) · [Mantis harness](../mantis/summary.md) · [Claude Code code review](../claude-code-review/summary.md)。

## Rating rationale

3.5/5：提供了大规模 pre-submit 安全扫描的生产经验与几条可复用原则，但多为概述，指标定义模糊、缺少对照和漏报分析，技术细节需靠开源仓库补全。
