# Agent Eval / Testing / Quality：Study & Paper List

更新：2026-12-26。基于本仓库已收录材料整理；这是我们的学习导航，不是新论文、完整领域综述或已实施系统。主清单提供本地笔记与原文入口；外部导航中的补读资料另标核验范围；版本、评级和证据限制以对应笔记为准。研究论文、工程文章与经验清单分别标注，不把经验案例当作受控实验。

## 先区分三个问题

| 方向 | 要回答什么 | 典型证据 |
| --- | --- | --- |
| Eval | 在指定任务分布和预算下，哪个系统更好？ | 可重复任务、grader、配对比较与不确定性 |
| Testing / Verification | 这次变更是否满足约束、修复问题且没有破坏已有行为？ | 单元、属性、差分、集成、E2E 与环境状态检查 |
| Quality | 真实使用是否持续可靠、成本可接受、失败可处理？ | 离线回归、线上结果、可观测性、人工复核与事故反馈 |

表中的区分是本仓库的组织方式。三者互补：trace 能帮助定位故障，但不是成功证明；测试通过只覆盖已检查条件；benchmark 得分不能代替生产效果。

## 最短阅读路径：先读这六篇

1. [Demystifying evals](../demystifying-evals-for-ai-agents/summary.md)：建立 task、trial、grader、outcome 的共同语言。
2. [AI Agents That Matter](../ai-agents-that-matter/summary.md)：把成本、简单基线和泛化加入实验。
3. [Claude Code verification](../claude-code-verification/summary.md)：明确可执行验收和证据边界。
4. [Infrastructure noise](../infrastructure-noise-agent-evals/summary.md)：先确认环境差异没有淹没真实收益。
5. [CALM](../calm-judge-bias/summary.md)：检查 judge 是否会被无关变化误导。
6. [Memory evolution failure modes](../memory-evolution-failure-modes/summary.md)：逐题分析修复、回归和不修改时的波动。

建议每读一篇，就给自己的评测方案补一项可检查的要求；不用先读完全部材料才开始做最小实验。

## 1. 评测基础与 benchmark 审查

目标：知道自己究竟在测模型、harness、协作能力还是整个产品。

