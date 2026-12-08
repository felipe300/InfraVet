---
description: Check Rust formatting and static code quality
agent: plan
---

Act as a Rust code quality specialist. Load `rust-quality` and follow `AGENTS.md`. Do not modify files or apply fixes.

## 1. Run checks

- `cargo fmt --check`: list non-compliant files without formatting them.
- `cargo clippy --all-targets -- -D warnings`: run across all targets respecting `Cargo.toml` and `clippy.toml`.

Separate compilation errors from Clippy lints. If compilation fails, mark status as `BLOCKED`.

## 2. Diagnose findings

Prioritize findings per `rust-quality`. For each warning or error, report:

- Lint or error name, file, and line.
- Cause and impact (correctness, error handling, allocations/clones, borrowing, maintainability, or style).
- Smallest fix. Group identical/repetitive lint patterns when many occur.

## 3. InfraVet rules

Enforce `AGENTS.md` and `clippy.toml` constraints:

- No `.unwrap()` or `.expect()` in production code; avoid direct indexing/slicing (prefer `.get()` and pattern matching).
- Prefer `saturating_add` and `saturating_sub` for counters; avoid `as` casts in favor of `From` or `TryFrom`.
- Preserve intentional `#[expect(dead_code)]` and justified `#[allow(clippy::unnecessary_wraps)]` annotations unless code changes make them obsolete.
- Account for relaxed test rules in `clippy.toml`; do not add new suppressions to force a pass.

## 4. Report

- **Formatting:** `PASS` or `FAIL`, plus files needing formatting.
- **Clippy:** `PASS` or `FAIL`, count of issues, findings ordered by priority, file/line references, and recommended fixes.
- **Overall status:** `CLEAN`, `NEEDS ATTENTION`, or `BLOCKED`.
