# research-notes

A manually curated collection of high-quality technical knowledge, summarized and critically analyzed by AI.

Add a paper, engineering article, essay, or agent skill by sharing its URL with a coding agent working in this repository. Each entry lives in `notes/<slug>/` with a `summary.md` and a `source.md` (or an authorized original PDF / SKILL.md). See [AGENTS.md](AGENTS.md) for the minimal process.

## Notes

| Title | Type | Source | Tags |
| --- | --- | --- | --- |
| [How the Claude Code team does code review](notes/claude-code-review/summary.md) | Engineering | [Original](https://claude.dev/blog/solving-code-review-at-anthropic/) | `verification` `evaluation` `agent-harness` |
| [Critical thinking when agents do the work](notes/critical-thinking-agents/summary.md) | Insight | [Original](https://x.com/addyosmani/status/2117512471930167377) | `human-ai` `verification` |
| [How to Build a Multi-Agent Orchestrator from Scratch](notes/multi-agent-orchestrator-from-scratch/summary.md) | Engineering | [Original](https://x.com/ErwinWu000/status/2127418399672463751) | `multi-agent` `orchestration` `agent-runtime` `agent-harness` |
| [Best practices for Claude Code](notes/claude-code-best-practices/summary.md) | Official docs | [Original](https://code.claude.com/docs/en/best-practices) | `agent-harness` `context-engineering` `skills` `verification` `security` |
| [Scaling Managed Agents: Decoupling the brain from the hands](notes/scaling-managed-agents/summary.md) | Engineering | [Original](https://www.anthropic.com/research/managed-agents) | `agent-harness` `agent-runtime` `context-engineering` `orchestration` |
| [Building always-on agents](notes/building-always-on-agents/summary.md) | Engineering | [Original](https://claude.com/resources/articles/building-always-on-agents) | `agent-runtime` `orchestration` `memory` `security` |
| [Harness design for long-running application development](notes/harness-design-long-running-apps/summary.md) | Engineering | [Original](https://www.anthropic.com/research/harness-design-long-running-apps) | `agent-harness` `multi-agent` `orchestration` `evaluation` `verification` |
| [The components of agent memory](notes/components-of-agent-memory/summary.md) | Research | [Original](https://www.anthropic.com/research/components-of-agent-memory) | `memory` `context-engineering` `evaluation` `rsi` |
| [Demystifying evals for AI agents](notes/demystifying-evals-for-ai-agents/summary.md) | Engineering | [Original](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | `evaluation` `verification` `agent-harness` |

Tags are listed in each note's YAML frontmatter and mirrored here. Use GitHub repository search or locally run `rg '^  - memory are archived only when redistribution rights permit it; otherwise source records link to the originals.
 notes -g summary.md` to find entries by tag.

Full third-party originals are archived only when redistribution rights permit it; otherwise source records link to the originals.
