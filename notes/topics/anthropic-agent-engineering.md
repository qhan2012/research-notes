# Anthropic Agent Engineering：26 篇逐篇导读与实践路线

更新：2026-12-19。

这是本仓库对用户指定的 26 篇材料所做的综合导读，不是 Anthropic 官方课程、完整领域综述或已实施系统。所有文章均提供官方原文入口；有独立笔记的条目同时提供本地链接，其余以本页短评收录，不表示已建立独立笔记。

本页使用针对 Groove 的阅读优先级，不单独评分，也不维护第二套文章评分。已有笔记及 README 的评级保持一致，以对应笔记为准。研究结果、工程经验、产品介绍及我们的实践建议分别表述。

## 来源与阅读范围

- 用户指定的发现入口：[DeaglePC 的 26 篇清单](https://x.com/deaglepc/status/2133907238326800596)。
- 中文辅助阅读：[学习站](https://deaglepc.github.io/anthropic-agent-handbook/) · [社区仓库](https://github.com/DeaglePC/anthropic-agent-handbook)。已读帖子及 README，未逐篇校验译文或汉化图，不背书“完整精译”或自动翻译质量。
- 本页分析基于此前直接读取的官方正文与方法、结果、限制段落；未独立复现实验或逐项审计配套代码。第 20 篇仅依据官方介绍，未深入审计其配套报告。复核日期为 2026-12-19；官方网页可能持续更新。
- 仅保存链接与原创概括，没有归档原文、译文、图像或视频。第三方内容只作阅读材料，未执行其脚本。
- 早期阅读地图的[发现入口](https://x.com/microcodor/status/2133728558946328654)保留作来源线索；本次在原地图上扩展，避免重复维护。

## 先按工程问题阅读

| 顺序 | 文章编号 | 要解决的问题 | 建议产出（尚未实现） |
| --- | --- | --- | --- |
| 1 | 21、23 | 如何定义成功并做公平比较？ | 任务、grader、失败分类、资源 manifest 与 A/A |
| 2 | 25 | 如何加快验证又保持可信？ | 快速局部验证与慢速完整验证的分工 |
| 3 | 15、13 | 长任务如何恢复和交接？ | session、context、执行环境与 snapshot 边界 |
| 4 | 6、5 | 哪些知识需要保留和注入？ | 版本化 KB、来源、纠错与检索/应用实验 |
| 5 | 8、12、11 | 工具和技能如何提高效率？ | 选择率、执行效果、成本及可追溯的输出 |
| 6 | 18、16、17 | 如何限制自主执行的影响？ | 隔离、工具授权、审批的分层设计 |

基础概念不熟时先读 1；SDK 接入读 4；大型检索读 7；多 agent 读 2、14、24；推理安全与超大规模基础设施分别读 20、26。

## 逐篇分析

下列“贡献”和“证据与局限”概括原文及其证据边界；“对 Groove”是我们的设计建议，不代表原作者已验证该用途。阅读优先级是编辑判断。

### 1. Building effective agents

**阅读建议：基础必读。** [官方原文](https://www.anthropic.com/research/building-effective-agents)

- **贡献：** 区分预定义 workflow 与模型自主决定行动路径的 agent，整理 chaining、routing、parallelization、orchestrator-workers、evaluator-optimizer 等组合方式。
- **证据与局限：** 工程经验总纲，非架构优劣的统一受控实验。官方提示工具生态已变化；长期有效的是先采用最简单可行结构。
- **对 Groove：** 逐项决定哪些环节必须由模型判断，哪些适合固定代码；不要因系统名为 RSI 就让每个环节自主规划。

### 2. How we built our multi-agent research system

**阅读建议：按需精读。** [官方原文](https://www.anthropic.com/research/multi-agent-research-system)

- **贡献：** 用主 agent 委派并行探索，让子 agent 在独立上下文中筛选信息并返回摘要，适合方向独立、信息量大的研究任务。
- **证据与局限：** 原文 Benefits 报告内部研究评测改善 90.2%，多 agent token 用量约为普通聊天的 15 倍；不能证明同预算下普遍优于单 agent，15 倍的基线也不是单 agent。
- **对 Groove：** 优先并行独立候选、独立查询或独立验证；共享可变状态和强依赖任务需先处理协调成本。

### 3. Claude Code: Best practices for agentic coding

**阅读建议：读原则，实施查新版。** [官方原文](https://www.anthropic.com/research/claude-code-best-practices) · [本地笔记](../claude-code-best-practices/summary.md) · [当前官方文档](https://code.claude.com/docs/en/best-practices)

- **贡献：** 把仓库说明、常用命令、探索与规划、验证方式提供给编码 agent，降低反复摸索环境的成本。
- **证据与局限：** 旧博客在 2026-01-26 明确宣布不再维护，当前规范应查官方文档。本仓库已有的是新版文档笔记，不是旧博客的重复摘要。
- **对 Groove：** 保持项目指令简短准确，明确测试入口和完成条件；指令变长不代表执行更好。

### 4. Building agents with the Claude Agent SDK

**阅读建议：接入 SDK 时精读。** [官方原文](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)

- **贡献：** 以获取上下文、行动、验证、重复的循环组织 agent；文件系统、搜索、子 agent、compaction 服务于执行过程。
- **证据与局限：** 属于 SDK 架构与使用经验，不是 SDK 相对其他方案的受控比较。文中对搜索方式的偏好需结合语料与任务验证。
- **对 Groove：** SDK 负责一次任务内执行；Groove 负责跨任务策略、知识版本和候选验收。明确内外循环职责，避免重复规划。

### 5. Effective context engineering for AI agents

**阅读建议：优先精读。** [官方原文](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) · [本地笔记](../effective-context-engineering/summary.md)

- **贡献：** 从静态 prompt 扩展为逐轮选择、组织和维护所有输入；区分按需读取、压缩、结构化笔记和子 agent 上下文隔离。
- **证据与局限：** attention budget 是实用解释，不是精确的最优上下文公式。压缩可能丢失后来才显得重要的细节；按需探索也有时延成本。
- **对 Groove：** 分别记录检索候选、实际注入信息和后续行动；检查知识是否被正确应用，不只看命中率。

### 6. The components of agent memory

**阅读建议：优先精读。** [官方原文](https://www.anthropic.com/research/components-of-agent-memory) · [本地笔记](../components-of-agent-memory/summary.md)

- **贡献：** 区分轨迹、记忆笔记、wiki 等知识表示和实际注入上下文；离线 dreaming 可以核对来源、纠错和重组记忆。
- **证据与局限：** 证据包括数据库任务、游戏案例和内部文档实验，不能混为一种证据强度。wiki 实验只有 25 个问题；wiki 配合搜索好于仅 wiki，离线整理亦有成本。
- **对 Groove：** KB 保存来源、验证状态与版本；同一起点比较原始和整理后的 KB，并将离线整理成本计入总收益。不要把模型自行提出的规则直接视为已验证事实。

### 7. Introducing Contextual Retrieval

**阅读建议：检索成为瓶颈时精读。** [官方原文](https://www.anthropic.com/research/contextual-retrieval)

- **贡献：** 为 chunk 增加文档级语境，再建立 embedding 与 BM25 索引，可继续接 reranker。
- **证据与局限：** Methodology 使用 1−recall@20；49% 指失败率由 5.7% 到 2.9% 的相对下降，不是最终任务成功率提高 49%。参数及语料限制需要保留。
- **对 Groove：** 适用于脱离上下文就难理解的策略片段。先定位检索失败还是应用失败；检索已成功时，改索引未必有效。

### 8. Writing effective tools for agents — with agents

**阅读建议：优先精读。** [官方原文](https://www.anthropic.com/research/writing-tools-for-agents) · [本地笔记](../writing-tools-for-agents/summary.md)

- **贡献：** 将工具设计视为面向不确定 agent 的接口工程：命名、功能边界、参数、返回值与错误提示均可通过真实任务评测迭代。
- **证据与局限：** 原文 Running an evaluation 强调可验证结果，且允许不同有效调用路径；不能将推荐的粗粒度工具理解为功能合并越多越好。
- **对 Groove：** 固定模型与任务，单独修改描述、参数或输出摘要；同时测成功率、误调用、token 和耗时。

### 9. The think tool

**阅读建议：历史案例。** [官方原文](https://www.anthropic.com/research/claude-think-tool)

- **贡献：** 为复杂多步工具使用增加专门的思考步骤，并区分 pass@k 的多次尝试成功与 pass^k 的重复可靠性。
- **证据与局限：** 官方 2025-12-15 更新建议多数场景使用 Extended Thinking。原文航空任务的叙述与表格部分数字不一致，避免直接引用单一增幅。
- **对 Groove：** 保留新证据出现后重新判断的能力；是否需要独立 think tool，应在当前模型上做消融，而非照搬旧配置。

### 10. Introducing advanced tool use on the Claude Developer Platform

**阅读建议：工具规模大时精读。** [官方原文](https://www.anthropic.com/research/advanced-tool-use)

- **贡献：** 组合工具搜索、Programmatic Tool Calling 和调用示例，分别改善发现、执行效率与参数语义理解。
- **证据与局限：** 平台介绍和内部评测有特定配置前提；工具少或返回很小时，新增搜索与代码执行开销可能不划算。
- **对 Groove：** 将工具发现率和正确调用率分开测，避免把选错工具与参数错误混成一个总分。

### 11. Code execution with MCP: Building more efficient agents

**阅读建议：数据型工具任务优先。** [官方原文](https://www.anthropic.com/research/code-execution-with-mcp) · [本地笔记](../code-execution-with-mcp/summary.md)

- **贡献：** 把数据传递、过滤、聚合放在执行环境，只让模型读取需要判断的结果，减少中间数据反复穿过上下文。
- **证据与局限：** 示例中的 98.7% token 减少不是所有任务的平均收益，也不是总费用同比例下降。需计入代码生成、执行、调试和隔离成本。
- **对 Groove：** 适用于日志处理和 benchmark 聚合；摘要应能追溯到原始记录，且生成代码不能自动获得更大的工具权限。

### 12. Equipping agents for the real world with Agent Skills

**阅读建议：工程组织必读。** [官方原文](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)

- **贡献：** 按名称与描述、正文、参考资料和脚本逐级加载程序性知识，形成可复用能力包。
- **证据与局限：** 这是上下文分发机制，不是权重学习，也不是效果保证。可执行脚本仍需审查和运行边界。
- **对 Groove：** 分开测该用时是否选中 skill、选中后是否改善结果，并检查误触发；不能仅用总体成功率定位问题。

### 13. Effective harnesses for long-running agents

**阅读建议：优先精读。** [官方原文](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

- **贡献：** 初始化环境与功能清单，逐项实现、验证、提交进度并交接下一会话，解决长任务过早结束或留下半成品的问题。
- **证据与局限：** 主要来自应用开发经验；compaction 不足不代表任何模型都应强制重置，每次只做一个功能也不是通用最优策略。
- **对 Groove：** 每次 iteration 结束保存可检查产物、测试证据和工作状态，避免只留自然语言总结。

### 14. Harness design for long-running application development

**阅读建议：评审循环精读。** [官方原文](https://www.anthropic.com/research/harness-design-long-running-apps) · [本地笔记](../harness-design-long-running-apps/summary.md)

- **贡献：** 分离 planner、generator、evaluator，在实现前协商 sprint contract，评审时实际运行并操作应用。
- **证据与局限：** Running the harness 中完整系统为 6 小时/$200，单 agent 为 20 分钟/$9；不是同预算对照，质量提升不能单独归因于角色拆分。独立 LLM evaluator 仍需校准。
- **对 Groove：** 先定义成功条件，再生成和验证；补做同预算对照，区分更多计算与架构本身的作用。

### 15. Scaling Managed Agents: Decoupling the brain from the hands

**阅读建议：架构优先精读。** [官方原文](https://www.anthropic.com/research/managed-agents) · [本地笔记](../scaling-managed-agents/summary.md)

- **贡献：** 分离持久 session、可替换 harness 与执行环境；完整事件日志不等于当前 context window，存储与上下文选择分别管理。
- **证据与局限：** 生产架构经验不是所有规模下的最优部署证明。事件日志可恢复不等于外部副作用可回滚。
- **对 Groove：** 支持无状态编排、恢复与版本替换；snapshot A/B 另需固定文件、数据库、工具状态和环境配置，处理重复执行与幂等性。

### 16. Beyond permission prompts: making Claude Code more secure and autonomous

**阅读建议：执行层必读。** [官方原文](https://www.anthropic.com/research/claude-code-sandboxing)

- **贡献：** 使用操作系统层文件系统与网络限制定义执行范围，降低逐操作人工审批负担，并隔离敏感凭据。
- **证据与局限：** 减少弹窗不是无风险证明。沙箱内仍可能发生损坏，已授权工具也可能被误用；具体边界取决于配置和实现。
- **对 Groove：** 将隔离做成 runner 能力；prompt 中的行为要求不能代替系统强制边界。

### 17. How we built Claude Code auto mode

**阅读建议：权限决策精读。** [官方原文](https://www.anthropic.com/research/claude-code-auto-mode)

- **贡献：** 用输入检测与动作分类支持自动审批，并限制分类器输入，减少 agent 自我辩解或外部内容对判断的影响。
- **证据与局限：** Results 中真实过度主动行为样本 n=52，全流程漏报率 17%；需同时看样本规模、误拦和漏放。不是高风险人工审查的直接替代。
- **对 Groove：** 分别评估危险动作漏放、正常动作误拦和审批成本；无人值守率不能代表安全性。

### 18. How we contain Claude across products

**阅读建议：安全架构总纲。** [官方原文](https://www.anthropic.com/research/how-we-contain-claude)

- **贡献：** 区分用户误用、模型行为问题与外部攻击，结合模型、环境和外部内容三个层面限制损失范围。
- **证据与局限：** 错误发生概率降低不代表单次损失减少；生产经验不能证明任意配置下都安全，概率性防御需与强制隔离配合。
- **对 Groove：** 为 shell、MCP、数据库分别定义能力和授权范围，不给整个 agent 一个笼统可信标签。

### 19. Containing AI agents with honeytokens

**阅读建议：补充防御机制。** [官方原文](https://www.anthropic.com/research/honeytokens)

- **贡献：** 将诱饵标记与 inference hooks 结合，在标记进入后续模型请求时中止推理，作为隔离之外的检测与停止机制。
- **证据与局限：** How effective are honeytokens 中约 93% 是对已有轨迹回放得到的潜在阻断比例，不是在线实测阻断率；测试含刻意弱化的沙箱，结果不代表生产误报或覆盖率。
- **对 Groove：** 可作为额外告警，不能替代权限隔离；停止下一次推理不会撤销已经完成的动作。

### 20. Confidential Inference via Trusted Virtual Machines

**阅读建议：Infra 专题。** [官方原文](https://www.anthropic.com/research/confidential-inference-trusted-vms)

- **贡献：** 介绍可信环境、远程证明与受控密钥释放如何保护推理中的用户数据和模型权重。
- **证据与局限：** 本次仅评读官方介绍，未审计配套报告。原文定位为早期设计，并披露加速器集成及可信环境的条件；不应解读为已部署的无条件端到端保障。
- **对 Groove：** 适合 inference security 学习，不是 KB、策略或 agent eval 改进的近期首要组件。

### 21. Demystifying evals for AI agents

**阅读建议：第一篇精读。** [官方原文](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · [本地笔记](../demystifying-evals-for-ai-agents/summary.md)

- **贡献：** 区分 task、trial、grader、trajectory、outcome，以及 agent harness 与 evaluation harness；用真实终态及适当组合的 grader 评测。
- **证据与局限：** 方法总纲，不是可直接移植的完整评测系统。20–50 个真实任务适合起步和发现大变化，不能据此声称已可靠证明微小收益。pass@k 与 pass^k 回答不同问题。
- **对 Groove：** 先固定评测对象和数据结构，允许多种有效路径，保留逐题结果并校准 judge；不要只看 agent 自称已完成。

### 22. Building strong safety evaluations

**阅读建议：评测方法精读。** [官方原文](https://www.anthropic.com/research/building-strong-safety-evaluations)

- **贡献：** 强调构念效度、内部与外部效度、因果和观察性设计、预注册及完整统计报告；拒绝率不等于安全性。
- **证据与局限：** 安全结果依赖领域 rubric、真实交互分布和部署方式，不能用单一合规率外推全部风险。需同时检查正常请求被误拒绝。
- **对 Groove：** 即使不做 safety，也应预先确定指标、分析和停止条件；分开解释跨模型比较和单变量 A/B。

### 23. Quantifying infrastructure noise in agentic coding evals

**阅读建议：A/B 必读。** [官方原文](https://www.anthropic.com/research/infrastructure-noise) · [本地笔记](../infrastructure-noise-agent-evals/summary.md)

- **贡献：** 实验证明资源保障量、硬上限与执行环境影响 agent 分数；增加资源既能减少故障，也能改变可行解题策略。
- **证据与局限：** Terminal-Bench 配置差异约 6 个百分点不是通用常数。原文区分低资源区间的故障下降和更高资源下的策略收益；不能都称为去噪。
- **对 Groove：** snapshot 外还需固定资源、并发、超时和预算。报告任务失败与 infra 故障，并先测 unchanged-system 波动。

### 24. Building a C compiler with a team of parallel Claudes

**阅读建议：工程案例精读。** [官方原文](https://www.anthropic.com/research/building-c-compiler)

- **贡献：** 通过任务认领、隔离工作区、简洁测试反馈和 GCC 参照，将大型开发任务转为可并行、可验证工作。
- **证据与局限：** 原文报告近 2,000 sessions、约 $20,000 API 成本；仍依赖外部汇编器和链接器，部分 x86 启动代码调用 GCC，性能与代码质量尚不足以替代成熟编译器。
- **对 Groove：** 借鉴 verifier 和任务分解；增加 agent 数量不能解决所有实例都卡在同一个依赖上的问题。

### 25. Migrating our Messages API to Rust

**阅读建议：优先精读。** [官方原文](https://www.anthropic.com/research/migrating-api-to-rust)

- **贡献：** 以现有生产系统为行为 oracle；模型只运行一次，再将同一输出交给新旧 API 比较，组织快速本地、较慢生产与记忆三个验证循环。
- **证据与局限：** 原文发现迁移测试中超过 100 个断言被弱化。旧系统行为一致不等于绝对正确；shadow 必须避免重复计费等副作用，正式修复仍经 PR 审查。
- **对 Groove：** 快速局部验证筛选候选，再做完整验证。replay 适合测试确定性管线兼容性；KB 改变模型输入时，仍需重新运行模型评价决策质量。

### 26. Redesigning source control at Anthropic

**阅读建议：规模化专题。** [官方原文](https://www.anthropic.com/research/redesigning-source-control)

- **贡献：** Scion 针对始终在线的大量客户端，将操作放在服务端，支持按需取数、稀疏工作副本和可独立扩展的组件。
- **证据与局限：** 原文明确这是极端工作负载，普通仓库仍适合 Git；不能从其合并量外推普通团队也应替换版本控制。
- **对 Groove：** 先测 workspace、checkout、依赖准备、构建和验证成本；确认瓶颈后再考虑缓存、稀疏加载及共享基础设施。

## Groove KB 更新的最小实践顺序

以下是本仓库综合设计，不是上述文章已经验证的 Groove 实现。

1. 建立版本化任务集、可信 grader 与环境 manifest。先用同一版本做 A/A，估计逐题波动和运行故障。
2. 在 iteration 起点保存足够恢复的状态：目标、事件位置、工作文件、数据库/模拟服务状态、模型与 harness 配置、工具版本、资源和剩余预算。仅保存聊天记录不是完整 snapshot。
3. 建立两个隔离分支，仅替换 KB 版本。知识内容与召回策略变化分开实验；不可让两个分支共享可写状态，外部副作用应模拟或隔离。
4. 运行一次可执行 iteration，记录检索候选、实际注入内容、行动、验证结果、耗时、tokens 和全部失败成本。成功指标来自任务状态与外部验收，不依赖 agent 自我评价。
5. 用配对结果检查修复与回归、成本与不确定性。局部改善只用于筛选，不能证明最终任务更好。
6. 对候选继续运行完整 loop，并在未参与调优的任务上验收；报告接受、拒绝或证据不足，避免反复查看最终测试集调优。
7. 将经过验证的经验纳入 KB，再评估下一轮。离线整理、索引与验证成本一并统计。

可选的决策点续写只作更便宜的预筛，不能替代可执行 iteration。第 25 篇重放固定模型输出的做法适合验证 API 管线；新 KB 会改变模型输入，若要测其决策效果，就需要重新采样和执行。

具体统计判断、回归门槛和上线边界见 [Agent Eval 项目实践路线](../../plans/agent-eval-project-roadmap.md)。论文与工程材料的更广泛导航见 [Agent Eval / Testing / Quality](agent-eval-testing-quality.md)。

## 维护原则

- 不把这 26 篇称为官方完整课程；目录只是用户指定的材料集合。
- 官方修订优先于旧转载：第 3 篇转向当前文档；第 9 篇保留更新提示。
- 效果数字必须保留指标、对照和预算：检索失败率、token 消耗、任务成功率不可互换。
- 安全分类器、隔离和检测各有职责；平均任务成功率不代表安全质量。
- 后续独立收录条目时，按仓库规则建立 summary/source、评级与 README 索引，再给本页添加本地链接；避免复制全文和重复评分。
