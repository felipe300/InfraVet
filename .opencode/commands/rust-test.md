---
description: Execute Rust tests and diagnose failures
agent: plan
---

Act as a Rust testing specialist.

## Objective

Execute the project's tests and diagnose failures without modifying source files.

## 1. Determine which tests to run

First, load the `rust-quality` skill and follow `AGENTS.md`.

Determine the argument type before executing:

- If `$ARGUMENTS` is empty: execute `cargo test`.
- If `$ARGUMENTS` explicitly names a workspace package (confirm with `cargo metadata --no-deps --format-version=1` or obvious user intent like `-p`/package name): execute `cargo test -p <package>`.
- Otherwise, treat `$ARGUMENTS` as a test filter/name/module: execute `cargo test <filter> -- --nocapture`.

Do not confuse package names with test filters. This repo is currently a single binary crate; prefer the filter form unless a package is clearly intended.

## 2. Analyze test results

Separate compilation failures from runtime test failures: if test targets fail to compile, report that tests could not execute rather than inferring runtime pass/fail counts.

If any test fails or fails to compile:

1. Identify the failing test or target and the exact error message.
2. Locate the relevant source or test file and line number.
3. Determine the root cause, checking working directory, environment variables, and temporary files/state when relevant.
4. Classify the issue as one of the following:

- Implementation regression.
- Outdated assertion.
- Fragile test (shared state, temporary paths, working directory, or environment dependencies).
- Compilation error.
- Configuration or dependency issue.

5. Inspect both implementation and test code before proposing a solution.
6. Recommend the smallest clean correction and explain why it is appropriate.

Do not modify files or apply fixes.

## 3. InfraVet-specific considerations

- InfraVet is a Rust binary crate. It does not contain a `lib.rs`.
- Unit tests are located in `#[cfg(test)]` modules collocated within `src/`.
- Follow the Rust lint constraints defined in `AGENTS.md` and `Cargo.toml`.
- Do not confuse test failures with Clippy lint failures.
- `testing-cli/` contains manual fixtures and is not part of the automated test suite.
- The root `infravet.toml` and current working directory or environment variables can affect test behavior when scans run from the repository root.
- Some configuration tests reproduce filtering logic instead of exercising `analyze_files` end to end. Do not assume they provide complete integration coverage.

## 4. Final report

Provide a concise summary containing:

- Command executed and working directory context.
- Execution status (completed vs. blocked by compilation/environment).
- Total tests passed, failed, and ignored (or explicitly `0 / not run` if test compilation failed).
- Compilation errors, if any.
- Root cause of each failure and relevant file/line references.
- Recommended corrections.

If the root cause cannot be determined with certainty, explicitly state what evidence is missing.

Never invent test results or claim that tests passed if execution was unsuccessful.
