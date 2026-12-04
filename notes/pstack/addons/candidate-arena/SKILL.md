---
name: candidate-arena
description: Compare multiple independent candidate implementations or designs under a shared task contract and independent rubric, choose a coherent base, selectively integrate useful alternatives, and verify the result. Use when competing approaches are plausible and extra compute is justified.
metadata:
  version: "1.0.0"
---

# Candidate Arena

Generate diverse solutions, not a committee that agrees before doing the work. Use only when the expected value of alternatives justifies cost.

## Frame
State one task, initial revision, scope, deliverable, shared visible requirements, budget and hard gates. Freeze a short task-specific rubric and independent evaluation before candidates run. Hidden test cases remain hidden; candidate requirements must still be sufficient to solve the task. Compare against a single-candidate or incumbent baseline when making cost/quality claims.

## Fan out
- Create independent workspaces from the same snapshot; isolate mutable state, dependencies where necessary, test resources and credentials. Worktrees alone are not a security boundary.
- Give each candidate the same task contract and shared grounding, with its own output location. For controlled comparisons match tool access, model settings and budget; label intentionally diverse models or strategies as different treatments.
- Ask for a concrete artifact and short rationale, assumptions and tradeoffs. Do not share other candidates' solutions before completion. Record timeouts, missing outputs and actual cost. Proceed with available candidates if appropriate; disclose dropouts.
- If the host cannot run independent agents, use separately authorized sequential isolated attempts or a single design comparison and state the limitation. Do not pretend parallel workers existed.

## Evaluate and select
Run independent hard gates on each artifact. Score against the registered rubric with evidence and blinded labels where practical. Optional cross-model reviewers should be independent of candidates; compare criterion-level scores, randomize presentation order if feasible and record disagreement. Diversity is not proof of correctness. Do not select a candidate that violates mandatory constraints.

Pick the most coherent verified base, using maintainability, scope and cost as declared tie-breakers. If none passes, report that result and diagnose before choosing another approach. If candidates converge, note agreement but still test. If divergent, check whether the original task was underspecified.

## Integrate selectively
Inspect alternatives for specific useful mechanisms. Graft only ideas that fit the chosen base's architecture and preserve its contracts. Record provenance, conflicts and rejected alternatives; do not merge whole patches blindly. Test each material graft and the final combination against the original oracle and regression cases. Revert unsuccessful grafts. Individual success does not imply combined success.

## Deliver
Return the synthesized artifact or reviewable proposal, base choice and reasons, criterion scorecard, verification evidence, graft list with candidate refs, rejected ideas, remaining risks and total resource cost. If no execution occurred, label the output DESIGN COMPARISON / DRAFT. No auto-merge, publication or unapproved spending.

For open-world recursive refinement compare [Harness²](../../../harness-squared/summary.md); for adversarial review rather than competing solutions use [evidence-based-review](../evidence-based-review/SKILL.md).

## Provenance and license

Adapted from Lauren Tan (poteto)'s pstack: [arena/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/arena/SKILL.md), [interrogate/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md). Copyright (c) 2026 Lauren Tan; [MIT license](../../LICENSE). This is an independently revised, host-agnostic protocol; see [source record](../../source.md) for reviewed blob identifiers. No execution or measured effectiveness is claimed.
