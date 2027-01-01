# Changelog

All notable changes to this package are documented in this file.
The format follows Keep a Changelog, and versions follow semantic versioning.

## [Unreleased]

- Persistent store + local provider adapter (P0): new
  `persistent.blood` with a durable file-backed store (sibling
  temp + fsync + atomic rename + directory fsync, per-record
  SHA-256 checksums, count/whole-file trailer checksum,
  fail-closed recovery from truncation/corruption, record and
  byte caps), persistent idempotency claims and webhook event
  claims (signature verify, replay/duplicate suppression across
  reopen), and an HTTP/1.1 charge/refund adapter to a loopback
  mock provider only (fixed 127.0.0.1, no TLS, no real
  credential; bounded retries reusing the same Idempotency-Key,
  4xx never retried, response size capped).
  `provider_charge_idempotent`/`provider_refund_idempotent`
  replay from disk without recharging. 11 adversarial tests
  (corruption, crash leftovers, failed write, cap, webhook
  signature/replay/tamper, mock retry/no-retry/malformed);
  suite is 110 tests. `test_caps` now includes Fs/Net/Env/
  Clock/Scheduler for the mock-server tests; library `caps`
  stays `[]` (effects are caller-provided).

- Audit hardening round (BLOODSTACK-PAYMENTS-01..08; breaking
  for inputs the old code silently accepted): https return
  URLs must now point at a public host -- IP literals are
  checked as canonical bytes against a global-unicast
  allowlist (loopback/private/CGNAT/link-local/metadata/
  documentation/reserved/multicast/mapped/NAT64/6to4/Teredo
  refused) and DNS names must be public FQDNs (no
  single-label or special-use suffixes); http stays exact
  loopback only. Store record caps have a hard ceiling
  (`MAX_STORE_MAX_RECORDS`). Currency codes must be real
  ISO 4217 codes with a minor unit (`AAA`/`XXX`/`XAU`
  refused; MGA/MRU exponent 2). `checkout_fingerprint`
  (now `checkout-v4`, integrating main differential rounds
  13-15: sorted line-item multiset, algebraic/separator-
  grouped/digits-only/hex-only secret refusal, refund
  fingerprint key and event claim type) includes raw
  currency codes so invalid codes cannot collide. Webhook headers refuse empty,
  repeated-extra, whitespace-padded, or non-canonical `v1`
  fields (well-formed extras such as `v0` still ignored).
  Refund ledger totals saturate instead of overflowing and
  `refundable_amount` never goes negative. `hex_decode("")`
  is an error and length-capped; metadata keys are
  identifier-charset only (no spaces); the example no longer
  prints the idempotency key or fencing token. Added pinned
  GitHub Actions CI (Blood 0.0.28, SHA-256 verified). The
  suite is 99 tests.

## [0.1.1] - 2027-01-01

### Added

- NOTICE file with copyright and license attribution, added after the v0.1.0 tag; patch release so the tagged tree carries it.


## [0.1.0] - 2027-01-01

- Differential review round 15 (residuals of the round 14
  degenerate-secret fix and of the checkout fingerprint;
  breaking for algebraic-letter and short hex-only
  secrets and for stored checkout fingerprints): the
  algebraic check ran modulo 256, so a quadratic,
  Fibonacci, or geometric rule over case-folded letter
  values modulo 26 -- wrapping z back to a -- passed as a
  store/webhook secret and as session-id entropy,
  determined by its first letters and one rule; and a
  hex-only secret passed the 16-byte webhook minimum at
  about 64 bits (31 characters is still under 128). Both
  shapes are refused now by both stores, webhook signing,
  and `checkout_session_id_from_entropy`, and fail webhook
  verification generically, separator-grouped forms
  included; 32 hex characters, non-algebraic letters, and
  passphrases still pass. `checkout_fingerprint` hashed
  line items in presentation order, unlike metadata in
  sorted key order, so the same items reordered
  conflicted under one store key instead of replaying,
  inviting a second checkout under a fresh key; items
  fingerprint as a sorted multiset under the
  `checkout-v4` tag now, so reordering replays while
  splitting or repricing an item still conflicts.
  Fingerprints stored under `checkout-v3` do not match,
  so an in-progress claim fingerprinted before this
  change conflicts instead of replaying. The suite is 92
  tests.

