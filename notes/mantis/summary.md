---
rating: 4.0
tags:
  - security
  - agent-harness
  - skills
  - verification
  - multi-agent
---

# Mantis: open-source bug finding-and-fixing harness

**Publisher:** Google (Nick Galloway, Yulong Zhang 为公告作者)  
**Published:** 2026-09-02（公告）  
**Type:** Engineering  
**Source:** [Official repository](https://github.com/google/mantis) · [Announcement](https://cloud.google.com/blog/products/identity-security/getting-started-with-the-mantis-harness-to-find-and-fix-bugs) · [Source record](source.md)

## TL;DR

Mantis 是 Google 开源（Apache-2.0）的漏洞发现、分诊、复现与修复 harness。它不是开箱即用的扫描器，而是一组 skills 加一个 ADK 参考 harness，可挂到 Gemini CLI、Antigravity CLI、ADK 等 coding agent 上。核心思路是用 critic / review agent 反驳候选 finding，并在沙箱中按不同保真度复现漏洞来“接地”，从而压低 AI 扫描的误报。仓库没有给出自身的评估数据。

## Key Insights

- **Method as skills，harness 可替换。** `skills/` 承载方法（threat modelling、research、review、patching、reporting），`reference/` 用 ADK 把方法串成流水线；README 称任何合格的 coding agent 都能移植到其他框架。
- **候选 → 反驳 → 复现。** 先广泛生成假设，再去重、triage、critic，最后在沙箱中复现，复现保真度从静态推断到 unit test 再到 mock-server exploit。
- **从仓库历史学习。** 审视过去的安全修复，自动生成架构与 threat model 文档。
- **分层摘要树省上下文。** 文件 → 目录 → 根目录的层级安全摘要；公告称 token 开销降低 85% 以上。
- **知识可沉淀、可反向使用。** 产出 `knowledge.db` 与 `.mantis/knowledge/`；`mantis-advise` skill 用累积知识指导 coding agent 一次写出安全代码。

## Technical Details

### 1. 流水线阶段（README）

1. Review codebase history for past vulnerabilities
2. Build semantic index / summaries
3. Generate threat model
4. Build hypotheses for agents, or scan every file
5. Execute research plans
6. Deduplicate findings
7. Triage and critique findings
8. Reproduce at varying fidelity（static guess → unit test → mock-server exploit）
9. Chain known vulnerabilities
10. Patch with an adversarial verification loop
11. Calibrate severity against a rubric
12. Reflect on each loop iteration

### 2. 结构与运行

| 组件 | 作用 |
| --- | --- |
| `skills/` | 按需加载的方法技能 |
| `reference/` | ADK 参考 harness 及配置 / 启动技能 |
| `action/` | 在 PR 上运行的 GitHub Action；README 明确未端到端测试，不应用作 merge gate |
| 输出 | `knowledge.db`（SQLite，可跨并行 campaign 共享）、`.mantis/knowledge/` |
| 控制 | `--max-tokens` / `--no-budget` 预算上限、`--parallel`、`--focus` / `--exclude`、`--import-knowledge`、`--objective` |

公告中的推荐实践：喂入人工整理的上下文（例如“用户只能让自己的程序崩溃”这类 bug 不值得修）；建立带漏洞**验收标准**的 cyber sandbox，用明确的复现准则筛选 finding 并验证修复。

### 3. 仓库声明的限制

- 只能在隔离、受限的环境运行，并建议额外的沙箱层与逃逸监控。
- AI 可能编造 finding 或产出错误补丁，报告前需安全专家人工核实。
- 复现失败不代表误报，复现成功也不等于可利用。
- 不要向开源维护者批量提交未核实的报告。
- 非 Google 官方支持产品，仅供演示。

## Critical Analysis

- **没有自身评估。** 公告提到“AI 代码扫描 true-positive rate 常低于 7%”，这是对行业普遍情况的描述，不是 Mantis 的结果；README 不给任何 precision / recall 数据。Google 内部报告的 3% FP、92% triage precision 来自内部版本，开源版本是否达到同样水平未知。
- **85% token 节省缺少对照。** 未说明基线、仓库规模分布，以及摘要压缩是否导致漏报。
- **复现的不对称性被正确承认。** README 明确复现失败 ≠ 误报，这是比多数工具更诚实的表述，但也意味着“未复现”的 finding 仍需人工处理。
- **运行风险高。** 让 Agent 构造 exploit 需要可靠隔离；仓库把沙箱责任留给使用者。
- **PR Action 不成熟。** 想直接接入 CI 的团队需要自行补验证。

## Takeaways

以下为借鉴建议，并非原文结论：

1. **“假设生成 → 去重 → critic 反驳 → 沙箱复现”** 是可迁移到非安全领域的通用 debug 骨架，例如把训练 / 推理中的 NaN 问题逐步收敛成最小 reproducer。
2. **复现保真度分级**（静态推断 / 单测 / 完整环境）让 Agent 在成本与可信度之间按需升级，适合 GPU 任务这类昂贵执行环境。
3. **分层摘要树** 是处理大仓库上下文的低成本方案，但应测量压缩带来的漏检。
4. **把累积知识反向用于写代码**（`mantis-advise`），让发现-修复闭环同时改进生成端。
5. **采用前先在已知漏洞 / 已知 bug 集上自测** precision、recall 与成本，而不是依赖 Google 内部数字。

相关笔记：[Mantis pre-submit scanning at Google](../agentic-presubmit-security-scanning/summary.md) · [BugFixAgent](../bugfixagent/summary.md) · [pstack](../pstack/summary.md)。

## Rating rationale

4.0/5：完整、开源、可直接阅读和移植的多 Agent 漏洞发现-复现-修复方法，skill 化设计与对限制的坦诚说明有较高参考价值；但缺少开源版本自身的评估数据，PR 集成尚不成熟。
