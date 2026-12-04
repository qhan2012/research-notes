---
name: harness-audit
description: Audit repository instructions, rules, skills and agent-facing documentation; replace redundant guidance with verified executable constraints and use isolated, blinded ablations to decide which optional context to retain, compress or retire. Use when instructions accumulate, agent failures recur, context costs rise, or harness changes need evidence. Do not equate low retrieval frequency with low value.
metadata:
  version: "1.0.0"
---

# Harness Audit

Optimize verified task outcomes and total cost, not the amount of prose removed. Keep hard safety, permission, correctness and resource boundaries intact. This skill is an experimental protocol, not evidence that minimal instructions always win.

## 1. Establish scope and baseline

- Identify the repo, base commit, agent/runtime version, model, permissions, available tools, evaluation environment and authorized budget. Record dirty files; do not overwrite user work.
- Default to a read-only inventory and proposed changes. With authorization, use disposable isolated worktrees or equivalent sandboxes for implementation and trials. Do not merge, delete production assets, spend beyond the approved budget or expose private code to unauthorized providers.
- Freeze external acceptance tests, task definitions and hard constraints. Keep evaluator code/results outside candidate write access. Do not weaken checks to improve scores.
- If no runner, isolated environment, independent grader or sufficient budget is available, complete the inventory and experiment plan; mark empirical decisions INCONCLUSIVE rather than simulating results.

## 2. Inventory claims, not just files

Find tracked AGENTS.md (including nested scope), CLAUDE.md, skills, .cursor/rules, agent configuration, architecture/spec docs and other text discoverable by the agent. Include runtime-injected instructions and skill metadata where observable. Record ignored/generated/external inputs separately; avoid scanning secrets or unrelated user files.

For each file record path, scope, byte size, token estimate (label tokenizer), injection/loading mechanism and source revision. Split mixed files into claims with stable IDs and evidence references.

| Class | Action |
| --- | --- |
| Redundant restatement | Candidate to remove after verifying code/type is authoritative and discoverable |
| Mechanically enforceable | Translate to a typed API, compiler check, lint, test or runtime guard |
| Judgment / domain knowledge | Candidate for concise guidance or on-demand skill |
| Human-facing / mandatory / unresolved | Preserve, relocate only with approval, or investigate |

Do not delete architecture rationale, public contracts, legal/compliance text, accessibility requirements, safety rules, rare-event runbooks or human maintenance docs merely because agents did not read them. Distinguish removing text from default context from deleting the canonical file. Identify dependencies, contradictory claims and stale examples.

## 3. Convert and verify

For each enforceable claim, locate the actual enforcement boundary. Prefer existing mechanisms over new frameworks. Implement minimal deterministic checks with actionable failures; validate positive cases, negative cases and bypass paths. Preserve intended semantics and avoid false rejection of valid inputs. Trace each rule ID to its code/test and observed result.

Examples: schema validation for input structure; dependency lint for module boundaries; contract tests for compatibility. A prose rule that says to handle all errors cannot automatically be replaced by a single test. Retain residual guidance where mechanical coverage is incomplete.

Prepare separate immutable candidate revisions. Do not remove prose before its replacement passes the relevant checks. Use the same independent acceptance oracle for all trial arms; treatment-specific checks can provide feedback but cannot redefine success. Never disable existing mandatory enforcement in the baseline.

## 4. Pre-register evaluation

Before viewing results, write an experiment manifest:

- Base revision, treatment manifests (file hashes and effective injected context), model/provider/runtime version, task IDs, task strata, starting state, allowed tools and fixed budgets.
- Objective rubric (e.g., 0–100), mandatory gates, primary metric, cost measures, minimum practically important difference/non-inferiority margin, sample size and stopping rule.
- Representative tasks from real failures and ordinary successes; include rare/high-impact applicable cases, negative controls, stress tests and a held-out validation set. Keep task prompts and external grading tests identical across arms.
- Define timeouts, tool errors, retries, infrastructure exclusions and missing data in advance. Record every attempted run. Do not discard failures selectively or tune on the held-out set.

Start with 1–2 tasks and 3 fresh replicates per condition only as a screening pilot. Determine confirmation sample size from variability, effect size, task diversity and budget; do not claim general equivalence from a small pilot.

### Factorial experiment: separate enforcement from text

| Arm | Optional text | Enforcement |
| --- | --- | --- |
| A | Full | Original |
| B | Full | Enhanced |
| C | Pruned | Original |
| D | Pruned | Enhanced |

Use only when all arms are safe in isolation. Original enforcement means the existing safe baseline, not disabled safeguards. If a condition would remove necessary protection, omit it and report that the interaction cannot be estimated. Compare A/B and C/D for enforcement effects, A/C and B/D for text effects, and their difference for interaction. Do not claim text-only attribution from A/D alone.

