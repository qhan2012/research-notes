---
rating: 4.5
tags:
  - agent-harness
  - rsi
  - evaluation
  - verification
  - human-ai
---

# Copanion: Towards a Trustworthy Autonomous Research Agent

**Authors:** Xiaohe Bo, Ruifeng Hu, Jianxun Lian, Haotian Li, Ji Zhu, Hao Liao, Xu Chen  
**Published:** 2026-12-03 · arXiv v1  
**Source:** [Paper](https://arxiv.org/abs/2612.04936v1) · [Source record](source.md)

## TL;DR

值得借鉴的研究 agent 架构：把探索、经验复用、证据登记和人类纠偏结合起来。评估显示潜力，但应区分材料齐全、实际复现和科学正确性，也不能将任务内优化直接当作 harness 的递归自我改进。

## Key Insights

PIME 结合 Pareto 候选筛选、UCT 分支选择及历史 insight；证据 contract 登记实验材料，阶段推进同时检查结构完整性与任务完成情况。报告保留证据快照供人追问和干预，剩余时间进入模型上下文。来源：[§3、附录 A](https://arxiv.org/html/2612.04936v1)。

## Technical Details

| 证据 | 原文结果与范围 |
| --- | --- |
| 科研写作 | Scientist-Bench 仅选五题，LLM 评审总分 3.14→3.36；§4.1–4.2 |
| MLE-bench | 75 题，三次运行，获奖率 65.78%；排行榜基线模型与预算不同；§4.1–4.2 |
| Post-training | GPQA 50 题上 40%→50%，70 小时探索，评估分数用于迭代反馈；§4.2、附录 C |
| 证据审计 | 检查材料完整性，不代表已成功重跑；附录 D |
| 预算 | 时间限制为软约束；API 成本不含 GPU；附录 B–C |

来源：[论文正文与附录](https://arxiv.org/html/2612.04936v1)。本笔记未运行系统或复现实验。

## Critical Analysis

以下为阅读分析：

- **证据存在只是起点。** 有 checkpoint、输出和指标脚本，仍需验证它们属于同一版本、相同数据划分和真实运行。应逐层增加重算指标、重跑推理和训练复现。
- **反馈集不等于独立测试集。** 对少量题反复优化可能适应该评估集合；禁止直接用题目训练仍不足以消除选择偏差。需要未参与选择的测试集和重复运行。
- **系统比较不等于组件因果证明。** 模型、预算和搜索路径差异会混入收益；应在匹配预算下比较组件消融，而非仅解释排行榜名次。
- **LLM 评审不是科学有效性的最终裁决。** 五项研究任务覆盖面有限，论文表达改善也可能影响评分；需独立检查核心实验和方法贡献。
- **Self-improvement 的对象需要明确。** 改进推荐模型或 post-training 方法，不能直接证明研究 agent 的策略在跨任务后变强。后者需要固定任务分布与独立验证。
- **预算提示不是强制资源控制。** 对 GPU 作业仍需调度器管理时间、资源配额、取消及 checkpoint，不能仅靠提示要求按时结束。

## Takeaways

以下为 Groove 的建议，不是论文已验证的实现：

1. **先补证据记录。** 每条 claim 关联 candidate SHA、baseline、数据/shape、软件环境、预算、原始输出及指标计算版本。Verifier 从这些材料得出结论，Recorder 保存判断来源。
2. **分层验证。** 先检查 schema 与文件，再重算指标；对最终候选运行独立正确性和性能回归。明确标记“材料完整”“重算通过”“已复现”，避免合并成一个 PASS。
3. **为 insight 保存边界。** 记录假设、改动、正负结果、适用条件、反例和证据指针。Planner 使用经验时检查当前环境是否匹配；失败经验也进入检索。
4. **逐步引入多目标搜索。** 先保留吞吐、延迟、显存之间的非支配候选，再实验树搜索是否优于简单策略。正确性作为门槛，不用性能收益抵消错误。
5. **报告绑定快照。** 人类看到的结果、提出的纠偏及后续执行都引用明确版本；后续实验不得悄悄覆盖旧报告依据。
6. **分别验证优化与 RSI。** 测候选方法是否变好，也测更新后的 harness 是否在 held-out 任务上更高效；统计总 GPU 时间、API 成本和人工介入。

相关笔记：[HarnessTax](../harnesstax/summary.md) · [RL task factory](../rl-task-factory/summary.md) · [Verification](../claude-code-verification/summary.md)。

## Rating rationale

4.5/5：探索与证据管理结合得具体，具有可复用的工程参考价值。小规模科研评审、反馈集复用和不完全匹配的系统比较限制了效果解释；评分不表示自主研究已全面可信或 RSI 已得到证明。
