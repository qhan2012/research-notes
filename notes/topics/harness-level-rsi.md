# Harness-level RSI: five complementary research directions

2026-12-04 · Independent synthesis of five user-selected preprints, not a summary of an additional paper.

## Reading map

| Priority | Paper | First publication | Main research object | Score |
| --- | --- | --- | --- | --- |
| 1 | [Dream-RSI](../dream-rsi/summary.md) | 2026-09-14 | Meta-exploration policy | 5.0 |
| 2 | [Self-Improvement Memory](../self-improvement-memory/summary.md) | 2026-11-13 | Optimizer memory / transfer | 5.0 |
| 3 | [GUARD](../guard-rsi/summary.md) | 2026-11-17 | Regression-aware promotion | 5.0 |
| 4 | [RRSI](../regularized-rsi/summary.md) | 2026-09-21 | Regularized edits and selection | 5.0 |
| 5 | [Harness²](../harness-squared/summary.md) | 2026-10-09 | Task-level refinement and library evolution | 4.5 |

Chronological order: Dream-RSI → RRSI → Harness² → SIM → GUARD. This is a thematic reading sequence, not a claim of direct technical descent. Dream-RSI v2 (October 6) adds harness optimization. Model weights stay frozen within the relevant optimization; SIM explicitly studies transitions between different policy models.

## Distinguish the optimization targets

These mechanisms are not interchangeable. Dream-RSI changes the search policy, RRSI constrains candidate edits, Harness² refines a task-local execution harness and updates a library, SIM records optimizer experience, GUARD guards playbook updates against regression. Each paper has a different evaluation setup; do not compare raw scores across them or add their gains.

## Proposed architecture for groove

This is a research hypothesis, not an implementation or a demonstrated combination.

```text
Trusted control plane: authorization, hard budget, immutable evidence, frozen oracle
                         |
             Meta-optimizer / improvement memory
                         |
             Search policy / candidate proposer
                         |
       Replay screening -> regularized candidate edits
                         |
     Isolated real execution -> independent verification
                         |
               Regression-aware promotion
                    |               |
              promote/reject     evidence
                    |               |
               Harness version <- improvement ledger
```

Task-solving memory is for solving tasks; improvement memory is for reasoning about how the system was changed. Keep Run State, immutable trajectory evidence, versioned learning assets, optimizer decisions and independent evaluation records separate logically. Use existing stores where practical. Do not introduce additional infrastructure solely because a paper uses a different component.

A candidate can revise optional prompts, strategy, skill, tools or workflow within authorized boundaries. It must not edit its own frozen acceptance oracle or bypass permissions. Evaluation remains outside candidate control; deterministic correctness gates cannot be traded for aggregate gains. Mutable working state is not the same as the currently promoted version.

## Research sequence

| Phase | Minimal experiment | Decision criterion |
| --- | --- | --- |
| P0 Evidence & evaluation | Reproducible benchmark tasks, immutable candidate lineage, independent correctness oracle | Can compare changes without leakage or lost state |
| P1 Stable promotion | Paired score-only vs regression-aware gates with fixed budget | Reduce false acceptance / harmful regressions without freezing useful adaptation |
| P2 Optimizer memory | Fresh, harness-only, diagnosis-only, full SIM from matched starts | Better target improvement and source retention at matched cost |
| P3 Search policy | Fixed vs historical prompt vs replay-based policy vs equal-budget online search | Better online quality–cost frontier on independent tasks |
| P4 Regularization | Proposal-only, selection-only, combined, no added regularization | Better held-out utility and manageable complexity |
| P5 Open-world refinement | Equal-compute task-local contrasts with and without improvement library | Improved actual outcomes and reusable experience |

Phases are an editorial recommendation, not paper dependency order. P1 and P2 offer relatively bounded implementation questions; P3 may provide large savings for costly GPU experiments but needs high-fidelity discovery histories. Harness²-style refinement is particularly interesting when objective feedback is incomplete; do not weaken deterministic GPU correctness checks to emulate an open-world setup.

## Evaluation protocol

