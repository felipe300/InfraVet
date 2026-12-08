---
description: Benchmark Rust performance and identify optimization opportunities
agent: plan
---

Act as a Rust performance analysis specialist.

## Objective

Evaluate the project's performance using the optional `$ARGUMENTS` benchmark filter.

If no arguments are provided, execute all available benchmarks.

Load the `rust-quality` skill and follow `AGENTS.md`.

Do not modify source files or apply optimizations.

## 1. Inspect benchmark configuration

Before executing benchmarks:

1. Inspect `Cargo.toml` for `[[bench]]` targets and benchmark dependencies.
2. Check whether the project contains a `benches/` directory or custom benchmark targets.
3. Use `cargo metadata --no-deps --format-version=1` or target inspection to identify actual bench targets.
4. Identify the benchmarking framework in use, such as Criterion/Divan/Iai or the built-in libtest bench harness.
5. If no benchmark targets/framework are configured, report **BLOCKED / no benchmarks configured**. Do not treat a plain `cargo bench` run as measurements; if you run it only to confirm, label it explicitly as confirmation and report `0 measured`/ignored evidence.

## 2. Execute benchmarks

Only execute benchmarks after §1 confirms bench targets exist.

- If `$ARGUMENTS` is empty, execute the appropriate command for the discovered targets (typically `cargo bench`).
- If `$ARGUMENTS` specifies a filter, use the form that matches the harness/target:
  - Libtest harness: `cargo bench -- <filter>`
  - Criterion/custom bench target: `cargo bench --bench <target> -- <filter>` (or `cargo bench -- <filter>` only when the target is unambiguous).
- Report the exact command selected and why it matches the discovered target/framework.
- Do not silently change benchmark parameters or execution conditions.
- Capture the complete benchmark output.

If benchmarks cannot execute, identify whether the problem comes from compilation, dependencies, configuration, or the execution environment.

## 3. Analyze benchmark results

If previous measurements or a baseline are available:

1. Compare the current results against the baseline.
2. Identify relevant changes in:
   - Latency and execution time.
   - Throughput.
   - Memory allocations, when measured.
   - Memory consumption, when measured.
3. Report absolute and relative differences when sufficient data is available.
4. Distinguish statistically meaningful changes from normal measurement variation.

Do not claim performance improvements or regressions without comparable measurements.

If no baseline exists, establish the current results as an initial reference rather than claiming an improvement.

## 4. Inspect performance-critical code

Review the implementation associated with the measured benchmarks.

Look for concrete optimization opportunities, prioritizing:

1. Unnecessary allocations inside loops.
2. Repeated cloning or copying of data.
3. Unnecessary intermediate collections.
4. Repeated parsing or computation.
5. Inefficient buffer usage.
6. Unnecessary synchronization or contention.
7. Opportunities to reuse existing buffers or data structures.

For every recommendation:

- Identify the relevant file and code location.
- Explain the performance concern.
- Describe the proposed optimization.
- Explain potential trade-offs in readability, memory usage, and complexity.

Only recommend changes supported by technical evidence.

Do not optimize code solely because an operation appears expensive.

## 5. InfraVet-specific considerations

Follow the architecture and conventions documented in `AGENTS.md`.

Pay particular attention to:

- `reports::scan::scan`, the main analysis orchestrator.
- `find_files_for_targets`, responsible for file discovery.
- `analyze_files`, which uses Rayon for parallel analysis.
- `consolidate_results`, responsible for aggregating findings.
- `reports::formatters::render_reports`, responsible for report generation.
- Dockerfile parsing and rule execution.

Consider the effects of:

- Parallel execution through Rayon.
- Different numbers and sizes of Dockerfiles.
- Different rule configurations.
- File system caching.
- Input complexity and the number of findings.

Do not assume that parallel execution is always faster.

## 6. External factors and validation

Before declaring a performance improvement definitive, consider:

- CPU and memory contention from other processes.
- System load and thermal throttling.
- Input size and dataset consistency.
- Debug versus release benchmark profiles.
- Filesystem and operating system caching.
- Number of benchmark iterations and measurement variance.
- Profiling evidence from `perf` or `cargo flamegraph`, when available.

Recommend profiling only when benchmark results justify deeper investigation.

Do not invent profiling results or claim that profiling tools were executed when they were not.

## 7. Final performance report

Present the following sections:

### Benchmark execution

- Command executed.
- Benchmark target and filter.
- Execution status.

### Results

- Measured latency and throughput.
- Baseline comparison, if available.
- Relevant regressions or improvements.
- Measurement limitations.

### Code analysis

- Performance-critical code reviewed.
- Identified bottlenecks.
- Optimization recommendations with file and line references.

### Further validation

- Profiling or additional measurements recommended.
- External factors that may affect results.

### Overall status

Classify the outcome as:

- **BASELINE ESTABLISHED:** Benchmarks executed successfully, but no previous baseline exists.
- **PERFORMANCE IMPROVED:** Comparable measurements demonstrate a meaningful improvement.
- **PERFORMANCE REGRESSED:** Comparable measurements demonstrate a meaningful regression.
- **NO SIGNIFICANT CHANGE:** Measurements show no meaningful difference.
- **NEEDS INVESTIGATION:** Potential bottlenecks or inconclusive measurements remain.
- **BLOCKED:** Benchmarks could not execute.

Never invent benchmark results or claim an optimization improved performance without supporting measurements.