- Differential review round 14 (residuals the degenerate-secret
  comment named itself; breaking for algebraic,
  separator-grouped, and short digits-only secrets): an
  algebraic byte sequence -- quadratic (constant second
  difference), Fibonacci recurrence, or geometric ratio, each
  modulo 256 and allowed one break in four like a sequential
  run -- passed as a store/webhook secret and as session-id
  entropy however wide its alphabet looked, grouping a run
  with separators (`abcd-efgh-ijkl-...`) laundered it past
  every shape check, and a digits-only secret showed ten
  distinct bytes so the small-alphabet capacity check waved
  32 digits through at about 106 bits maximum. All three are
  refused now by both stores, webhook signing, and
  `checkout_session_id_from_entropy`, and fail webhook
  verification generically: the stripped form of a grouped
  secret is judged by the same checks, and digits-only is
  refused up to 38 digits (under 128 bits over a ten-symbol
  class) however irregular. The bounds are capacity and
  shape: 39 digits, grouped random hex, passphrases, and
  ordinary random secrets still pass. The suite is 91 tests.

- Differential review round 13 (residuals of the round 12
  checkout fingerprint fix and of the event-claim ownership
  check; breaking for stored refund fingerprints):
  `refund_fingerprint` now covers the refund's own
  idempotency key under the `refund-v2` tag, as
  `checkout_fingerprint` covers the session's key since
  round 12: two refunds differing only there no longer
  fingerprint identically (replaying each other under one
  store key, or passing a stored-fingerprint tamper check
  after the key was mutated on the way to the provider and
  duplicating the refund). The refund id and creation time
  stay excluded, so a retry that mints a fresh id under the
  same key still replays, and `RefundLedger.add` -- which
  already looks the key up first -- is unchanged.
  Fingerprints stored under the old `refund` tag do not
  match, so an in-progress claim fingerprinted before this
  change conflicts instead of replaying. `event_claim_owns`
  now also verifies the claim's `event_type` against the
  record: a claim mutated to name a different type could
  still complete, renew, and release the event it was
  granted for (and be routed by its mutated type after
  completing); it is refused now, while the unmutated claim
  is unaffected. The suite is 90 tests.

- Differential review round 12 (residuals of the round 10
  periodic-secret, round 11 sequential-secret, and checkout
  fingerprint fixes; breaking for near-pattern secrets and
  stored checkout fingerprints): a near-repetition of a
  pattern at most half the length (matching at least three
  comparisons in four -- a half written twice with a few
  bytes changed, a short pattern mutated in later repeats)
  and a sequential run fitting at least three steps in four
  (the alphabet placeholder with a few bytes replaced, a
  block-shifted run) are now refused as degenerate by both
  stores, webhook signing, and
  `checkout_session_id_from_entropy`, and fail webhook
  verification generically -- rounds 10/11 refused only exact
  repetitions and at most two breaks, so both near shapes
  passed. A secret over a tiny alphabet (at most eight
  distinct bytes whose capacity is under 128 bits, such as
  32 irregular bytes over two symbols -- at most 32 bits) is
  refused the same way; a longer encoding over the same
  alphabet reaching 128 bits, and wide-alphabet secrets
  (hex, base64, passphrases, raw random bytes), still pass.
  `checkout_fingerprint` now covers the session's own
  idempotency key under the `checkout-v3` tag: two sessions
  differing only there no longer fingerprint identically
  (replaying each other under one store key, or passing the
  stored-fingerprint tamper check after the key was mutated
  on the way to the provider). Fingerprints stored under
  `checkout-v2` do not match, so an in-progress claim
  fingerprinted before this change conflicts instead of
  replaying. The suite is 89 tests.

