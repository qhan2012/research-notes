---
name: formal-verification
description: Select and verify a high-risk system invariant with an appropriate formal method, document implementation correspondence, assumptions, bounds and counterexamples, and leave a repeatable project-local verification skill. Use for concurrency, retries, state machines, resource accounting, parsers and safety-critical contracts.
metadata:
  version: "1.0.0"
---

# Formal Verification

Check a concrete property of an actual system. Prefer the most important tractable property, not the easiest demonstration.

## Define the target
Inspect implementation and contracts. State the property in plain language, failure impact, relevant state, inputs, transitions and environment assumptions. Distinguish safety (bad state unreachable), liveness (progress under stated assumptions), boundedness and fairness. Identify atomicity, failure and concurrency boundaries from the code, not wishful modeling.

Example candidate properties (not established facts): at most one successful promotion per candidate/version; no committed state lost after restart; concurrent resource reservations stay within budget; unauthorized candidates cannot become active.

## Select the method
Use a model checker (e.g. TLA+/TLC) for state transitions and interleavings, an SMT-backed/code verifier for program-level properties, or a proof assistant for general mathematical claims. Match the tool to scope and available expertise. Pin its version. If no suitable formal tool is available, propose one or use property-based/fault-injection tests and label them testing, not formal proof.

## Construct and check
- Map each modeled transition/assumption to actual functions, files and revisions. Document abstractions, excluded side effects, failure model, scheduler assumptions, nondeterminism, bounds and state-space coverage. Do not claim an atomic transition unless the implementation supports it.
- Keep properties and evidence outside candidate control. Execute the checker in an approved sandbox within resource limits; capture commands, tool version, exit state, explored states/bounds or proof obligations, and counterexamples.
- Check vacuity: reachable representative states, nontrivial behavior and at least one known-broken variant. Introduce mutations in an isolated scratch copy, verify the corresponding property catches the defect, then restore and rerun. A model mutation tests the model; a code mutation only tests implementation correspondence if the checker actually observes it. Establish both where feasible.
- Translate each counterexample into a sequence in code-level terms; try a safe real-code repro if practical. Distinguish real bug, modeling error, unsupported assumption and exhausted search. Do not weaken a property simply to obtain a pass.

## Deliver a reusable check
Create a project-local skill using actual host discovery conventions, with invariant, code-to-model map, runnable command, tool version, coverage bounds, known counterexamples, evidence refs and last verified revision. A change touching mapped behavior requires checking correspondence before updating the revision. Keep a short routine check and a separately budgeted deeper check if necessary.

Report VERIFIED WITHIN STATED SCOPE, COUNTEREXAMPLE, or INCONCLUSIVE, with assumptions and limitations. A bounded pass or proof of an abstract model is not a proof of the deployed system. If no run occurred, deliver a DRAFT only. Product fixes require their own authorization and independent verification.

## Provenance and license

Adapted from Lauren Tan (poteto)'s pstack: [create-formal-verification-skill/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/create-formal-verification-skill/SKILL.md). Copyright (c) 2026 Lauren Tan; [MIT license](../../LICENSE). This is an independently revised, host-agnostic protocol; see [source record](../../source.md) for reviewed blob identifiers. No execution or measured effectiveness is claimed.