| 阅读材料 | 类型 | 阅读问题 |
| --- | --- | --- |
| [Demystifying evals for AI agents](../demystifying-evals-for-ai-agents/summary.md) · [原文](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | Engineering | 任务、尝试、轨迹与真实结果如何分离？pass@k 和 pass^k 分别回答什么？ |
| [A Survey on Evaluation of LLM-based Agents](../survey-llm-agent-evaluation/summary.md) · [原文](https://arxiv.org/abs/2503.16416v2) | Research | 如何从能力、领域、环境和评测粒度组织文献？ |
| [Lies, Damned Lies, and AI Benchmarks](../benchmark-trace-auditing/summary.md) · [原文](https://hamel.dev/blog/posts/benchmarks/) | Engineering | 如何通过异常轨迹审查任务、grader 与结果汇总？抽查能证明什么、不能证明什么？ |
| [Lessons from 12 Evals: Where They Break and What to Measure Instead](../public-evals/summary.md) · [原文](https://eugeneyan.com/writing/public-evals) | Engineering | 任务规格、grader、环境和参考解各可能如何失效？ |
| [AI Agents That Matter](../ai-agents-that-matter/summary.md) · [原文](https://arxiv.org/abs/2407.01502) | Research | 高分是否只是更多重试、更大预算或较弱的泛化要求？ |
| [τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](../tau2-bench/summary.md) · [原文](https://arxiv.org/abs/2506.07982) | Research | 多人共同改变环境时，如何区分推理和协作障碍？ |

## 2. Testing、验证器与回归门槛

目标：给产物建立可信的外部验收，并检查验收规则本身。

| 阅读材料 | 类型 | 阅读问题 |
| --- | --- | --- |
| [Testing for coding agents](../testing-for-coding-agents/summary.md) · [原文](https://x.com/i/article/2133335290442067968) | Engineering | 如何选择 unit、integration、E2E、property-based 与形式化检查，并验证测试本身？ |
| [How the Claude Code team thinks about verification](../claude-code-verification/summary.md) · [原文](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) | Engineering | E2E、property、differential testing 如何组合？规则和候选版本如何隔离？ |
| [Building a bug-fixing agent that proves its patches and gets better as it learns](../bugfixagent/summary.md) · [原文](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale) | Engineering | 新测试是否真的捕捉原 bug？如何检查修复前失败、修复后通过？ |
| [Writing effective tools for agents — with agents](../writing-tools-for-agents/summary.md) · [原文](https://www.anthropic.com/research/writing-tools-for-agents) | Engineering | 如何测试工具契约和结果质量，同时允许合理的替代调用路径？ |

## 3. 实验可信度：A/B、噪声与成本

目标：区分候选修改的收益与预算、服务或运行环境带来的变化。

| 阅读材料 | 类型 | 阅读问题 |
| --- | --- | --- |
| [Quantifying infrastructure noise in agentic coding evals](../infrastructure-noise-agent-evals/summary.md) · [原文](https://www.anthropic.com/research/infrastructure-noise) | Engineering | CPU、内存保障量/上限与超时是否一致？ |
| [Non-Determinism of “Deterministic” LLM Settings](../nondeterminism-deterministic-llm-settings/summary.md) · [原文](https://arxiv.org/abs/2408.04667) | Research | 输出一致、行动一致和结果正确是否被混为一谈？ |
| [Defeating Nondeterminism in LLM Inference](../defeating-nondeterminism-inference/summary.md) · [原文](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) | Engineering | 动态 batching 和浮点计算怎样改变单请求输出？ |
| [HarnessTax: How Much Does the Harness Matter for Coding Agents?](../harnesstax/summary.md) · [原文](https://arxiv.org/abs/2612.05657v1) | Research | 如何比较成本与效果？不显著为什么不等于等效？ |
| [Freehand: The Bitter Lesson Comes to Agent Harnesses](../freehand/summary.md) · [原文](https://arxiv.org/abs/2612.02442v2) | Research | 哪些外部预设帮助或限制模型？如何隔离组件及交互贡献？ |

## 4. Judge 校准与质量判定

目标：把裁判当作需要测试的组件，不把模型共识当作真值。

| 阅读材料 | 类型 | 阅读问题 |
| --- | --- | --- |
| [Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge](../calm-judge-bias/summary.md) · [原文](https://arxiv.org/abs/2410.02736v2) | Research | 顺序、长度、身份等扰动是否改变判断？稳定错误如何被识别？ |
| [Assessing Judging Bias in Large Reasoning Models: An Empirical Study](../reasoning-model-judge-bias/summary.md) · [原文](https://arxiv.org/abs/2504.09946v2) | Research | 更多推理是否真的改善当前领域的判断？如何验证缓解方法？ |

## 5. 从轨迹到持续改进

目标：把实际失败转成回归案例，再证明修改可以泛化。

| 阅读材料 | 类型 | 阅读问题 |
| --- | --- | --- |
| [How to eval your coding agents](../warp-coding-agent-evals/summary.md) · [原文](https://www.warp.dev/blog/how-to-eval-your-coding-agents) | Engineering | 如何从 PR＋trace 重建任务，并比较 review / research 配置的质量、成本和延迟？如何避免成功样本偏差和人工 steers 泄漏？ |
| [RSI 为什么应当被视作基础建设？](../rsi-as-infrastructure/summary.md) · [原文](https://wanshuiyin.github.io/ARIS-in-AI-Offer/blogs/rsi_as_infrastructure.html) | Insight | 如何区分任务收益、经验积累和改进者能力提升？如何保存失败实验并对齐完整研发预算？（综合分析，引用工作未全部独立复核。） |
| [TraceDance: An Automated System for Building Agent Behavior Benchmarks from Real-World Agent Deployment Traces](../tracedance/summary.md) · [原文](https://arxiv.org/abs/2609.33295) | Research | 如何从日志构建决策点测试？为什么下一轮续写不等于真实执行？ |
| [How we do agent evals at Together AI](../together-ai-agent-evals/summary.md) · [原文](https://www.together.ai/blog/how-we-do-agent-evals-at-together-ai) | Engineering | 如何用真实任务比较文档、工具和 Skill，并从成功轨迹发现绕路？ |
| [Automating eval design and hillclimbing with Claude](../automating-eval-design-and-hillclimbing/summary.md) · [原文](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) | Engineering | 如何约束修改、回滚候选，并防止反复选择污染保留集？ |
| [Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop](../memory-evolution-failure-modes/summary.md) · [原文](https://arxiv.org/abs/2611.39847) | Research | 平均分上涨是否掩盖已通过任务的退化？怎样建立 unchanged-system 对照？ |

## 6. 线上质量与可观测性

目标：将版本、行为、实际状态变化、用户结果和成本关联起来。

| 阅读材料 | 类型 | 阅读问题 |
| --- | --- | --- |
| [Enterprise Agent Observability: How to Debug, Trace and Audit Autonomous AI Systems in Production](../enterprise-agent-observability/summary.md) · [原文](https://x.com/i/article/2131597775909650433) | Insight | 如何处理外部写操作 unknown、重复执行和跨 agent 关联？（经验设计清单，非效果实验。） |

补充：[Production agent serving](../production-agent-serving/summary.md)（LangChain 工程指南）将恢复、插话、身份与凭据、记忆归属和评测联系起来。阅读时区分 checkpoint 与外部副作用恢复，使用故障注入检查运行时契约；厂商产品声明未经过本仓库部署验证。

## 对应的实践作业

以下为我们的学习作业，不是上述论文已经验证的统一方案；具体实施见 [Agent Eval 项目实践路线](../../plans/agent-eval-project-roadmap.md)。

| 阶段 | 交付物 | 完成标准 |
| --- | --- | --- |
| 任务与 oracle | 小型真实任务集、正反例、数据划分、grader 测试 | 已知正确与错误样本可复核；开发与最终测试分离 |
| 可重跑环境 | iteration snapshot、环境 manifest、独立副作用空间 | 两个分支从同一起点执行，不共享可变状态 |
| A/A 与 A/B | 旧版本重复对照、候选配对报告 | 报告噪声、逐题成败转换、成本和不确定性 |
| Judge 校准 | 人工核验样本与扰动集 | 分开报告正确性、稳定性、误接收及误拒绝 |
| 版本晋升 | 完整 loop + 未参与调优的任务 | 接受、拒绝、证据不足三种结果；检查负迁移 |
| 持续质量 | CI 回归 + 线上质量反馈 | 关联版本和结果；shadow 不执行真实写副作用，canary 才承接受控真实流量 |

对 Groove 的 KB 更新，可先做“决策点续写预筛 → 可执行 iteration A/B → 完整 loop / holdout”。第一层可选，不能代替后两层；快测通过不等于版本已更好。

补充作业：[Harness 故障诊断与回归 checklist](../../plans/agent-eval-project-roadmap.md#14-harness-故障诊断与回归-checklist)。这是吸收 Trackmind 经验清单后形成的综合设计：从可见信息、可执行动作和可判错证据定位问题，经最小干预与独立回归验证；不把示例数字当实测，也不把所有失败归因于 harness。

## 仍需补充的专题

当前清单对以下方面覆盖不足：专门的 prompt-injection / 工具投毒评测、生产线上实验统计、状态化故障注入、专业领域 oracle 构建。这里只标记学习缺口，不自动加入未经阅读的新文献。安全质量应作为独立维度，不能由平均任务成功率代替。

## 延伸阅读：Anthropic 工程案例

[26 篇逐篇导读](anthropic-agent-engineering.md)补充了与本页相关的工程材料：第 22 篇讨论安全评测的构念与因果设计；第 25 篇讨论生产系统作为 oracle、差分测试与快慢验证循环；第 17、19 篇分别说明自动审批和 honeytokens 的证据边界。这些材料在导读中提供原文与短评，尚未全部建立独立笔记。中文学习站仅作辅助阅读入口，不替代原文。

## 外部资源导航：课程、工具与补读入口

[The Ultimate AI Agent Evals Resource Collection](../agent-evals-resource-collection/summary.md) · [原文](https://generativeprogrammer.com/p/the-ultimate-ai-agent-evals-resource) — Bilgin Ibryam，2026-12-19。资源导航，评分 **4.0/5.0**；已读合集全文，不代表逐项精读其引用资料。它补充课程与工具入口，不替代上面的六主题学习路径。

- **复用已有笔记**：Demystifying evals、Lessons from 12 Evals、AI Agents That Matter 已在本页列出，不重复收录。原合集的 τ-bench 与本页 τ²-Bench 是不同工作。
- **优先补读 judge 方法**：[Who Validates the Validators?](https://arxiv.org/abs/2404.12272)。已核对摘要，关注人工反馈与 criteria drift；尚未完成全文审查，不独立评分。
- **优先实践课程**：[Improving Agents With Evals](https://academy.langchain.com/courses/improving-agents-with-evals)。已核对公开大纲及 FAQ，涵盖失败分类、baseline、CI、judge 对齐与线上转离线；尚未完成课程，不独立评分。
- **按需求查工具**：用原合集的工具章节查找受控执行、trace 观测或实验管理入口；不把目录当成工具效果排行榜，不批量添加未经审查的独立笔记。

我们的使用建议：先做失败分类与最小 baseline，再补对应方法或工具；正式 A/B 固定 grader 版本。单 iteration 的快测仍需完整 loop / holdout 验证，不能由课程完成度或观测面板代替。


## 架构参考：Google Cloud 三篇指南

[组件、设计模式与生产系统](../google-agent-architecture-guides/summary.md)将三篇官方指南作为一组参考，分别讨论组件选型、编排结构与生产运行。适合检查工具契约、循环退出、权限、故障模拟及持续评估；不将多 agent 或 critic 当作质量保证。模式选择仍需同任务、同预算的 A/B，第三方“20 步课程”仅作发现入口。

## 2026-12-26 补充：阅读入口与实践跟进

以下导航不新增独立文章评分；仅将已读来源接到现有学习路径，不能视为其全部引用均已核实。

| 来源 | 使用方式 | 证据边界 |
| --- | --- | --- |
| [Cloris：Agent Eval 全景图（2026.12）](https://x.com/i/article/2135894739916619776) · [分享帖](https://x.com/clorissignal/status/2135966853952569609) | 按应用场景与横向质量维度找补读方向；避免只看总分 | 经 FxTwitter 读取正文；附图及所有引文未逐项审查。经验预算阈值不是通用上线标准，审计数字须回到原报告核对分母和版本 |
| [Benchmark Radar](https://github.com/ktwu01/benchmark-radar) · [发现帖](https://x.com/ktwu01/status/2136528963866370247) | 查 benchmark 的原论文、实现和成绩出处，再审查与本地任务的匹配度 | 读取 README，未运行 CLI、审计整个目录或下载数据。记录量不是独立高质量 benchmark 数；BFE 层级不等于模型难度或 RSI 能力证明；使用数据前另查相应许可 |
| [Morgan Linton：only-AI evals](https://blog.morganlinton.com/essays/why-you-cant-build-great-evals-using-only-ai/) | 思考谁定义成功与风险取舍 | 已读作者博客；经验观点不是自动化不可能性证明。落实为 [rubric ownership 作业](../../plans/agent-eval-project-roadmap.md#16-人工负责目标自动化负责可检验步骤) |

补充核验说明：Benchmark Radar 为动态目录，README 与仓库简介的来源计数可不一致，不记录为固定覆盖保证。BFE 论文尚未完成全文审查，暂不独立评分；发现帖关于 RSI 的推断不作为本库结论。Cloris 的审计数据也不直接转录为门禁依据。

已落地到笔记的工程材料：

- [Claude Code / Addy 委派补充](../claude-code-best-practices/summary.md)：启动验证、独立 challenger、交付证据，以及 Stop hook 与合并门禁的区别。
- [GEPA 教程批注](../gepa/summary.md)：逐样本候选选择、完整费用口径与不可用于调参的 locked test。
- [Workspace-first agents](../workspace-first-agents/summary.md)：区分脚本测试、agent 测试和平台验收。

这些来源形成 [实践路线 §15–17](../../plans/agent-eval-project-roadmap.md#15-大任务委派与候选晋升契约) 的验收契约与 follow-up 记录。文档已整理，Groove runner 和对照实验尚未实现。

## 2026-12-26 待收录清单补齐

| 材料 | 放入的学习位置 | 重点检查 |
| --- | --- | --- |
| [Designing an Agent You Can Evaluate](../testable-agent-evals/summary.md) | Testing / 回归实现 | 测试接口、负对照、经验 all-pass 与概率估计；compare 不把用例删除自动当回归 |
| [Baseten internal agents](../baseten-internal-agents/summary.md) | 生产质量与上下文 | 共享数据、派生知识失效、来源追溯与真实业务 eval |
| [Agent runtime recovery](../agent-runtime-recovery/summary.md) | 状态故障与结果验证 | UNKNOWN、幂等键、远端取消、恢复授权与版本验收 |
| [R³](../r3-improve-the-improver/summary.md) | 自改进实验的可信度 | solver / editor / improver 分离，选择集偏差与独立任务确认 |

### 带批注的入门阅读：Evals: how to know whether an AI system actually works

[Sergii Makarevych 原文](https://x.com/i/article/2106452411397165056) · [分享帖](https://x.com/sermakarevich/status/2106453816757354947)。原帖及文章镜像标注 2026-10-03；2026-12-26 读取正文，通过 FxTwitter 公共镜像访问。它以支持助手贯穿任务、grader、误差条、分层评估和持续回归，适合建立概念，作为本页补读而不新增独立条目。

补充阅读价值 **3.5/5**：教程结构清楚，但统计和通用性表述需修正。本文给出的示例运行数字是作者报告；本库未找到并运行其完整教程来独立复核，未逐篇验证全部引用论文。不归档全文或附图。

阅读批注：

- 区间包含零表示证据不足以支持预设的差异判断，不证明差异为零，也不能直接用于非劣效结论。
- κ=0.6/0.8 不是跨领域的上线标准；同时报告误接收、误拒绝、样本构成与不确定性。
- 从同一手册生成问题与 gold 不保证二者正确；需独立核验可解性、事实和歧义。
- 代码 grader 可检查数据库终态、算术与业务不变量，不能一概称为只懂格式。规则本身同样需要测试。
- Benchmark 可以评测整个 agent 系统，不只评测裸模型；软件缺陷也会产生看似合理的错误结果。
- 根据测试输出设计或调整 grader 后，该批数据已参与开发。后续可靠性判断需要新的独立确认数据。
- 60 个案例的检出能力取决于目标效应、配对不一致率、显著性水平、功效和聚类；不能把某次区间宽度当普适“检测下限”。
- 多 judge、换模型家族、置信度阈值都需本地校准，不能视为消除偏差或注入风险的保证。

这篇与上面的可测试架构文章互补：前者作概念入口，后者用于检查实现。落地见 [实践路线 §18](../../plans/agent-eval-project-roadmap.md#18-分层测试接口与门禁负对照)。

## 如何维护

新增材料先进入普通 notes 条目，保留原文、版本和局限，再按它回答的问题加入本页。每个主题优先保留基础方法与有独立证据的增量；同一文章可以跨主题，但不为凑数量重复列出。排名与阅读顺序是编辑判断，不代表方法效果排名。

相关：[Anthropic Agent Engineering 阅读地图](anthropic-agent-engineering.md) · [Harness-level RSI](harness-level-rsi.md)。
