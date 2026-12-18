# Error handling standards

Use these rules when writing, planning, or reviewing Rust error types in
`sqlrest` (Rust edition 2024, MSRV 1.98).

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
