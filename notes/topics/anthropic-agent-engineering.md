# Anthropic Agent Engineering 阅读地图

本仓库的阅读顺序与实践建议，不是 Anthropic 官方课程，也不是对“20 篇教科书”清单的完整收录。以下均链接已收录笔记；本地图不单独评分。

## 按工程问题阅读

| 顺序 | 问题 | 笔记 | 建议产出（尚未实现） |
| --- | --- | --- | --- |
| 1 | 如何定义成功？ | [Demystifying evals](../demystifying-evals-for-ai-agents/summary.md) | 明确任务、grader、失败分类 |
| 2 | A/B 比较是否公平？ | [Infrastructure noise](../infrastructure-noise-agent-evals/summary.md) | 固定运行条件并做 A/A |
| 3 | 每一步需要哪些知识？ | [Context engineering](../effective-context-engineering/summary.md) | 记录实际注入的内容与版本 |
| 4 | 工具是否方便模型使用？ | [Writing tools](../writing-tools-for-agents/summary.md) | 比较接口、描述和输出形态 |
| 5 | 中间数据是否必须经过模型？ | [Code execution with MCP](../code-execution-with-mcp/summary.md) | 测量代码组合的总收益与代价 |
| 6 | 长任务如何推进与验证？ | [Harness design](../harness-design-long-running-apps/summary.md) | 在完整任务中验证局部改进 |
| 7 | 运行系统如何扩展？ | [Scaling Managed Agents](../scaling-managed-agents/summary.md) | 检查执行环境与调度边界 |

## Groove KB 更新的最小实践顺序

以下为本仓库综合设计，不是上述文章已验证的 Groove 实现。

1. 建立版本化任务集和环境 manifest，先用同一版本做 A/A。
2. 从同一 iteration 起点建立两个隔离分支，只替换 KB 版本；其余状态与资源策略一致。
3. 同时记录检索候选、实际注入文本、工具动作、结果、耗时与全部失败成本。新 KB 的内容变化和召回策略变化分开做实验。
4. 对局部改善的候选运行完整 loop，并使用未参与调优的任务判断是否保留。
5. 若考虑代码组合工具，单独做第二组实验，避免同时改变 KB、工具接口和执行机制。

具体实验设计、统计判断和上线边界见 [Agent Eval 项目实践路线](../../plans/agent-eval-project-roadmap.md)。

## 使用边界

- 阅读地图只是组织知识；实验有效性取决于真实任务和评测实现。
- 单步得分不能替代长期任务成功率；降低 token 也不能替代质量与总成本。
- 文中的 6 个百分点和 98.7% 分别属于不同原文的特定实验或场景，不能移植为 Groove 的预期收益。
- [发现入口](https://x.com/microcodor/status/2133728558946328654) 是第三方导航；本仓库直接引用原文，不把其包装标题当作官方课程声明。
