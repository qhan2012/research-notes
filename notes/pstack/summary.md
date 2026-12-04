---
rating: 4.5
tags:
  - agent-harness
  - skills
  - verification
  - evaluation
  - strategy
---

# pstack: practical engineering skills for coding agents

**Author:** Lauren Tan (poteto)  
**Published:** 2026; exact launch date not verified  
**Type:** Engineering  
**Source:** [Official repository](https://github.com/cursor/plugins/tree/main/pstack) · [Source record](source.md) · [MIT license](LICENSE)

## TL;DR

pstack 将 Agent 的工作方式分成任务路由、工程 Playbook 与专项 Skill。最值得复用的是证据驱动的工程执行：先确认任务和测量，再进行可隔离的尝试、真实验证与可审计决策。不是将所有说明注入每轮上下文，也不是把并行度当作质量。

## Key Insights

- **Mode / Playbook / Skill:** poteto-mode 根据任务选择流程，再读取适用的叶子技能和原则；README 当前列出 22 个 Playbooks。该分层为 Agent 的 Strategy 与 Skill 如何组合提供实际案例，并非 groove 架构的直接实现。
- **Evidence before conclusions:** benchmark-checklist 核查实际工作、错误、瓶颈、公平调优、理论上限和可重复性；blast-radius / interrogate 强调可执行证据而非大量未经验证的意见。
- **Verification as an asset:** create-verification-skill 和 create-formal-verification-skill 针对真实产品入口或高风险不变量生成可复用的项目级验证能力，并要求试运行。
- **Learning from work:** reflect 筛选持久经验，correct 优先通过架构或机械检查消除重复错误，no-prose 对剩余可选文本做消融。

## Technical Details

| Original | Mechanism | Local disposition |
| --- | --- | --- |
| [benchmark-checklist](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md) | 审核性能结果是否有效、可解释、可复现 | [performance-benchmark](addons/performance-benchmark/SKILL.md) |
| [hillclimb](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/hillclimb.md) | 冻结测量、每次尝试记录保留或撤销、停滞后改变方向 | [scientific-hillclimb](addons/scientific-hillclimb/SKILL.md) |
| [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md) | 启动、健康检查、真实入口、证据、清理、功能地图 | [verification-builder](addons/verification-builder/SKILL.md) |
| [create-formal-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-formal-verification-skill/SKILL.md) | 选不变量与工具、反例、失效变体、覆盖记录和同步 revision | [formal-verification](addons/formal-verification/SKILL.md) |
| [blast-radius](https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md) / [interrogate](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md) / [why](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md) | 间接影响、关键安全假设、对抗复现与设计历史 | [evidence-based-review](addons/evidence-based-review/SKILL.md) |
| [arena](https://github.com/cursor/plugins/blob/main/pstack/skills/arena/SKILL.md) | 独立候选、跨模型评估、选基底、吸收有效局部、重新验证 | [candidate-arena](addons/candidate-arena/SKILL.md) |
| [no-prose](https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md) / [correct](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md) | 文本消融和重复错误结构化修复 | 更新现有 [harness-audit](../freehand/addons/harness-audit/SKILL.md) |
| [reflect](https://github.com/cursor/plugins/blob/main/pstack/skills/reflect/SKILL.md) | 从授权 session 提炼持久、非重复的学习建议 | 更新现有 [agent-workspace-setup](../claude-code-best-practices/addons/agent-workspace-setup/SKILL.md) |
| [show-me-your-work](https://github.com/cursor/plugins/blob/main/pstack/skills/show-me-your-work/SKILL.md) | 可追溯决策记录、证据检查与交接 | 纳入 scientific-hillclimb，并在 workspace 中按需引用 |

作者的 no-prose 与此前用户提供的 instruction-pruning prompt 内容高度相似；不能据此确认原始 prompt 的确切传播来源。保留现有 harness-audit 的独立实验设计与来源说明，不重复创建相同技能。

## Critical Analysis

以下为独立分析。

- pstack 的实践经验、原则、工具接口不是对 Skills 有效性的独立 benchmark。尚未全面审计辅助脚本、维护流程或所有 Playbooks。
- Markdown 指令不能代替真实隔离、访问控制、预算、CI 与独立验收。原版 Cursor 绑定的自动派发、外部操作、PR shipping 和模型配置不直接移植。
- 固定重复次数是初始经验值，不保证统计精度。性能比较应考虑配对、漂移、测量边界、真实工作与失败成本；昂贵 GPU 试验可预注册分阶段筛选，确认不足时保持不确定。
- 拒绝所有未复现 Review finding 可能漏掉严重罕见风险；将 confirmed 与 plausible/unverified 分开，不虚构证明。形式化结果仅适用于模型、假设和界限，模型与实现之间仍需对应证据。
- 多模型评分不自动产生独立真值；候选相互隔离、隐藏评价与真实检查重要，分歧和资源限制都应记录。
- 反思并不自动获得修改生产资产的权限。重复错误不一定来自 Skill；先归因，再提出最小变更。

## Takeaways

六个新增 Skill 均为 Agent-agnostic 的独立改编，保留原作者及 MIT 许可，默认按需使用，不安装插件，不自动运行或推送其他项目。

对 GPU/RSI：用 performance-benchmark 验证测量真实性，再让 scientific-hillclimb 提出并试验单个假设；verification-builder 提供可重现产品行为入口；formal-verification 检查预算、重试、状态机等高风险性质；evidence-based-review 与 candidate-arena 对候选执行证据审查。通过 [harness-audit](../freehand/addons/harness-audit/SKILL.md) 和 [benchmark-builder](../benchmark-from-agent-trajectories/addons/benchmark-builder/SKILL.md) 进一步验证整个机制的净收益。

相关研究：[Dream-RSI](../dream-rsi/summary.md)（搜索策略）、[Harness²](../harness-squared/summary.md)（候选比较与组合）、[SIM](../self-improvement-memory/summary.md)（优化器记忆）、[GUARD](../guard-rsi/summary.md)（回归门禁）。上述映射和 GPU 适配是研究建议，并非已验证的组合架构。

## Rating rationale

4.5/5：源码中有明确的任务组织、测量检查、真实验证与学习闭环，长期工程复用价值高；缺少受控效果评价，部分机制依赖特定宿主，不能据此认定所有 Skills 有效。
