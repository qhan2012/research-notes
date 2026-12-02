---
rating: 4.5
tags:
  - evaluation
  - verification
  - agent-harness
  - rsi
---

# Evals for AI Agents: How to Get the Most Out of Every New Model

**Presenter:** Anmol Tukrel / Anthropic Applied AI  
**Type:** Technical Talk  
**Source:** [Recording and transcript](https://anthropic.ondemand.goldcast.io/on-demand/097d2ea4-05cc-4e8b-b41d-5041a744307f) · [Source record](source.md)

## TL;DR

将评测从单轮回答扩展到完整的 Agent 运行及环境状态。以真实失败建立测试，分别衡量能力拓展与既有能力回退，再以同一套 Harness 和 Grader 比较模型更新。

## Key Insights

- Outcome 与 Agent 自述不是同一件事；可确定性验证的任务优先使用代码判定。
- 评测集覆盖失败类别，而非机械地按出现次数收集样本。
- 能力测试需要足够挑战性；稳定能力则需要防回退。
- Judge 本身也需要校准；质量、成本、延迟共同决定是否升级。

## Technical Details

以下按原始录播章节定位。

| 章节位置 | 方法 |
| --- | --- |
| 06:18–13:24 | 测完整工作流；从真实故障建立测试并去重 |
| 13:24–18:30 | 重复试验、代码检查、分步骤诊断、LLM rubric |
| 18:30–22:12 | 结合质量与资源代价选择模型 |
| 22:12–24:52 | 环境污染、评判偏差、难度与双套评测 |
| 26:20–33:14 | 保持其他条件固定，比较模型并决定部署 |
| 37:02–42:17 | Q&A：起步规模、真实任务与成本取舍 |

### Capability vs. Regression

Capability Suite 用于尚未稳定解决的困难任务；Regression Suite 用于已经掌握的能力。任务稳定通过后可迁入后者。结尾建议先采集约 20 个真实失败，Q&A 给出 20–100 个任务的经验范围；这不是统计学上的充分样本量保证。

## Critical Analysis

以下为独立分析，不是讲座报告的实验结论。

- **Outcome 与诊断分开。** 例如最终实验确有吞吐提升且无正确性退化才算成功。中间检查可定位假设、执行与结果解释的问题，却不应惩罚所有合法的替代求解路径。
- **环境是测量的一部分。** 固定数据、工具、硬件、编译器、软件版本和初始状态；阻止候选访问其他试验答案、历史补丁和私有 grader。对于 GPU benchmark，还需控制并行负载、热身、测量噪声。
- **重复测试不是独立样本的替代。** 相同任务多轮执行可以估计方差，但不能取代未见任务。报告分任务表现和不确定性，而非只汇报一个汇总比例。
- **Judge correctness。** 用人工标注、真实环境状态和反例评估 grader。模型自我评判、共享偏差、错误证据和不稳定 rubric 都会扭曲提升幅度。
- **评测集演进。** Capability/Regression 是功能分类；development/validation/held-out test 是数据使用边界，两者正交。反复调优同一评测集会发生过拟合，即便称其为 regression suite。任务迁移不应导致历史指标失去可比性。
- **证据范围。** 该讲座是工程方法论与示例，没有提供一套可独立复现的模型/成本对照实验。具体阈值仍需按业务风险、任务复杂度和预算制定。

## Takeaways

以下是对 groove 的独立设计建议，并非讲座已经实现的 RSI 功能。

### A. Two suites, three splits

| | Development | Validation | Locked test |
| --- | --- | --- | --- |
| Capability | 产生改进候选 | 选择资产版本 | 测量泛化与能力拓展 |
| Regression | 调试已知回退 | 阻止候选退化 | 独立检查保留能力 |

记录 task ID、任务版本、初始状态、环境、verification contract、资源上限。保留固定 anchor suite 便于跨版本比较；稳定通过的任务可根据预定义重复验证条件进入 regression 集合。

### B. Failure-to-eval pipeline

从真实失败 trace 提取可观察行为、最小复现、失败类别和明确成功条件。先人工确认任务有效、检查可信，再进入测试集。不把已有失败日志中的最终正确答案泄露给执行 Agent。环境故障单独统计。

### C. Controlled RSI comparison

固定 Model、Harness、Evaluator、Environment 和预算，比较 Strategy/Skill/KB 的单项更新；同一任务做配对重复试验。记录 capability success、regression pass rate、GPU-hours、cost per verified success、time to solution、INCONCLUSIVE 比例。研究交互效应时再设计多变量实验，不从单项消融推断全局因果。

资产晋升需要同时满足预定的能力收益、回退容忍阈值及安全门禁；不满足时保留旧版本。对昂贵实验可使用低成本 proxy 筛选，但必须在真实工作负载上复验。

### D. Implementation starting point

在 groove 现有 Runtime 的 provenance gate 之外增加独立 task verifier；先用小型可重现任务和 mock fault cases 建立测试，再引入真实 GPU 工作负载。不要把当前 LLM Judger 的 PASS 当作 semantic correctness。与 [groove Issue #3](https://github.com/qhan2012/groove/issues/3) 的可靠性改进互补。

相关笔记：[Demystifying evals](../demystifying-evals-for-ai-agents/summary.md) · [Eval design and hillclimbing](../automating-eval-design-and-hillclimbing/summary.md) · [Agent evaluation survey](../survey-llm-agent-evaluation/summary.md) · [Agent trace evaluation](../practical-guide-evaluating-agent-traces/summary.md)。

## Rating rationale

4.5/5：从真实失败、独立验证、双套评测到模型升级决策形成实用闭环，值得作为长期工程参考；主要内容是成熟方法的组织与教学，缺少新的受控实验或算法，因而不评满分。