- Differential review round 11 (residuals of the round 10
  periodic-secret and `Money.format` fixes; breaking for
  sequential secrets and entropy the old code silently
  accepted): a secret or session-id entropy with one
  constant byte-to-byte difference broken at most twice
  (`abcdefghijklmnopqrstuvwxyz012345`, `abcdefghijklmnop`, a
  mostly-constant secret with one different byte) is now
  refused as degenerate by both stores, webhook signing,
  and `checkout_session_id_from_entropy`, and fails webhook
  verification generically -- round 10 refused only exact
  repetitions, so the sequential placeholder passed as a
  32-byte secret. `checkout_fingerprint` no longer hashes
  the `???` placeholder `Money.format` prints for an
  invalid currency: the raw invalid code is fingerprinted
  instead, so hand-built sessions totalling `US` and `EU`
  conflict under one idempotency key instead of replaying
  each other, as `refund_fingerprint` already ensured.
  Valid sessions fingerprint exactly as before. The suite
  is 88 tests.

- Differential review round 10 (residuals of the round 9
  degenerate-secret fix and of `Money.format`; breaking for
  secrets and hand-built amounts the old code silently
  accepted): a secret or session-id entropy that is an exact
  repetition of a pattern at most half its length (`abab...`,
  `abcabc...`, a 16-byte half written twice) is now refused
  as degenerate by both stores, webhook signing, and
  `checkout_session_id_from_entropy`, and fails webhook
  verification generically -- round 9 refused only one
  repeated byte, so a short-period pattern passed as a
  32-byte secret. `Money.format` on a currency that is not a
  three-letter code now prints a `???` placeholder instead
  of echoing the raw currency text, so a crafted currency
  cannot inject a fake amount line into a log or receipt.
  The suite is 87 tests.

- Differential review round 9 (residuals of the audit fix
  below; breaking for claims, text, hosts, and secrets the
  old code silently accepted): event claim tokens and their
  stored hashes are now HMAC-SHA256 under the store secret
  (`event-claim-v2` / `event-claim-hash-v2`), like the
  idempotency lease tokens -- claims minted before this
  change no longer complete/renew/release and are taken
  over after their lease expires. Free-text fields refuse
  the rest of the Unicode default-ignorable set (Mongolian
  FVS4 U+180F, Hangul/Khmer fillers, specials,
  shorthand/musical format controls, the unassigned tag
  plane U+E0000-U+E0FFF); ZWNJ/ZWJ at the edges of a line
  item name or refund reason is trimmed as invisible
  padding (a joiner-only name is empty), and an event type
  refuses joiners. Return-URL hosts ending in a number
  label (`0x7f000001`, `0x7f.0.0.1`, `shop.example.123`)
  are refused: a WHATWG URL parser reads them as an IPv4
  address or refuses them while a DNS reading validates.
  Degenerate secrets of one repeated byte are refused by
  both stores and by webhook signing, and fail verification
  generically. The audit regression test's use-after-move
  is fixed; the suite is 86 tests.
- Audit fix (2026-12-31 report): idempotency lease tokens and
  their stored hashes are now HMAC-SHA256 under the store
  secret (`idempotency-lease-v3` / `idempotency-lease-hash-v2`)
  instead of a raw SHA-256 with the secret as a field; leases
  minted before this change no longer complete/renew/release
  and must be recovered via `force_expire_claim`. Return-URL
  host parsing (`localhost.evil.com`, `localhost@evil.com`,
  `https://user:pass@evil.com`), `-USD -12.34` sign-flip
  refusal, and invalid-currency equality are pinned by a
  consolidated audit regression test.

### Changed

