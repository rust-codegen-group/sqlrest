# Contributing to SQLRest

Read the [Rust coding standards](contributing/rust-coding-standards.md) before
writing or reviewing Rust code. The [delivery guide](docs/delivery.md) explains
pinned build inputs, PostgreSQL and SDK test prerequisites, container
verification, and CI lanes.

## Before opening a pull request

- Add a focused contract test under `tests/` (or unit test beside the module)
  for the behavior you change.
- If users or embedded hosts can observe the change, update the owning contract
  document under `docs/` (`interfaces.md`, `execution.md`, `registry.md`,
  `migrations.md`, `http.md`, `delivery.md`) in the same pull request.
- Keep private driver diagnostics out of public HTTP JSON responses and
  `Display`, and preserve write-outcome safety (`commit_outcome_unknown` and
  `transaction_cleanup_failed`).
- Run `just fmt`, `just clippy`, `just turso`, and `just publish-dry-run` (plus
  `just postgres`, `just sdk-turso`, `just sdk-postgres`, and `just sdk-schema`
  when touching PostgreSQL, OpenAPI generation, or HTTP wire contracts). Never
  run blanket `cargo test -- --ignored`. See the [Justfile](Justfile) for the
  exact recipes.
