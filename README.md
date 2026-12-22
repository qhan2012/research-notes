# research-notes

A manually curated collection of high-quality technical knowledge, summarized and critically analyzed by AI.

Add a paper, engineering article, essay, or agent skill by sharing its URL with a coding agent working in this repository. Each entry lives in `notes/<slug>/` with a `summary.md` and a `source.md` (or an authorized original PDF / SKILL.md). See [AGENTS.md](AGENTS.md) for the minimal process.

## Notes

| Title | Type | Source | Tags | Rating / 5 |
| --- | --- | --- | --- | ---: |
| [RSI 为什么应当被视作基础建设？](notes/rsi-as-infrastructure/summary.md) | Insight | [Original](https://wanshuiyin.github.io/ARIS-in-AI-Offer/blogs/rsi_as_infrastructure.html) | `rsi` `agent-harness` `learning` `evaluation` `gpu-systems` | 4.5 |
| [How to eval your coding agents](notes/warp-coding-agent-evals/summary.md) | Engineering | [Original](https://www.warp.dev/blog/how-to-eval-your-coding-agents) | `evaluation` `agent-harness` `verification` `observability` | 4.0 |
| [The Ultimate AI Agent Evals Resource Collection](notes/agent-evals-resource-collection/summary.md) | Resource Guide | [Original](https://generativeprogrammer.com/p/the-ultimate-ai-agent-evals-resource) | `evaluation` `learning` `agent-harness` | 4.0 |
| [Lies, Damned Lies, and AI Benchmarks](notes/benchmark-trace-auditing/summary.md) | Engineering | [Original](https://hamel.dev/blog/posts/benchmarks/) | `evaluation` `verification` `observability` `agent-harness` | 4.5 |
| [Testing for coding agents](notes/testing-for-coding-agents/summary.md) | Engineering | [Original](https://x.com/i/article/2133335290442067968) | `verification` `evaluation` `agent-harness` | 4.5 |
| [Quantifying infrastructure noise in agentic coding evals](notes/infrastructure-noise-agent-evals/summary.md) | Engineering | [Original](https://www.anthropic.com/research/infrastructure-noise) | `evaluation` `agent-harness` `agent-runtime` | 4.5 |
| [Writing effective tools for agents — with agents](notes/writing-tools-for-agents/summary.md) | Engineering | [Original](https://www.anthropic.com/research/writing-tools-for-agents) | `tools` `evaluation` `context-engineering` `agent-harness` | 4.5 |
| [Effective context engineering for AI agents](notes/effective-context-engineering/summary.md) | Engineering | [Original](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | `context-engineering` `memory` `tools` `agent-harness` | 4.5 |
| [Code execution with MCP: Building more efficient agents](notes/code-execution-with-mcp/summary.md) | Engineering | [Original](https://www.anthropic.com/research/code-execution-with-mcp) | `tools` `context-engineering` `agent-runtime` `security` | 4.5 |
| [TraceDance: An Automated System for Building Agent Behavior Benchmarks from Real-World Agent Deployment Traces](notes/tracedance/summary.md) | Research | [Original](https://arxiv.org/abs/2609.33295) | `evaluation` `observability` `agent-harness` `rsi` | 4.5 |
| [AI Agents That Matter](notes/ai-agents-that-matter/summary.md) | Research | [Original](https://arxiv.org/abs/2407.01502) | `evaluation` `agent-harness` `verification` | 4.5 |
| [Defeating Nondeterminism in LLM Inference](notes/defeating-nondeterminism-inference/summary.md) | Engineering | [Original](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) | `inference` `gpu-systems` `evaluation` `learning` | 4.5 |
| [τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment](notes/tau2-bench/summary.md) | Research | [Original](https://arxiv.org/abs/2506.07982) | `evaluation` `human-ai` `tools` `agent-harness` | 4.5 |
| [Non-Determinism of “Deterministic” LLM Settings](notes/nondeterminism-deterministic-llm-settings/summary.md) | Research | [Original](https://arxiv.org/abs/2408.04667) | `evaluation` `inference` `verification` | 4.0 |
| [A Harness Isn't a Wrapper. It's an Experimental Science.](notes/harness-experimental-science/summary.md) | Engineering | [Original](https://x.com/i/article/2131699398119673856) | `agent-harness` `evaluation` `tools` `observability` | 4.0 |
| [Enterprise Agent Observability: How to Debug, Trace and Audit Autonomous AI Systems in Production](notes/enterprise-agent-observability/summary.md) | Insight | [Original](https://x.com/i/article/2131597775909650433) | `observability` `agent-runtime` `evaluation` `security` `multi-agent` | 4.0 |
| [The Proactive Agent Platform](notes/proactive-agent-platform/summary.md) | Insight | [Original](https://x.com/i/article/2131787560892461056) | `agent-runtime` `orchestration` `human-ai` `evaluation` `product-strategy` | 4.0 |
| [Harness, Loop and Graph: The Three Layers Every AI Agent Runs On](notes/harness-loop-graph/summary.md) | Insight | [Original](https://x.com/i/article/2129790390777548800) | `agent-harness` `orchestration` `evaluation` `verification` `rsi` | 4.0 |
| [The new set of problems for engineers to solve](notes/multiagent-engineering-problems/summary.md) | Insight | [Original](https://x.com/i/article/2114537761030230016) | `multi-agent` `agent-runtime` `security` `observability` `memory` | 4.0 |
| [Our PRs doubled every 45 days](notes/prs-doubled-every-45-days/summary.md) | Engineering | [Original](https://claude.dev/blog/our-prs-doubled-every-45-days/) | `verification` `evaluation` `human-ai` `observability` | 4.0 |
| [Workload Authorization Grant (WAG)](notes/workload-authorization-grant/summary.md) | Standard | [Original](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/) | `security` `agent-runtime` `tools` | 3.5 |
| [Building a bug-fixing agent that proves its patches and gets better as it learns](notes/bugfixagent/summary.md) | Engineering | [Original](https://cloud.google.com/blog/topics/systems/bugfixagent-uses-gemini-to-automate-patch-remediation-at-scale) | `verification` `security` `memory` `agent-harness` `rsi` | 4.0 |
| [Mantis: open-source bug finding-and-fixing harness](notes/mantis/summary.md) | Engineering | [Original](https://github.com/google/mantis) | `security` `agent-harness` `skills` `verification` `multi-agent` | 4.0 |
| [Changing the game: Using agentic AI to secure infrastructure code](notes/agentic-presubmit-security-scanning/summary.md) | Engineering | [Original](https://cloud.google.com/blog/topics/systems/using-ai-agents-to-secure-google-infrastructure) | `security` `verification` `multi-agent` `agent-harness` | 3.5 |
| [Unhobbling agent harnesses](notes/unhobbling-agent-harnesses/summary.md) | Engineering | [Original](https://claude.dev/blog/unhobbling-agent-harnesses/) | `agent-harness` `evaluation` `verification` `context-engineering` `multi-agent` | 4.5 |
| [Good writing, with or without an agent](notes/good-writing-with-agents/summary.md) | Insight | [Original](https://x.com/i/article/2130096228415455232) | `human-ai` `technical-writing` `verification` | 4.0 |
| [From Classical RL to Frontier LLMs](notes/rl-systems-2026/summary.md) | Technical Talk | [Original](https://rlhfbook.com/teach/rl-systems-2026/) | `learning` `gpu-systems` `inference` `evaluation` | 4.5 |
| [Stronger Models, Leaner Harnesses: What Should We Still Control?](notes/leaner-harnesses/summary.md) | Insight | [Original](https://x.com/i/article/2130103145044856833) | `agent-harness` `evaluation` `context-engineering` `rsi` `strategy` | 4.5 |
| [Copanion: Towards a Trustworthy Autonomous Research Agent](notes/copanion/summary.md) | Research | [Original](https://arxiv.org/abs/2612.04936v1) | `agent-harness` `rsi` `evaluation` `verification` `human-ai` | 4.5 |
| [How we built our RL task factory](notes/rl-task-factory/summary.md) | Engineering | [Original](https://x.com/i/article/2129815377148608512) | `evaluation` `verification` `agent-harness` `learning` `rsi` | 4.5 |
| [Anatomy of an AI Software Factory](notes/ai-software-factory/summary.md) | Engineering | [Original](https://x.com/i/article/2129588860137230336) | `agent-harness` `multi-agent` `orchestration` `verification` `evaluation` | 4.0 |
| [Rethinking the Inference Engine](notes/rethinking-inference-engine/summary.md) | Insight | [Original](https://x.com/i/article/2129510857092599808) | `inference` `gpu-systems` `agent-harness` `rsi` `evaluation` | 4.0 |
| [HarnessTax: How Much Does the Harness Matter for Coding Agents?](notes/harnesstax/summary.md) | Research | [Original](https://arxiv.org/abs/2612.05657v1) | `agent-harness` `evaluation` `multi-agent` `context-engineering` `rsi` | 4.5 |
| [Harness Engineering: How to Build AI Agent Teams That Actually Work](notes/multi-agent-team-harness/summary.md) | Engineering | [Original](https://x.com/i/article/2129200852183207937) | `multi-agent` `agent-harness` `orchestration` `verification` `context-engineering` | 4.0 |
| [Is trajectory search all you need for agent memory?](notes/letta-trajectory-search-vs-dreaming/summary.md) | Research blog | [Original](https://www.letta.com/blog/is-search-all-you-need/) | `memory` `evaluation` `context-engineering` `agent-harness` | 4.5 |
| [How the Claude Code team does code review](notes/claude-code-review/summary.md) | Engineering | [Original](https://claude.dev/blog/solving-code-review-at-anthropic/) | `verification` `evaluation` `agent-harness` | 4.5 |
| [Critical thinking when agents do the work](notes/critical-thinking-agents/summary.md) | Insight | [Original](https://x.com/addyosmani/status/2117512471930167377) | `human-ai` `verification` | 4.0 |
| [How to Build a Multi-Agent Orchestrator from Scratch](notes/multi-agent-orchestrator-from-scratch/summary.md) | Engineering | [Original](https://x.com/ErwinWu000/status/2127418399672463751) | `multi-agent` `orchestration` `agent-runtime` `agent-harness` | 4.0 |
| [Best practices for Claude Code](notes/claude-code-best-practices/summary.md) | Official docs | [Original](https://code.claude.com/docs/en/best-practices) | `agent-harness` `context-engineering` `skills` `verification` `security` | 4.5 |
| [Scaling Managed Agents: Decoupling the brain from the hands](notes/scaling-managed-agents/summary.md) | Engineering | [Original](https://www.anthropic.com/research/managed-agents) | `agent-harness` `agent-runtime` `context-engineering` `orchestration` | 4.5 |
| [Building always-on agents](notes/building-always-on-agents/summary.md) | Engineering | [Original](https://claude.com/resources/articles/building-always-on-agents) | `agent-runtime` `orchestration` `memory` `security` | 4.0 |
| [Harness design for long-running application development](notes/harness-design-long-running-apps/summary.md) | Engineering | [Original](https://www.anthropic.com/research/harness-design-long-running-apps) | `agent-harness` `multi-agent` `orchestration` `evaluation` `verification` | 4.5 |
| [The components of agent memory](notes/components-of-agent-memory/summary.md) | Research | [Original](https://www.anthropic.com/research/components-of-agent-memory) | `memory` `context-engineering` `evaluation` `rsi` | 4.5 |
| [Demystifying evals for AI agents](notes/demystifying-evals-for-ai-agents/summary.md) | Engineering | [Original](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | `evaluation` `verification` `agent-harness` | 5.0 |
| [How we do agent evals at Together AI](notes/together-ai-agent-evals/summary.md) | Engineering | [Original](https://www.together.ai/blog/how-we-do-agent-evals-at-together-ai) | `evaluation` `skills` `tools` `context-engineering` | 4.5 |
| [Introducing Hurdle: Run agent evals on your API, skills, and docs](notes/hurdle-agent-eval-framework/summary.md) | Engineering | [Original](https://www.together.ai/blog/introducing-hurdle-run-agent-evals-on-your-api-skills-and-docs) | `evaluation` `agent-harness` `skills` `verification` `security` | 4.0 |
| [Automating eval design and hillclimbing with Claude](notes/automating-eval-design-and-hillclimbing/summary.md) | Engineering | [Original](https://claude.dev/blog/automating-eval-design-and-hillclimbing/) | `rsi` `evaluation` `skills` `agent-harness` `verification` | 5.0 |
| [How the Claude Code team thinks about verification](notes/claude-code-verification/summary.md) | Engineering | [Original](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) | `verification` `evaluation` `agent-harness` `skills` `rsi` | 5.0 |
| [A Survey on Evaluation of LLM-based Agents](notes/survey-llm-agent-evaluation/summary.md) | Research | [Original](https://arxiv.org/abs/2503.16416v2) | `evaluation` `agent-harness` `memory` `verification` `rsi` | 4.5 |
| [Unified Context Evolution for LLM Agents](notes/unified-context-evolution/summary.md) | Research | [Original](https://arxiv.org/abs/2606.02304v2) | `strategy` `memory` `skills` `context-engineering` `rsi` | 5.0 |
| [A Practical Guide to Evaluating Agent Traces](notes/practical-guide-evaluating-agent-traces/summary.md) | Engineering | [Original](https://x.com/wjayesh/status/2127801451254845826) | `observability` `evaluation` `context-engineering` `agent-harness` `verification` | 5.0 |
| [Using Claude Code: The unreasonable effectiveness of HTML](notes/unreasonable-effectiveness-of-html/summary.md) | Engineering | [Original](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/) | `human-ai` `agent-harness` `visualization` | 4.5 |
| [Your Ambition is your Agent's Bottleneck](notes/agent-ambition-bottleneck/summary.md) | Insight | [Original](https://x.com/addyosmani/status/2128026328871952420) | `human-ai` `strategy` `verification` `orchestration` `rsi` | 4.5 |
| [Evals for AI Agents: How to Get the Most Out of Every New Model](notes/anthropic-agent-evals-webinar/summary.md) | Technical Talk | [Original](https://anthropic.ondemand.goldcast.io/on-demand/097d2ea4-05cc-4e8b-b41d-5041a744307f) | `evaluation` `verification` `agent-harness` `rsi` | 4.5 |
| [The bitter lesson for agent memory](notes/bitter-lesson-agent-memory/summary.md) | Research | [Original](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) | `memory` `context-engineering` `rsi` `evaluation` `observability` | 5.0 |
| [Learn Anything So Fast People Think You're Cheating](notes/learn-anything-fast/summary.md) | Insight | [Original](https://x.com/mscizzz/status/2127138717294883261) | `learning` `rsi` `evaluation` `verification` | 4.0 |
| [Software Ate the World. Now It's Starving to Death.](notes/software-ate-the-world-now-starving/summary.md) | Insight | [Original](https://x.com/awilkinson/status/2127434438682542350) | `product-strategy` `human-ai` `agent-harness` `visualization` | 4.0 |
| [Prompt和Skill之后，我们可能都得学一点「AI管理学」。](notes/ai-management/summary.md) | Insight | [Original](https://x.com/khazix0918/status/2127977232861974939) | `human-ai` `orchestration` `rsi` `strategy` `verification` | 4.5 |
| [Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge](notes/calm-judge-bias/summary.md) | Research | [Original](https://arxiv.org/abs/2410.02736v2) | `judge-bias` `evaluation` `verification` | 5.0 |
| [Assessing Judging Bias in Large Reasoning Models: An Empirical Study](notes/reasoning-model-judge-bias/summary.md) | Research | [Original](https://arxiv.org/abs/2504.09946v2) | `judge-bias` `evaluation` `verification` `rsi` | 4.5 |
| [Treat Bias as Noise: Training Bias-Robust LLM Reasoning via Reinforcement Learning](notes/treat-bias-as-noise/summary.md) | Research | [Original](https://openreview.net/forum?id=jPnZFyHo4X) | `judge-bias` `evaluation` `verification` `rsi` `learning` | 4.5 |
| [Beyond 1M+ Tokens: New Ways to Evaluate Long-Horizon Agents](notes/agentic-evaluation/summary.md) | Engineering | [Original](https://www.judgmentlabs.ai/blogs/evaluating-long-horizon-agents) | `evaluation` `observability` `agent-harness` `verification` `context-engineering` | 5.0 |
| [Freehand: The Bitter Lesson Comes to Agent Harnesses](notes/freehand/summary.md) | Research | [Original](https://arxiv.org/abs/2612.02442v2) | `agent-harness` `rsi` `memory` `strategy` `evaluation` | 5.0 |
| [TrajectoryStore: Agent data has a new form](notes/trajectory-store/summary.md) | Engineering | [Original](https://www.judgmentlabs.ai/blogs/trajectorystore) | `observability` `agent-harness` `memory` `context-engineering` `evaluation` | 4.5 |
| [A Visual Guide to Agent Harnesses](notes/visual-guide-agent-harnesses/summary.md) | Engineering | [Original](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) | `agent-harness` `agent-runtime` `memory` `skills` `context-engineering` | 4.5 |
| [大bench时代生存指南](notes/benchmark-from-agent-trajectories/summary.md) | Engineering | [Original](https://x.com/jameszhu1102/status/2126350662892138733) | `evaluation` `rsi` `verification` `agent-harness` `observability` | 4.5 |
| [Dream-RSI: Recursive Self-Improvement through Evolving Worlds](notes/dream-rsi/summary.md) | Research | [Original](https://arxiv.org/abs/2609.14858v2) | `rsi` `strategy` `agent-harness` `evaluation` | 5.0 |
| [RRSI: Regularized Recursive Self-Improvement of Agent Harnesses](notes/regularized-rsi/summary.md) | Research | [Original](https://arxiv.org/abs/2609.24972v1) | `rsi` `agent-harness` `evaluation` `strategy` `verification` | 5.0 |
| [Harness²: Recursive Agent Harnessing for an Open World](notes/harness-squared/summary.md) | Research | [Original](https://arxiv.org/abs/2610.14224v1) | `rsi` `agent-harness` `strategy` `memory` `evaluation` | 4.5 |
| [Self-Improvement Memory Enables Continual Recursive Self-Improvement](notes/self-improvement-memory/summary.md) | Research | [Original](https://arxiv.org/abs/2611.18856v1) | `rsi` `memory` `agent-harness` `strategy` `evaluation` | 5.0 |
| [GUARD: Stabilizing Recursive Self-Improvement with Regret Guidance](notes/guard-rsi/summary.md) | Research | [Original](https://arxiv.org/abs/2611.23476v1) | `rsi` `evaluation` `verification` `agent-harness` `strategy` | 5.0 |
| [pstack: practical engineering skills for coding agents](notes/pstack/summary.md) | Engineering | [Original](https://github.com/cursor/plugins/tree/main/pstack) | `agent-harness` `skills` `verification` `evaluation` `strategy` | 4.5 |
| [We Raised $3B to Build the Best Video Game](notes/autonomous-agent-organization/summary.md) | Insight | [Original](https://x.com/walden_yan/status/2128579875783196872) | `product-strategy` `multi-agent` `orchestration` `human-ai` `agent-runtime` | 4.5 |
| [How to Build an Internal AI Team From Scratch](notes/internal-ai-team/summary.md) | Insight | [Original](https://x.com/joshcons0/status/2128205536097103969) | `human-ai` `product-strategy` `strategy` `evaluation` | 4.0 |
| [Lessons from 12 Evals: Where They Break and What to Measure Instead](notes/public-evals/summary.md) | Engineering | [Original](https://eugeneyan.com/writing/public-evals) | `evaluation` `verification` `agent-harness` | 4.5 |
| [How to build your knowledge infrastructure](notes/company-knowledge-infrastructure/summary.md) | Insight | [Original](https://x.com/i/article/2125074598740058113) | `memory` `knowledge-management` `agent-harness` `human-ai` | 4.0 |
| [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](notes/gepa/summary.md) | Research | [Original](https://arxiv.org/abs/2507.19457) | `evaluation` `agent-harness` `strategy` `rsi` | 4.5 |
| [Simplicity is Enough: ReAct Agents for Prompt Optimization](notes/reapo/summary.md) | Research | [Original](https://arxiv.org/abs/2611.36061) | `evaluation` `agent-harness` `strategy` `rsi` | 4.5 |
| [Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop](notes/memory-evolution-failure-modes/summary.md) | Research | [Original](https://arxiv.org/abs/2611.39847) | `memory` `evaluation` `verification` `rsi` | 4.5 |
| [Learning to Learn Experiential Knowledge](notes/notetaker/summary.md) | Research | [Original](https://arxiv.org/abs/2612.06319) | `memory` `learning` `evaluation` `rsi` | 4.5 |
| [Not Every Token Deserves Softmax](notes/attention-routing-kernels/summary.md) | Research | [Original](https://arxiv.org/abs/2612.06276) | `attention` `gpu-systems` `inference` `evaluation` | 4.5 |
| [Agentic Geometric Perception](notes/agentic-geometric-perception/summary.md) | Research | [Original](https://arxiv.org/abs/2612.06322) | `agent-harness` `tools` `verification` `evaluation` | 4.5 |
| [What Is Agent State?](notes/agent-state-lifecycle/summary.md) | Engineering | [Original](https://x.com/i/article/2128908564970520577) | `agent-runtime` `memory` `verification` `security` `observability` | 4.0 |
| [A practical guide to shipping with Claude Code](notes/shipping-with-claude-code/summary.md) | Engineering | [Original](https://x.com/i/article/2125456204969512961) | `agent-harness` `orchestration` `verification` `skills` `evaluation` | 4.5 |

Tags are listed in each note's YAML frontmatter and mirrored here. Use GitHub repository search or locally run `rg -l '^  - memory$' notes -g summary.md` to find entries by tag.

Ratings are editorial assessments of overall reading/reference value, on a 0.5–5.0 scale in 0.5 increments (5.0 = exceptional reference). They consider technical substance, evidence quality, originality and reusable insights, not popularity or relevance to any single project. See each summary for the rationale and [AGENTS.md](AGENTS.md) for the rubric.

Full third-party originals are archived only when redistribution rights permit it; otherwise source records link to the originals.

## Research topics

- [Agent Eval / Testing / Quality：Study & Paper List](notes/topics/agent-eval-testing-quality.md) — six-topic study map, shortest reading path, practical milestones, and curated course/tool navigation with explicit review boundaries.

- [Anthropic Agent Engineering 阅读地图](notes/topics/anthropic-agent-engineering.md) — 26 article-by-article reviews, evidence limitations, official sources, and a Groove KB A/B reading path; original synthesis, not an official curriculum.

- [Harness-level RSI: five complementary research directions](notes/topics/harness-level-rsi.md) — reading map, architecture synthesis and staged experiments.

## Practice roadmaps

- [Agent Eval 项目实践路线：从 Groove KB A/B 到持续回归](plans/agent-eval-project-roadmap.md) — original design synthesis: phases, deliverables, acceptance criteria, and corrections to the user-provided 12-project checklist; not an article rating or implemented system.
