---
tags:
  - evaluation
  - agent-harness
  - verification
  - observability
rating: 4.0
---

# Designing an Agent You Can Evaluate: Architecture, Eval Levels, Stability, and Guardrails

## TL;DR

Sergii Makarevych 的文章与 agent-evals 仓库展示如何为 agent 留出分层测试接口。最可复用的是模型注入、隔离的副作用记录、独立单步调用与负对照；稳定性指标和 compare CLI 需要修正后才能用作严肃发布门禁。[文章](https://x.com/i/article/2136347405394366464) · [仓库](https://github.com/sermakarevich/agent-evals)

## Key Insights

- 产品 agent 与通用 eval 引擎分离，通过 AgentSpec 的 run_tool、run_node、run_turns 回调连接。
- 模型可注入，工具与 ledger 按运行创建；prompt 版本和步数上限显式记录。
- 使用脚本坏模型检查 grader 是否真的会拒绝“没行动却声称成功”、重复调用、违反前置条件等行为。
- 结果、轨迹和副作用分别检查，避免把语言自述等同实际完成。

## Technical Details

| Target | 检查对象 | 解释边界 |
| --- | --- | --- |
| one_tool | 工具与 fixture | 局部规则，不覆盖模型决策 |
| one_node | 一个模型决策 | 不等同恢复环境后执行完整 iteration |
| full_turn | 一个 ReAct turn | 不自动覆盖后续用户交互 |
| multi_turn | 共享历史的多轮执行 | 需同时检查重复动作与约束变化 |
| saved_trajectory | 保存轨迹的重新评分 | 不重新执行 agent，不证明新 KB 的效果 |

静态审查发现：

- reporting/stability.py 将 pass_pow_k 计算为观测成功比例的 k 次方，同时另存实际 all-pass 比例。
- reporting/compare.py 只有从 passed 变成非 passed 才标 REGRESSION；删除用例是 REMOVED，两边都通过但分数下降不单独阻断。
- agent/agent.py 除最后一步不绑定工具外，路由还会在达到 max_steps 时返回 END。循环停止应归因于这个控制逻辑，不能只依赖模型不再调用工具。
- saved_trajectory.py 读取轨迹并接受外部传入的 side_effects；不是重新查询业务系统验证副作用。

## Critical Analysis

以下是本库分析，不是作者已完成的修复：

1. 以三次运行的成功率估计未来连续成功概率，依赖独立同分布假设且不确定性很大。区分经验 all-pass、plug-in 估计与置信区间；不同重复次数不能混成同一个 k 比较。
2. 旧轨迹重复评分测的是 grader 重复性，不是 agent 稳定性。LLM judge 仍有调用费用；工具测试也可能消耗环境资源。
3. 工具序列相同不等于正确。只对必要前置条件和禁止动作施加强约束，允许合理替代路径。
4. compare 需要额外校验任务覆盖、grader 与配置版本；缺失用例和评分错误不能静默通过。随机质量回归应按配对差异及不确定性判断。
5. 负对照还需正常对照以检测误拒；九个脚本案例不是安全完备性证明。移除工具仅在不存在其他访问路径时限制该能力。
6. max_steps 限制模型轮数，不保证单次工具调用会及时返回；生产环境仍需超时、取消和外部副作用管理。

## Takeaways

对 Groove，先实现工具测试、决策点测试和可执行 snapshot runner 的明确边界；不要为了接入而迁移整个框架。把坏候选与好候选 fixture 纳入 grader 验收，分别测试缺失证据、虚假完成、重复动作与无效权限。

实施建议见 [实践路线](../../plans/agent-eval-project-roadmap.md)。本次仅阅读和静态检查，未安装依赖、运行仓库测试或验证真实模型效果。

## Rating rationale

4.0/5：接口与代码可检查，负对照和分层测试很有实践价值；统计口径、回归门禁与生产状态验证仍需完善，不能作为开箱即用的可靠性证明。