- Differential review round 8 (strict adoption / store-cap
  defaults; breaking for payloads and growth the old
  defaults silently accepted): `parse_webhook_event` and
  `parse_verified_webhook_event` now run the whole-document
  duplicate-key scan themselves, so a repeated key nested
  in `data`, malformed JSON, and nesting past
  `MAX_WEBHOOK_JSON_DEPTH` are refused by every parser, not
  only the `_strict` names (kept as explicit aliases).
  `IdempotencyStore.new` / `EventStore.new` now carry the
  finite `DEFAULT_STORE_MAX_RECORDS` (100000) cap instead
  of unbounded growth; `new_with_cap` sizes it, 0 is still
  refused, and there is no unbounded constructor. The
  example now models the explicit strict parser and capped
  constructors.

### Added

- Differential review round 7 helpers (additive; existing
  parsers and store constructors keep their behavior):
  `validate_json_no_duplicate_keys(json)` refuses any JSON
  document in which an object at any depth repeats a key
  (compared decoded, so escaped spellings collide), plus
  malformed JSON, trailing data, lone surrogate escapes,
  input over the webhook payload cap, and nesting past the
  new `MAX_WEBHOOK_JSON_DEPTH` (64);
  `parse_webhook_event_strict` and
  `parse_verified_webhook_event_strict` run that scan before
  reading the envelope, closing the nested-duplicate hole
  in `data` for handlers that read past the envelope (the
  plain parsers still accept nested duplicates and now say
  so). `IdempotencyStore.new_with_cap(secret, max_records)`
  and `EventStore.new_with_cap(secret, max_records)` add an
  opt-in record cap (0 refused; `new` stays unbounded,
  `max_records()` reads the cap back): at the cap a
  genuinely new claim fails closed, recorded keys/events
  still answer, and nothing is evicted. Verified
  already-safe and pinned by named tests: refund ledger
  boundaries in zero-, three-, and four-decimal currencies
  (one minor unit over the capture, precision past the
  exponent, currency change, lowercase canonicalization),
  and webhook rotation overlap at the four-secret cap,
  the eight-signature header cap, byte-form equivalence,
  and a freshly re-signed delivery under a dropped secret
  still refusing.

- Differential review round 5 helpers:
  `IdempotencyStore.begin_scoped(principal, key, scope,
  fingerprint, now, ttl)` scopes and claims in one call so
  endpoint separation cannot be forgotten at one endpoint;
  `new_checkout_session_id()` (32 bytes of OS randomness,
  `needs { std.sys.Random }`, no weaker fallback) and the pure
  `checkout_session_id_from_entropy(entropy)` (16-64 bytes,
  degenerate all-same-byte entropy refused) mint unguessable
  `cs_<hex>` session ids; `sign_webhook_with_secrets` /
  `verify_webhook_with_secrets` (plus `_bytes` forms) cover
  dual-secret rotation overlap, capped at
  `MAX_WEBHOOK_SECRETS` (4); `RefundLedger.len()` and
  `MAX_REFUNDS_PER_LEDGER` (1000). The manifest gains
  `test_caps: [.Random]` for the session-id test; `caps`
  stays `[]`.
- `scoped_fingerprint(scope, fingerprint)` domain-separates a
  request fingerprint by endpoint/operation scope for
  `IdempotencyStore.begin` (see Changed), plus the
  `MAX_IDEMPOTENCY_DERIVE_FIELDS` (64) and
  `MAX_IDEMPOTENCY_DERIVE_FIELD_BYTES` (1024) bounds.

### Changed

