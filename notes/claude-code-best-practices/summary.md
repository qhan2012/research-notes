---
rating: 4.5
tags:
  - agent-harness
  - context-engineering
  - skills
  - verification
  - security
---

# Best practices for Claude Code

**Type:** Official engineering documentation / Agent Harness best practices  
**Publisher:** Anthropic (Claude Code Docs; individual author not specified)  
**Publication date:** Not stated; living documentation  
**Accessed:** 2026-12-01  
**Source:** [Official documentation](https://code.claude.com/docs/en/best-practices) · [Source record](source.md)

## TL;DR

本文不是一份 Prompt Engineering 技巧大全，而是解释**何时让 LLM 自主判断、何时由 Agent Harness 强制执行、以及如何让 Agent 的工作结果可验证**。官方的核心框架可以压缩为：

1. **Tell Claude what it can't see：** 只提供代码中无法自行发现的知识、意图和约束。
2. **Give Claude a check to run：** 把完成标准转化成可执行、可观察的检查。
3. **Enforce rules that can't have exceptions：** 将硬性规定放入 Hooks / Permissions / Sandbox，而不是依赖提示词。
4. **Change defaults only when necessary：** 根据实际 Token、延迟、打断和安全成本调整模型、Effort、上下文与 Subagents。
5. **For unattended runs：** 明确成功条件、权限范围、成本上限和最终人工签核。

**最重要的工程原则：LLM 负责具有例外和判断空间的决策；Harness 负责不允许例外的执行约束。**

本文是 Anthropic 对其产品的实践指南，**不是对这些建议进行随机对照或跨 Harness 基准评测的研究论文**。

## Key Insights

### 1. Non-deterministic vs. Deterministic Instructions

| Model-mediated（非确定性） | Harness-enforced（系统强制） |
| --- | --- |
| Prompt、`CLAUDE.md`、模型自行选择的 Skill | Hooks、deny rules、sandbox、managed settings |
| “优先使用已有模块” | “绝不读取某个 secrets 目录” |
| “实现后运行测试” | Stop Hook 执行测试；CI / branch protection 设立交付门槛 |
| 适合有判断空间的约定 | 适合不可违反的约束 |

模型读到指令并不等于指令一定执行。把必须每次执行的检查写进 `CLAUDE.md`，再用 ALL CAPS 或 IMPORTANT 强调，不能代替硬约束。

*边界：* 官方也特别指出，Hook 若使用 `prompt` 或 `agent` 类型来调用另一个模型，其判断依旧是非确定性的。命令式 / HTTP / MCP Tool Hook 才能对执行步骤形成系统级控制，但其脚本和工具自身仍可能失败。（原文：*Deterministic and non-deterministic instructions*；*Enforce the rules that can't have exceptions*）

### 2. Minimal Context：只写 Agent 自己找不到的事实

- 在 `CLAUDE.md` 中保留具体测试命令、项目特有的陷阱、历史决策、反直觉约定，以及已经重复纠正过的问题。
- 能从代码、测试、配置直接发现的目录布局和框架约定，通常不必重复解释。
- 只适用于某些路径的规则放入有 `paths:` 限定的 `.claude/rules/`。
- 长流程或团队专有知识放入 `Skills`，按需加载完整内容；对高副作用 Skill 可禁用模型自主触发。
- CLI 优先解决已有系统的访问需求；无 CLI 时考虑 MCP。连接过多 MCP Server 也会增加上下文开销。

这份建议与“越完整的全局指令文件越好”的旧习惯相反。它优先减少冗余和维护负担。（原文：*Tell Claude what it can't see*）

### 3. Verifiable Goals：让完成条件可执行

Agent 会在“看起来完成”时停止；要避免假完成，应给出它可以检查的信号：

- 单元或集成测试及 Exit Code；
- Typecheck / Lint；
- Golden fixture 的输出对比；
- 对照设计稿的 UI 验证；
- 按 Spec 逐项评审。

官方给出从弱到强的几种机制：

1. Prompt 请求模型执行检查。
2. `/goal` 在轮次后核查目标并决定是否继续。
3. Stop Hook 在模型尝试结束时运行脚本；例如返回特定状态码时继续阻止结束。
4. 独立 `/code-review` 或只读 Reviewer 检查实现与 `SPEC.md` 的差异。
5. 最终由 CI、Branch Protection 和人工 Review 决定是否合入。

**“Tests passed” 是 Claim；实际测试命令、输出和可重现的运行证据才便于审查。** 测试绿灯只能证明测试覆盖的性质，不能自动证明需求全部实现。（原文：*Give Claude a check to run*）

### 4. Independent Review：看 Spec 与 Correctness，而不是无限找 Style

作者建议让没有参与代码生成的 Reviewer 对照 Spec 检查：

- 每个 Requirement 是否完成？
- 重要 Edge Cases 是否有测试？
- 有哪些真正影响 Correctness 的 Gap？

特别提醒 Reviewer 跳过 Style 类意见，否则容易产生无意义的重构、抽象层和测试。

独立 Reviewer 的价值是**不同上下文和较少的先入为主**，不是同一个任务换个 Subagent 就会自动更聪明。（原文：*Review against your spec*；*Know what subagents cost*）

### 5. Cost, Context and Steering

- 不同任务的上下文应尽量隔离；长 Session 混入多个不相关任务会持续增加请求成本。
- 使用 `/usage` 观察花费，再考虑 `/clear`、`/compact`、模型和 Effort 选择。
- Subagents 适合独立并行工作、隔离大量输出、提供独立审查或缩小权限，但增加 Token 消耗；新 Agent 需要重新发现上下文，甚至可能更慢。
- 发现 Agent 方向偏离时应尽早中断和纠正；连续失败的修正可能让污染的上下文越积越多，重新整理 Prompt 并开启新 Session 往往更好。
- 根据任务难度调整 Effort，而不是靠重复使用 “think harder” 等口号。

文档所述模型名称、默认权限模式、缓存 TTL、上下文窗口大小和具体 CLI 命令**属于 2026-12-01 的产品状态**，不应视为长期固定的 API 合约。（原文：*Change a default*；*Steer the session*）

### 6. Unattended Runs：离线自主执行前的五个问题

1. **Definition of Done：** 是否写下明确的目标或 Spec？
2. **Verification：** Agent 是否可以检查自己的工作？
3. **Permission Boundary：** 它能触碰哪些资源、分支和工作区？
4. **Budget / Stop Condition：** 如何限制回合、时间或成本？
5. **Human Sign-off：** 结果提交到哪里，谁负责不可逆操作的批准？

对于并行开发，作者建议分别使用独立 worktree，减少文件修改冲突；对云端或定时工作，应限制权限，并让分支保护成为不可绕过的最后一道关卡。（原文：*Let Claude run without you*）

## Technical Details

### 典型职责映射

| Concern | Claude Code 的做法 | 一般化 Harness 设计 |
| --- | --- | --- |
| 隐藏业务意图 / 非显然约定 | Prompt、`CLAUDE.md` | Task Spec / Dynamic Context |
| 按需加载流程知识 | Skill | Skills Registry |
| 有例外的工程策略 | Model Judgment | Planner / Strategy |
| 不可违反的策略 | Hooks / Deny / Sandbox | Policy Enforcement |
| 是否满足完成标准 | Tests、`/goal`、Stop Hook、Review | Verifier + Objective Checks |
| 控制资源 | Effort、max turns/budget、model selection | Budget / Scheduler |
| 隔离并行工作 | Subagents、worktrees | Worker Isolation |
| 结果审批 | Branch protection、human approval | Approval Gate |

上表右列为**通用化设计推论**，不是 Anthropic 声称实现了 groove/RSI 的架构。

### 例子：把软指令升级为系统边界

**软指令：**
`Always run tests before declaring done.`

**更可靠的链路：**

1. 在任务输入中指定正确测试命令及成功标准；
2. Agent 执行测试并保留命令、日志和 Exit Code；
3. Harness 的可执行 Stop Hook 或 CI 在交付前再次检查；
4. 测试无法证明的场景由独立 Reviewer 或人工审核；
5. 对高风险提交继续使用权限控制和分支保护。

不要简单把“写了 Stop Hook”当作绝对安全：Hook 可能失败、超时、覆盖不全；要显式设计 `onFailure: block` 等失败行为并测试 enforcement。

### 例子：上下文信息的归属

- **Task Spec：** “修复 timeout 后的 token refresh；新增回归测试”属于本次任务的意图。
- **CLAUDE.md：** “本仓库运行单个测试的命令及 DB 准备条件”属于持续使用的非显然规则。
- **Skill：** “生产发布流程”属于按需加载的团队操作手册。
- **Harness Policy：** “未经审批不得推送生产分支或读取机密”属于必须强制的权限边界。

## Critical Analysis

1. **厂商建议并非独立 Benchmark。** 文章没有报告结构化的 A/B 试验或跨模型结果；“当前模型已足够好，不再需要某些旧习惯”应被理解为 Anthropic 对自家产品的经验建议。
2. **Deterministic 不等于全面正确。** 系统能强制“执行某个测试”，不意味着该测试具有足够 Coverage；正确性仍依赖 Test Oracle、Spec 和独立证据。
3. **权限规则有边界。** 文档明确说明，某些读文件的 deny patterns 无法阻止由脚本间接读取文件；仅靠工具级过滤不能替代操作系统 Sandbox 与组织权限。
4. **短指令有前提。** 当模型对领域、隐含设计约束或新环境不了解时，必要背景仍需明确提供。原则是删除能发现的冗余，而不是人为压缩关键信息。
5. **版本依赖性高。** Auto Mode、模型与 Effort、`/goal`、`/verify`、`--bare`、缓存等细节可能变化，实际配置前需要查阅当时的官方文档。
6. **Subagent 的效果高度依赖任务结构。** 对可并行、低通信任务很有帮助；跨 Agent 高频沟通、上下文重复获取和文件冲突可能抵消收益。这可与 [Erwin 的 Multi-Agent Orchestrator 笔记](../multi-agent-orchestrator-from-scratch/summary.md)对照阅读。

## Takeaways

- **For Agent users:** 精确描述成功标准；优先提供可执行检查和原始证据，而不是反复叮嘱“认真完成”。
- **For Repository instructions:** `CLAUDE.md` / `AGENTS.md` 只保留非显然知识和最小流程；具体工作流交给按需加载的 Skill。
- **For Harness design:** 明确区分 Model Judgment、Deterministic Enforcement、Objective Verification、Human Approval；不要把硬性安全策略仅写在 Prompt 中。
- **For groove / RSI（工程推论）：** 保持 Stateless Orchestrator loop；Planner 选择 Strategy，Executor 执行；Verifier 使用独立的可运行证据判断；Harness 管理硬约束、隔离、成本和提交边界。将 Agent Memory 的 Retrieval、Application 与 Verification 分开评测。
- **For expensive RSI evaluations:** 按成本和可靠性分层验证（快速局部检查 → 中等集成测试 → 昂贵 E2E）；让便宜检查先淘汰明显错误。此分层是结合 groove 需求提出的延伸，不是官方文档原有结论。
- **For this note:** 官方文档会持续更新；复用具体命令或安全边界时，以实时原文为准。

### Reusable skill: Agent Workspace Setup

[agent-workspace-setup / SKILL.md](addons/agent-workspace-setup/SKILL.md) 将 Greg Isenberg 的 [How to get dangerously good with AI agents](https://x.com/gregisenberg/status/2128546860163879229)（2026-12-03，[英文镜像](https://www.techtwitter.com/articles/how-to-get-dangerously-good-with-ai-agents-claude-grok-bot-gemini-etc-2128546860163879229)）转化为通用 Workspace 初始化协议。原文的七部分覆盖任务 Brief、Memory、Skills、Evals、Taste、并行 Agent 与定期 Review；建议阅读价值 4.0/5，不单独索引。

新增设计：按需加载上下文，将事实与偏好分离，基于真实接受/拒绝案例提议 Preference Assets，独立验收后晋升；默认从一个真实任务开始，不自动启用定时任务或覆盖现有指令。与 benchmark-builder、harness-audit 互补。该 Skill 是独立改编，原文无受控实验；尚未运行真实 Workspace 初始化或评测。原始 X 页面本次未重新核实，正文通过英文镜像阅读。


## 2026-12-23 更新：Boris Cherny 的工作流变化

本节依据 Boris Cherny 的 [12 条实践线程](https://x.com/bcherny/status/2135821781680509089)，经 [Thread Reader 镜像](https://threadreaderapp.com/thread/2135821781680509089.html) 阅读；第 10 条的性能目标另经 FxTwitter 核对。它是作者个人经验和团队自述，不是本页官方文档的新版本，也不是受控效果实验。上面的 2026-12-01 文档笔记和 Workspace Setup 改编保留其原有来源与日期。

### 作者报告了哪些变化

| 线程位置 | 本次实践 | 与既有笔记的关系 |
| --- | --- | --- |
| 1–2 | 主要使用 Projects、Tag 和云端执行，减少手动切换多个终端与维护本地 checkout | 执行入口和管理方式变化；不意味着本地工作或 CLI 不再适用 |
| 3、9 | 使用模型辅助权限判断，并自动化 review、修复 CI／评审问题、推进 PR 和审批 | 自动化减少打断；权限判定、质量审查和合入政策仍是不同职责 |
| 4 | 给 Agent 端到端检查环境，将验证流程写入 verify skill | 延续可执行验收原则；skill 本身不构成强制门禁 |
| 5–6、10、12 | 用 routines 执行维护与优化，给出高层目标，尝试更完整的任务 | 减少微观步骤规定；仍需提供验收标准、预算和范围 |
| 7–8 | 接入工作所需工具，记录产品原则、设计原则和 threat model | 补足模型无法自行推断的团队背景；工具接入不等于无限权限 |
| 11 | 用交互产物和解释视频帮助理解复杂系统、讨论设计 | 辅助人类理解；解释不能替代代码与运行证据 |

### 证据与适用边界

- 作者关于自动 review 更可靠的描述没有在该线程提供可复核对照数据。个人使用占比不是产品效果指标；不推导普遍生产率收益。
- Projects、Tag、auto mode、routines、模型名称和界面入口均按该日线程记录，不保证所有账户或组织可用；实际配置需另查当前产品文档。本次没有重审整页官方文档，也未测试这些功能。
- 高层目标允许 Agent 自主选步骤，但不省略成功条件、权限、资源上限与停止规则。领域知识不足时仍需必要背景。
- 模型辅助审批可能误判；不能将它等同于确定性权限隔离。自动 review 的采用也不自动授权任何仓库绕过现有合入政策。
- verify skill 描述如何自测；独立验收应使用受保护的判据和结果证据。测试通过只覆盖已验证性质。
- 文档中的人工签核建议与本线程的自动化审批自述具有不同场景和时间范围，保留差异，不拼接成统一默认配置。

### 对 Groove 的延伸设计（我们的建议，尚未实现）

将一次性优化扩展成可控的持续目标：监测指标 → 提出候选修改 → 隔离实验 → 独立验收 → 晋升或回滚。先选择一种维护任务，定义完成条件、允许改动范围、总预算和无人值守退出条件，再决定是否需要多个 worker。

比较周期任务与人工触发任务时，除成功率与运行成本，还记录人工打断次数、审核时间和回滚率。持续监测与重复调优会消耗验证集，应保留独立确认任务；不能仅因为 Agent 能长时间运行，就声称产生 RSI 收益。模型更新后重新测量哪些编排仍有价值。

本线程的补充阅读价值为 **4.0/5**：一手工作流经验，变化具体，但缺少受控效果证据；不独立索引。本页整体仍按官方文档的长期参考价值维持 **4.5/5**。

## 2026-12-26 更新：将更大的任务委派给 Claude Code

Addy Osmani 的 [How to hand Claude Code bigger work](https://x.com/i/article/2135994655087202304) 是实践教程，与 Boris 的工作流更新互补。本节只提炼可迁移的委派与验证原则；演示没有构成受控效果实验。

- 先把应用启动、依赖准备和关键路径验证整理成可维护的 skill。单测通过不能证明应用可启动；skill 提供操作流程，不自动成为强制验收。
- 委派目标、允许改动范围、预算与成功条件；大任务开始前先澄清影响实现的关键选择。不能把“让 agent 自主”理解成省略约束。
- Challenger 使用独立上下文并执行反例检查；第二个模型同意不是正确性证明。要求命令、产物及复现条件。
- 重复纠正时，区分缺失规则、缺失上下文和工具故障；不要每遇到一次错误就给 CLAUDE.md 加补丁。
- 交付报告列出改动、验证证据、未验证项、重要决策和停止原因；优先审查难以撤销的变化。

### Stop hook 与最终验收分离

[官方 Stop hooks 文档](https://code.claude.com/docs/en/hooks#stop)（2026-12-26 核对）说明：默认连续八次继续执行后，会覆盖下一次阻止并结束回合；工具调用会重置计数，上限可配置。产品版本可能变化。这是防循环机制，不是“验证成功”的证明。

因此把执行状态与接受状态分开：completed / blocked / budget-exhausted 描述运行为何停止；accepted / rejected / inconclusive 由独立验收决定。Stop hook 可提供快速反馈，CI 和受保护的 acceptance oracle 负责版本晋升。

文章建议 flaky 修复后连续运行 20 次。我们的统计提醒：若各次独立、失败概率仍为 5%，连续 20 次通过的概率约为 35.8%；不能据此证明已消除 flaky。先量化基线，再按要排除的失败率与置信要求确定样本。

对 Groove 的具体字段与回归场景见 [实践路线 §15](../../plans/agent-eval-project-roadmap.md#15-大任务委派与候选晋升契约)。这是尚未实现的设计，不代表已经验证长期自治或 RSI 收益。本次补充阅读价值 **4.0/5**，不单独索引；本页整体评分保持 4.5。

## Rating rationale

4.5/5：一手工程指南，验证、约束与上下文原则可复用；部分建议依赖具体产品版本。
