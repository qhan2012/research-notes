---
rating: 4.0
tags:
  - evaluation
  - agent-harness
  - skills
  - verification
  - security
---

# Introducing Hurdle: Run agent evals on your API, skills, and docs

**Authors:** Mo King, Sam Barrowclough, Hassan El Mghari  
**Published:** 2026-11-25  
**Source:** [Official article](https://www.together.ai/blog/introducing-hurdle-run-agent-evals-on-your-api-skills-and-docs) · [Source record](source.md)

## TL;DR
Hurdle 是面向 Claude Code 和 Codex 的开源 npm 评测框架，通过任务矩阵、独立运行、证据收集与评分比较 Agent 配置。它适合验证文档、工具和 Skill 是否真正改善任务表现。

## Key Insights
- 将初始 Context/Skill/MCP 作为可控实验条件，而不是把效果默认归因于模型。
- 运行时的 Guard 和运行结束后的 Grader 职责不同。
- 记录轨迹和真实产物，便于调查失败，而不仅展示最终分数。

## Technical Details
| Abstraction | Responsibility |
| --- | --- |
| Task | 用户任务输入及相关文件 |
| Suite | 组合任务、Agent/Model、条件和重复次数 |
| Code Check | 程序化检查文件、结果或已捕获的请求 |
| Guard | 拦截禁止的 API 请求，并将尝试计入失败 |
| Judge | 按 rubric 评价已记录会话 |

原文示例对两种模型、两个 Skill 条件分别运行 15 次，共 60 次；Hybrid verdict 要求代码检查和 Judge 都通过。

Local mode 适用于受信任任务，但不是安全 Sandbox，不能使用请求级 Guard/Check。Sandbox mode 通过 Together Sandbox 隔离环境，并由本地 Guardian 代理网络请求与注入凭据。限制 API 权限仍需专用低余额密钥和显式 Guard。

项目：[togethercomputer/hurdle](https://github.com/togethercomputer/hurdle)（MIT）。截至访问日，README 说明支持本地运行和 Together Sandbox，结果可以在 viewer 中查看。

## Critical Analysis
- Hybrid verdict 仍依赖正确的程序检查和 Judge，不能保证评分覆盖用户真实意图。
- 代理能阻止被规则覆盖的请求，但不代表自动实现所有业务约束。Sandbox 默认并不禁止全部危险 API 操作。
- 多次运行成本按任务矩阵增长；昂贵的 GPU 实验不能单靠自动化框架解决。
- 当前公开文档主要围绕 Claude Code/Codex，未验证可直接接入 groove 的自定义 backend。
- 这是 Eval Infrastructure，不是自主更新策略或资产的 RSI Framework。

## Takeaways
以下为本笔记的工程建议：
- groove 可先复用 Task × Backend × Condition × Repeat 的实验接口，将 Skill/KB/Strategy 作为可独立替换的条件。
- 将 Objective Check、Semantic Judge 和 Runtime Guard 分成三个明确接口；验证器不得自行放宽固定成功标准。
- 针对 GPU 优化设计低成本代理检查、完整性能评测及 held-out 复验，分别记录资源成本和置信程度。
- 资产更新后应使用冻结的基线评测，而不是仅凭同一训练任务上的改善晋升。
- 结合 [Together AI 的 Skill 迭代案例](../together-ai-agent-evals/summary.md) 阅读：前者提供实证动机，本篇提供工具机制。

## Rating rationale

4.0/5：可用的开源评测实现与明确的 Guard/Check/Judge 分工；尚未独立测试其适用范围。
