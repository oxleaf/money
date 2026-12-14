# oxleaf-money

Exact money for Rust, used by Oxleaf Commerce (`oxleaf/commerce`). Write code and docs in English.

- **No IO, no framework:** no `oxleaf`, `laravel`, `tokio`, HTTP client or clock. Dependencies are
  caret requirements of the locked version written in full (`1.43.0`), and `Cargo.lock` is
  committed.
- **Versions:** its own version line, independent of commerce's.
- **Skills:** `.agents/skills/` holds `rust-best-practices` (Apollo GraphQL), which applies to all
  code, and `git-conventions` for branches, commits and pull requests, both pinned in
  `skills-lock.json` (the standard set in the README of `oxleaf/skills`); `.claude/skills/` links
  each one.

## Checks

Before you finish a change, run these and fix what they report (CI runs the same):

```shell
cargo fmt --all
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```
