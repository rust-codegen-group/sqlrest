# Error architecture for agents

Implementation and review reference for `sqlrest`'s value-typed error model.
Normative crate rules live in the
[Rust coding standards](../contributing/rust-coding-standards.md#error-handling); this
document maps where each failure lives, how database and parsing errors convert
at crate boundaries without leaking private driver diagnostics over HTTP, which
legacy shapes are being retired, and what reviewers must verify.

## Placement decision table

Choose the representation from the role of the failure:

| Role | Representation | Naming | `std::error::Error` |
| --- | --- | --- | --- |
| General or small server/runtime failure (1–4 variants) | Direct variant on `SqlrestError` (e.g., `ListenFailed`, `ServerFailed`, `SignalFailed`, `ShuttingDown`) | Variant on `SqlrestError` | Via `SqlrestError` |
| Self-contained domain subsystem (5+ structured variants) | Public `#[non_exhaustive]` payload-only sub-enum on `SqlrestError` + accessor (internal helpers within that subsystem may return `Result<T, <Subsystem>Error>`) | `pub enum <Subsystem>Error` | Yes (`thiserror::Error`) |
| Registry lifecycle, publication, or recovery state / control flow | Value enum carrying state or outcome metadata (`Outcome`, `PublishStep`, `Recovery`, `Phase`) | `*Outcome`, `*Disposition`, `*Rejection` | No |
| HTTP wire error envelope | Dedicated sanitized serialization projection (`{"error": {"code", "message", "parameter?"}}` + `Allow` header on `405`) built from `SqlrestError` | Wire projection struct | No |
| External trait requiring a foreign error (`serde::de::Error::custom`) | Minimal file-private adapter, converted to structured `SqlrestError` before leaving that file | File-private adapter | Foreign trait error only |

## Target public sub-enum map

Public sub-enums stay strictly payload-only (`pub fn` returns
`Result<T, SqlrestError>`) and follow the value-typed contract
(`Clone + Debug + PartialEq + Eq + thiserror::Error`, `#[non_exhaustive]`)
defined in the
[Rust coding standards](../contributing/rust-coding-standards.md#error-handling):

| Sub-enum | Owning domain boundary | Accessor | Wire codes covered |
| --- | --- | --- | --- |
| `DefinitionError` | Interface tree layout, SQL lexing/parsing/compilation, parameter declarations, and JSON Schema / OpenAPI 3.1 validation | `definition()` | `invalid_definition` (distinct structured variants for route, SQL, param, and schema failures) |
| `RequestError` | HTTP path/query/body/JSON parsing, parameter missing/type mismatch, duplicate params, route not found, method not allowed, media type | `request()` | `invalid_path`, `invalid_query`, `invalid_body`, `invalid_json`, `duplicate_parameter`, `parameter_missing`, `parameter_type_mismatch`, `route_not_found`, `method_not_allowed`, `unsupported_media_type` |
| `DatabaseError` | Turso and PostgreSQL execution, read-only/constraint/busy rejections, execution timeout, cancellation, uncertain commit outcome, transaction cleanup failure, row limit, worker failure, and response contract mismatches | `database()` | `read_only_violation`, `constraint_violation`, `database_busy`, `database_error`, `execution_timeout`, `request_cancelled`, `commit_outcome_unknown`, `transaction_cleanup_failed`, `row_limit_exceeded`, `execution_task_failed`, `response_contract_mismatch` |
| `RegistryError` | Database configuration, registration, operation lookup/concurrency, workspace locking/durability/I/O, missing DB files, and migration validation/history integrity | `registry()` | `invalid_configuration`, `database_configuration_required`, `invalid_database_path`, `invalid_operation_id`, `database_not_found`, `operation_not_found`, `database_already_registered`, `invalid_persisted_configuration`, `operation_in_progress`, `database_unavailable`, `management_task_failed`, `workspace_locked`, `workspace_commit_uncertain`, `workspace_io_failed`, `database_file_missing`, `invalid_migration`, `migration_history_mismatch`, `migration_history_corrupt`, `migration_history_changed` |

Small 1–4 variant server/lifecycle failures (`ListenFailed`, `ServerFailed`,
`SignalFailed`, `ShuttingDown`) live directly on `SqlrestError`.

Wire contract invariants to preserve across all variants:
- `status() -> u16`, `code() -> &'static str`, `parameter() -> Option<&str>`,
  and `allowed_methods() -> Option<&str>` are derived deterministically from
  typed variants.
- `commit_outcome_unknown` and `transaction_cleanup_failed` remain distinct
  variants so callers never mistake an uncertain write commit for a clean
  rollback or retryable failure.
- `diagnostic() -> Option<&str>` stores operator-only driver details as owned
  value data (`Option<String>`, not `Option<Arc<str>>`) and never enters
  `Display` or HTTP JSON serialization.

## Foreign-error boundary extraction

Extract every policy- and diagnostic-relevant signal where a foreign error
enters `sqlrest`, keeping raw driver details strictly in private diagnostics
while producing sanitized client-visible errors:

| Foreign source | Signals extracted at boundary | Target destination |
| --- | --- | --- |
| `turso::Error` | Classify `Interrupt` → timeout, `Readonly` (plus pinned-SDK `query_only` prepare parse error) → `read_only_violation`, `Constraint` → `constraint_violation`, `Busy` / `BusySnapshot` → `database_busy`, fallback → `database_error`; attach sanitized private diagnostic | `DatabaseError` |
| `tokio_postgres::Error` | Classify SQLSTATE: `57014` → timeout, `25006` → `read_only_violation`, `23505`/`23503`/`23502`/`23514`/`23P01` → `constraint_violation`, `40001`/`40P01`/`55P03` → `database_busy`, fallback → `database_error`; attach sanitized private diagnostic | `DatabaseError` |
| `std::io::Error` & `same_file` | Extract `kind: io::ErrorKind`, `os_code: raw_os_error()`, operation context, and message (preserving lock/durability uncertainty vs ordinary workspace I/O vs listener bind failures) | `RegistryError` / `DefinitionError` / `SqlrestError` |
| `sqlparser::parser::ParserError` | Extract SQL parse failure detail and statement/position context | `DefinitionError` |
| `serde_json::Error`, `serde_norway::Error`, `toml::de::Error`, `toml::ser::Error` | Extract codec kind (JSON/YAML/TOML) and context (request body vs response schema vs workspace config vs migration history) | `RequestError` / `DefinitionError` / `RegistryError` / `DatabaseError` |
| `jsonschema` validation errors | Extract schema compilation vs response contract mismatch detail | `DefinitionError` / `DatabaseError` |
| `axum` / `url` / `percent_encoding` / UTF-8 errors | Map directly to structured path, query, body, or PostgreSQL URL validation variants | `RequestError` / `DefinitionError` / `RegistryError` |
| `tokio::task::JoinError` / timeout (`Elapsed`) | Extract execution vs management worker failure or deadline expiry | `DatabaseError` / `RegistryError` |

## Legacy surfaces being retired during convergence

Pre-existing modules still contain legacy shapes until convergence finishes.
Keep edits to adjacent code clean by routing new failure paths through
structured value types rather than extending these legacy items:

- **Flat stringly `pub struct SqlrestError` (retiring):** `src/error.rs`
  currently stores `pub code: String`, `pub message: String`, `pub parameter: Option<String>`,
  and `pub status: u16` without `PartialEq`/`Eq`, encoding 40+ distinct wire
  codes via free-form `&str` arguments to `SqlrestError::new` and deriving
  `Serialize` directly on the error struct.
- **`Arc<str>` diagnostic field and constructor side effect (retiring):**
  `diagnostic: Option<std::sync::Arc<str>>` (`src/error.rs`) and stderr JSON
  logging inside `SqlrestError::with_diagnostic`—move structured stderr logging
  to the driver/HTTP boundary so error construction stays pure and value-typed.
- **Collapsed stringly helpers (retiring):** 50+ distinct interface/SQL/schema/
  parameter validation failures collapsed into `SqlrestError::definition(String)`
  across `loader.rs`, `sql.rs`, `schema.rs`, `params.rs`, and `response.rs`,
  and 11 distinct response-contract mismatches collapsed into
  `SqlrestError::contract(String)` across `execution.rs`, `response.rs`,
  `turso_driver.rs`, and `postgres_driver.rs`.
- **Discarded foreign error causes (retiring):** `map_err(|_| ...)` sites in
  `http.rs`, `migration.rs`, `registry.rs`, `execution.rs`, and `params.rs`
  that drop underlying I/O, join, or codec details instead of capturing safe
  operator diagnostics while keeping wire responses sanitized.

## Review checklist

Verify every item before approving any PR that adds, modifies, or classifies
errors:

- [ ] Every added or modified fallible library, embedded `DataService`, or CLI
      API returns `Result<T, SqlrestError>` (or `T` directly when infallible),
      with zero crate- or module-local `Result` aliases.
- [ ] Every newly added error type (excluding file-private foreign-trait
      adapters)—and every error type whose convergence is complete—derives
      `Clone`, `Debug`, `PartialEq`, `Eq`, and `thiserror::Error` with
      `#[non_exhaustive]` and owned structured fields (zero `Arc` clone
      wrappers, `Box<dyn std::error::Error>`, `Other` catch-alls, or raw
      foreign error fields).
- [ ] Every public sub-enum owns a self-contained domain boundary, carries 5+
      structured variants, stays payload-only with a `SqlrestError` accessor,
      and is marked `#[non_exhaustive]`.
- [ ] New failure paths use explicit domain variants with direct pattern
      matching and deterministic `status()` / `code()` mapping—zero new
      free-form `SqlrestError::new(status, "code", ...)` stringly codes or
      `downcast_ref` lookups.
- [ ] Private driver diagnostics (`diagnostic()`) stay completely out of
      `Display` and HTTP JSON responses, and error constructors perform no I/O
      or stderr logging side effects.
- [ ] Retry-safety distinctions (`commit_outcome_unknown`,
      `transaction_cleanup_failed`, `execution_timeout`, `request_cancelled`)
      stay separate and never collapse into a generic `database_error`.
- [ ] Lifecycle and control-flow carriers (`Outcome`, `PublishStep`, `Recovery`,
      `Phase`, and new `*Outcome` / `*Disposition` / `*Rejection` types) do not
      implement `std::error::Error`.
- [ ] Contract docs (`docs/http.md`, `docs/execution.md`, `docs/registry.md`,
      `docs/migrations.md`, `docs/interfaces.md`) stay accurate when observable
      error codes or HTTP statuses change.
- [ ] Unit tests cover `Clone`, `PartialEq` (distinct failures compare unequal),
      HTTP status/code projection, and private diagnostic redaction for every
      newly value-typed error or variant.
