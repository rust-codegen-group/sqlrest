# Rust coding standards

Use these rules when writing or reviewing Rust in `sqlrest` (Rust edition 2024,
MSRV 1.98, toolchain pinned in [rust-toolchain.toml](../rust-toolchain.toml)).
Observable service and embedded-host contracts live under `docs/`.

Formatting and linting use default `rustfmt` and `clippy` settings. CI runs
`just fmt` (`just --fmt --check`, `cargo fmt --check`, `git diff --check`) and
`just clippy` (`cargo clippy --locked --all-targets -- -D warnings`).

## Modules and imports

- **Keep `src/lib.rs` focused on the crate surface.** Keep internal drivers and
  helpers private (`postgres_driver`, `schema`) unless an embedded caller
  requires them.
- **Name imported items explicitly outside unit tests.** Reserve
  `use super::*;` for `#[cfg(test)]` modules. Group imports as `std`, external
  crates, then `crate::` / `super::`, with a blank line between groups and
  items sorted within each block.
- **Remember embedded module docs are compiled.** `src/migration.rs` and
  `src/registry.rs` include `../docs/migrations.md` and `../docs/registry.md`
  via `#![doc = include_str!(...)]`; keep Rust code blocks in those guides
  accurate for rustdoc and `cargo test --doc`.

## Ownership, borrowing, and async execution

- **Prefer one owner and borrowed references over `Arc`.** Reserve `Arc` for
  shared handles (`Registry`, `Database`, `Endpoint`, `TursoDatabase`,
  `FileClaim`, `DataService` state) rather than borrowing workarounds.
- **Borrow data, not containers.** Prefer `&T`, `&[T]`, `&str`, `&Path`, and
  `Option<&T>` over `&Box<T>`, `&Vec<T>`, `&String`, `&PathBuf`, and
  `&Option<T>`.
- **Keep blocking driver and filesystem work off async executor threads.**
  Isolate synchronous Turso, `std::fs`, and schema-validation work on dedicated
  blocking/worker tasks with explicit cancellation and execution deadlines.
- **Never hold locks across external I/O or database waits.** Acquire mutexes
  only to inspect or update short-lived in-memory state, drop the guard, then
  await.

## Function inputs, public APIs, and enums

- **Use a named enum for an ambiguous `bool` parameter.** Model backend,
  parameter type, lifecycle phase, and recovery policies with explicit enums
  (`Backend`, `params::Type`, `Phase`, `Recovery`, `Outcome`).
- **Mark extensible public enums `#[non_exhaustive]` and match known variants
  explicitly.** Keep Turso and PostgreSQL behavior symmetric wherever a
  contract is backend-neutral, and document backend-specific differences
  explicitly.
- **Keep docs, comments, and test names in English.** Update owning `docs/*.md`
  pages alongside observable changes.

## Error handling

- **Choose the return type by caller contract.** Return `Option<T>` for
  expected absence when no reason is needed, `T` directly when an operation is
  infallible by construction, and `Result<T, SqlrestError>` for fallible
  library, embedded HTTP (`DataService`), and standalone CLI operations when
  callers must distinguish or recover from failures.
- **Spell `Result<T, Error>` directly.** Never define or re-export a crate- or
  module-local alias for `Result`.
- **Keep `SqlrestError` value-typed (`Clone + Debug + PartialEq + Eq`).**
  `SqlrestError` and every public payload sub-enum derive `Debug`, `Clone`,
  `PartialEq`, `Eq`, and `thiserror::Error`, and carry `#[non_exhaustive]`.
  Represent failures with typed variants and owned structured payloads rather
  than free-form `code: String` / `status: u16` stringly constructors, opaque
  catch-alls (`Other`), erased `Box<dyn std::error::Error>` wrappers, or `Arc`
  wrappers added solely to imitate `Clone` (such as `Option<Arc<str>>`);
  callers avoiding clones borrow `&SqlrestError`. Use `PartialEq` to keep the
  taxonomy honest: if two semantically distinct failures compare equal, refine
  the structured taxonomy.
- **Derive wire projections from typed variants and keep diagnostics private.**
  Map HTTP `status()`, stable wire `code()`, optional `parameter()`, optional
  `Allow` header (`allowed_methods()`), and sanitized public message
  deterministically from typed variants without exposing `SqlrestError`'s
  internal fields directly or coupling internal representation to HTTP
  `Serialize`. Keep private driver details (`diagnostic()`) strictly out of
  HTTP JSON responses and `Display`, and perform diagnostic logging at the
  driver or HTTP boundary rather than as a side effect inside pure error
  constructors.
