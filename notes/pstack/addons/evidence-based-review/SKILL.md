---
name: evidence-based-review
description: Review a change or design for indirect breakage, critical safety assumptions and reproducible defects; use independent adversarial probes when justified. Distinguish proven findings from unresolved risks and cite code, design history and actual execution evidence.
metadata:
  version: "1.0.0"
---

# Evidence-based Review

Find what can break and why, especially beyond the changed lines. Optimize for actionable evidence, not the number of comments.

## Establish intent and scope
Read the change, base revision, requirements and intended behavior. Check relevant PRs, commits and design decisions to understand why an invariant exists; distinguish author-stated rationale from inference. Include working-tree changes only if explicitly in scope. Use read-only review by default; keep repros in an authorized scratch environment.

## Trace the impact
- Identify changed contracts, data shapes, timing, failure modes and state ownership. Follow indirect consumers: serialization/wire formats, DB migrations, ABI, pinned dependency behavior, asynchronous callbacks, caches, flags, lifecycle, external side effects and multi-hop callers.
- Identify the key facts that must hold for the change to be safe. Search for counterexamples and inspect real source and versioned dependencies. A caller list alone is not a proof.
- Prioritize by consequence, reachability and evidence; avoid inventing likelihood numbers. Look at normal, boundary, invalid, retry/concurrency and recovery paths as relevant.

## Verify and challenge
Use the cheapest decisive probe for each important claim. Distinguish assertion, code evidence, logical argument under assumptions, actual failing/passing test, and reproduction on the real target. Run real code in an isolated environment where safe. A check must detect an intended wrong behavior; avoid tests that bypass the relevant path.

For wide or contested changes, optionally give independent reviewers the same intent and scope with separate workspaces and a shared evidence standard. Use model diversity only when supported and worthwhile. Ask them to produce exact repro commands, observed versus expected output and source refs. Re-run claims independently, merge duplicate root causes, and do not assume consensus proves correctness.

Keep significant unresolved risks visible even if no cheap repro exists. Never execute destructive or unauthorized probes. For unavailable devices, expensive races or privileged paths, label missing verification and propose a safe next check.

## Output
- Summary of actual behavioral change and intent.
- Key safety assumptions, evidence level and remaining uncertainty.
- CONFIRMED findings: impact, triggering conditions, file/line and revision, exact repro or decisive evidence, suggested test/fix.
- UNVERIFIED risks: plausible mechanism, severity, missing evidence and proposed check.
- CLEARED within tested scope: actual check and observed result.
- Merge blockers versus non-blocking follow-up; no verified findings is not a safety guarantee.

Do not auto-fix or push as part of a review-only request. Distinguish original design history from your conclusions. Use [formal-verification](../formal-verification/SKILL.md) or [verification-builder](../verification-builder/SKILL.md) for checks worth retaining.

## Provenance and license

Adapted from Lauren Tan (poteto)'s pstack: [blast-radius/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md), [interrogate/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md), [why/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/why/SKILL.md). Copyright (c) 2026 Lauren Tan; [MIT license](../../LICENSE). This is an independently revised, host-agnostic protocol; see [source record](../../source.md) for reviewed blob identifiers. No execution or measured effectiveness is claimed.
