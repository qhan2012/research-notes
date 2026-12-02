---
rating: 4.5
tags:
  - human-ai
  - agent-harness
  - visualization
---

# Using Claude Code: The unreasonable effectiveness of HTML

**Author:** Thariq Shihipar  
**Published:** 2026-05-20  
**Source:** [Official article](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/) · [Example gallery](https://thariqs.github.io/html-effectiveness/) · [Source record](source.md)

## TL;DR

作者用 HTML 代替许多面向人的 Markdown 产物，希望通过更易导航、可视化且可交互的文档，让人继续参与 Agent 的关键决策。更一般的设计思想是按任务生成 Human-Agent Interface，而不是默认将所有信息表达为线性文本。

## Key Insights

- 表达形式应匹配人的阅读和决策任务；源文件的编辑便利性并非唯一目标。
- 临时交互界面可以把人的选择转换为结构化反馈，交还 Agent。
- 设计、实现与验收阶段可以共享可追溯的参考产物。

## Technical Details

原文 *Why use HTML?*、*Use cases* 和 FAQ 给出了作者的工程经验。HTML 能表达空间关系、视觉效果和交互；浏览器可直接展示文档。作者通常先生成探索材料，确定方向后形成实现计划，并将这些材料交给独立的实现和验证会话。

[配套 gallery](https://thariqs.github.io/html-effectiveness/) 展示了 20 个自包含 HTML 示例：

| Example | 适用问题 |
| --- | --- |
| [Three code approaches](https://thariqs.github.io/html-effectiveness/01-exploration-code-approaches.html) | 比较候选实现及取舍 |
| [Annotated pull request](https://thariqs.github.io/html-effectiveness/03-code-review-pr.html) | 阅读有定位的 diff 与注释 |
| [Animation sandbox](https://thariqs.github.io/html-effectiveness/07-prototype-animation.html) | 交互调整动画参数 |
| [Incident timeline](https://thariqs.github.io/html-effectiveness/12-incident-report.html) | 回顾故障过程 |
| [Feature flag editor](https://thariqs.github.io/html-effectiveness/19-editor-feature-flags.html) | 检查配置依赖并导出修改 |
| [Prompt tuner](https://thariqs.github.io/html-effectiveness/20-editor-prompt-tuner.html) | 编辑模板与预览样例 |

其中值得复用的是临时编辑器的 export 机制：让 UI 产生 JSON、Diff 或可交回 Agent 的文本，而不是只展示信息。原文没有提供可量化的 HTML/Markdown 效果对照。

## Critical Analysis

以下为本笔记的分析，而非作者报告的实验结果。

- **人机协作收益尚未量化。** 更吸引人阅读不等于理解更准确；精美可视化也可能让未经验证的结论显得可信。应测量决策正确率、阅读时间和错误发现率。
- **Token 和维护成本。** HTML 常有额外布局及脚本开销；生成、调试、修改和审查成本应纳入总成本。简单记录无需采用复杂界面。
- **Source of Truth。** 报告中的数值、代码和状态必须能追溯到原始记录。HTML 不宜成为唯一的持久化数据格式；生成时绑定来源版本，避免展示过时的状态。
- **安全边界。** Agent 生成的 HTML/JS 应视为不可信代码；限制脚本权限、网络访问和敏感数据暴露。不要把 UI 的自带校验当作真正的授权或验收机制。
- **反馈的语义。** 用户导出的结构化数据应通过 schema、版本与权限校验。对高风险操作需要明确确认，而不是把任何 UI 交互都视为执行授权。

## Takeaways

以下是针对 Agent System / groove 的建议，不是原文实现。

### 1. 将持久化资产与人类界面分开

| Object | Suggested representation |
| --- | --- |
| KB / Strategy / Skill | Markdown |
| Run state | JSON |
| Trace | JSONL + artifact references |
| Campaign report / observability view | Generated HTML |
| Human decision | Validated structured data |

保留现有 Agent-friendly canonical data；只有当任务确实需要比较、交互或解释时，生成对应视图。不要为了每种情况预先实现独立的 Dashboard。

### 2. Human-in-the-loop decision interface

例如，Planner 提出三种 GPU 优化方向；UI 展示假设、证据、预计收益、实验成本和风险。Human 选择方向并限定 GPU-hours，导出如下决策（示例，不是真实实验）：

```json
{
  "campaign_id": "example",
  "state_version": 3,
  "selected_strategy": "bottleneck-driven",
  "budget_gpu_hours": 8,
  "constraints": ["preserve correctness"]
}
```

Orchestrator 校验 state_version、预算、权限和约束之后再执行；Recorder 保存原始候选与实际决策。预估收益不应在界面中伪装成已验证结果。

### 3. Evaluation proposal

采用同一份输入数据和相同决策任务，对照 Markdown、静态 HTML 和交互式 HTML。控制内容、候选顺序与数据质量；评估决策准确率、阅读时间、错误发现率、反馈结构化程度、生成成本以及维护成本。使用未参与 UI 优化的任务做复验。

相关笔记：[Critical thinking when agents do the work](../critical-thinking-agents/summary.md) · [Claude Code verification](../claude-code-verification/summary.md) · [Agent trace evaluation](../practical-guide-evaluating-agent-traces/summary.md)。

**Follow-up design:** [MCP UI Bridge implementation plan](mcp-ui-bridge-plan.md) — 本笔记的独立工程延伸，未实现。

**Addon:** [interactive-html / SKILL.md](addons/interactive-html/SKILL.md) — 可直接注册的通用 Agent Skill（v1.0.0），涵盖交互界面选择、HTML 生成、结构化反馈、安全与验证。默认本地文件及显式反馈；可选接入已授权且可用的 UI Bridge。独立原创实践扩展，并非作者发布的 Skill；尚未在真实 Agent Session 中验证。

## Rating rationale

4.5/5：有明确的工程实践与可直接参考的交互示例，将 Agent 产出从单向文本扩展到双向人机协作，具备跨场景复用价值；但文章属于个人经验，没有受控的人类理解、效率或成本对照实验。
