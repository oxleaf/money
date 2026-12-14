# oxleaf-money

Exact money for Rust, used by Oxleaf Commerce (`oxleaf/commerce`). Write code and docs in English.

- **No IO, no framework:** no `oxleaf`, `laravel`, `tokio`, HTTP client or clock. Dependencies are
  caret requirements of the locked version written in full (`1.43.0`), and `Cargo.lock` is
  committed.
- **Versions:** its own version line, independent of commerce's.
- **Skills:** `.agents/skills/<name>/` is the source and `.claude/skills/<name>` links to it, one
  link per skill, pinned in `skills-lock.json`. `npx skills install --no-telemetry` restores them,
  `npx skills update --no-telemetry` updates them.
  - `git-conventions` (from `oxleaf/skills`): branches, commits and pull requests.
  - `rust-best-practices` (Apollo GraphQL): applies to all code.

## Checks

Before you finish a change, run these and fix what they report (CI runs the same):

```shell
cargo fmt --all
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```
