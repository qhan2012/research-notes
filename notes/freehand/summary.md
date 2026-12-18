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
**Published:** 2026-12-01；updated 2026-12-09 (arXiv v2)  
**Type:** Research  
**Source:** [arXiv v2](https://arxiv.org/abs/2612.02442v2) · [PDF](https://arxiv.org/pdf/2612.02442v2) · [Project](https://microsoft.github.io/FreeHand/) · [Source record](source.md)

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

v2 的成本口径见 Appendix C；11 个设置的汇总见 Appendix G.2 / Table 10：平均得分提升 +5.1 pp，聚合平均每任务成本降低 **45.4%**；逐设置降幅等权平均为 **42.9%**。这两个统计量不能混用，旧笔记的 49.2% 不再作为当前结果。

Appendix H / Tables 15–16 的同机同端点复测覆盖共同正常完成的 44 个任务。其他 harness 慢 17–62% 指逐设置相对时间比值的平均，不是总体平均时间之比，也不是全部任务的端到端耗时。

### 3. Crutch-to-Cage (Figure 5, Table 8, Appendix G.4)

TB4，63 个任务、每组五轮；差值为 Freehand 减原厂 Harness：

| Model (paper labels) | First-party score | Freehand score | Delta |
| --- | ---: | ---: | ---: |
| DeepSeek V4.1 Flash | 28.9% | 23.8% | -5.1 pp |
| GPT-6 Sol | 34.9% | 29.2% | -5.7 pp |
| Claude Sonnet 5.5 | 41.6% | 34.9% | -6.7 pp |
| Gemini 4 Carbon | 49.5% | 57.1% | +7.6 pp |
| GPT-6-astra | 54.6% | 57.1% | +2.5 pp |
| Claude Opus 5.5 | 54.9% | 61.9% | +7.0 pp |

同家族交互检验比单独比较均值更重要：Claude 的 reversal +13.7 pp，95% CI [4.1, 23.5]；GPT-6 的 +8.3 pp，95% CI [-1.6, 18.1]，sign-flip p≈0.05（正文 0.053、Table 14 为 0.052）；合并 +11.0 pp，95% CI [3.7, 18.6]，p<0.001。并非所有单项效果都独立显著。

### 4. Ablations and behavioral evidence (Tables 7, 9, 13)

| Variant (GPT-6-astra) | TB4 score / cost | ALE score / cost |
| --- | --- | --- |
| Freehand | 57.1% / $3.34 | 67.5% / $2.06 |
| Fixed compaction instead of self-management | 56.8% / $3.52 | 67.7% / $2.43 |
| Add Codex prompt + tools | 54.6% / $5.07 | 63.7% / $3.44 |

自主管理主要显示费用收益；添加 prompt 与 tools 的费用变化显著，但准确率差异的统计证据较弱。Table 9 显示上下文编辑比例在短任务约 0.2%，在 TB-Science 约 59–64%，GUI 约 78–92%（含图片插入/删减）。不同任务的编辑需求不能直接解释为单纯的时长因果关系。

### 5. Minimalist baselines and current implementation

v2 Appendix I / Table 17 补充 Terminus-2 与 DeepSeek Harness Minimal。其意义是检验“减少组件”与“提供自主控制接口”的区别；并不能仅凭组件数量推断效果。

[当前 README](https://github.com/microsoft/FreeHand/blob/3a712af82a5a0f3f7097563b7dceae0489e2ed9e/README.md)（2026-12-18 核对）明确：CLI 不自带 sandbox 或操作确认；自动压缩可选且默认关闭，但窗口装不下时仍有兜底摘要。这是当前实现状态，不应直接当作论文实验配置。实验复现必须固定代码版本和配置。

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

### D. Supplementary reading: Harness Failure Attribution

Trackmind (@0xTrackmind), [Harness Engineering: How to Fix Your Agent Without Changing the Model](https://x.com/0xtrackmind/status/2124105677748527453), 2026-11-21 · [英文镜像](https://teapawt.net/0xTrackmind/article/2124105677748527453)。工程经验文章，建议阅读价值 4.0/5；作为 Freehand 的补充参考，不单独索引，不改变主文献评分。

**原文要点**（见 “How to fix the seven failures you blame on the model” 与 “How to tell a model failure from a harness failure”）：

| Failure | Harness remedy |
| --- | --- |
| 目标偏移 | Task contract |
| 违反项目规范 | Context map |
| 工具误用 | Focused tool interface |
| 丢失决策 | Durable progress state |
| 虚假完成 | Verification sensors |
| 重复失败 | Exit conditions |
| 越权操作 | Enforced boundaries |

诊断先问信息是否可获得、动作是否可执行、错误是否可观测，再考虑模型能力不足。原文建议持久化进度、机械化验收、限制重试，并逐步增加必要机制。API migration 的 11/40 与 39/40 对照为文中说明性场景；作者引用真实工程经验，但未给出该数值对照的实验协议或原始记录，不能当作独立 benchmark。

**独立分析：Failure attribution is a hypothesis, not a verdict.**

三个问题是诊断入口，而非完备的根因分类器。信息存在于文件不等于已检索或正确理解；有权限不等于工具可用；有检查不等于检查可靠。权限拒绝也可能是预期的安全行为，不能一律视作 Harness 缺陷。应区分缺失证据、检索失败、工具失败、环境异常、评价错误及模型推理失败，允许多个原因并存或保持 UNKNOWN。原文的重复错误两次后停止属于启发式，不证明第三次一定无效。

#### RSI: identify which component should evolve

以下分类和修改策略是结合 Freehand 的独立建议，不是 Trackmind 已实现或验证的系统。

| Attribution hypothesis | Candidate intervention | Validation |
| --- | --- | --- |
| Missing knowledge | KB | 检索覆盖与事实正确性 |
| Poor experiment direction | Strategy / search policy | 单位资源的有效发现 |
| Incorrect procedure | Skill | 操作正确性与未见任务迁移 |
| Context delivery failure | Retrieval / context assembly | 信息可获得性及实际使用 |
| Tool / environment failure | Tool interface / runtime | 可复现执行与错误反馈 |
| False acceptance / rejection | Evaluator | 冻结 oracle 下的错误率 |
| Coordination / redundant work | Workflow / state | 依赖完整性与重复工作成本 |

归因应记录 failure event、expected vs. observed behavior、evidence refs、candidate causes、proposed intervention、待验证检查与不确定性。先用实际 trace 确认失败环节，再对照实验；不要因单个失败自动修改所有组件。

#### Bidirectional Harness Evolution

Trackmind 强调针对实际失败增加必要机制；Freehand 检验减少预设指导的效果。可综合为双向演化：添加、修改或移除可选指导均是候选操作。这里的综合原则并非两篇文章共同验证的结论。

1. 冻结模型、任务、初始状态、预算、工具实际能力及外层验收契约。
2. 选择有证据支持的归因，提出最小变更；同时考虑不改、添加、简化、删除可选机制的对照。
3. 在同样的开发任务上运行配对试验，保留真实失败及正常通过案例；使用未见任务检查收益和负迁移。
4. 比较 verified success、false acceptance/rejection、cost per verified success、重复故障率与安全违规；GPU 任务另计 GPU-hours。仅靠阻断全部任务降低 false acceptance 不算进步。
5. 经独立验证、权限审批和回归检查后晋升版本；不达标则回滚，保存诊断证据。

强制安全边界、资源上限和独立验收不可被演化 Agent 自行移除或弱化。可优化的是不必要的求解约束、工具呈现、上下文注入和可选角色调用。该设计延伸前文 Adaptive Harness 实验，不代表 groove 已实施。

### E. Reusable skill: Harness Audit

[harness-audit / SKILL.md](addons/harness-audit/SKILL.md) 将用户在对话中提供的 instruction-pruning prompt 转化为可复用实验协议：claim inventory → mechanical enforcement → factorial / text-only ablation → evidence-based retention。原始 prompt 作者及外部来源未提供，未将其归因给 Freehand 作者。

该 Skill 将文本精简与新增约束的贡献分离，要求冻结外部验收、隔离试验、审计实际上下文曝光和盲评；以预注册非劣效规则、罕见任务覆盖和回滚机制决定保留、压缩或淘汰。小样本仅用于筛选，证据不足标记 INCONCLUSIVE。它是独立扩展，尚未执行真实仓库审计或验证收益。

## Rating rationale

5.0/5：以可检验的跨模型、跨领域比较挑战默认 Harness 设计，通过配对统计、消融及具体执行机制提供可反复参考的实验框架。评分并不意味着其安全性、所有单项结果或长期 RSI 假说已经证实。核心研究问题是何时应该减少外部指导，而不是无条件减少所有系统组件。
