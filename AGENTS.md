# AGENTS.md

SQLRest is a Rust library and standalone HTTP service turning typed SQL files
and response schemas into database-backed HTTP APIs over Turso and PostgreSQL
(edition 2024, MSRV 1.98).

## Standards and guardrails

- Read and follow the
  [Rust coding standards](contributing/rust-coding-standards.md) before
  writing, planning, or reviewing Rust changes.
- Before editing code or reviewing a PR, check
  [.agents/defensive-patterns.md](.agents/defensive-patterns.md) for the change
  surface you touch.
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

## Workspace layout

```text
src/               Library crate and `sqlrest` binary (`error`, `execution`, `http`, `loader`, `migration`, `params`, `registry`, `response`, `sql`, drivers, `workspace`)
tests/             Contract integration suites (`*_contract.rs`)
docs/              Behavioral and delivery contract documents (`migrations.md` and `registry.md` included into rustdoc)
examples/          Runnable Todolist, Ledger, and generated TypeScript SDK examples
skills/            Distributable runtime skill (`skills/sqlrest-runtime/`)
CONTRIBUTING.md    Contributor guide
contributing/      Workspace coding standards
.agents/           Agent-only checklists and workflow references
```

## Verification gates

Run focused tests while iterating, then verify the gates relevant to your
change before handing off:

- Formatting and whitespace: `just fmt`
- Lints: `just clippy`
- Default tests (backend-neutral, doctests, Turso): `just turso`
- Crate packaging dry run: `just publish-dry-run`
- Full contract suite (with PostgreSQL and `openapi-nexus` env vars): `just all`
