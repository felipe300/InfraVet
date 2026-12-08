---
name: rust-grill
description: Clarify requirements, edge cases, types, and rule contracts through targeted questions with recommended defaults before implementing non-trivial Rust features, refactors, or new lint rules.
---

# Rust Pre-Implementation Interview

## Objective

Eliminate ambiguity before writing or refactoring Rust code. Surface hidden edge cases, type boundaries, error contracts, and architectural trade-offs through concise, high-leverage questions.

Use this skill whenever the user asks to:

- Add a new static analysis or linting rule.
- Design or refactor a module, public API, or data pipeline.
- Implement a multi-file feature where requirements leave open choices.

Do not use this skill for trivial bug fixes, single-function edits with obvious behavior, or read-only diagnostic commands.

## 1. Ground in the repository first

Before asking any question:

1. Read `AGENTS.md` and `Cargo.toml` to respect existing architecture, crates, and constraints.
2. Inspect the target module(s) and similar existing implementations (for example, existing rules or formatters).
3. Answer everything you can from the codebase itself — never ask the user about conventions already established in the repo.

## 2. Interview rules

- **Ask in batches of 3 to 5 focused questions** per turn; do not overwhelm with a wall of text.
- **Provide a concrete recommended default** for every question so the user can reply with "yes", "use defaults", or override specific items.
- **Focus on decisions that change code structure**, not cosmetic details:
  1. **Scope and trigger:** Exact input conditions that activate the behavior or rule, and what must explicitly be ignored (false-positive boundaries).
  2. **Type and data model:** Ownership vs. borrowing (`&str`/`&Path` vs. owned types), newtypes/enums needed, and whether existing structs suffice.
  3. **Error and failure contract:** Recoverable `Result` variants vs. skipped inputs, warning/error severity, and CLI exit behavior.
  4. **Performance and concurrency:** Hot-path impact, parallel execution behavior (e.g., Rayon), and allocation bounds.
  5. **Configuration and compatibility:** Flags or `infravet.toml` / config keys, default enabled/disabled state, and backward compatibility.
- **Stop interviewing once critical ambiguities are resolved** — usually 1 or 2 rounds.

## 3. Question format

Present each question cleanly with a short trade-off note and a default:

1. **[Decision topic]:** Concise question?
   - **Recommended:** `<default option>` — _<why it fits the repo's conventions>_
   - **Alternatives:** `<option B>`, `<option C>`

## 4. Handoff to implementation

Once the user confirms the answers:

1. Summarize the agreed contract in 4–6 bullet points (inputs, outputs, edge cases, config, and test cases to add).
2. Load `rust-quality` and proceed with implementation or planning under `AGENTS.md` rules.