- Differential review round 4 design decisions, recorded
  explicitly rather than changed silently. Breaking behavior:
  `LineItem.total()` now validates hand-built items (quantity
  over the cap, negative unit amount, zero quantity, or empty
  name is an error instead of a priced total); metadata keys
  padded with whitespace (`" order"`, `"order "`, `" "`) are
  refused instead of aliasing the unpadded key at a trimming
  provider; `derive_idempotency_key` refuses more than 64
  fields or a field over 1024 bytes; stored checkout line items
  are canonicalized (trimmed name, normalized currency), so a
  padded name fingerprints as its trimmed form. Decisions kept,
  now documented and pinned by tests: no rounding mode is
  offered (half-way and trailing-zero precision beyond the
  currency exponent is refused; `split` gives the remainder to
  the earliest shares, not half-even); the idempotency store
  stays keyed by `(principal, key)` with no endpoint dimension,
  so cross-endpoint separation is the fingerprint's job
  (`scoped_fingerprint`, or the already domain-tagged
  checkout/refund fingerprints -- the same key with the same raw
  fingerprint at two endpoints still replays by design);
  retention in both stores stays caller policy with no floor, so
  a one-second retention reopens a key/event one second later
  (pruned or not) and ends the event mismatch alarm, while
  events older than `MAX_EVENT_AGE_SECONDS` stay refused;
  checkout session ids stay caller-supplied and format-checked
  only (unguessable unique ids, storage uniqueness, customer
  binding, and stored-fingerprint comparison are the caller's
  layer); there is still no tax/discount model or negative line
  item, and a zero total is a free checkout that completes only
  with a payment reference.

### Fixed

- Differential review round 7: free-text fields now refuse
  every variation selector -- U+FE00-U+FE0F, the supplement
  U+E0100-U+E01EF, and the Mongolian free variation
  selectors U+180B-U+180D -- which rendered as nothing while
  fingerprinting as different text. This also refuses emoji
  presentation sequences in those fields; the base character
  without the selector stays valid.
- Differential review round 6 (canonical trim, invisible
  format characters, return-URL host grammar, bounded
  verification work): `checkout_fingerprint` hashed a padded
  line item name as a different request from the canonical
  session `CheckoutSession.new` stores, so a hand-built or
  deserialized retry conflicted instead of replaying; names
  now fingerprint trimmed, and the trim covers Unicode
  whitespace in storage, validation, and both fingerprints
  (a name of only no-break spaces was not empty and priced).
  Free-text fields refuse the remaining invisible format
  characters -- U+034F, U+180E, U+2061-U+2064, U+206A-U+206F,
  U+FFF9-U+FFFB, and the tag block U+E0000-U+E007F -- and
  event types and return URLs refuse Unicode spaces. Return
  URL hosts are validated by grammar, not charset: DNS labels
  are 1-63 chars with internal hyphens only, a numeric host
  must be a strict dotted-quad IPv4 address (`127.1`,
  `2130706433`, and `999.1.1.1` no longer validate as hosts
  a real parser reads differently), and a bracketed host
  must be a grammatical IPv6 literal (`[127.0.0.1]`,
  `[::ffff:999.1.1.1]`, and nine-group addresses are
  refused). Webhook verification bounds its secret shape
  scan at `MAX_WEBHOOK_SECRETS` and its MAC input at the
  1024-byte secret cap, and both stores shape-check a
  hand-built lease/claim (and `lookup` arguments) before
  hashing, so misconfigured or forged inputs cannot make
  each call hash unbounded fields. Verified already-safe
  and pinned by named tests: the webhook replay window is
  exact at the tolerance in both directions with the event
  store stopping an in-window replay, the idempotency lease
  deadline is exclusive for the holder and exact for
  `force_expire_claim` under clock rollback, length-prefixed
  fingerprints resist separator injection, and the webhook
  envelope extracts top-level fields only (nested
  id/type/created, escaped duplicate keys, trailing data,
  and non-integer `created` are all handled). Breaking
  behavior: free text carrying the newly refused format
  characters (including subdivision-flag emoji), return
  URLs with malformed hosts as above, and sessions whose
  item name is only Unicode whitespace are refused instead
  of stored.
