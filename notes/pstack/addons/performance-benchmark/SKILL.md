---
name: performance-benchmark
description: Validate a measured speedup, slowdown, or resource claim using matched workloads, correctness checks, bottleneck evidence, reproducible timing and end-to-end relevance. Use for CPU/GPU benchmarks, kernels, training, inference, and performance decisions.
metadata:
  version: "1.0.0"
---

# Performance Benchmark

Establish what the number means before accepting or reporting it. Do not optimize the measurement at the expense of useful work.

## Frame the claim
- State workload, baseline and candidate revisions, primary metric, unit, improvement direction, and material effect threshold. Define correctness, work completed, failures and resource limits.
- Read the actual measurement code and identify precisely what is timed and excluded. Distinguish throughput, latency, cost, startup and steady state; do not compare different units or percentile definitions.
- Compare the same hardware/software, input shapes, precision, output quality, parallelism, load and effective configuration. If comparing best achievable configurations, tune each fairly within a declared budget. Record differences explicitly.

## Check the measurement
1. **Bottleneck:** profile a separate diagnostic run, not a timed run unless profiling overhead is explicitly the target. Identify the limiting stage and validate with counters or controlled perturbation. Check whether the driver/load generator is limiting.
2. **Limits:** use a relevant upper bound (bandwidth, compute, link capacity, or Amdahl's law). A speedup beyond a justified limit requires investigation, not celebration.
3. **Correctness and actual work:** validate outputs, error/retry counts and completed useful work. Confirm the intended code path executed and results were consumed. Fast failures, skipped requests, cached outputs and silently reduced workloads do not count as wins.
4. **Reproducibility:** use warmup appropriate to the intended scenario and repeat matched A/B runs in balanced or randomized blocks. Five runs per side is an initial default for inexpensive deterministic workloads, not a statistical guarantee. Record all samples, warmup, exclusions and reasons; report median/spread and uncertainty when estimable. Do not claim equivalence from an insignificant result.
5. **End-to-end:** measure the relevant user-facing path or clearly bound the microbenchmark claim. Explain how much total cost/time the improved stage represents.

## GPU and distributed checks
- Record accelerator model/count, clock/power settings, temperature, driver, libraries, compiler flags, topology, dtype, shapes, batch/sequence size, and sharding. Note competing workloads and runtime changes.
- For asynchronous work, synchronize or use appropriate device events; distinguish kernel event time from wall-clock elapsed time and avoid accidentally timing enqueue only. Do not add synchronization that changes the production path without reporting it.
- Validate against a reference with justified numerical tolerances; include NaN/Inf checks, relevant seeds and edge cases. Training comparisons must preserve the intended optimizer/precision/data contract and separately assess convergence when claimed.
- Report steady-state versus compilation/startup; inspect algorithm selection, fallback paths, allocator pressure, communication overlap, rank imbalance and stragglers. Track per-rank failures and global useful tokens/s; distinguish per-device from aggregate metrics.
- Record GPU-hours, allocated versus busy time if observable, and experiment cost. A faster isolated kernel may not improve full training/inference.

## Verdict
Return FASTER, SLOWER, NO MATERIAL DIFFERENCE (only with sufficient evidence for the stated margin), or INCONCLUSIVE. Include commands, revision, raw evidence refs, sample count, units, baseline/candidate, delta, checks, limiter, uncertainty and limitations. A requested single-run estimate is a labeled ballpark, not a selection experiment. If important checks cannot run, report missing evidence and do not assert a reliable win.

For iterative optimization, use [scientific-hillclimb](../scientific-hillclimb/SKILL.md).

## Provenance and license

Adapted from Lauren Tan (poteto)'s pstack: [benchmark-checklist/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md). Copyright (c) 2026 Lauren Tan; [MIT license](../../LICENSE). This is an independently revised, host-agnostic protocol; see [source record](../../source.md) for reviewed blob identifiers. No execution or measured effectiveness is claimed.
