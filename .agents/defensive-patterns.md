# Defensive patterns for agents

High-signal failure modes encountered in `sqlrest` that `rustc` alone does not
prevent. Check the sections relevant to your change before implementing or
reviewing a PR. For general Rust rules, see the
[Rust coding standards](../contributing/rust-coding-standards.md).

## Transactional commit safety and write outcomes

- **Validate result columns, types, row limits, and response JSON Schema before
  committing.** In [execution.rs](../src/execution.rs) and
  [response.rs](../src/response.rs), a response contract mismatch or row-limit
  violation must fail and roll back rather than committing a partial write or
  truncating rows.
- **Never treat `commit_outcome_unknown`, `transaction_cleanup_failed`, or a
  client disconnect as proof of rollback.** Keep `commit_outcome_unknown` and
  `transaction_cleanup_failed` distinct from retryable database errors; when
  cleanup cannot be confirmed, discard the connection rather than returning it
  to service ([commit_contract.rs](../tests/commit_contract.rs)).

## Turso and PostgreSQL backend parity

- **Preserve the pinned Turso `query_only` prepare classification.** Turso
  `0.8.0-pre.10` reports write statements in `query_only` mode as a generic
  `TursoError::Error` parse string rather than `TursoError::Readonly`; keep
  that boundary check intact in [turso_driver.rs](../src/turso_driver.rs) so
  read-only violations return `403 read_only_violation` identically to
  PostgreSQL SQLSTATE `25006`.
- **Keep SQLSTATE and Turso error classes symmetric.** Map timeout (`57014` /
  `Interrupt`), read-only (`25006` / `Readonly`), constraint (`23505`, `23503`,
  `23502`, `23514`, `23P01` / `Constraint`), and busy/conflict (`40001`,
  `40P01`, `55P03` / `Busy`, `BusySnapshot`) deterministically in
  [postgres_driver.rs](../src/postgres_driver.rs) and
  [turso_driver.rs](../src/turso_driver.rs).

## Workspace locks, durability, and migration integrity

- **Explicitly unlock the workspace lock file in `Workspace::drop`.** A
  duplicated or inherited file descriptor keeps an OS `flock` alive after the
  original handle closes; keep `let _ = self._lock.unlock();` in
  [workspace.rs](../src/workspace.rs) so logical workspace ownership releases
  cleanly on drop.
- **Preserve atomic configuration replacement and uncertain durability
  reporting.** Write temporary TOML files, `sync_all()`, rename, then
  `sync_directory()`; surface directory-sync failure as
  `workspace_commit_uncertain` rather than claiming the replacement did not
  happen.
- **Reject modified or missing applied migrations instead of rewriting history.**
  Surface `migration_history_mismatch` or `migration_history_corrupt` in
  [migration.rs](../src/migration.rs) and verify with
  [migration_contract.rs](../tests/migration_contract.rs).

## Embedded `DataService`, HTTP routing, and filesystem validation

- **Preserve `HEAD`/`OPTIONS`, JSON `404`/`405`, and `Allow` headers in
  embedded `DataService`.** Mounting via Axum `nest_service` or calling
  `DataService::handle()` ([http.rs](../src/http.rs)) must preserve the same
  parsing, deadlines, sanitized JSON errors, and `Allow` header as standalone
  listeners without opening sockets or exposing management routes
  ([embedded_http_contract.rs](../tests/embedded_http_contract.rs)).
- **Share upload cancellation across `DataService` clones and shut down while
  Tokio is running.** Dropping a clone or router does not close the shared
  `Registry`; await `data.shutdown().await` (or `Registry::shutdown().await`)
  while request tasks and Tokio remain alive to confirm transaction cleanup.
- **Reject symlinks, devices, path traversal, and external schema `$ref`s.**
  Validate interface directory entries in [loader.rs](../src/loader.rs) and
  local JSON Schema pointers/anchors in [schema.rs](../src/schema.rs) before
  building snapshots or OpenAPI documents.

## Error sanitization, docs, and packaging gates

- **Keep private driver diagnostics strictly out of HTTP JSON and `Display`,
  and keep error constructors pure.** Route failures through value-typed
  `SqlrestError` payloads without `Arc<str>` wrappers, stderr side effects in
  constructors, or `SqlrestError::new(status, "code", ...)` drift. Check
  [error-architecture.md](error-architecture.md) for the target sub-enum map,
  boundary extractions, and review checklist.
- **Remember embedded docs and crates.io packaging run in CI.**
  [docs/migrations.md](../docs/migrations.md) and
  [docs/registry.md](../docs/registry.md) are included via
  `#![doc = include_str!(...)]` and compiled by doctests; `just fmt` enforces
  `just --fmt --check`, `cargo fmt --check`, and `git diff --check`; and
  `just publish-dry-run` validates the full crate archive. Never run blanket
  `cargo test -- --ignored`—use the scoped `Justfile` recipes.
