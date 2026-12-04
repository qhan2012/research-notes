---
tags:
  - memory
  - learning
  - evaluation
  - rsi
rating: 4.5
---

# Learning to Learn Experiential Knowledge

## TL;DR

NoteTaker 冻结任务模型，训练负责更新持久笔记的模型；先做教师监督 SFT，再按后续任务奖励做 RL。重点是学习经验写入策略，而不只是设计记忆存储结构。[原文 §3](https://arxiv.org/html/2612.06319v1#S3)

## Key Insights

写出的知识是否有价值，应由未来使用效果判断。论文将一次更新的信用限定到其后的任务，并按相同任务位置比较 rollout，减少任务难度差异对训练信号的干扰；这不是对每条知识的独立因果验证。[§3.3](https://arxiv.org/html/2612.06319v1#S3.S3)

## Technical Details

- 输入是旧 notebook 与刚结束的任务轨迹，输出是重写后的 notebook。
- 教师更新用于 SFT 初始化；RL 使用短序列，任务 solver 保持冻结。
- 每条评估流包含 40 个任务，并非总计只有 40 条任务流。
- 使用 Qwen3.5-9B solver 时，训练后的 9B notebook 模型使平均 held-out 成功率从 33.6% 到 53.8%。这是特定组合与任务分布下的结果。
- 不同 benchmark 和 notebook 模型规模分别训练，不能把主结果理解为单个通用 writer 已覆盖任意环境。

来源：[§3–5，尤其 §4.1、§4.3](https://arxiv.org/html/2612.06319v1)。

## Critical Analysis

以下为本笔记分析。

“会使用知识”与“会产生知识”应分别评估。将强模型生成的总结交给弱 solver，是值得测试的系统分工，但不应默认节省总成本：数据收集、教师推理、训练与后续读取都需要计费。

Groove 的 KB、strategy、skill 是资产组织方式；NoteTaker 提供的是写入者优化目标。两者可以结合，但论文并未验证这套三分结构。也不能从任务成功率提高推断 writer 会越来越擅长修改自身训练算法。

测试协议要区分两件事：部署阶段允许在任务流内更新记忆；离线开发时却不能利用最终验收流反复调 prompt、选 checkpoint。前者是能力定义，后者会使验收数据参与优化。

## Takeaways

### Groove 实验提案（未实现、未运行）

先固定 solver、工具、任务顺序与每次执行预算，比较：

| 组别 | 写入方式 | 要回答的问题 |
| --- | --- | --- |
| A | 无持久记忆 | 原始表现 |
| B | 固定 prompt 总结 | 普通写入有无收益 |
| C | 固定 prompt 抽象规则，记录适用条件和反例 | 结构化经验是否更可迁移 |
| D | GEPA 优化 writer prompt | 不训练权重时是否足够 |
| E（后续） | SFT/RL writer | 训练写入者是否值得投入 |

D、E 都必须在独立开发任务上优化。为区分生成和使用，另做“固定 notebook、更换 solver”和“固定 solver、更换 writer”的交叉实验。

每条经验建议保存来源轨迹、适用前提、反例和版本。报告后续任务收益、原本成功却变失败的比例、读取 token、写入费用与重复运行差异。GPU 调试任务先用可重置的短 reproducer 探索，再验证迁移到长任务。

相关笔记：[GEPA](../gepa/summary.md)、[Memory evolution failure modes](../memory-evolution-failure-modes/summary.md)。

## Rating rationale

4.5/5：将经验写入变成可训练、可用后续任务检验的问题，具有较强参考价值。任务分布、专门训练和总成本限制了直接外推；评分不代表已复现，也不预测 Groove 的收益。
