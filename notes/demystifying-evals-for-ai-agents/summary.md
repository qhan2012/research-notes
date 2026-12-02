---
rating: 5.0
tags:
  - evaluation
  - verification
  - agent-harness
---

# Demystifying evals for AI agents

**Author / publisher:** Anthropic Engineering  
**Published:** 2026-01-09  
**Source:** [Official article](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · [Source record](source.md)

## TL;DR
Agent Eval 评价模型与 Harness 的组合，不能只评分最终回答。应检查实际环境结果，用不同类型的 Grader 测量质量与可靠性，并持续运行回归评测。

## Key Insights
| 概念 | 含义 |
| --- | --- |
| Task / Trial | 测试定义 / 一次运行 |
| Grader | 评分逻辑 |
| Transcript | 执行轨迹 |
| Outcome | 最终环境状态 |

Capability Eval 测新能力，Regression Eval 防止已掌握能力下降。优先代码检查，其次按需使用 LLM rubric，并用专家校准。

## Technical Details
- pass@k 表示 k 次中至少一次成功；pass^k 表示 k 次全部成功。
- 原文建议从 20–50 个真实失败任务起步，准备参考解，独立初始化各 Trial，兼顾应该与不应该触发某行为的案例。
- 评分以可接受结果为主，避免将某一工具路径强制当作唯一正确解。来源：*How to evaluate AI agents*、*Going from zero to one*。

若固定单任务成功概率 p 且试验独立，理论 pass@k = 1 − (1 − p)^k，pass^k = p^k。这是公式推导所需假设；不同任务的概率通常不相同，不能直接代入全局平均概率。

## Critical Analysis
- Deterministic Grader 也可能有漏洞或覆盖不足；测试设计错误可导致误判。
- LLM Judge 的偏差与生成者可能相关；一致的分数不是独立正确性的证明。
- Agent 会改变环境，因此缓存、残留文件、Git 历史、共享资源都可能影响独立性。
- 对高成本实验，应同时看成功率、时间、成本和结果质量。仅报告 pass@k 容易隐藏重试开销。

## Takeaways
- groove 的 Eval 建议分三层：低成本可执行检查、任务级 E2E、跨任务 held-out 学习收益；后两层不能由前一层替代。
- GPU 优化示例：先验证数值正确性，再以固定 workload 测吞吐与延迟，最后检查多 shape、多配置回归。
- 评估 RSI 更新时冻结基线及评分规则，对相同任务分配相同资源预算；同时记录失败案例与负迁移。
- 上述 groove 设计是本笔记延伸，不是 Anthropic 对 GPU 优化的实测。

## Rating rationale

5.0/5：系统化、可操作且长期适用的 Agent Eval 基础方法，适合作为工程设计与评测的常备参考。
