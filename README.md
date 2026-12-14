<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oxleaf/cms/main/docs/brand/oxleaf-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/oxleaf/cms/main/docs/brand/oxleaf-logo.svg" alt="Oxleaf" width="260">
  </picture>
</p>

<h3 align="center">Exact money for Rust.</h3>

<p align="center">
  <a href="https://oxleaf.dev">Website</a> ·
  <a href="https://github.com/oxleaf/cms">Oxleaf CMS</a> ·
  <a href="https://github.com/oxleaf/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/oxleaf/money/issues/new/choose">Report an issue</a>
</p>

<p align="center">
  <a href="https://github.com/oxleaf/money/actions/workflows/ci.yml"><img src="https://github.com/oxleaf/money/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://crates.io/crates/oxleaf-money"><img src="https://img.shields.io/crates/v/oxleaf-money?label=crates.io&color=A9481E" alt="crates.io version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4A2416" alt="MIT license"></a>
</p>

## About oxleaf-money

Exact money for Rust: ISO 4217 currencies, `i64` minor units, decimal rates and explicit
rounding. No IO, no framework.

```rust
use std::str::FromStr;
use oxleaf_money::{Currency, Money, Rate, RoundingRule};

let eur = Currency::from_code("EUR")?;
let usd = Currency::from_code("USD")?;

let price = Money::new(1995, eur); // €19.95
let exact = price.convert(Rate::from_str("1.0832")?, usd)?; // 2160.984 cents, unrounded
let shown = exact.round(RoundingRule::Ending { modulus: 100, remainder: 99 })?;

assert_eq!(shown, Money::new(2199, usd)); // $21.99
Ok::<(), Box<dyn std::error::Error>>(())
```

The example is compiled and run as a doc test (`cargo test --doc`), so it cannot go stale.

- **Money** is a whole number of minor units of one currency. Adding two currencies or
  overflowing an `i64` is an error, never a wrap.
- **Exact** is an unrounded amount. Converting and scaling work on it; rounding happens
  once, at the edge.
- **Rounding rules:** `Minor` (half away from zero), `Increment { step }` (cash rounding,
  such as CHF 5 cents), `Ending { modulus, remainder }` (up to a price ending such as .99).
- **Rates** are exact decimals with a string wire form (`"1.0832"`); no float touches them.
- **Wire form:** `{ "amount": 1995, "currency": "EUR" }`.

Where a rate comes from (a provider, a manual override) is the application's data, not
this crate's.

## Currencies

`src/currency_table.rs` is generated from the ISO 4217 list one of the maintenance agency
(SIX Group). To regenerate it, download `list-one.xml` and run:

```sh
python3 -I scripts/iso4217.py list-one.xml > src/currency_table.rs
```

## Installing

```toml
[dependencies]
oxleaf-money = "0.1.0-alpha.2"
```

## Status

Alpha. Built for [Oxleaf Commerce](https://github.com/oxleaf/commerce), which moved it here with
its history; it depends on nothing of commerce. Its version line is its own.

## Licence

MIT, see [LICENSE](LICENSE).