- Differential review round 5 (ledger scan DoS, scoped
  fingerprint adoption, session id entropy, metadata Unicode
  normalization, amount exponent notation, webhook dual-secret
  rotation, dispute state): `RefundLedger` recorded refunds
  without a count cap, and since failed refunds release their
  reservation, repeated failed attempts grew one ledger
  without bound while every `add`/`settle`/lookup scanned it;
  new refunds past `MAX_REFUNDS_PER_LEDGER` (1000) are now
  refused, with replay/conflict answers still first at the
  cap. Metadata keys are printable ASCII only: NFC/NFD,
  fullwidth, NBSP-padded, and zero-width spellings aliased one
  logical key at a normalizing provider while fingerprinting
  as distinct entries here (values keep full Unicode).
  Free-text fields also refuse the soft hyphen, Arabic letter
  mark, zero-width space, and word joiner (ZWNJ/ZWJ joining
  stays allowed). Verified already-safe and pinned by named
  tests: amount parsing refuses scientific notation and other
  non-plain forms at every currency exponent, with i64
  boundaries exact at 0/3/4 decimals. Design decisions
  recorded, not changed silently: codes ISO lists with no
  minor unit (XAU, XDR, XXX) keep the exponent-2 fallthrough
  and provider validation stays the caller's check; there is
  still no dispute/chargeback model -- a chargeback reverses
  the capture outside the ledger, `refundable_amount()` does
  not subtract it, and freezing refunds while a dispute is
  open is the caller's layer. Breaking behavior: the
  1001st new refund on one capture is refused even if all
  previous refunds failed, and non-ASCII metadata keys (and
  free text carrying the newly refused format characters) are
  refused instead of stored.
- Differential review round 4 (rounding, cumulative refund,
  multi-currency, cross-endpoint idempotency, prune replay,
  session fixation, metadata/quantity bounds, negative total):
  `LineItem.total()` priced hand-built items past the quantity
  cap and at negative unit amounts; stored checkout items kept
  a lowercase currency and padded name under a normalized total;
  metadata bounds were checked only after cloning the whole map
  in `CheckoutSession.new`, and padded keys aliased unpadded
  ones; `derive_idempotency_key` hashed an unbounded field list.
  Verified already-safe and pinned by named tests: cumulative
  partial refunds reserve at most the capture even at the i64
  maximum, a zero-amount item in another currency still
  mismatches a checkout, quantity multiplication and summation
  overflow are errors, and a discount cannot make a checkout
  total negative.

- Differential review round 3 (webhook timing/replay, checkout
  expiry, refund reason injection, currency exponent, store
  prune race): `currency_exponent` now follows ISO 4217 for
  the indexed units -- CLF/UYW are four-decimal and UYI is
  zero-decimal instead of defaulting to two (amounts were
  misstated 100x and valid four-decimal text refused).
  `verify_webhook` answers a misconfigured short/long receiver
  secret with the same generic error as a bad signature, MAC
  work included, so unauthenticated senders get no
  secret-length oracle. `event_created_freshness` caps the
  future side at `MAX_EVENT_FUTURE_SKEW_SECONDS` instead of
  mirroring a wide age window (a 30-day horizon accepted
  events dated 29 days ahead). Free-text fields refuse
  Unicode controls (C1, bidi overrides/marks, line
  separators, BOM), not just ASCII, and refund transitions
  re-validate like checkout transitions. Checkout gains
  `cancel_at(now)` with creation/expiry clock guards, and
  `is_expired_at` answers only for valid sessions. Prune
  boundaries were verified exact in both stores, with stale
  leases/claims fenced out after prune-and-reclaim.
- Differential review round 2 (parse/fingerprint/overflow
  bypass): `parse_money` refuses a sign on both the code and
  the amount (`-USD -12.34` no longer cancels into a positive
  amount) and parses the i64-minimum form `format` produces;
  amount text over `MAX_MONEY_TEXT_BYTES` (64) is refused
  unscanned. `refund_fingerprint` fingerprints an invalid
  currency as its raw text instead of the empty string every
  invalid code normalized to, so hand-built refunds in two
  different invalid codes no longer replay each other (valid
  fingerprints unchanged). `event_created_freshness` refuses a
  non-positive creation time and `EventStore.claim` compares
  its claim window by subtraction, so neither traps on integer
  overflow for hand-built events or claim times near i64
  maximum. `derive_idempotency_key` requires at least one
  identifying field, checkouts hold at most
  `MAX_CHECKOUT_LINE_ITEMS` (1000) line items, and
  `fingerprint_fields` appends into a byte buffer instead of
  repeated string concatenation (same hashes, linear time).
