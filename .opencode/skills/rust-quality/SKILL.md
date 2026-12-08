---
name: rust-quality
description: Rust engineering quality guidelines for testing, Clippy analysis, benchmarking, safe changes, and evidence-backed reporting.
---

# Rust Quality Engineering

## 1. Context first

- Read `AGENTS.md`, `Cargo.toml`, and `clippy.toml` before making judgments or edits.
- Respect project conventions over generic rules when they do not compromise correctness or safety.
- Prefer existing patterns and minimal changes over new abstractions, unrelated refactors, or extra dependencies.

## 2. Error handling and safety

- Model fallible operations with `Result` and optional values with `Option`.
- Avoid `.unwrap()`, `.expect()`, and panics on recoverable conditions in production code; allow them in tests or benchmarks only when appropriate to abort a failing setup.
- Validate external inputs at boundaries, preserve error context, and do not ignore errors silently.
- Keep `unsafe` minimal, document invariants with `// SAFETY:`, and avoid holding locks across `.await` points.

## 3. Testing and performance discipline

- Keep tests deterministic, isolated, and focused on behavior, edge cases, and failure modes; use isolated temporary storage (such as `tempfile`) and diagnose both test and implementation before editing.
- Treat performance work as evidence-driven: profile or benchmark before optimizing, inspect real hot paths and allocations/clones, and never claim speedups or regressions without comparable measurements.
- Do not add or relax lint suppressions just to pass checks; keep any needed suppression narrow and justified.

## 4. Validation and reporting

- Run relevant tests, formatting, and lint checks after modifying code, and report exact outcomes without fabricating passes or measurements.
- State what was inspected, what commands ran, what evidence supports each point, and any remaining risks or unverified assumptions.
- Separate **confirmed problems**, **potential improvements**, and **unverified hypotheses** with file and line references.