### Text-only ablation: after enforcement is fixed

| Arm | Optional context |
| --- | --- |
| Full | Current instructions/skills |
| Domain | Concise domain guidance and applicable skills |
| Minimal | Minimal root guidance, no optional skills or extra docs |

Keep mandatory instructions and access controls identical. Define whether the intervention changes default injection, on-demand availability or file contents. Control alternate copies, nested rules, skill catalogs and retrieval paths. If removed material remains searchable, label the experiment injection-only, not removal. First compare bundles; then test individual files/claims or groups to attribute gains, including interaction effects. Do not infer that every member of a losing bundle is useless.

## 5. Execute isolated and blind

- Start each run from its assigned clean revision in a fresh session and isolated writable workspace. Disable cross-run memories, shared mutable caches, prior transcripts and artifacts. Preserve identical allowed dependencies, credentials scope, tool access and task inputs. Use matched seeds when supported; otherwise randomize/block order by task and replicate and record provider variance.
- Capture actual observable requests, auto-loaded instructions, opened files, skill activations, retrievals, tool events, output diffs, artifacts, tokens, wall time and spend. Distinguish never opened, auto-injected, retrieved, used and unknown. Do not claim visibility into hidden provider context or infer application solely from file access.
- Check for treatment leakage, extra configuration differences, unauthorized access and task contamination; flag compromised runs using the registered rule. Do not silently rerun until a desired outcome appears.
- Give an independent grader anonymized candidate diffs, built artifacts, neutral task rubric and objective probe outputs. Strip condition labels, branch names, revision identifiers and audit notes where feasible; never strip substantive code or evidence needed for correctness. Keep identity mapping outside grader access. Document residual cues or imperfect blinding.
- Run trusted tests outside candidate control. Model judges assess only non-mechanical dimensions with frozen rubrics; calibrate on reference examples, use symmetric comparison/order randomization where relevant, and flag disagreement. Model agreement is not ground truth.

## 6. Decide with evidence

Use task-level paired comparisons, repeated runs, distributions and uncertainty, not only aggregate median. Treat repeats of one task as clustered, not independent task diversity. Report per-stratum regressions, gate failures, cost per verified success and actual context exposure. Separate model cost from test/CI/compute/human review costs.

Example decision rule (illustrative; register before runs): on a 0–100 higher-is-better scale, retire optional text only when the upper one-sided confidence bound on the full-minus-pruned task-level score is below a 2-point non-inferiority margin, mandatory gates pass, no protected stratum regresses beyond its predefined tolerance, and context/cost reduction is meaningful. Use a task-cluster-aware uncertainty method if enough tasks exist. If sample size cannot support that inference, classify as INCONCLUSIVE, not RETIRE. Choose a different margin only before collecting confirmation data. Compare multiple candidates with a predeclared selection/confirmation policy to avoid repeated-test optimism.

| Decision | Meaning |
| --- | --- |
| RETAIN | Demonstrated benefit or mandatory/protected content |
| ENFORCE | Equivalent verified mechanism covers the claim; consider redundant prose separately |
| COMPRESS / RELOCATE | Keep canonical knowledge but reduce default injection |
| RETIRE | Sufficient applicable-task evidence supports removal, after approval |
| INCONCLUSIVE | Missing data, insufficient precision, mixed effects or untested applicability |

A never-opened skill may be essential for a rare task. Do not retire based on usage count alone. Track applicability, version, retrieval/application, marginal verified benefit and negative transfer. Re-evaluate when models, runtime or workload change.

## 7. Report and propose changes

Produce a concise Markdown report plus machine-readable run records if practical (JSON/CSV). Include:

- Inventory/claim ledger: path, claim ID, scope, bytes/tokens, class, disposition, evidence, enforcement refs and unresolved coverage.
- Registered manifest and immutable revision mapping, trial isolation checks, observed context loading, leakage and deviations.
- Scorecard: task/arm/replicate, gate outcomes, score, tokens, latency, total cost, artifact refs, grading evidence and exclusion reason. Report aggregate comparisons, uncertainty, never-opened versus injected assets and where extra text helps/hurts.
- Proposed patch: verified enforcement first, optional text changes separately, retained exceptions, protected content, cost/benefit, rollback revision and remaining work.

Obtain approval before promoting irreversible or broad changes. Preserve recoverable originals in version history, run regression/CI checks on the final combined candidate, and use a reviewable PR if requested. Roll back regressions without deleting diagnostic evidence. Never claim an audit was executed when only the protocol was drafted.

Recurring failures should become executable checks when feasible; when not feasible, justify concise guidance and test its effect. Apply the same lifecycle to KB, strategy and skill assets, while preserving factual provenance and rare-event coverage.
