---
tags:
  - agent-harness
  - context-engineering
  - verification
  - security
rating: 4.0
---

# How to Build Agents That Scale

## TL;DR

Khalid Alshammari 提出以版本化 workspace 组织数据、领域说明、skill 和确定性检查，由较小的 read / write / bash harness 按需使用。它适合作为企业 agent 的架构参考；配套 revenue-ops 示例展示文件与规则组织，未证明该架构普遍优于工作流，也未证明自主学习收益。[原文](https://x.com/i/article/2130150465413206016)

## Key Insights

- 数据原件保存在文件中，模型按需读取和执行计算，减少长上下文中手工汇总造成的信息损失。
- INDEX、领域 caveat、操作 skill、检查程序各有职责；新增业务任务可以复用 workspace，而不必新增完整 agent。
- 学到的规则作为版本化变更，经实验和审核晋升；运行时临时产物不直接变为正式知识。
- 最小工具表面不等于最小可信系统。沙箱、身份绑定、外部访问控制和持久化协议仍需要工程实现。

## Technical Details

原文 §II 的示例目录包含 data、skills、checks、tools、evals。§IV–V 把不可信执行放在隔离空间，权限在外部控制面及 policy tunnel 判定；§VI 指出多个业务 workspace 的语义漂移，提出共享的版本化 ontology。这是架构建议，配套小仓库并未实现整套企业平台。

2026-12-26 静态检查 [配套仓库](https://github.com/Kastarter/revenue-ops-agent)：

| 文件／变更 | 实际检查到的行为 | 可支持的结论 |
| --- | --- | --- |
| checks/reconcile.py | 按整数 cents 求和，排除 void 与 TEST-，拒绝未知类型，检查逐账户与总额偏差 | 可执行的局部业务规则，不是完整业务真值 |
| evals/run_evals.py | 两组 CSV fixture 调用 reconcile.py，根据退出码判定 | 检查脚本回归；没有运行 agent、检查其报告或检索行为 |
| PR #1 | 允许 chargeback 类型，并在 billing.md 增加相应说明 | 同时改变领域说明与检查器；不能据此单独证明 agent 学会泛化 |
| tools 的定位 | README 描述本地示例为复制 fixture | 企业 policy tunnel 是后续集成设计，不能视为示例已具备的能力 |

[PR #1](https://github.com/Kastarter/revenue-ops-agent/pull/1) 的改动可读，但本次未运行代码或确认作者描述的无人值守生成过程。

## Critical Analysis

以下是我们的分析：

- “退出码为零”表示程序接受了输入，不代表程序实现了正确的业务规则。测试检查器本身时，必须有独立预期结果和已知错误 fixture。
- 文中不同公司的性能案例不能直接归因于 workspace 模式；本次没有逐项复核引用案例，不将其百分比作为本条效果证据。
- 只有 read/write/bash 的设计把复杂度转移到环境和脚本；固定流程、事务、权限与低延迟单步查询仍可能适合 typed tools 或确定性代码。
- 共享 ontology 能统一定义，但错误定义也会一致传播。它仍需业务责任人、版本兼容和独立验收。
- 不应让同一候选通过修改自己的 grader 获得晋升。业务规则确实变化时，先独立审定新 oracle，再在同一 oracle 下比较候选与基线。
- 文件级回滚不能撤销已经发生的业务写入；外部副作用继续需要幂等、unknown 协调和补偿设计。

## Takeaways

对 Groove 的建议，尚未实现：

1. 给 KB / strategy / skill 设置明确入口和版本，按需加载；保留原始数据及证据引用。
2. 区分可修改的解题资产、临时工作状态、受保护的 acceptance oracle。
3. 将夜间维护结果作为候选；同时记录父版本、失败案例、改动、验收结果和全部成本。
4. 对比有无领域说明、可选自检与外部强制验收；每组真正执行 agent 并检查最终产物，不能只运行检查脚本。
5. 在 [实践路线](../../plans/agent-eval-project-roadmap.md) 的 snapshot 配对与完整 loop 验证框架中测试，不预设文件式设计一定胜出。

## Rating rationale

4.0/5：workspace 组织、信任边界与跨业务一致性问题讲得具体，有可检查的小型代码示例。扣分在于效果比较缺少统一实验，示例 eval 覆盖有限，企业隔离与学习闭环主要仍是设计说明。
