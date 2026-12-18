# AGENTS.md

SQLRest is a Rust library and standalone HTTP service turning typed SQL files
and response schemas into database-backed HTTP APIs over Turso and PostgreSQL
(edition 2024, MSRV 1.98).

## Standards and guardrails

- Read and follow [contributing/error-handling.md](contributing/error-handling.md)
  before adding or changing Rust error types.
- Before adding, changing, or reviewing error types, foreign-error boundary
  conversions, or failure-recovery control flow, read
  [.agents/error-architecture.md](.agents/error-architecture.md).
- Preserve HTTP error sanitization: private driver diagnostics must never enter
  public JSON responses or `Display`.
- Preserve write-outcome safety: never treat `commit_outcome_unknown` or a lost
  response as proof of rollback.

## Route by change surface

Read the owning contract document before changing behavior, and update it in
the same PR when observable behavior changes:

| Changing | Read first |
| --- | --- |
| Interface directory layout, SQL parameters, response schemas | [docs/interfaces.md](docs/interfaces.md) |
| Transactions, deadlines, row limits, driver execution | [docs/execution.md](docs/execution.md) |
| Workspace registry, atomic publish, operations, recovery | [docs/registry.md](docs/registry.md) |
| Migration loading, validation, history integrity | [docs/migrations.md](docs/migrations.md) |
| Standalone listeners, `DataService` embedding, HTTP errors | [docs/http.md](docs/http.md) |
| Release packaging, container lifecycle, CI gates | [docs/delivery.md](docs/delivery.md) |

## Verification gates

Run focused tests while iterating, then verify the gates relevant to your
change before handing off:

- Formatting and whitespace: `just fmt`
- Lints: `just clippy`
- Default tests (backend-neutral, doctests, Turso): `just turso`
- Crate packaging dry run: `just publish-dry-run`
- Full contract suite (with PostgreSQL and `openapi-nexus` env vars): `just all`
