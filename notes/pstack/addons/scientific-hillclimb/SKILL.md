---
name: scientific-hillclimb
description: Optimize one measurable objective through reproducible, budgeted hypothesis-driven experiments with a frozen measurement contract, independent correctness gates, append-only decision history and verified promotion. Use for GPU tuning, kernel engineering, systems performance and iterative agent improvement.
metadata:
  version: "1.0.0"
---

# Scientific Hillclimb

Improve a real outcome, not merely an evaluator score. Own the experiment contract and verify every accepted change.

## Establish the experiment
- Reproduce the symptom using a realistic workload. If it cannot be reproduced, investigate instead of optimizing noise.
- Define primary metric, direction, meaningful effect, hard correctness/resource gates, protected workloads, target, budget and stopping rule. Freeze measurement, acceptance logic, input distribution and baseline revision after validating sensitivity with known contrasting cases.
- Use [performance-benchmark](../performance-benchmark/SKILL.md) for measurement integrity. For non-performance tasks use the relevant independent acceptance checks. Budget expensive trials in advance; separate cheap screening and confirmation.

## Loop
1. Inspect the current incumbent and prior attempts. Ground one hypothesis in actual code, profiling, trace or prior evidence. State the mechanism, predicted effect and potential regressions before measuring.
2. Make one scoped candidate change from a known revision. Isolate concurrent candidates in separate workspaces with genuinely isolated resources. Do not let a candidate change the frozen verifier, access hidden test data or spend unapproved resources.
3. Run a matched baseline/candidate comparison and gates. Preserve actual measurements, errors and commands. Include protected cases, not only the best-performing shape. Re-measure a promising candidate independently before promotion when screening was adaptive.
4. Decide KEEP, REJECT, or INCONCLUSIVE. Promote only if the improvement clears the registered threshold and hard gates; preserve the previous revision and reject or quarantine the candidate otherwise. Inconclusive is not failure or a win. Do not stack unmeasured changes.
5. Record and continue from the incumbent, not an arbitrary rejected revision. If an interaction is the hypothesis, test the combination explicitly against its components. On a plateau revisit assumptions, new categories, or a cheaper diagnostic rather than repeating the same tweak.

## Canonical decision history
Use a single owner or serialized writer for an append-only local ledger. JSONL or TSV is fine; use existing trusted run storage if present. Keep raw evidence separate. Record one row per meaningful decision/attempt, including negative results:

```text
ts | run_id | iteration | parent | hypothesis | candidate |
before | after | units | checks | cost | decision | why | evidence_refs
```

Link actual logs and artifact revisions, not private chain-of-thought. Correct incorrect records with superseding entries, never silently rewrite history. Redact secrets; keep restricted evidence local. For TSV exports normalize newlines/tabs and prevent spreadsheet formula injection. Before resuming, reconcile ledger with actual state, including interrupted work. Review the history against authorized run evidence; if independent review is available, have it flag weak claims or missing gates.

## Stop and report
Stop at a satisfied target under registered criteria, exhausted budget, safety failure, invalid measurement or insufficient remaining useful hypotheses. Do not prolong work merely to reach an arbitrary count or relax the gate after observing results. Report baseline/final, uncertainty, accepted/rejected/inconclusive counts, costs (including failures), gate outcomes, history and rollback refs, and remaining best hypothesis. Never invent an experiment or auto-push/merge without authorization.

For cross-campaign search policy and replay research, see [Dream-RSI](../../../dream-rsi/summary.md); replay screens observed history, not unknown real-world outcomes. For regression-aware promotion see [GUARD](../../../guard-rsi/summary.md).

## Provenance and license

Adapted from Lauren Tan (poteto)'s pstack: [poteto-mode/playbooks/hillclimb.md](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/hillclimb.md), [show-me-your-work/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/show-me-your-work/SKILL.md), [benchmark-checklist/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md). Copyright (c) 2026 Lauren Tan; [MIT license](../../LICENSE). This is an independently revised, host-agnostic protocol; see [source record](../../source.md) for reviewed blob identifiers. No execution or measured effectiveness is claimed.
