# Changelog

## 0.1.0-alpha.2

- On crates.io: `oxleaf-money = "0.1.0-alpha.2"`. The code is that of `0.1.0-alpha.1`.
- `serde_json` 1.0.157 for the tests, past its advisories.

## 0.1.0-alpha.1

- First alpha: `Money` in `i64` minor units of an ISO 4217 `Currency`, the unrounded `Exact`,
  decimal `Rate`s with a string wire form, conversion, and the rounding rules `Minor`,
  `Increment` and `Ending`.
- Moved out of `oxleaf/commerce` with its history.
