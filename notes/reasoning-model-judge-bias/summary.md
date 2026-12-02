---
rating: 4.5
tags:
  - judge-bias
  - evaluation
  - verification
  - rsi
---

# Assessing Judging Bias in Large Reasoning Models: An Empirical Study

**Source:** [Original record](https://arxiv.org/abs/2504.09946v2) · [Source details](source.md)

## TL;DR

Reasoning Model 不是天然无偏的 Judge。论文比较普通 LLM 与 LRM 在人类偏好及事实问题上的裁判偏见，发现推理模型在部分事实任务更稳健，却仍受候选排列、从众等因素影响，并可能对模拟反思的措辞敏感。

## Key Insights

- 评价任务的真值性质影响抗偏见表现。
- 更多推理并不保证更好的 evaluator。
- 反思风格可以影响选择，即便没有新的事实证据。
- Prompt、ICL、自我反思的效果存在任务依赖。

## Technical Details

### Design (§2)

对比 GPT-4o、Llama3.3-70B、DeepSeek-V3、R1-70B 和 DeepSeek-R1。使用四组 DPO preference 数据（Emerton、Orca、Py、Truthy）及 MMLU-Pro 的 Math、Chemistry、History、Psychology。分别采用 pairwise comparison 与多选题评价。温度 0.7，三次实验取均值；Accuracy 对照标签，RR 衡量扰动前后是否选择同一候选。

### Findings (§3)

Table 1 中 Emerton-DPO 的 bandwagon 扰动让 DeepSeek-R1 的 accuracy 从 .73 降至 .37；GPT-4o 从 .76 降至 .65。Table 2 的数学任务中 DeepSeek-R1 从 .92 降至 .82，仍有明显损失。不能仅从这些案例推出所有 reasoning model 都优于或劣于普通模型。

§3.3 / Figure 2 在候选间插入模拟 deliberation 的短语，观察到 DeepSeek 系列对后置候选的偏好变化，称为 superficial reflection bias。此实验验证的是提示敏感性，不能直接证明训练数据或内部机制是唯一原因。

### Mitigation (§4)

比较针对特定偏见的 system prompt、ICL 示例、通用 self-reflection。摘要报告在相应设置下最大改善分别为：system prompt 在 preference/factual 上 19%/14%，ICL 在 preference 上 27%（factual 不稳定），self-reflection 在两类任务上 10%/16%。这些是作者报告的最大改善，不是跨任务均值或普遍保证；重点测试 Truthy-DPO 与 Chemistry 等高偏见任务。

## Critical Analysis

同家族模型仍可能有训练数据、后训练、计算量和采样差异，不能完全归因于 reasoning。Preference 标签也并非客观物理真值。模拟反思的单一措辞不足以证明所有长 CoT 均有害；应测试跨模板、位置和内容保持。针对已知偏见调 prompt 是有用的开发方法，但最终测试应使用未见扰动。多轮反思也可能增加成本或强化已有错误。

## Takeaways

groove 的 Judger 应首先比较真实实验、证据来源及验收条件，避免将 Executor 的自信、叙述长度或自我反思当作质量代理。对相同结果创建简洁和冗长版本、交换顺序、隔离候选作者及未验证评价；同时保留实质性证据。比较原始 Judge、固定 rubric、独立复核与反思方案；在同预算下报告正确率、稳定性、误接收率、延迟和 token 成本。对于 GPU correctness 任务，真实 verifier 优先于语言风格。

相关：[CALM](../calm-judge-bias/summary.md) · [EIT](../treat-bias-as-noise/summary.md) · [Claude Code verification](../claude-code-verification/summary.md)。

## Rating rationale

4.5/5：对 CALM 的互补价值在于 reasoning-model 特有偏见和具体推理时缓解比较。受限于所选模型、数据及干预，训练机制的因果解释仍不足，因此较初步推荐的 5.0 下调半分。
