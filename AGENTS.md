# AGENTS.md

Rust binary crate (`infra_vet`); no `lib.rs`, no CI, no integration tests. All
tests are `#[cfg(test)]` modules collocated in `src/`.

## Commands

```bash
cargo test                       # ~84 unit tests
cargo test df009                 # single test by name/substring
cargo fmt
cargo clippy --all-targets       # lints are deny-by-default in Cargo.toml
cargo run -- scan                # scan cwd
cargo run -- scan -d             # Dockerfiles only
cargo run -- scan -f json -o r.json
cargo run -- rules               # embedded docs/rules.json
```

## Lint constraints (will fail the build)

`Cargo.toml` denies pedantic + nursery and also `unwrap_used`, `expect_used`,
`panic`, `indexing_slicing`, `arithmetic_side_effects`, `as_conversions`,
`string_slice`, `todo`, `unreachable`, `exit`.

- Use `.get(range)` / `if let Some(x)` instead of `slice[i]` or `&s[a..b]`.
- Use `saturating_add`/`saturating_sub` for counts. No `as` casts: use
  `From`/`TryFrom`.
- `clippy.toml` relaxes these **only in tests**.
- Intentional unused helpers use `#[expect(dead_code)]`; `Result`-returning
  formatters use `#[allow(clippy::unnecessary_wraps)]`. Keep that pattern.
- Edition 2024: let-chains (`if let ... && ...`) are already in use.

## Architecture

- `main.rs` declares every module; `reports::scan::scan` is the orchestrator:
  `find_files_for_targets` → rayon `analyze_files` → `consolidate_results` →
  `reports::formatters::render_reports`.
- Only Dockerfile analysis exists. Compose/Terraform/Kubernetes/Ansible are
  discovered but `analyze_single_file` returns empty vecs for them.
- `match_file_type` (in `reports/scan.rs`) is the only place file discovery
  patterns live; its Kubernetes and Ansible matchers overlap on `.yml/.yaml`.
- The `cli` format renders only `ScanSummary`, not individual findings;
  `output::issue` is dead code.

## Adding a Dockerfile rule

1. Add `rules/dfNNN.rs`: a `DockerfileRule` impl for per-instruction checks, or
   a `check(&AnalysisContext)` fn for whole-file/stage checks.
2. Register in `rules/mod.rs` **and** in `instruction_rules.rs` or
   `execution_rules.rs`. Missing the second registration is a common mistake.
3. Rules get `content` plus byte `span` from `dockerfile_parser`; read the text
   with `content.get(span.start..span.end)`. `line` is computed by the caller.
4. Update `docs/rules.json` (embedded via `include_str!` in `commands/rules.rs`,
   so `rules` output needs a rebuild) and `docs/rules.md`. Severity is
   duplicated between rule code and `rules.json` — keep both in sync.

## Config

- `infravet.toml` is auto-loaded from the scan root; `-C/--config` overrides the
  path. Missing file → defaults. Loading calls `validate_config`, which rejects
  absolute ignore paths and empty rule IDs.
- `[rules."DFxxx"]` overrides are applied in `analyze_files`: short form
  (`= "ERROR"`) replaces severity; `{ enabled = false }` drops the finding.
- `default-severity` is parsed but **not applied** to findings; don't claim it
  works or rely on it in tests.
- The root `infravet.toml` is a sample but is behavior-affecting: scans started
  at the repo root disable DF002 and override DF001/DF003.
- Some config tests reimplement the override filter inline instead of calling
  `analyze_files`; they are not end-to-end coverage of that code path.

## Manual fixtures

`testing-cli/` contains Dockerfiles (empty, malformed, multi-stage variants) for
`cargo run -- scan testing-cli`. It is not used by the test suite.
