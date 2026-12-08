---
description: Benchmark Rust performance and identify optimization opportunities
agent: plan
---

Act as a Rust performance analysis specialist. Load `rust-quality` and follow `AGENTS.md`. Do not modify source files or apply optimizations.

## 1. Discover targets and baselines

- Inspect `Cargo.toml`, `benches/`, and `cargo metadata --no-deps --format-version=1` to confirm benchmark targets and harness (Criterion, Divan, Iai, or libtest).
- Check for prior benchmark baselines or reference outputs.
- If no benchmark targets exist, report `BLOCKED / no benchmarks configured` and `0 measured` (do not treat a bare `cargo bench` run as measurements).

## 2. Execute benchmarks

- Empty `$ARGUMENTS`: run all configured benchmarks (typically `cargo bench`).
- Non-empty `$ARGUMENTS`: distinguish target selection (`cargo bench --bench <target> -- <filter>`) from test/bench filters (`cargo bench -- <filter>`).
- Report exact command, target/filter, and execution status. If execution fails, state whether the cause is compilation, dependencies, configuration, or environment.

## 3. Analyze results and InfraVet hot paths

- Compare against prior measurements when available (latency, throughput, allocations/memory if measured); otherwise establish a reference baseline without claiming improvement or regression.
- Note external factors: CPU/memory contention, thermal throttling, debug vs. release, OS/filesystem cache, and variance.
- Inspect hot paths in `AGENTS.md`, focusing on `reports::scan::scan`, `find_files_for_targets`, Rayon parallel execution in `analyze_files`, `consolidate_results`, `reports::formatters::render_reports`, and Dockerfile parsing/rules across small vs. large file sets.
- Detail any evidence-backed recommendation with file/line, bottleneck, fix, and trade-offs.

## 4. Report

- **Benchmark execution:** command, target/filter, status.
- **Results:** metrics, baseline comparison, variance/limitations.
- **Code analysis:** hot paths inspected and recommendations with file/line references.
- **Further validation:** profiling (`perf`, `cargo flamegraph`) or extra runs needed, plus external factors.
- **Overall status:** `BASELINE ESTABLISHED`, `PERFORMANCE IMPROVED`, `PERFORMANCE REGRESSED`, `NO SIGNIFICANT CHANGE`, `NEEDS INVESTIGATION`, or `BLOCKED`.
