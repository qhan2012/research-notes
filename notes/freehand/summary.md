---
rating: 5.0
tags:
  - agent-harness
  - rsi
  - memory
  - strategy
  - evaluation
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses

**Authors:** Zezi Zeng, Yuke Zhao, Muzhao Tian et al.  
**Published:** 2026-12-01 (arXiv v1)  
**Type:** Research  
**Source:** [arXiv v1](https://arxiv.org/abs/2612.02442v1) · [PDF](https://arxiv.org/pdf/2612.02442v1) · [Project](https://microsoft.github.io/FreeHand/) · [Source record](source.md)

## TL;DR

Freehand 将策略、操作方式和工作上下文的选择权交给模型。相同基础模型在不同 Harness 下的表现可以显著不同，且外部行为约束的收益可能随模型能力发生反转。论文提供了跨领域基准、受控消融和模型能力交互检验。它不等于取消独立验证、安全权限或持久化，更没有验证长期 RSI。

## Key Insights

- 区分任务求解决策与不可越过的系统边界。
- 移除预设不够，还需要给模型足以自主调节行为的操作接口与资源反馈。
- 专用工具和预定义流程的收益取决于模型、任务与预算。
- Working context 的自主整理与跨任务 Learning Assets 的积累应分别研究。

## Technical Details

### 1. Architecture (Section 3, Appendix B)

| Axis | Freehand design |
| --- | --- |
| A1 — Strategy | 约 200-word runtime description |
| A2 — Execution | bash(command, timeout_s?) |
| A3 — Working memory | provider-native transcript.json + resource meter |

执行循环采用模型返回的工具调用；无调用则结束。修改后的消息数组在后续请求中生效，格式错误或 API 拒绝时恢复并反馈。模型可自行构造脚本、删减历史或插入原生图片消息。每轮报告上下文大小、累计 token、费用及时间。Host 负责权限、隔离和总预算。详见 Appendix B 的上下文更新过程。

### 2. Benchmark results (Section 4, Figure 3)

五个基准：Terminal-Bench 4 (63 tasks)、TB-Science (70)、Agents' Last Exam (105)、OSWorld 2.1 (108)、AutomationBench (600)。GPT-6-astra 与 Claude Opus 5.5 覆盖五项，Gemini 4 Carbon 额外测试 TB4；高 reasoning effort，共 11 个 frontier settings。191 轮包含主实验和消融，另有低阶模型对照。

Figure 3 的十个设置等权平均：

| Harness | Score | Cost / task | Normalized net runtime |
| --- | ---: | ---: | ---: |
| Freehand | 63.2% | $3.23 | 31.7 min |
| First-party | 58.4% | $6.70 | 33.0 min |
| Pi | 59.3% | $4.49 | 36.5 min |
| OpenCode | 56.8% | $5.16 | 32.0 min |
| DeepSeek Harness | 57.4% | $12.76 | 35.1 min |

所有 11 个 frontier 设置相对原厂 Harness：平均 +5.1 pp，费用降低 49.2%；整体配对检验 p < 0.001（Appendix G）。历史 runtime 经归一化；Appendix H 的同机同端点复测仅覆盖共同正常完成的 44 个任务，非全部任务的真实端到端耗时。

### 3. Crutch-to-Cage (Figure 5, Table 7, Appendix G.4)

TB4，63 个任务、每组五轮；差值为 Freehand 减原厂 Harness：

| Model (paper labels) | First-party score | Freehand score | Delta |
| --- | ---: | ---: | ---: |
| DeepSeek V4.1 Flash | 28.9% | 23.8% | -5.1 pp |
| GPT-6 Sol | 34.9% | 29.2% | -5.7 pp |
| Claude Sonnet 5.5 | 41.6% | 34.9% | -6.7 pp |
| Gemini 4 Carbon | 49.5% | 57.1% | +7.6 pp |
| GPT-6-astra | 54.6% | 57.1% | +2.5 pp |
| Claude Opus 5.5 | 54.9% | 61.9% | +7.0 pp |

同家族交互检验比单独比较均值更重要：Claude 的 reversal +13.7 pp，95% CI [4.1, 23.5]；GPT-6 的 +8.3 pp，95% CI [-1.6, 18.1]，sign-flip p=0.053；合并 +11.0 pp，95% CI [3.7, 18.6]，p<0.001。并非所有单项效果都独立显著。

### 4. Ablations and behavioral evidence (Tables 6, 8, 12)

| Variant (GPT-6-astra) | TB4 score / cost | ALE score / cost |
| --- | --- | --- |
| Freehand | 57.1% / $3.12 | 67.5% / $1.92 |
| Fixed compaction instead of self-management | 56.8% / $3.35 | 67.7% / $2.28 |
| Add Codex prompt + tools | 54.6% / $4.78 | 63.7% / $3.23 |

自主管理主要显示费用收益；添加 prompt 与 tools 的费用变化显著，但准确率差异的统计证据较弱。Table 8 显示上下文编辑比例在短任务约 0.2%，在 TB-Science 约 59–64%，GUI 约 78–92%（含图片插入/删减）。不同任务的编辑需求不能直接解释为单纯的时长因果关系。

## Critical Analysis

以下为独立分析。

- **Treatment isolation:** 添加 Codex prompt 与工具同时改变两项机制；关闭 self-management 同时替换 compaction、移除 meter 并增加图片工具。不能把全部效果归因于单一组件。建议逐项消融并测试交互。
- **Capability crossover:** 不同模型家族、训练时工具格式、reasoning budget、任务分布均可能改变结果。低阶模型对照主要集中在 TB4；不能由此确定通用能力阈值。
- **Benchmark scope:** 单 Agent 的求解表现不代表跨 Campaign 的能力迁移，也不能证明独立 Judger、multi-agent coordination 或学习资产无用。固定工作流与可信验收机制是不同对象。
- **Cost and statistics:** 平均成本采用论文价格口径；不等于生产总成本。运行时长涉及归一化、共同完成样本筛选及排除基础设施与评分时间。应同时报告失败、超时、资源消耗和置信区间。
- **Editable context is not authoritative evidence:** 模型可以整理工作上下文，但不能获得修改可信执行日志、原始实验结果、权限或验收条件的能力。可编辑历史可能引入误删、证据污染及 prompt injection；需独立记录、可恢复快照和 role/message validation。
- **Security:** 通用 shell 需要真实隔离、scoped credentials、网络及资源限制。没有专用工具并不保证更安全；不能从任务得分推断安全性。
- 论文为新预印本，开源实现和实验尚未独立审计或复现。

## Takeaways

以下是 Groove / RSI 的独立研究建议，不是论文已有实现。

### A. Separate hard boundaries from optional guidance

保留 Orchestrator 的持久状态、预算、隔离、artifact provenance 和独立 verification contract。模型可以决定是否使用规划、检索和专用技能，但不能跳过强制验收或自行扩大权限。

不要立即删除现有 Planner → Executor → Judger；先以可配置执行模式开展对照。对于开放式科学任务，保留独立结论验证不等于强制每一次尝试都调用三个角色。用户或可信外层 evaluator 决定验收规则。

### B. Adaptive Harness experiment

| Arm | Design |
| --- | --- |
| A | Minimal execution loop + mandatory boundaries |
| B | A + optional KB / Strategy / Skill retrieval |
| C | Structured Planner / Executor / Judger workflow |
| D | Adaptive selection of optional guidance and role calls |

在较小模型与 frontier model 上分别测试。固定任务、初始环境、工具实际能力、外层 verifier、预算和安全限制。使用开发任务选择路由策略，锁定未见任务测试；保持同一模型下的各组 reasoning effort 一致。进一步按 prompt、tool interface、context editing、resource meter 做因素消融，避免将 workflow 差异与可用工具差异混为一谈。

指标：verified success、cost per verified success、false acceptance、GPU-hours、token、time to solution、预算耗尽率、回退率以及负迁移。对昂贵 GPU 任务先用代理任务筛选，再在真实 workload 独立验证。跨任务学习需要专门实验，不能用单次求解成功代替。

### C. Working context vs. persistent history

建议把可编辑模型上下文、append-only execution evidence 与 versioned learning assets 分开。Model 可以按需搜索历史并选择上下文；可信 Runtime 保存实际调用、结果及版本。只有经过独立验证的资产才能晋升。记录检索及使用情况，判断新增资产究竟改善行为、减少成本，还是引入无效约束。

相关笔记：[The Bitter Lesson for Agent Memory](../bitter-lesson-agent-memory/summary.md) · [Agentic Evaluation](../agentic-evaluation/summary.md) · [AI Management](../ai-management/summary.md) · [UCE](../unified-context-evolution/summary.md)。

## Rating rationale

5.0/5：以可检验的跨模型、跨领域比较挑战默认 Harness 设计，通过配对统计、消融及具体执行机制提供可反复参考的实验框架。评分并不意味着其安全性、所有单项结果或长期 RSI 假说已经证实。核心研究问题是何时应该减少外部指导，而不是无条件减少所有系统组件。