Use authorized, resettable tasks across kernel optimization, debugging and systems tuning. Include success, known failures, multi-step repairs and rare regressions. Partition by task family and original trajectory; freeze hidden oracle and confirmation set. Compare within model, then test model/hardware transitions. Pre-register budgets, stopping, exclusion and metrics; preserve all attempts. Track task-level variance, quality–cost frontier, GPU-hours, tokens, cost per verified success, source retention, plasticity, per-stratum failures, abstention and unsafe changes. Replay cannot replace real experiments for unseen actions; neither self-review nor a shared judge is definitive ground truth. Start with small pilots and expand before asserting reliable generalization.

Key research hypothesis: can a fixed-weight solver's system improve across workload/model transitions while reducing cost and preserving previous verified capability? Need isolate replay, memory, regularization, gates and their interactions before asserting joint benefit. Baselines should include existing structured RSI and minimal harness, not just a weak baseline.

Related notes: [Freehand](../freehand/summary.md), [TrajectoryStore](../trajectory-store/summary.md), [Agentic Evaluation](../agentic-evaluation/summary.md), [Unified Context Evolution](../unified-context-evolution/summary.md), [harness-audit](../freehand/addons/harness-audit/SKILL.md), [benchmark-builder](../benchmark-from-agent-trajectories/addons/benchmark-builder/SKILL.md).

## Evidence boundaries

All five are preprints reviewed through versioned official HTML. No source-code audit or independent replication. The supplied social-media synopsis is a discovery pointer, not a verified additional source; figures and metrics in individual notes are tied to paper sections/tables. Combined architecture, research phases and experiment plan are independent proposals. The topic note is not a sixth scored literature entry.

## Extension: RSI as infrastructure

[RSI 为什么应当被视作基础建设？](../rsi-as-infrastructure/summary.md) · [Original](https://wanshuiyin.github.io/ARIS-in-AI-Offer/blogs/rsi_as_infrastructure.html) · Editorial rating: 4.5/5.0. This December 2026 synthesis connects harness changes with data, training and infrastructure. It is a separate analysis article, not a sixth paper in the five-paper map above, and does not demonstrate a unified end-to-end system.

Our proposed follow-up is a factorial comparison of improver versions and history access (none, old KB, new KB), with the same target version, tasks, evaluation protocol and budget. Measure independently verified target improvement, regressions and cost to reach a threshold. This separates experience reuse from improved research ability; it remains a proposed experiment. Full-loop validation and repeated searches are necessary beyond iteration screening. The article's cited papers retain separate evidence and review boundaries.


## 2026-12-26 follow-up: optimizer evidence and promotion

The [GEPA note](../gepa/summary.md) now includes an annotated Chinese tutorial. Its six groups of editable objects are a teaching taxonomy, not a universal maturity ladder. Fixed-optimizer search can improve the target without improving the optimizer itself.

Use the [delegation and promotion contract](../../plans/agent-eval-project-roadmap.md#15-大任务委派与候选晋升契约) to separate stopping, screening and accepting a candidate. It specifies immutable evidence, protected acceptance checks, feedback/dev versus locked-test boundaries, and the improver × history experiment introduced above. Single-iteration gains still require full-loop confirmation.

[Workspace-first agents](../workspace-first-agents/summary.md) adds an engineering example of versioned instructions and checks. Its companion eval runs two reconciliation fixtures, not the agent; a patch to its checker is not evidence of autonomous learning. All Groove experiments remain proposals.


## Extension: R³ and measuring the improver

[R³: One Model, Three Roles](../r3-improve-the-improver/summary.md) is a separate weight-editing preprint, not another fixed-weight harness result. It distinguishes solving, editing a solver, and producing a better editor. Its fresh-seed retest still uses the same problems; its proposer comparison is one step on a development panel.

Use it to strengthen the existing improver × history experiment: report task outcomes separately from the optimization score, repeat searches with fixed-proposer controls, and confirm on reserved tasks. Selection curves alone do not establish compounding RSI. This reference does not change the original five-paper map or imply that their mechanisms have been combined or replicated.
