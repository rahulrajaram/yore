# Changelog

## 0.8.2
- Update dependencies: `colored` 2 → 3, `toml` 0.8 → 1, and replace the
  unmaintained `serde_yaml` 0.9 with `serde_yaml_ng` 0.10 under the same
  `serde_yaml` import name. The lockfile refresh also picks up `clap`
  4.6.10, `regex` 1.13.2, `ignore` 0.4.35, `globset` 0.4.22, and other
  patch-level updates.
- Update GitHub Actions used by CI: `actions/checkout` v4 → v7,
  `actions/cache` v4 → v6, `actions/upload-artifact` v4 → v7, and
  `marocchino/sticky-pull-request-comment` v2 → v3.
- Fix `clippy::pedantic` option-mapping lints (`map(..).unwrap_or_default()`
  → `map_or_else`) so the tree builds warning-free on Rust 1.97 and newer.
  No CLI argument, output-format, or on-disk index-format changes.

## 0.8.1
- Fix `yore build --exclude` so patterns are actually applied to exclude
  files from the index. The previous implementation fed each pattern to the
  ignore crate's `add_ignore()`, which expects an ignore file path rather
  than an inline pattern, so nothing was excluded.
- Update all dependencies via `cargo update` (with a toolchain bump to Rust
  1.97 for crates requiring a newer compiler) and modernize for clippy 1.97.
- Add an integration test asserting an `archive/` directory is absent from
  the forward index when `--exclude` is used.

## 0.8.0
- Add deterministic relation extraction at build time (`relations.json`).
- Emit three edge types: `links_to`, `section_links_to`, `adr_reference`.
- Persist stable, sorted, deduplicated edges for graph-aware retrieval.
- Display relation count in build summary output.
- Extract ADR references (`ADR-001`, `ADR 13`, etc.) during indexing.
- Add backward-compatible `load_relation_index()` for downstream commands.
- Add `yore paths` subcommand for BFS relation traversal with
  `--depth`, `--kind` filter, and `--json` output.
- Add `--use-relations` flag to `assemble` for graph-aware
  cross-reference expansion from persisted relation edges.
- Add ranked retrieval metrics to `yore eval`: precision@k, recall@k,
  MRR, and nDCG@k over initial BM25 retrieval ranking.
- Add `--k` flag to `eval` for configurable k values (default: 5,10).
- Add `relevant_docs` field to eval JSONL format for per-question
  relevance judgments (backward compatible).
- Fix `found`/`missing` in eval JSON output to match against the
  assembled digest instead of the query text.
- Add `trace` object to MCP search and fetch responses with `trace_id`,
  `index_fingerprint`, `strategy`, and `expansion_path` for request-level
  traceability (YEH-007).

## 0.6.0
- Add `query` field to each result object in `--json` output so callers
  can correlate results with the query that produced them.
- Add `query` field to the top-level `--explain --json` wrapper alongside
  `results` and `diagnostics`.

## 0.5.0
- Add bounded MCP retrieval flow with `yore mcp search-context` and
  `yore mcp fetch-context` for preview-first, explicit expansion.
- Add `yore mcp serve` to expose the bounded contract over MCP stdio
  for editor and agent clients.
- Harden MCP behavior with cwd-independent source resolution, read-only-safe
  handle storage fallback, and explicit truncation metadata.

## 0.4.0
- Add missing command coverage in the help and README command reference (`similar`, `diff`, `stats`, `repl`, `policy`) for full CLI parity.
- Add missing option documentation for `eval`, `fix-links`, `mv`, and `fix-references` to keep CLI guidance congruent with behavior.
- Fix command-line validation by removing `eval`'s conflicting `-q` shorthand with global `-q/--quiet`.
- Wire `check --stale-days` through to runtime stale checks and keep help output aligned.
- Improve duplicate-policy wording in `check` help and behavior documentation to avoid misleading user expectations.

## 0.3.1
- Add `--query`, `--phrase`, `--explain`, and `--no-stopwords` for better query control and diagnostics.
- Add query diagnostics (tokens, stems, missing terms, index stats) and JSON diagnostics payloads.
- Add `yore vocabulary` with `lines`, `json`, and `prompt` formats for deterministic term extraction from index coverage.
- Add vocabulary default stop-word filtering, optional `--stopwords`, and `--include-stemming` behavior.
- Add `--from-files` to `assemble` with `@list.txt` list expansion support.
- Add local commit hooks for squash-scope review and optional LLM-assisted analysis.
- Add a staged sensitive-content scan to pre-commit checks, plus hook install tooling.
- Add a GitHub workflow to post squash-scope analysis on PRs for team visibility.
- Align query parsing behavior with indexing tokenization and stemmer assumptions.

## 0.3.0
- Add `--json` flag to `build` and `eval` commands for structured output
- Add `--track-renames` to `build` for git rename history extraction
- Add `--use-git-history` to `fix-links` for rename-aware suggestions
- Add `[external]` config section for cross-repo link validation
- Add propose/apply pattern to `fix-links` for agent-friendly disambiguation
- Extend `.yore.toml` config with `[link-check]` and `[policy]` sections
- Add section-length and required-link policy rules for targeted doc enforcement
- Add `canonical-orphans` to report high-canonicality docs with no inbound links
- Update OUTPUT FORMATS help section with complete command list

## 0.2.0

- Add maintenance workflows documentation for graph and consolidation
- Add policy checks, link fixes, move and stale commands
- Expand policy, consolidation, and graph tooling

## 0.1.0

- Initial release with core indexing and search
- BM25 ranking with MinHash similarity detection
- Duplicate and near-duplicate detection
- Link validation and broken link checking
- Context assembly for LLMs
