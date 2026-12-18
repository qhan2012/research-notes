---
tags:
  - verification
  - evaluation
  - agent-harness
rating: 4.5
---

# Testing for coding agents

**Author:** Addy Osmani  
**Published:** 2026-12-18 UTC（2026-12-17 America/Los_Angeles）  
**Type:** Engineering  
**Source:** [X Article](https://x.com/i/article/2133335290442067968) · [Source record](source.md)

## TL;DR

可自动运行、能提供有效失败反馈的测试，让 coding agent 在人工介入前发现并修正错误。本文把不同测试方法映射到 agent 工作流，是实践指南，不是验证某种测试组合收益的受控实验。

## Key Insights

- **测试也可能复制需求误解。** 同一个 agent 同时写实现与测试，可能让二者以相同方式出错。关键边界的预期结果需要独立明确。
- **可委派范围取决于验证覆盖。** 大改动可以由稳定的外部行为契约约束，但只有被检查的行为受到保障。
- **验证反馈要适合反复运行。** 一条命令可启动、判定明确、错误可定位、结果稳定且足够快，是作者提出的五项要求。
- **测试自身必须能被证伪。** 故意引入错误，检查测试是否捕获；不能把“始终通过”当作高质量。

## Technical Details

原文对应章节：*What an agent needs from a check*、*Unit and integration tests*、*End-to-end tests*、*Property-based tests*、*TLA+ specs*。

| 方法 | 原文强调的作用 | 边界 |
| --- | --- | --- |
| 类型检查、lint、build | 快速发现基础错误 | 不能确认业务语义 |
| Unit / Integration | 检查局部行为及模块、数据库之间的契约 | mock 可能掩盖真实服务差异 |
| E2E | 约束重要用户旅程，允许内部实现自由变化 | 覆盖有限，也可能被硬编码结果蒙混 |
| Property-based | 生成输入并缩小失败例，检查往返、边界、幂等与一致性 | 单个弱属性可能被错误实现满足 |
| TLA+ | 检查并发协议模型中的事件交错与不变量 | 模型正确不证明实现符合模型 |

作者建议修 bug 先建立失败的复现测试。E2E 使用独立初始数据和隔离环境，等待实际条件而不是固定 sleep；只有状态互不干扰时才适合并行。

*Building an e2e suite with Claude Code* 从人工确认关键用户旅程开始，先建立一个可重复执行的完整流程，再逐步扩展、接入日常检查和 CI。编辑 hook 仅覆盖部分编辑路径，shell 修改可能绕过，因此不能当作完整的测试保护机制。

## Critical Analysis

以下为本笔记分析：

- “最有效的性能提升方式”是经验判断；文章没有对照实验或总体收益估计。团队代码生成比例也不能证明验证机制的因果收益。
- red → green 需要确认失败原因确实对应目标缺陷；依赖缺失、环境错误造成的 red 不构成修复证据。
- Property-based testing 的生成器、输入域和属性都可能漏掉需求；应保留反例及 seed，并检查多个互补属性。
- TLA+ model checking 的保证受建模假设、探索范围和完成情况限制。自然语言解释能辅助审查，但不能替代规格正确性检查。
- 稳定的 grader 不等于被测 agent 必须确定。应区分测试框架 flakiness、系统允许的随机性和真实功能失败。
- E2E 测试保护需要可信 CI、审查或权限边界；把“不要改测试”写进 prompt 不能强制执行。测试通过也不代表安全、可维护性或产品价值已被证明。

与 [Claude Code verification](../claude-code-verification/summary.md) 的区别：后者更偏验证体系、验收版本与治理；本篇更偏测试方法选型和建立可执行反馈。与 [BugFixAgent](../bugfixagent/summary.md) 可串读，重点比较修复前后的测试证据。

## Takeaways

以下是 Groove 的延伸设计，尚未实现或验证，不是作者对 Groove 的结论。

| 对象 | 建议检查 |
| --- | --- |
| Snapshot restore | 保存与恢复后的受管状态等价；明确排除时间戳等非语义字段 |
| 工具重试 | 对设计为幂等的操作验证重复执行；超时后的 unknown 结果先核对再重试 |
| KB 晋升与回滚 | 激活版本与验收版本一致；回滚恢复旧资产及其检索配置 |
| Iteration | 用低成本契约与不变量检查动作结果，保留失败证据 |
| 完整 loop | 用冻结的外部验收确认最终任务结果，覆盖未参与调优的任务 |

快速检查放在内循环，昂贵 E2E 放在候选晋升阶段；执行成本与遗漏风险共同决定频率。对并发资产晋升、租约或恢复协议，只有普通测试不足以覆盖且错误代价较高时，再考虑形式化模型。

相关：[Agent Eval / Testing / Quality 学习清单](../topics/agent-eval-testing-quality.md) · [Agent Eval 实践路线](../../plans/agent-eval-project-roadmap.md)。

## Rating rationale

4.5/5：把成熟测试方法与 agent 自纠错、可委派范围联系起来，实施路径清楚，也说明了 hook 与形式化规格的边界。内容主要是工程经验，缺少受控实证，因此不将其强表述作为已证实的普遍结论。
