---
tags:
  - evaluation
  - agent-harness
  - strategy
  - rsi
rating: 4.5
---

# GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning

## TL;DR

GEPA（Genetic-Pareto）固定模型权重，用执行与评测反馈进化 prompt，再通过任务评分选择候选。它适合作为 Groove 策略优化的 baseline，但不能由论文标题推断其普遍优于 RL。[论文 v2](https://arxiv.org/html/2507.19457v2)

## Key Insights

论文 §3 / Algorithms 1–2：反思生成修改，实验判断修改；按实例保留互补候选，避免只沿平均分最高的单一路径搜索。先在训练小批次筛选，再在用于选择的 Pareto 集评估。该选择集参与优化，不是最终 test。

## Technical Details

### 论文机制与结果

论文 §3、§3.1、Appendix D.1 描述 reflective mutation、instance-wise Pareto selection 和可选 system-aware merge。实例最优候选集合还会剔除被支配者，再按覆盖实例数加权抽样；最终选择综合得分最好的候选，并非自动部署策略路由器。

§4 Table 1（Qwen3 8B）中，AIME-2025 的 GEPA 为 32.00，GRPO 为 38.00；GEPA+Merge 综合分 52.40，低于 GEPA 的 54.85。优势有条件，merge 不保证收益；rollout 数也不能直接当总费用。

### 当前实现边界

以下依据官方库与文档在访问时的内容，不代表原始论文覆盖了所有功能：

| 接口 | 用途 | Groove 接入含义 |
| --- | --- | --- |
| 独立 GEPA 库 | 优化命名文本组件 | 可以保留已有 runner |
| DSPy GEPA | 优化 DSPy program | 已用 DSPy 时更自然，无须为此整体迁移 |
| optimize_anything | 扩展到代码、配置等文本产物 | 仍需自建 evaluator 与执行隔离 |

[官方 README](https://github.com/gepa-ai/gepa) 将 prompt 优化和更广的文本产物优化分开介绍。代码可作为文本候选不代表能无适配地演化任意 harness。

[GEPAAdapter 文档](https://gepa.dev/api/core/GEPAAdapter/) 的主要边界：

- candidate 是组件名到文本的映射。
- evaluate 运行完整系统，返回逐任务输出、分数和按需采集的轨迹。
- make_reflective_dataset 将轨迹整理为组件输入、输出和反馈；优化器不自动理解任意日志对象。
- 分数用于选择，诊断文本用于提出修改；二者不能互相替代。

[DSPy 算法说明](https://dspy.ai/current/api/optimizers/GEPA/overview/) 描述小批次比较、验证集更新候选池及预算终止。实施时应固定包版本，不能默认文档 main 与已安装版本一致。

## Critical Analysis

以下为本笔记分析。

- 反思模型可能给出错误归因。应保留日志证据，不能把解释写得合理视为策略有效。
- Grader 缺陷会变成搜索目标的缺陷；最终验收应独立于候选修改权限。
- 反复查看 dev 会产生适配。按任务族或 repo 隔离 test，避免同题改写跨集合。
- 更强的 reflection model 也是资源投入。比较时同时核算任务运行、反思、验证与推理成本。
- 原始任务上的收益不能直接外推到数小时 GPU 调试，也不能自动认定跨模型迁移。
- 搜索多个策略与运行时检索多个策略是两个问题。后者需要单独评估 router。
- Prompt 优化可以是 RSI 的一个组件，但并不意味着优化器本身也在递归改进。

## Takeaways

### Groove 接入提案：先只优化 Planner strategy

以下是设计提案，未实现、未运行；不代表对 Groove 当前代码的审查。

先冻结模型、Executor、工具权限、环境与最终 grader，只开放一个字段：

```python
# 候选数据示意，不是可直接运行的 API 示例
candidate = {"planner_strategy": "..."}
```

将 GEPA 放在跨任务的外层优化循环。Groove 内层继续完成一次任务；外层比较不同策略在任务集合上的表现。一次任务内部自我纠错，不等同于已学到跨任务策略。

| Groove 概念 | 建议职责 |
| --- | --- |
| Runner | 在干净环境中注入候选并执行任务 |
| Verifier | 生成结果分数与诊断证据，保持独立 |
| Trace recorder | 记录输入、动作、工具结果和失败检查项 |
| GEPA adapter | 将记录转成适量、可追踪的反思材料 |
| Registry | 保存候选、父版本、评测配置与晋升状态 |

示例：NaN 调试中，agent 修改精度参数后只跑一次便宣布修复。反馈应指出“基线复现频率未知、重复测试仍失败”，而非未经证据就断言“根因是同步”。候选策略可以要求先建立基线、设计区分实验、再重复验证。是否采用它，由未见任务上的表现和费用决定。

### 最小对照实验

| 组别 | 做法 | 检验目的 |
| --- | --- | --- |
| A | 固定原始 strategy | 基础能力 |
| B | 同样反馈驱动的多轮反思，始终沿当前最佳候选修改 | 简单反思 baseline |
| C | GEPA 的候选搜索与选择，先关闭 merge | 候选多样性的额外收益 |
| D（后续） | 在 C 上开启 merge | 单独测合并的价值 |

B、C 使用相同任务划分、reflection model、可修改字段与预算。除总结果外，绘制预算—性能关系；必要时分别按 rollout 与总费用对齐，以免一种预算掩盖另一种开销。

推荐流程：

1. 先用少量可重置、能快速验证的任务检查 adapter、grader 与轨迹质量。
2. 按任务族划分 train/dev/test，记录每个候选接触过的任务。最终 test 的轨迹不得反馈给候选生成、检索或资产写回。
3. 用短任务初筛候选，再复核完整任务。周期性检查短任务排序是否能预测长任务表现。
4. 验收报告逐任务成功率、重复运行稳定性、错误宣告成功、运行成本和人工介入。小样本结论只作探索，不宣称显著提升。
5. 未达到预先约定的正确性和成本条件时保留旧版本；晋升记录要能回滚。

第一阶段的问题是：在预算相同、反馈相同的条件下，GEPA 是否比简单反思学到更可迁移的策略？确认后再扩大到 Executor、Skill 或 harness 代码；暂不同时修改评分器。

相关笔记：[Public evals](../public-evals/summary.md)、[Eval hillclimbing](../automating-eval-design-and-hillclimbing/summary.md)、[Knowledge infrastructure](../company-knowledge-infrastructure/summary.md)。

## 2026-12-26 补读：GEPA 中文推演与工程修正

[一文读懂 Agent RSI（Harness 自进化）](https://x.com/i/article/2136869084155572224)（我喜欢秋天 / @FishWoWaterA）将 GEPA、A-MEM、AFlow、AlphaEvolve、DGM、Hyperagents 按可修改对象组织成六类，并给出教学轨迹与工程清单。补充阅读价值 **4.0/5**：机制解释具体、构造示例有标注、承认成本与泛化边界；不是新的算法或复现实验，不单独索引。

### 与原论文核对的内容

- Algorithms 1–2 的单模块变异、小批次筛选、逐样本最优候选与支配剪枝、按领先样本数采样，主要描述一致。
- Table 1 的 IFBench：最佳 prompt 在 678 次 rollout 时找到，完整 GEPA 优化预算为 3,593 次，GRPO 为 24,000 次。“约 35 倍”采用前一种口径，不是完整训练／推理费用比。
- Qwen3-8B 的 GEPA+Merge 综合分低于 GEPA；合并必须重测。该结果本身不能确定退化的因果机制。

### 收录时保留的修正

1. 六类是教学分类，不是严格继承关系、互斥集合或收益递增阶梯。当前 GEPA 实现也支持代码等文本候选；扩大修改范围不保证更好的收益或更难的验证，具体取决于性质与 oracle。
2. 文中 §6.2 建议按“候选在隐藏测试集上的表现调整分配”，与测试隔离原则冲突。预算和搜索策略在 dev 上调整；locked test 仅在配置冻结后使用。查看结果并据此修改后，应把该批数据视为已消耗的开发信息。
3. 单模块修改减少同时变化的因素，不自动完成因果归因。模型采样、外部数据、检索和环境仍需配对控制；重复试验保留任务层聚合。
4. 多维指标能降低部分投机空间，但不是防 reward hacking 的充分条件；仍需独立 oracle、评分器权限隔离和明确失败处理。
5. 任务表现提升与优化器改进能力提升分别验证。后者须在同目标、同任务与预算下比较新旧 improver，不能只观察 solver 得分。

落地继续采用本页既有 A/B/C（固定策略、贪心反思、GEPA）对照，不同时改变 grader。单 iteration 只用于预筛，完整 loop 与封存任务负责验收。具体补充见 [实践路线 §15](../../plans/agent-eval-project-roadmap.md#15-大任务委派与候选晋升契约)。

## Rating rationale

4.5/5：有具体算法、公开实现和任务对照，能作为反思式策略优化的实用 baseline。扣分在于结果依赖任务、模型、反馈与预算，复杂 harness 上仍需工程适配和独立验证。评分是长期参考价值判断，不是对 Groove 实验效果的预测。