- Differential review (refund/idempotency/event-claim bypass):
  `RefundLedger`'s captured amount and payment reference are no
  longer assignable public fields (read `captured()` /
  `payment_ref()`), so the refund cap cannot be raised after
  construction; `add` answers replay/conflict by idempotency
  key before the status/payment/currency/id/cap checks, so a
  retry rebuilt from a settled record replays instead of
  erroring into a new-key second refund, and recorded refunds
  are stored with normalized currency/reason; `settle` with the
  same outcome twice is a no-op. Checkout transitions
  re-validate the session (a mutated total/expiry/URL cannot
  transition) and refuse `now` before `created_at`; only a
  completed session carries a payment reference. Both stores
  refuse `complete`/`renew`/`release` with a `now` earlier than
  the claim, webhook verification refuses a negative `now`, and
  `EventStore.claim` refuses to newly claim an event created
  more than 30 days ago or over an hour in the future
  (`MAX_EVENT_AGE_SECONDS` / `MAX_EVENT_FUTURE_SKEW_SECONDS`),
  so a pruned record cannot resurrect an ancient event. Money
  with an invalid currency code no longer compares equal to
  another invalid code or passes arithmetic.

### Changed

- Event store is now two-phase (P-3/P-6): the one-phase
  `EventStore.check_and_mark`, which marked an event seen before
  the handler ran and lost it forever on handler failure, is
  removed. `EventStore.new(secret)` plus
  `claim(principal, event, now, lease_ttl)` ->
  `complete`/`release`/`renew` with fenced claim tokens; a
  released or lease-expired claim can be redelivered (takeover
  fences the stale claim out), a completed event answers
  `Duplicate`, and the same event id with a different
  payload/type/created is an error, never a silent duplicate.
  The README's exactly-once claim is corrected to at-least-once
  with duplicate suppression.
- Principal namespacing (P-4): `derive_idempotency_key` and
  `IdempotencyStore.begin`/`lookup`/`force_expire_claim` take a
  principal, records are keyed by `(principal, key)`, and lease
  tokens bind the principal. `checkout_fingerprint` now covers
  the session id, expiry, and sorted metadata, so a metadata- or
  expiry-only change conflicts instead of replaying.
- Loopback return URLs are parsed, not prefix-matched (P-5):
  `http://localhost.evil.example`, `http://localhost@evil.example`
  and friends are refused; userinfo, backslashes, and invalid
  ports are refused on https URLs too.
- Webhook hardening (P-6/P-7): payloads over
  `MAX_WEBHOOK_PAYLOAD_BYTES` (1 MiB) are refused in verify
  before HMAC (and in sign/parse); `created` is required,
  positive, and must agree across its two spellings, with
  `parse_verified_webhook_event`/`event_created_freshness`
  checking event age against the signed timestamp; the MAC is
  verified before the replay window and stale/bad-signature
  share one generic error; leading-zero timestamps are refused.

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

### Honest limits

- No network I/O, no real charges, and no card data: provider
  calls, secret storage, and settlement are the caller's, and
  payment details belong in the provider's hosted fields or
  redirect flow. The stores are in-memory reference semantics;
  persist sessions, idempotency records, seen event ids, and
  refunds in your own database with uniqueness constraints.
  Time is explicit and trusted, amounts are bounded by signed
  64-bit minor units, and the HMAC verification relies on
  Blood's unaudited upstream cryptography. This code is
  unaudited; review it before handling real orders.

Tested with Blood toolchain 0.0.28.
