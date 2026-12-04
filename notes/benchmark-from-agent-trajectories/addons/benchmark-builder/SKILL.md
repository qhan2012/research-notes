---
name: benchmark-builder
description: Build and validate reproducible agent evaluation tasks from authorized real interaction trajectories, failures, or expert examples. Use to isolate capability gaps, reconstruct initial environments, create independent verifiers and reference solutions, and prepare regression or held-out benchmark tasks. Do not fabricate results or expose confidential traces.
metadata:
  version: "1.0.0"
---

# Benchmark Builder

Build a trustworthy evaluation task before scaling a benchmark. Optimize diagnostic value, solvability, validity and reproducibility, not difficulty or task count alone.

## 1. Scope and permissions

- Identify the intended capability, target agent/runtime/model family, task domain, allowed tools, execution budget and target runner/version.
- Use only authorized trajectories and workspace snapshots. Inventory sensitive code, credentials, logs, private data and proprietary dependencies. Do not send them to unapproved services or publish them. Prefer sanitized or synthetic equivalents when needed; label fidelity gaps.
- Default to a local, reviewable task proposal. Run trials only in authorized isolated environments with approved resources. If execution or independent grading is unavailable, report what remains unvalidated.

## 2. Find and slice

Select a valuable observable failure or expert-defined gap. Record original event IDs, expected vs observed behavior, correction history, initial inputs, deliverables and why the task matters.

Check information sufficiency: was the requirement available before the failure? Distinguish model/agent errors from missing user requirements, broken infrastructure, denied permissions, unreliable measurements and invalid evaluation. Exclude hindsight-only tasks or explicitly redefine them as new tasks.

Choose the smallest natural task that preserves the targeted difficulty. If prerequisites fail individually, consider separate subtasks. If they pass individually but fail together, retain a composition/integration task. Preserve genuinely necessary long-horizon dependencies.

Define an input boundary, an output contract and success criteria before writing the task. Avoid naming the desired fix when choosing it is part of the capability under test.

## 3. Reconstruct the initial environment

Recreate the task-visible state at its start, not the final corrected workspace. Pin code revisions, dependencies, tools, resource limits and datasets where possible. Capture setup steps, required hardware, network policy, seeds and environment assumptions. Verify reset and isolation between attempts.

Do not include reference solutions, post-failure instructions, hidden tests, previous attempts or evaluator labels in agent-visible inputs. Store restricted evidence separately; do not assume a directory name prevents access.

An illustrative runner-agnostic layout:

```text
task/
  instruction.md
  task.toml
  environment/
    Dockerfile
  solution/
    solve.sh
  tests/
    test.sh
    test_outputs.py
  provenance.md
```

This is a proposed layout, not a guaranteed runner schema. Check the actual target runner/version and adapt paths and entrypoints. Split agent-visible environment from evaluator-only files at runtime; keep sensitive provenance and solution material out of public artifacts. For non-code or hardware-dependent tasks, use an appropriate resettable environment instead of pretending Docker reproduces external state.

## 4. Define the independent oracle

Specify objective output requirements, mandatory gates and scoring dimensions. For open-ended tasks use explicit anchored rubrics and calibrated expert or independent judge evaluation; distinguish subjective quality from mechanical correctness. Freeze the acceptance contract before confirmation trials.

- Construct at least one feasible reference solution without assuming it is the only correct approach.
- Prefer behavior/output checks to exact code matching. Validate legitimate alternative approaches.
- Exercise empty, incorrect, partial, boundary and deliberately misleading submissions; check false positives and false negatives.
- For performance tasks, include warmup, fixed hardware/configuration, numerical correctness, measurement variance, repeated measurements and meaningful effect thresholds.
- Protect evaluator code, hidden fixtures, labels and results from the candidate. Enforce execution permissions and resource limits independently of task scoring.
- Document known oracle coverage gaps. If a check is incomplete, do not claim it proves full correctness.

## 5. Trial and diagnose

First verify environment setup and the reference solution using the independent checker; confirm negative and alternative-solution probes. Then run fresh agent sessions from the same initial snapshot with no previous solution, prior-session memory or hidden evaluator access. Control tool access, model version, budgets and run configuration; retain all attempts and report infrastructure failures separately.

Record task version, run ID, model/runtime, initial revision, observed context, tool outcomes, artifact refs, gate results, score, elapsed time, tokens and costs. Capture authorized traces with sensitive material appropriately restricted.

Inspect why agents pass or fail:

| Observation | Investigate |
| --- | --- |
| Reference solution fails | Environment, specification or verifier defect |
| Correct alternative rejected | Over-constrained or incomplete oracle |
| Incorrect output accepted | Missing checks, leakage or exploitable grader |
| All runs fail before target difficulty | Setup, prerequisites or task scope |
| Agents solve immediately | Genuine capability, excessive hints, or lost difficulty |
| Outcomes fluctuate | Model variance, nondeterminism, resource noise |

A task that becomes easy may remain useful as a regression task. Never artificially force failure or change the rubric to preserve a desired difficulty. Mark uncertain diagnoses and distinguish task repair from model improvement.

## 6. Freeze and validate

Iterate on development versions only. Once setup, reference solve, verifier probes and target-capability diagnostics are satisfactory, freeze task/environment/evaluator hashes and document the acceptance evidence.

Separate development and confirmation sets by original session, task family and derived variants. Do not place related solution-bearing traces into training or retrieval context for held-out trials. After exposure, reclassify a task as development or regression rather than continuing to call it unseen. For claims of generalization, use independent task families and report variability and uncertainty, not only the mean score.

A small pilot is diagnostic, not proof of discrimination or benchmark-wide validity. Predefine confirmation sampling, comparison conditions, cost budget, stopping/exclusion rules and independent review. Do not repeatedly tune using locked test results.

## 7. Report and deliver

Deliver a reviewable task bundle and a short validation report including:

- Capability target, source provenance, data authorization and known reconstruction gaps.
- Initial environment, agent-visible inputs, hidden evaluator boundary, runner/version and reset instructions.
- Reference solve, positive/negative/alternative probes, actual execution results and remaining oracle limitations.
- Trial scorecard with run IDs, costs, latency, failure attribution and evidence references.
- Dataset split, contamination risks, task version and promotion status.

Use DRAFT when only authored, PILOTED when actual trial evidence exists, VALIDATED only when the documented acceptance conditions and independent checks pass. Never invent test passes or imply execution from a generated file. Require review before publishing or promoting tasks. Keep rollback and revision lineage.

For RSI, keep generated learning assets separate from the benchmark's independent acceptance contract. Pair this skill with harness-audit to compare candidate guidance or enforcement against frozen, applicable tasks.
