# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

### Changed

- Refund idempotency: `RefundLedger.add` now requires an
  idempotency key and returns `RefundAddOutcome`. A retry with
  the same key and the same refund fingerprint (payment, amount
  with currency, reason) replays the recorded refund and
  reserves nothing, instead of reserving a second refund when
  only the refund id changed; the same key with a different
  fingerprint is a conflict. Added `refund_fingerprint`,
  `refund_by_id`, and `refund_by_idempotency_key`.
- Idempotency store fencing: `IdempotencyStore.new(secret)`
  takes a store secret, `begin` returns `Started(lease)` with a
  never-reused fencing generation and a secret-derived token,
  and `complete`/`renew`/`release` require that lease.
  In-progress claims are never silently taken over or pruned
  after their lease deadline; recovery is the explicit
  `force_expire_claim`, to be called only after verifying with
  the provider that the original operation did not execute.
  `prune` removes only completed records past retention.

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
