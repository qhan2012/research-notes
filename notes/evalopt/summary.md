---
rating: 5.0
tags:
  - rsi
  - evaluation
  - strategy
  - agent-harness
  - verification
---

# EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback

**Authors:** Muzhao Tian, Anzhe Cheng, Zezi Zeng et al.  
**Published:** 2026-12-01 (arXiv v1)  
**Type:** Research  
**Source:** [arXiv](https://arxiv.org/abs/2612.02431v1) · [PDF](https://arxiv.org/pdf/2612.02431v1) · [Project](https://microsoft.github.io/EvalOpt/) · [Source record](source.md)

## TL;DR

固定模型权重，利用人类偏好改进可执行 Evaluator。EvalOpt 将候选验收、研究方向是否继续、全局版本晋升分开；失败修改可以被撤销，其诊断证据仍能指导下一轮。有限的人类标注优先用于评估信号存在分歧的案例。

## Key Insights

- 实现失败不必然否定背后的研究假设。
- 允许受限的暂存修改，为多步改进留出空间。
- 分歧用于选择反馈样本，而非代替真值。
- 评测器与参考判断更加一致，仍需验证下游实际产出。

## Technical Details

### 1. Preference mining (§3.2, Appendix C.3)

按同一质量维度内、不同来源组的相反判断排序。相关模型/指标归组，缺失信号不当作同意。保留 20% 随机样本。先按原始输入分割 Train/Val/Test；仅 Train 揭示反馈及轨迹。

### 2. Depth-first evolution (§3.3, Figure 2)

Direction = target failure + proposed correction。H 保存观测、解释、未解决问题。新方向初始化 R = W = B。

| State | Meaning |
| --- | --- |
| B | Val 保留的全局最佳版本 |
| R | 当前方向的比较与回滚基准 |
| W | 可含临时修改的工作版本 |
| C | 当前候选 |

| Candidate decision | Transition |
| --- | --- |
| Confirm | R ← C；W ← C |
| Stage | W ← C；R 不变 |
| Rollback | W ← R；保留 H |

拒绝检查优先；Confirm 要求相对 R 有受支持的收益、局部不退化及声明检查通过。Stage 共享累计损失和步数限制，不因再次暂存而重置。Continue/End 独立决定，受连续拒绝与资源上限约束。Val checkpoint 可晋升执行有效的 W（包括 Stage），仅更新 B；Val 明细封存。Train 的波动缓冲是启发式，不是显著性检验。

### 3. Reported results (§4, Table 1)

19 domains，分别进化 Evaluator，等权汇总；共同反馈和搜索预算。独立打分，Val/Test 取重复执行的中位数，预测平局算错。

| Method | Held-out decisive-pair accuracy |
| --- | ---: |
| Seed | 61.5% |
| Signal fusion | 63.0% |
| SkillOpt | 63.9% |
| GEPA | 64.1% |
| Meta-Harness | 63.7% |
| EvalOpt | 69.6% |

作者报告相对 Seed +8.0 pp（未舍入值），相对 GEPA +5.5 pp。

### 4. Ablation and feedback (Figure 4, Tables A8–A10)

四个分析领域：webpage generation、image captioning、summarization、research ideas。

| Variant | Accuracy | Revisions/direction |
| --- | ---: | ---: |
| EvalOpt | 72.1% | 3.8 |
| Fixed scope | 68.7% | 3.8 |
| Fixed patience | 68.2% | 3.6 |
| No staging | 68.1% | 3.4 |
| Reduced feedback | 68.0% | 3.5 |
| Text-only | 67.9% | 3.0 |
| No retained history | 67.6% | 3.1 |
| History-based | 67.4% | 1.6 |
| Immediate branching | 67.1% | 1.0 |

100 input groups：随机反馈 70.3%，mined 72.1%；总 model/tool cost 分别 102、106 相对单位，不含人工。下游独立盲评（Figure 4b）：critique-guided refinement 60.8%，reward-guided training 59.1%，均为对 Seed 的 tie-aware preference（胜率加半数平局），非准确率。

## Critical Analysis

以下为独立分析；不将作者的观察外推为已经证明的通用 RSI 机制。

- **Direction persistence vs. sunk cost.** 深入探索可以修复未完成的实现，但延长一个错误方向也会浪费预算。必须区别机制未实现、证据没有进入决策、假设不成立、实验环境失败和测量不足。回滚不等于否定假设；预算耗尽也不等于假设被证伪。
- **Ablation interpretation.** Fixed patience 与完整方法的平均深度相近，支持进一步研究诊断驱动的继续决策；不能单凭平均深度证明因果机制。切换方向同时重置工作状态、局部 panel 和修改范围，控制组并不是单一 direction ID 的变化。Table A10 的交互差异只是描述性对照。
- **Local vs. global progress.** 训练反馈指导搜索，验证集负责保留候选。反复访问验证分数仍可能导致适应性过拟合，即使不暴露案例细节。对于真实长期研究，需要版本化、锁定测试集，保留长期 anchor 与负迁移样本。
- **Judge bias and label quality.** 分歧采样可能偏向难例、含噪标签或边界案例；相关评估器的一致错误也可能漏检。随机 anchor 是补救，而非充分保证。偏好标签、客观事实真值和数值正确性不能混为一个指标。
- **Cost and external validity.** 论文匹配的搜索预算不等于总生命周期成本。还应计入反馈标注、工具失败、部署、推理成本及验证开销。昂贵 GPU 实验尤其需要把轨迹分析成本与实际实验成本分开。四领域的下游验证不能推出全部领域效果；未验证跨域迁移。
- **Evaluator self-improvement vs. reward hacking.** 若执行 Agent 同时能改变 Judge、验收目标及外部 oracle，则可能通过降低门槛得到虚假进步。需要冻结外层评测、独立授权与可信 Runtime，区分允许演化的评价程序与不可由其自行改变的硬性约束。

## Takeaways

以下是 groove 的独立研究设计建议，不是 EvalOpt 已实现的 GPU 系统，也不是对现有代码状态的新审计。

### A. Direction as a first-class search object

建议用三个逻辑粒度组织搜索，而不是要求每轮重新选 Strategy：

| Scope | Responsibility |
| --- | --- |
| Campaign | 最终目标、外层验收契约、资源上限、全局最佳版本 |
| Direction | 假设、预期机制、策略引用、诊断历史、局部预算及退出条件 |
| Iteration | 具体候选、实验、证据、验证结果及决策 |

Direction 表达研究假设与待检验的修正方向；Strategy 是可复用的方法，二者不是同一个对象。一条 Direction 可使用多项 Strategy；改进实现细节不必结束方向，但若目标机制变化则应记录新方向。候选失败后保留证据，而非无条件继续。先用现有 run state 的扩展字段试验，不必马上重构为复杂搜索树。

### B. Separate candidate, direction and promotion decisions

- Candidate：CONFIRM / STAGE / ROLLBACK。
- Direction：CONTINUE / END，附可追溯的理由及下一项验证。
- Promotion：由独立 verifier 或可信 controller 根据冻结契约决定是否保留全局最佳。

B/R/W 可以是不可变 artifact revision 的引用，不必复制整个工程。每次实验应有独立 workspace 和版本，回滚仅移动工作引用，不能删除原始日志。运行时应强制累计预算、权限、staging 深度与版本一致性。实验代码未通过正确性检查可在隔离环境继续修复，但不可晋升或部署。

对于确定性 GPU 优化，B 的晋升可以使用数值正确性、性能置信区间和回退测试；开放式任务则需要校准的人类反馈或独立 oracle。不要将 EvalOpt 的主观偏好准确率直接当作 GPU 任务的验收标准。

### C. Controlled RSI search experiment

比较以下模式，固定模型、工具能力、初始任务、资源上限、外层 evaluator 和有效实验环境：

| Arm | Search behavior |
| --- | --- |
| A | 单轮未提升则切换方向 |
| B | 固定次数继续同一方向 |
| C | 诊断驱动方向延续，但无 staging |
| D | 诊断驱动延续 + bounded staging + B/R/W |

用开发任务选择策略，锁定未见任务测量。包含需多次修改才能完成的有效方向、真实无效方向、工具未执行、噪声测量及环境错误。记录 verified success、time/GPU-hours per verified improvement、正确方向的过早放弃率、无效方向的浪费成本、回滚/晋升正确性、regression rate。先用廉价可复现任务，后用真实工作负载验证。不要预设深度优先优于并行或广度搜索。

### D. Evolving the evaluator safely

将评价程序本身作为版本化候选资产：可优化 evidence retrieval、rubric prompts、工具及评分连接，外层目标、权限和真实验收条件仍受独立控制。利用多个评估信号的分歧选择人工复核案例，保留随机样本及客观错误案例；测试已知偏见与未见扰动。先证明 evaluator 的可靠性，再证明它指导下游 Agent 获得更好的实际成果。

相关笔记：[Freehand](../freehand/summary.md) · [Unified Context Evolution](../unified-context-evolution/summary.md) · [Agentic Evaluation](../agentic-evaluation/summary.md) · [CALM](../calm-judge-bias/summary.md) · [Automating eval design and hillclimbing](../automating-eval-design-and-hillclimbing/summary.md) · [AI Management](../ai-management/summary.md)。

## Rating rationale

5.0/5：不仅提出评估程序的可编辑表示，还提供方向级诊断搜索、受限暂存、局部与全局版本分离，以及有限反馈的选择机制；配套对照、消融和独立下游判断，使其具备长期参考价值。评分不表示所有结论已复现，或该机制已证明适用于跨领域及 GPU 系统的长期 RSI。
