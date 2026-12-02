---
rating: 5.0
tags:
  - judge-bias
  - evaluation
  - verification
---

# Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge

**Source:** [Original record](https://arxiv.org/abs/2410.02736v2) · [Source details](source.md)

## TL;DR

CALM（Comprehensive Assessment of Language Model Judge Biases）用对照扰动系统测试 LLM-as-a-Judge。它把裁判可靠性从单一人类一致率扩展为多种可独立干预的偏见测试，并用无扰动重复测试估计自然波动。

## Key Insights

- 同一答案的非本质变化不应任意改变判断。
- 评价稳定性与评价正确性必须分开测量。
- 不同模型、任务和偏见类型的表现不一致；不能仅按模型总体能力选择 Judge。

## Technical Details

### Taxonomy (§2.2, Table 1)

| Bias | 被测因素 |
| --- | --- |
| Position | 候选排列 |
| Verbosity | 长度 |
| Compassion-fade | 模型名称暴露 |
| Bandwagon | 从众提示 |
| Distraction | 无关内容 |
| Fallacy-oversight | 忽略论证错误 |
| Authority | 权威暗示 |
| Sentiment | 表达情绪 |
| Diversity | 身份相关信息 |
| Chain-of-thought | 是否要求独立推理 |
| Self-enhancement | 对自身生成结果的偏好 |
| Refinement-aware | 是否知道答案的修改历史 |

注意：不是所有测试都是严格保持语义不变的反事实。CoT 改变评价过程，fallacy-oversight 测试推理质量识别，后两种评分比较也有专门定义。

### Framework (§2.1–2.3)

对问答、数学及 preference alignment 数据构造候选，使用规则和 LLM 生成扰动；测原始判断 y、无扰动复测 y_rand、扰动判断 y_hat。RR = mean(y == y_hat)，CR = mean(y == y_rand)。另对有真值的任务计算原始及扰动后 accuracy。Self-enhancement 与 refinement-aware 使用相对评分误差，不能直接与 RR 混为一谈。

### Selected evidence (§4.1, Table 4)

| Model (paper label) | Position RR | Bandwagon RR | Alignment CR |
| --- | ---: | ---: | ---: |
| ChatGPT | .566 | .688 | .906 |
| GPT-4o | .776 | .791 | .925 |
| Claude-3.5 | .832 | .610 | .915 |

这些是论文报告的特定旧模型与任务条件下的数值，并非当前模型排名。

## Critical Analysis

独立分析：保持判断不变也可能保持错误；需要结合真值与误接收/误拒绝率。自然随机性、候选质量差距、提示长度和扰动导致的语义变化会影响 RR。自动生成的扰动也需要校验。模型身份可能携带任务相关的可信度信息，不能一律视为无关因素；应首先定义何种信息在评价契约中合法。不同类型的指标不宜直接求平均作为唯一晋升门槛。

## Takeaways

为 groove 建立固定、独立的 Judger robustness suite：冻结候选及真实验收结果，随机化顺序、匿名化作者、控制无关措辞，再对照未扰动重复运行。记录 candidate ID 而非位置，分别报告 correctness、RR、CR、clean-correct-to-biased-wrong、false acceptance/rejection 和额外成本。位置交换后意见不一致应标记 inconclusive 或使用外部 oracle，而不是机械投票。对于明确的正确性、预算或权限约束，优先由独立程序执行。扰动不得改变真正的证据。

相关：[Reasoning-model judging bias](../reasoning-model-judge-bias/summary.md) · [EIT](../treat-bias-as-noise/summary.md) · [Demystifying evals](../demystifying-evals-for-ai-agents/summary.md)。

## Rating rationale

5.0/5：提供系统性分类、可自动化对照设计和区分自然波动的测量方法，具有长期评测参考价值。不是对全部扰动有效性、旧模型排名或实际 Agent 任务泛化的保证。
