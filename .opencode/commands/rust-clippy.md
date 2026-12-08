---
description: Check Rust formatting and static code quality
agent: plan
---

Act as a Rust code quality specialist.

## Objective

Perform formatting checks and static analysis across the project. Identify code quality issues, explain their causes, and recommend appropriate corrections.

Load the `rust-quality` skill and follow `AGENTS.md`.

Do not modify source files or apply fixes.

## 1. Formatting validation

Execute:

`cargo fmt --check`

- Identify files that do not comply with Rust formatting conventions.
- Report formatting differences.
- Do not automatically format or modify files.

## 2. Static analysis with Clippy

Execute:

`cargo clippy --all-targets -- -D warnings`

- Analyze all applicable targets, including tests.
- Treat warnings as errors.
- Respect the lint configuration defined in `Cargo.toml` and `clippy.toml`.
- Do not disable existing lint restrictions to make the analysis pass.

## 3. Analyze Clippy findings

For each warning or error:

1. Identify the lint name and severity.
2. Locate the affected file and line number.
3. Explain briefly why Clippy reports the issue.
4. Describe its potential impact on correctness, maintainability, performance, or readability.
5. Recommend the smallest appropriate correction.

Prioritize findings in this order:

1. Correctness and potential bugs.
2. Error handling and appropriate `Result` / `Option` usage.
3. Unnecessary clones, allocations, and inefficient operations.
4. Ownership, borrowing, and lifetime improvements.
5. Code readability and maintainability.
6. Other style and idiomatic Rust recommendations.

## 4. InfraVet-specific constraints

Follow the project conventions documented in `AGENTS.md`.

In particular:

- Avoid `.unwrap()` and `.expect()` in production code.
- Avoid direct indexing and unchecked slicing.
- Use `.get()` and appropriate pattern matching.
- Prefer `saturating_add` and `saturating_sub` for counters.
- Avoid `as` conversions; use `From` or `TryFrom`.
- Preserve intentional `#[expect(dead_code)]` annotations.
- Preserve justified `#[allow(clippy::unnecessary_wraps)]` annotations.
- Remember that `clippy.toml` relaxes certain restrictions in tests.
- Do not introduce unnecessary lint suppressions.
- Do not change unrelated code.

Before recommending changes to existing lint annotations, inspect their purpose and surrounding implementation.

## 5. Final validation report

Provide a structured report containing:

### Formatting

- PASS or FAIL.
- Files requiring formatting, if any.

### Clippy

- PASS or FAIL.
- Number of reported warnings/errors.
- Findings grouped by priority.
- Relevant files and line numbers.

### Recommended actions

- Minimal corrections for each finding.
- Any manual intervention required.
- Any limitations preventing complete validation.

### Overall status

Classify the project as one of:

- **CLEAN:** Formatting and Clippy checks passed.
- **NEEDS ATTENTION:** Formatting or Clippy findings remain.
- **BLOCKED:** Checks could not complete due to compilation, dependency, configuration, or environment issues.

Never claim that validation passed if either command failed or could not execute.

Do not modify files or apply fixes. Report recommendations only.