- **Extract foreign errors at crate boundaries.** Convert dependency errors
  (`turso::Error`, `tokio_postgres::Error`, `std::io::Error`, `same_file`,
  `sqlparser::parser::ParserError`, `serde_json::Error`, `serde_norway::Error`,
  `toml::de::Error`, `toml::ser::Error`, `jsonschema`, `axum`, `url`,
  `tokio::task::JoinError`, and timeout errors) into `sqlrest`-owned
  value-typed payloads where they enter the crate so third-party error types
  stay out of public error signatures and callers never rely on `downcast_ref`.
  Preserve operator-relevant causes in private diagnostics while keeping
  client-visible messages sanitized.
- **Keep public subsystem sub-enums rare, self-contained, and payload-only.**
  Introduce `pub enum <Subsystem>Error` only when a subsystem (1) owns a
  self-contained domain boundary, (2) requires 5 or more distinct structured
  variants (1–4 variant failures live directly on `SqlrestError`), and (3)
  stays strictly payload-only—reachable through a `SqlrestError` variant and
  accessor, never as a standalone `pub fn` return type—while following the same
  value-typed contract.
- **Use the same error hierarchy internally, and separate control-flow
  outcomes.** Internal fallible functions return `Result<T, SqlrestError>` (or
  `Result<T, <PublicSubEnum>>` within a subsystem). Keep lifecycle and
  control-flow carriers (`Outcome`, `PublishStep`, `Recovery`, `Phase`, and any
  module-private admission, retry, or cleanup dispositions) as plain enums
  named `*Outcome`, `*Disposition`, or `*Rejection`—never `*Error` and never
  `impl std::error::Error`. Only when a foreign trait signature requires a
  foreign error type (such as `serde::de::Error::custom`), keep a minimal
  file-private adapter and convert into structured `SqlrestError` before
  leaving that file.
- **Use `thiserror` across non-test code.** Derive `thiserror::Error` instead
  of hand-writing `Display` and `std::error::Error`.
- **Never panic on untrusted input, database failures, or I/O.** Invalid SQL
  definitions, malformed requests, schema mismatches, driver errors, and
  shutdown/timeout races return `SqlrestError`. Reserve panics strictly for
  tests and violated programmer invariants documented under `# Panics`.

*Transitional note:* While existing modules converge onto the value-typed
enum hierarchy, the flat `pub struct SqlrestError` (`code: String`,
`status: u16`, `diagnostic: Option<Arc<str>>`), stderr logging inside
`SqlrestError::with_diagnostic`, and stringly `SqlrestError::definition` /
`contract` / `new` call sites still exist in `src/error.rs` and adjacent
modules. New error types, variants, and call sites must follow the value-typed
rules above without adding new `Arc` clone wrappers, `Other` catch-alls,
`Box<dyn std::error::Error>` carriers, local `Result` aliases, or leaking
private driver diagnostics into HTTP responses.

## Unsafe code and security

- **Do not introduce `unsafe`.** `sqlrest` contains zero `unsafe` blocks; any
  future exception requires explicit design review and a `// SAFETY:` comment.
- **Bind all request parameters as SQL values.** Never interpolate parameters
  into SQL identifiers or statement structure; reject native placeholder mixing
  and unsupported transaction statements at load time.
- **Validate filesystem and schema inputs strictly.** Reject symlinks, devices,
  and path traversal in interface trees, reject external JSON Schema `$ref`s,
  and keep HTTP error bodies free of driver diagnostics, paths, or credentials.

## Testing and contract suites

- **Extend the owning contract suite under `tests/`.** Place unit tests beside
  the implementation in `#[cfg(test)] mod tests`, and place observable contract
  tests in the matching `tests/*_contract.rs` file (`commit_contract`,
  `embedded_http_contract`, `execution_contract`, `http_contract`,
  `loading_contract`, `migration_contract`, `postgres_contract`,
  `registry_contract`, `sdk_contract`, `turso_contract`).
- **Never run blanket `--ignored`.** Use the scoped `Justfile` recipes
  (`just postgres`, `just sdk-turso`, `just sdk-postgres`, `just sdk-schema`)
  so helper subprocess fixtures and intentionally skipped upstream probes stay
  isolated.
- **Always build and test with `--locked`** so `Cargo.lock` and pinned Turso
  (`0.8.0-pre.10`) inputs remain deterministic.

## Enforcement and verification

| Area | Gate / Review |
| --- | --- |
| Justfile, Rust formatting, and whitespace | `just fmt` |
| Lints and warnings (`-D warnings`) | `just clippy` |
| Backend-neutral contracts, doctests, and Turso | `just turso` |
| PostgreSQL contracts (disposable DB) | `just postgres` |
| Generated TypeScript SDK & example contracts | `just sdk-turso`, `just sdk-postgres`, `just sdk-schema` |
| Crates.io packaging dry run | `just publish-dry-run` |
| Release binary & container lifecycle | `just release`, `just container` |
| Ownership, error redaction, commit & lock safety | Code review against this document |

When a review settles a durable crate convention not covered here, update this
document in the same change.
