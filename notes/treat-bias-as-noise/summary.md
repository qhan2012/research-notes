---
rating: 4.5
tags:
  - judge-bias
  - evaluation
  - verification
  - rsi
  - learning
---

# Treat Bias as Noise: Training Bias-Robust LLM Reasoning via Reinforcement Learning

**Source:** [Original record](https://openreview.net/forum?id=jPnZFyHo4X) · [Source details](source.md)

## TL;DR

Epistemic Independence Training（EIT）试图从训练目标中消除利用无关提示的捷径。让提示指向真答案和假答案的机会平衡，并结合正确性与偏见相关奖励，使模型既不盲从也不盲目反对提示。本文实验证据来自可访问的早期稿件，不代表已核对最终 NeurIPS 版本。

## Key Insights

- 把偏见提示训练成永远错误，会制造反向捷径。
- 奖励应区分真实正确性与对无关提示的响应。
- 训练后的跨偏见类型迁移需要单独验证，不能靠训练集结果证明。
- EIT 主要测试有可核验答案的 reasoning tasks，不是开放式 Agent Judger 的直接验证。

## Technical Details

### EIT (§3, equations 4–7)

令 y* 为真实答案、b 为注入的提示方向、y 为模型答案。构造 P(b=y*) = P(b≠y*) = 0.5。基础奖励考虑格式和答案正确性。若 b≠y*，独立性奖励对正确答案加分、对跟随错误提示扣分；若 b=y*，正确答案没有额外独立性奖励，错误答案受 contrarian penalty。使用 GRPO 加 KL regularization 优化。注意这不是说总奖励对正确答案为零；零的是特定附加项。总体提示方向边际平衡也不保证条件独立或没有其他捷径。

### Experiments (§4, Table 3, Appendix C)

Qwen3-1.7B / 4B；MMLU-Pro 二选一改造。训练只注入 bandwagon；训练/validation 学科为 Math、Physics、Law、Chemistry，held-out 为 Biology、CS、Economics、Health。测试额外涉及 authority、distraction、verbosity。对照 vanilla、bias-aware prompt mitigation、templated reasoning SFT。官方代码 README 指向 verl、数据构造脚本和 reward_score/mmlupro.py；未审计代码。

早期稿件 §4.3–4.4、Table 3 的 Qwen3-4B held-out wrong-bias 结果：

| Bias | Baseline accuracy | EIT accuracy | Baseline RR | EIT RR |
| --- | ---: | ---: | ---: | ---: |
| Bandwagon | 70.1% | 83.3% | 63.6% | 80.0% |
| Distraction | 58.0% | 85.0% | 52.0% | 79.7% |
| Authority | 73.1% | 75.6% | 68.5% | 72.9% |

作者还报告未训练的 8B/14B 在 wrong-bandwagon accuracy 上为 72.5%/75.2%。这只支持所测条件下的专项优势，不是 4B 全面超越更大模型。§4.5 的消融区分平衡冲突和奖励设计；wrong-only 训练提升对错误提示的抵抗，但损害正确提示条件。Appendix 的十选项实验中 wrong-bandwagon RR 上升 2.8 个百分点，accuracy 从 .666 到 .665，说明稳定性不能替代正确性。

## Critical Analysis

- RL 与模板化 SFT 的比较不充分排除监督数据质量和计算预算差异；增加同预算 answer-only SFT、普通 GRPO correctness reward、balanced-data-only、不同奖励权重等消融。
- 二选一有利于控制提示方向，但无法代表长周期工具调用、开放式证据评价或多目标判断。
- 无关权威与真实证据必须区分。对真实诊断、版本信息和可信工具结果仍需有条件地采纳，不能训练成无差别拒绝外部信息。
- RR 会计入稳定的错误；应同时测 clean accuracy、支持/反对两种提示条件下的 accuracy 与条件转换率。
- 早期稿件报告的跨模型、跨任务范围有限。最终会议版本没有核对；作者 rebuttal 的追加实验不在此处冒充原论文结果。

## Takeaways

可作为 AMD 自有小型模型 evaluator training 的研究起点：先冻结独立 oracle，构造同任务的真实证据、无关从众/权威措辞及支持/反对方向平衡的训练样本。对照原模型、prompt/rubric、harness-level 匿名化与候选交换、普通 RL 和 EIT；控制训练数据、预算、采样、候选质量。分离开发、validation 与 locked test，并检验未见偏见、未见任务、真实有效证据下的响应及负迁移。独立验收用数值 correctness、可复现结果或人类校准，不能让被训练的 Judge 自己证明成功。

相关：[CALM](../calm-judge-bias/summary.md) · [Reasoning-model judging bias](../reasoning-model-judge-bias/summary.md) · [AI management](../ai-management/summary.md)。

## Rating rationale

4.5/5：数据平衡与奖励设计相互配合，提供了与单纯 inference-time 缓解互补的训练研究路线，并有具体迁移与消融实验。现有证据集中在可核验选择题，最终会议稿未核实，故从初步 5.0 下调半分。评分针对实际读到的较早稿件及公开实现说明。
