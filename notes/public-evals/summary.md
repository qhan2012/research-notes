---
tags:
  - evaluation
  - verification
  - agent-harness
rating: 4.5
---

# Lessons from 12 Evals: Where They Break and What to Measure Instead

## TL;DR

Eugene Yan 拆解公开 agent evals，提醒读者同时检查任务、grader 和 harness。读榜单之外，应在自己的工作流中验证可靠性。[原文](https://eugeneyan.com/writing/public-evals)

## Key Insights

原文观点（见原文 Patterns、Gaps、Hot takes）：

- Grader 会误杀正确结果，也会放过错误结果。
- 平均成功率不能替代重复执行的可靠性。
- 分数反映 model–harness 组合。
- 完整规格下的执行能力，不等于模糊需求下的判断和多轮协作能力。
- 成本应考虑人的审核与返工。

## Technical Details

原文比较 instruction、environment、grader、reference，以及 all-pass 与 partial credit 的取舍。其审计案例来自不同 benchmark 版本和外部报告，不是统一条件下重跑全部实验。

可靠性指标 pass^k 要求同一任务的 k 次尝试全部通过；pass@k 关注至少一次成功。指标来源另见 [τ-bench](https://arxiv.org/abs/2406.12045)。

## Critical Analysis

文章的长期价值是提供评测审查视角。它不是一套已经验证的通用训练方案；作者在 Hot takes 中也承认部分判断带有主观性。不能将被审计样本的缺陷比例外推到所有 benchmark。

## Takeaways

以下是本笔记对 Groove 的设计建议，尚未实现或验证，并非原文结论。

- 给 Verifier 建立已知正确、已知错误、等价实现三类测试样本。
- Recorder 分开记录 agent、environment、grader 错误；未确认的失败不得直接沉淀为策略禁忌。
- 固定模型、任务、grader、harness、资产版本与预算，比较更新前后的变化。
- 新策略通过保留任务验证后再晋升；同时检查成功率、稳定性、成本和人工介入。
- GPU 调优任务增加方向判断检查：是否有证据定位瓶颈，实验是否排除候选假设，而不只看最终 speedup。

### 将 benchmark 用于模型 RL 或 harness RSI

这是针对本次讨论的实施提案；方法链接用于说明现有工具能力，不表示这些工具已在 Groove 上测试。

| 路线 | 修改对象 | 可复用方法 | 主要前提 |
| --- | --- | --- | --- |
| 模型 RL | 模型权重 | RLVR + GRPO；先用合格轨迹做 SFT 作为起点 | 可训练权重、可重置环境、可信 reward、足够 rollout |
| Harness 优化 | prompt、策略文本、示例 | GEPA 的 trace-feedback-reflection-search | 明确候选表示、反馈与独立验证集 |
| Harness 代码演化 | 工具包装、上下文管理、编排代码 | 候选生成、沙箱评估、淘汰与回滚 | 工程改造较大，不等于直接调用 prompt optimizer |

成熟组件：[TRL GRPOTrainer](https://huggingface.co/docs/trl/main/grpo_trainer) 支持自定义 reward；[GEPA](https://dspy.ai/api/optimizers/GEPA/overview/) 提供基于轨迹反馈的 prompt 优化；[Verifiers](https://github.com/PrimeIntellect-ai/verifiers) 提供训练与评估环境抽象。main 文档与稳定发行版可能不同，实施时应固定版本。这里没有新增独立文章条目。

建议流程：

1. 先审计使用许可、环境可重置性、grader 和运行费用。公开可见不代表允许训练；按具体数据许可与 benchmark 规则处理。
2. 按 repo、任务族或问题来源隔离 train/dev/test；同一道题的改写不能跨集合。优先使用官方训练划分。没有训练集时，另建任务族；若拿公开题训练，须披露，且不能再把这些题的成绩当独立泛化证据。
3. 先冻结模型和 grader，只让 Groove 更新一个受限策略字段。用训练轨迹提出候选，在 dev 上选择，在最终 test 上一次性验收；test 不参与检索、反思或资产生成。
4. 采用短任务初筛、较长任务复核、最终多次运行的预算分层；定期用完整任务检查短任务是否仍有代表性。
5. 再冻结 harness 做模型训练。对同一训练任务采样多条轨迹，用外部执行结果打分，GRPO 更新权重；工具输出不作为模型生成目标训练。若全组失败、奖励没有差异，先用更简单任务或经验证的示范建立课程。
6. 成本优化建立在正确性门槛之上，避免奖励“快速放弃”。训练中的中间奖励只能是代理指标，最终验收仍检查完整结果。
7. 用四组消融区分贡献：原模型/原 harness、新模型/原 harness、原模型/新 harness、新模型/新 harness。固定工具权限与预算，同时报告训练费用和推理费用。

起步建议：优先实现 GEPA 风格的 strategy/prompt 优化，验证是否能迁移到未见任务，再扩展到代码演化和模型 RL。一次昂贵长任务的提高不足以证明可复用能力提升。

相关笔记：[Agent evals](../demystifying-evals-for-ai-agents/summary.md)、[Eval hillclimbing](../automating-eval-design-and-hillclimbing/summary.md)、[Judge bias](../calm-judge-bias/summary.md)。

## Rating rationale

4.5/5：跨评测的批判性整理很有复用价值，能指导 grader 审计和实验设计；证据来自异质案例，部分主张属于观点，不能替代受控实验。评分是阅读价值判断，不是实验结果。
