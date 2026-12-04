---
name: verification-builder
description: Create or maintain a project-local verification skill that launches and drives the actual product or CLI/API, captures evidence, checks user-visible behavior and side effects, and safely cleans up. Use when a repo lacks a reproducible end-to-end verification entry point.
metadata:
  version: "1.0.0"
---

# Verification Builder

Leave the next agent a reliable way to verify the real artifact, not just a command that builds it.

## Inspect the project
Determine the primary user surface (web, CLI/TUI, desktop, API, library, device), actual build/launch commands, readiness, dependencies, test data, auth, existing driver, observable outcomes and isolation needs. Prefer the project's existing harness. Ask only for missing material requirements. If the baseline cannot run, report the exact blocker; do not write speculative commands as confirmed.

Choose a safe verification environment with approved test credentials, sandboxed side effects, separate ports/state/profiles, and no access to production by default. A dry-run name does not prove isolation. Verify its actual side effects.

## Generate the local skill
Use the host's confirmed skill path and format. Include:
- **Launch:** pinned build/version, commands, fixtures, migrations and usable-ready condition. A listening socket alone does not prove readiness.
- **Doctor:** cheap read-only checks for instance identity, build, ownership, auth, and dependencies.
- **Drive:** real user-facing entry points and stable selectors/commands, not implementation shortcuts that bypass the path under test.
- **Evidence:** reproducible assertions, user-visible state and resulting durable effects (including error paths). Link actions and outputs, not just screenshots of the final state. Prefer existing code and scripted checks. Clearly label mocks, stubs, simulation and limitations.
- **Cleanup:** only resources created by the run; preserve evidence and return test data to known state. Handle partial launch/failure; never kill arbitrary processes by name.
- **Helpers:** exact runnable commands and documented dependencies.

Add an on-demand feature map (start with the most important 3–5 journeys when available). Each records feature, entry points, setup, expected observable outcome, negative case and known pitfalls. For devices record the real hardware/firmware and physical setup; distinguish simulator evidence from target-device validation.

## Validate the generated skill
Run launch → doctor → one meaningful journey → evidence checks → cleanup on an authorized isolated instance. Confirm artifacts remain available. Test a failing case to establish the checker detects incorrect behavior; do not weaken expected outcomes to pass. A skill only written down is DRAFT. A successful journey is PILOTED for that journey, not proof of all features. Report untested target environments and side effects explicitly.

Record the verified revision and coverage. On changes to commands, routes, feature contracts, dependencies, hardware or isolation, recheck affected journeys and update only with evidence. Findings may be proposed fixes; do not silently edit product behavior while building a verifier.

For independent benchmark tasks use [benchmark-builder](../../../benchmark-from-agent-trajectories/addons/benchmark-builder/SKILL.md); for critical invariants use [formal-verification](../formal-verification/SKILL.md).

## Provenance and license

Adapted from Lauren Tan (poteto)'s pstack: [create-verification-skill/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md). Copyright (c) 2026 Lauren Tan; [MIT license](../../LICENSE). This is an independently revised, host-agnostic protocol; see [source record](../../source.md) for reviewed blob identifiers. No execution or measured effectiveness is claimed.
