---
name: rust-quality
description: Rust engineering quality guidelines for testing, formatting, Clippy analysis, benchmarking, performance investigation, and safe code improvements.
---

# Rust Quality Engineering

## Objective

Apply consistent Rust engineering practices when testing, reviewing, analyzing, or optimizing a Rust project.

Use these guidelines whenever working on Rust code quality tasks.

## 1. Understand the project first

Before performing a quality-related task:

1. Read `AGENTS.md` if available.
2. Inspect `Cargo.toml` and `clippy.toml` when relevant.
3. Understand the project structure and existing conventions.
4. Identify the affected modules and their responsibilities.
5. Prefer existing project patterns over introducing new abstractions.

Do not assume that every Rust project uses the same architecture, test organization, or dependencies.

## 2. Testing guidelines

When working with Rust tests:

- Prefer focused tests for individual functions and behaviors.
- Use descriptive test names that communicate expected behavior.
- Cover success cases, error cases, and relevant edge cases.
- Keep tests deterministic and independent.
- Avoid shared mutable state between tests.
- Handle temporary files and directories safely.
- Do not weaken assertions simply to make tests pass.
- Distinguish implementation regressions from outdated assertions and fragile tests.

When diagnosing failures, inspect both the test and the implementation before recommending changes.

## 3. Formatting and static analysis

Use the project's configured Rust formatting and linting rules.

Standard validation commands:

- `cargo fmt --check`
- `cargo clippy --all-targets -- -D warnings`

Respect the existing lint configuration.

Prioritize:

1. Correctness and potential bugs.
2. Proper error handling with `Result` and `Option`.
3. Ownership, borrowing, and lifetime improvements.
4. Unnecessary allocations, cloning, and copying.
5. Readability and maintainability.
6. Idiomatic Rust practices.

Do not suppress lints without understanding their purpose.

Prefer fixing the underlying issue over adding `#[allow]` attributes.

When a lint suppression is genuinely necessary, explain its justification and keep its scope as narrow as possible.

## 4. Performance and benchmarking

Treat performance optimization as an evidence-driven process.

Before benchmarking:

- Identify available benchmark targets and frameworks.
- Understand the workload being measured.
- Keep input datasets and execution conditions consistent.
- Check whether previous measurements are available.

When investigating performance:

- Identify actual hot paths.
- Look for unnecessary allocations and clones.
- Evaluate buffer reuse opportunities.
- Inspect repeated parsing and computation.
- Consider algorithmic complexity.
- Evaluate parallelization and synchronization overhead.

Do not assume that fewer allocations or more parallelism automatically produce better performance.

Use profiling tools such as `perf` or `cargo flamegraph` when measurements indicate a potential bottleneck.

Never claim an optimization is effective without comparable measurements.

## 5. Error handling and safety

Prefer explicit and recoverable error handling.

- Use `Result` when operations can fail.
- Use `Option` when a value may legitimately be absent.
- Avoid unnecessary `.unwrap()` and `.expect()` in production code.
- Avoid panics for recoverable conditions.
- Do not ignore errors silently.
- Preserve useful error context.
- Validate external input at appropriate boundaries.

Follow the project's existing error-handling conventions.

## 6. Code improvement principles

When recommending or implementing changes:

- Prefer the smallest solution that correctly addresses the problem.
- Preserve existing public interfaces unless a change is justified.
- Avoid unrelated refactoring.
- Avoid premature abstractions and unnecessary dependencies.
- Preserve existing behavior unless the task explicitly requires changing it.
- Consider readability and maintainability alongside performance.
- Explain non-obvious trade-offs.

Do not optimize code based solely on assumptions.

## 7. Validation after changes

After authorized code modifications:

1. Run the most relevant focused tests.
2. Run the complete test suite when appropriate.
3. Run `cargo fmt --check`.
4. Run `cargo clippy --all-targets -- -D warnings`.
5. Run relevant benchmarks if performance behavior was modified and benchmarks are available.
6. Report any validation that could not be completed.

Never claim successful validation without executing the corresponding commands.

## 8. Reporting standards

For quality-related tasks, provide:

- What was inspected.
- What commands were executed.
- What problems were identified.
- The evidence supporting each finding.
- Recommended or applied corrections.
- Remaining risks and validation limitations.

Distinguish clearly between:

- Confirmed problems.
- Potential improvements.
- Unverified hypotheses.

Prefer concise technical explanations with file and line references.

## 9. Project-specific conventions

Project-specific rules take precedence over generic recommendations when they do not conflict with correctness or safety.

Always consult `AGENTS.md` for repository-specific constraints (lint allowances/exceptions, module layout, test organization). For example, in some repos `#[expect(dead_code)]` or specific `#[allow(...)]` are intentional and approved there—follow AGENTS over generic “never allow” advice.

Do not assume that conventions observed in one Rust project apply to another.
