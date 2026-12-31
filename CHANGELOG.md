# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Library shape for registry listing (bloodbank): removed `entry` from the
  library manifest, declared `caps: []` (smallest true set; see manifest),
  moved the example program to the `examples/` workspace member, and pinned
  the toolchain in `workspace.blood`.

## [0.1.0] - 2026-12-31

### Added

- Money as integer minor units plus an ISO 4217 currency code,
  with checked arithmetic, exact parsing, exponent-aware
  formatting, and splitting.
- Checkout session model with line items, a computed total, and
  a guarded open / complete / expired / canceled lifecycle.
- Webhook signature verification: HMAC-SHA256 over
  `<timestamp>.<payload>`, constant-time comparison, a replay
  window, secret-rotation signatures, event envelope parsing,
  and duplicate-delivery detection.
- Idempotency keys with validation, deterministic derivation,
  request fingerprints, and a claim store distinguishing start,
  replay, in-progress, and conflict outcomes.
- Refund model and a ledger that caps cumulative refunds at the
  captured amount.

Tested with Blood toolchain 0.0.28.
