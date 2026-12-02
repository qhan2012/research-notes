---
rating: 4.5
tags:
  - evaluation
  - skills
  - tools
  - context-engineering
---

# How we do agent evals at Together AI

**Authors:** Hassan El Mghari, Sam Barrowclough, Zain Hasan, Mo King  
**Published:** 2026-11-16  
**Source:** [Official article](https://www.together.ai/blog/how-we-do-agent-evals-at-together-ai) · [Source record](source.md)

## TL;DR
Together AI 将 Agent Experience (AX) 当作可测量的产品属性：用真实任务比较不同指导方式，分析失败轨迹，再修改文档、Skill 和接口。重要的不只是成功率，还包括 Agent 为克服障碍付出的成本。

## Key Insights
- 同一平台的使用难度因模型和指导方式而异；强模型可能掩盖接口缺陷。
- Skill 合并不是天然的优化，过量指导、错误示例和过时知识都会产生负收益。
- 成功轨迹也值得分析，Agent 的绕行和重试可能暴露产品问题。

## Technical Details
### 实验设计
以真实用户任务为输入，比较 baseline（默认工具）、文档 MCP、Skill 三组；使用多个模型及重复试验。隔离运行环境，保存会话和 API 记录，使用 LLM Judge 区分 Pass、Incomplete 和 Fail。9 月 30 日的评测为 192/215 次通过。

### Skill 迭代的观测结果

| 配置 | Pass rate | 平均耗时 | 平均成本 |
| --- | ---: | ---: | ---: |
| 原始 14 个 Skills | 90.3% | 11.6 min | $0.431 |
| 统一 Skill V1 | 75.0% | 10.2 min | $0.898 |
| 统一 Skill V2 | 97.2% (70/72) | 9.3 min | $0.433 |

数据来自原文 Skill 合并案例的图表。团队通过轨迹发现了过大的路由说明、失效产品信息和错误代码示例，随后缩短入口、按需读取参考资料、更新信息并增加示例运行检查。

## Critical Analysis
- 跨月份比较更换了模型、任务和平台版本，不能据此估计 Skill 单独带来的因果效应。
- 同一任务的多次运行并非多个独立任务；72 次运行的结果不能直接推广到任意用户任务。
- LLM Judge 可能误判，尤其当轨迹不含完整证据时。对关键要求应补充确定性检查。
- 多个改动同时发生，因此无法从 V1/V2 差距确定每项修改的贡献。
- 本案例是以人工诊断和维护为主的反馈循环，不等于系统已实现跨任务自主 RSI。

## Takeaways
以下是面向 groove 的延伸建议，而非原文实测：
- 对 Skill、Strategy 和 KB 分别进行 ablation，冻结模型、任务、预算、环境及评分规则。
- 用独立开发任务诊断失败；保留 held-out 任务验证更新的泛化收益，并检测负迁移。
- 区分未检索、未应用、错误应用、环境故障等失败类型，不要把所有失败都归于 Skill。
- 以版本化资产和评测结果作为晋升门槛，同时记录成本、延迟及约束违规。
- 结合 [Demystifying evals](../demystifying-evals-for-ai-agents/summary.md) 和 [Hurdle](../hurdle-agent-eval-framework/summary.md) 阅读。

## Rating rationale

4.5/5：有失败轨迹诊断与 Skill 改进的对照数据；多项修改及任务分布限制因果归因。
