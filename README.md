# bloodstack-payments

A provider-agnostic payment core in **pure Blood Lang**: integer
minor-unit money, checkout sessions, HMAC webhook verification
with a replay window, idempotency keys, and refunds.

The core models move no money. `persistent.blood` adds a durable
file-backed store and an HTTP/1.1 adapter to a **loopback mock
provider only** (fixed 127.0.0.1, no TLS, no real credential), so
the claim -> charge -> complete -> replay path can be exercised
end to end locally; a production provider still needs a
TLS-capable transport behind the same shapes.

## Install

No release tag exists yet for this package (local development version 0.1.1), so there is no pinned `blood pkg add github:…@vX.Y.Z` install to copy today. Clone the repository next to your project and vendor it as a path dependency in `package.blood`:

```blood
Dep { name: "bloodstack_payments", source: .Path { path: "../bloodstack-payments" }, caps: [] }
```

Path dependencies must be workspace members: put a `workspace.blood`
at the common ancestor of your project and the clone, declaring both
(a bare `../bloodstack-payments` path dependency without it is refused by the
toolchain):

```blood
Workspace {
    members: ["app", "bloodstack-payments"]
    toolchain: "0.0.28"
}
```

That is, `app/` (your project; replace `app` with its directory name)
sits next to `bloodstack-payments/` under that ancestor, and the `Dep` above goes in
`app/package.blood`. If your layout differs, adjust the member names
and the `Dep` path together so both still resolve to workspace members.

It has no dependencies beyond the Blood standard library.

## Quick start

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let now: i64 = 1767225600
    let items: Vec<bloodstack_payments.LineItem> = [
        bloodstack_payments.LineItem {
            name: "Notebook",
            quantity: 2,
            unit_amount: bloodstack_payments.Money { minor: 1250, currency: "USD" },
        },
    ]
    let key = match bloodstack_payments.derive_idempotency_key(
        "cust_42", "checkout", ["order-1001", "USD 25.00"],
    ) {
        .Ok(v) => v,
        .Err(_) => "checkout_order-1001",
    }
    let session = bloodstack_payments.CheckoutSession.new(
        "cs_1001",
        items,
        "cust_42",
        "https://shop.example.com/checkout/success",
        "https://shop.example.com/checkout/cancel",
        now,
        now + 1800,
        key,
        Map.new<str, str>(),
    )
    match session {
        .Ok(s) => std.sys.Stdio.write_out("${s.id}: ${s.amount_total.format()}\n")?,
        .Err(m) => std.sys.Stdio.write_out("error: ${m}\n")?,
    }
}
```

`blood run` in this package root runs a fuller example: a checkout
session, an idempotency claim and replay, a verified webhook, and
a partial refund.

## Money

Amounts are integer minor units plus an ISO 4217 currency code.
Money never passes through floating point.

```blood
let price = bloodstack_payments.Money { minor: 1234, currency: "USD" }
price.format()                       // "USD 12.34"
bloodstack_payments.parse_money("USD 12.34")    // 1234 minor
bloodstack_payments.parse_money("JPY 500")      // 500 minor
bloodstack_payments.parse_money("KWD 1.234")    // 1234 minor
bloodstack_payments.money_from_decimal("USD", "12.3")  // 1230 minor
```

- `currency_exponent` follows ISO 4217: zero-decimal currencies
  such as JPY, KRW, and UYI, three-decimal currencies such as
  KWD and BHD, four-decimal indexed units CLF and UYW, and two
  decimals for the rest (including MGA and MRU, whose ISO
  minor-unit exponent is 2).
- Parsing is exact and plain-decimal only: scientific notation
  (`1e3`, `1.00e2`), a leading `+`, `.5`, `5.`, and non-ASCII
  digits are refused. Precision beyond the currency exponent is an
  error, never a silent rounding -- including half-way values
  such as `USD 1.005` and exact trailing zeros such as
  `USD 12.340` -- and thousands separators are refused. No
  rounding mode (half-even, half-up, or otherwise) is offered:
  which mode applies to tax or discount arithmetic is the
  provider's rule, so round explicitly by that rule before
  constructing `Money`, or amounts will differ from a provider
  that rounded the other way. The sign may appear once (`-USD 12.34` or
  `USD -12.34`); `-USD -12.34` is refused instead of cancelling
  into a positive amount, and the most negative value `format`
  can produce parses back. Amount text over
  `MAX_MONEY_TEXT_BYTES` (64 bytes) is refused unscanned.
  `is_valid_currency` requires a real ISO 4217 currency or
  fund code with a minor unit: fictional or unassigned codes
  (`AAA`, `ZZZ`), the no-currency code `XXX`, and metal/
  supranational codes with no minor unit (`XAU`, `XDR`) are
  refused by construction and parsing. Still validate the
  code against your provider's supported currencies.
  `format` on a hand-built `Money` whose currency is not a
  valid code prints a `???` placeholder instead of echoing
  the raw currency text into a log or receipt.
- `add`, `sub`, `neg`, `mul_int`, `mul_quantity`, and `compare`
  return `Result<Money, str>`: a currency change, an invalid
  currency code, or an overflow is an error, never a wrap. Two
  invalid codes never compare equal through `eq`.
- `split(parts)` divides an amount into shares that sum back to
  the original, with the remainder going one minor unit at a time
  to the earliest shares (not half-even rounding).
- `sum_money(items, currency)` totals a list in one currency.

## Checkout sessions

`CheckoutSession.new` computes `amount_total` from the line items
instead of trusting a caller-supplied total, and validates ids,
references, URLs, the expiry window, the idempotency key, and
metadata. A checkout holds at most `MAX_CHECKOUT_LINE_ITEMS`
(1000) line items, each of quantity at most 1,000,000, and every
item must share one currency -- a zero-amount item in another
currency still mismatches. Stored line items are canonicalized
(name trimmed of ASCII and Unicode whitespace, normalized
currency) even when hand-built, so a
session never carries `usd` items under a `USD` total, and
`LineItem.total()` validates hand-built items instead of pricing
past the quantity cap or at a negative unit amount. There is no
tax or discount model and no negative line item: model tax as a
positive item and a discount by reducing unit prices, so a total
can reach zero (a free checkout, which still completes only with
a payment reference) but never below it; a provider minimum
charge amount is the caller's check.

The session `id` is only format-checked. Use an unguessable,
unique id -- a provider session id, or
`new_checkout_session_id()` (32 bytes of operating-system
randomness as `cs_<hex>`; `checkout_session_id_from_entropy`
is the pure form for caller-supplied entropy of 16-64 bytes,
degenerate near-repeated-pattern, sequential, algebraic
(including letter-value rules modulo 26), separator-grouped,
digits-only, hex-only under 32 characters, or
small-alphabet entropy refused) -- enforce
uniqueness where sessions are stored, and
bind the session to the authenticated customer in your own layer
before completing it: a predictable id such as `cs_1` can be
fixated or guessed, two sessions may share an id locally, and
`customer_ref` is a reference, not authentication. Validation
proves consistency, not authenticity -- a session mutated
consistently (items, total, and customer together) looks freshly
built -- so where tampering is a concern, store
`checkout_fingerprint` at creation and compare it before
completing.

| Field | Meaning |
|---|---|
| `id` | your session reference |
| `status` | `open`, `complete`, `expired`, or `canceled` |
| `line_items` | name, quantity, and unit amount per item |
| `amount_total` | computed line-item total |
| `customer_ref` | optional customer reference |
| `success_url` / `cancel_url` | https return URLs to a public host (global-unicast IP literal or public FQDN); http is allowed on exact loopback only |
| `created_at` / `expires_at` | unix seconds; lifetime up to 30 days |
| `idempotency_key` | optional key for the creation request |
| `payment_ref` | payment reference recorded on completion |
| `metadata` | up to 50 entries; keys 1-64 chars of `[A-Za-z0-9._:-]` (no spaces; Unicode spellings such as NFC/NFD or fullwidth would alias at a normalizing provider while fingerprinting as distinct keys); values up to 500 bytes, no controls, full Unicode |

Lifecycle transitions are guarded:

- `complete(now, payment_ref)` moves open to complete, and
  refuses at or past expiry.
- `expire(now)` moves open to expired once expiry is reached.
- `cancel_at(now)` moves open to canceled, refusing before
  creation and at or past expiry (expire it instead).
  `cancel()` is the clockless form and cannot make those
  checks; prefer `cancel_at` wherever `now` is known.
  `is_expired_at(now)` answers only for a valid open session,
  agreeing with the `expire` transition.
- Terminal sessions refuse every further transition.
- Transitions re-validate the session first, so a mutated
  `amount_total`, expiry, or return URL cannot complete, expire,
  or cancel; completion and expiry also refuse a `now` before
  `created_at`. Only a completed session carries a
  `payment_ref`, and a completed session always does.

`checkout_fingerprint(session)` produces a stable request
fingerprint for idempotency checks. It covers the session id,
total, customer, return URLs, expiry, the session's own
idempotency key, line items (as a sorted multiset, so
presentation order does not matter), and metadata (in
sorted key order), so the same key presented with
different metadata, a different expiry, or a different
session idempotency key conflicts instead of replaying
the first session, while the same items reordered replay.
The domain tag is `checkout-v4`; a fingerprint stored
under `checkout-v3` does not match, so an in-progress
claim fingerprinted before the change conflicts (fails
closed) instead of replaying. Line item names fingerprint
in their canonical trimmed form, so a hand-built or
deserialized session with a padded name replays the
stored session instead of conflicting into a second
checkout. Amounts fingerprint in
their `format` spelling, except an invalid currency, which
fingerprints as its raw code: the `???` placeholder is a
display redaction, and hashing it would collapse every
invalid code into one request. Return URLs are
parsed, not prefix-matched: https only to a public host --
an IP literal must be global unicast on its canonical bytes
(loopback, private, CGNAT, link-local including the cloud
metadata address, documentation, benchmarking, reserved,
multicast, IPv4-mapped, NAT64, 6to4, and Teredo forms are
refused in every spelling) and a DNS name must be a public
FQDN (no single-label intranet names, no `.localhost`,
`.local`, `.internal`, `.onion`, or other special-use
suffixes) -- and http only on an exact loopback host
(`localhost`, `127.0.0.1`, `[::1]`, each
with an optional valid port); userinfo, backslashes, and
lookalikes such as `http://localhost.evil.example` or
`http://localhost@evil.example` are refused. The host itself
is validated by grammar, not charset: DNS labels of 1-63
chars with internal hyphens only, a numeric host only as a
strict dotted-quad IPv4 address (no shorthand or overflow
forms such as `127.1` or `999.1.1.1`, and no host ending in
a number label such as `0x7f000001` or `shop.example.123`,
which a WHATWG URL parser reads as an IPv4 address or
refuses while a DNS reading validates), and a bracketed host
only as a grammatical IPv6 literal (at most one `::`, an
embedded IPv4 only as the final group, no zone id).

## Webhooks

Signature headers use the form `t=<unix seconds>,v1=<hex>`, where
the signature is HMAC-SHA256 over `<timestamp>.<raw payload>`
with your webhook secret.

```blood
let verified = bloodstack_payments.verify_webhook(
    secret,
    header,
    raw_payload,
    now,
    bloodstack_payments.DEFAULT_WEBHOOK_TOLERANCE_SECONDS,
)
```

- Pass the exact payload bytes received, before any JSON parsing
  or re-encoding. `verify_webhook_bytes` takes `Vec<u8>` for
  payloads that are not text.
- Comparison is constant-time through `std.crypto.ct_eq`, and
  every presented signature is compared, including malformed
  ones.
- The timestamp must sit inside the replay window:
  `|now - timestamp| <= tolerance_seconds`. The default tolerance
  is 300 seconds; the accepted range is 0 to 3600. Timestamps
  must be canonical decimal (`t=00123` is refused). The MAC is
  checked before the window, and a stale timestamp and a bad
  signature return the same generic error, so the response is
  not an oracle for which check failed. A misconfigured
  (too short/long) receiver secret is generic too, with the
  MAC work still run, so an unauthenticated sender cannot
  learn the secret is short enough to brute-force. Header
  whitespace and hex case are canonicalized, so deduplicate
  deliveries by event id (below), never by raw header text.
- Payloads over `MAX_WEBHOOK_PAYLOAD_BYTES` (1 MiB) are refused
  in verify, before any HMAC work, and in signing and parsing.
- Several `v1` values may be presented, so a sender can rotate
  secrets with an overlap period. Extra header fields are
  ignored. `sign_webhook_with_secrets(secrets, ...)` signs with
  1 to `MAX_WEBHOOK_SECRETS` (4) secrets at once (duplicates
  refused), and `verify_webhook_with_secrets(secrets, ...)`
  accepts a delivery signed with any of them: one HMAC per
  secret, every presented signature compared against every
  one, so the work does not reveal which secret matched. An
  empty or over-cap list, or any misconfigured secret in it,
  fails with the same generic error as a bad signature; the
  shape scan and the MAC input are bounded at the same caps,
  so a misconfigured list or over-long secret cannot make
  each unauthenticated delivery cost unbounded work. Drop
  the previous secret once the roll ends; until then a
  delivery signed only with it still verifies.
- Secrets shorter than 16 bytes, and degenerate secrets,
  however long, are refused: a near-repetition of a pattern
  at most half their length (matching at least three
  comparisons in four -- `aaaa...`, `abab...`, a half written
  twice with a few bytes changed), a sequential run (one
  constant byte-to-byte difference fitting at least three
  steps in four, such as the alphabet-plus-digits
  placeholder), an algebraic sequence (a quadratic,
  Fibonacci, or geometric rule fitting at least three
  steps in four, over bytes modulo 256 or over
  case-folded letter values modulo 26), a
  separator-grouped form of any of these (the stripped
  form is judged by the same checks), a digits-only
  secret of at most 38 digits or a hex-only secret under
  32 characters (known classes under 128 bits however
  irregular -- 16 hex characters carry only about 64
  bits), or a tiny
  alphabet (at most eight distinct bytes whose capacity is
  under 128 bits, such as 32 bytes over two symbols). Use a
  long random secret per endpoint.
- `sign_webhook` produces a header for senders and tests.
- `parse_webhook_event` reads the envelope of a verified payload:
  string `id` and `type`, and a required positive integer
  `created` (or `created_at`; both present must agree), with the
  raw payload kept on the event. Verify first, then parse.
  `parse_verified_webhook_event(payload, signed_timestamp,
  max_age_seconds)` also checks the event's creation time
  against the signed timestamp, so an old event re-signed on a
  provider retry is not accepted as fresh outside your age
  window. The future side is skew, not age: creation after
  the signed timestamp is capped at
  `MAX_EVENT_FUTURE_SKEW_SECONDS` (1 hour) however wide the
  age window is. Every parser here is strict: it first runs
  `validate_json_no_duplicate_keys` over the whole document
  and refuses any object at any depth that repeats a key --
  compared decoded, so an escaped spelling is the same key
  -- plus malformed JSON and nesting past
  `MAX_WEBHOOK_JSON_DEPTH` (64), so two JSON consumers of
  `data` cannot read different values from one verified
  delivery. `parse_webhook_event_strict` (or
  `parse_verified_webhook_event_strict`) is the same check
  under the explicit name; there is no lenient
  envelope-only parser to adopt by accident.
- `EventStore` is a two-phase duplicate guard (the old one-phase
  `check_and_mark` is removed: marking before the handler ran
  lost the event forever when the handler then failed).
  `EventStore.new(secret)` keys claim tokens with
  HMAC-SHA256 under the secret, like the idempotency store's
  lease tokens (a repeated-byte secret is refused there
  too). `claim(principal, event, now, lease_ttl)`
  answers `Claimed(claim)`, `Duplicate` (already completed
  inside retention), or `InProgress`; the same event id with a
  different payload, type, or creation time is an error to alarm
  on, never a silent duplicate. Run the handler, then
  `complete(claim, now, retention)` on success or
  `release(claim, now)` on failure so a redelivery can claim
  again; `renew(claim, now, ttl)` heartbeats long handlers.
  A newly claimed event must be plausibly dated -- created at
  most `MAX_EVENT_AGE_SECONDS` (30 days) before the claim and
  at most `MAX_EVENT_FUTURE_SKEW_SECONDS` (1 hour) after it --
  so an ancient event whose completed record was pruned cannot
  be resurrected as new, even if the freshness check was
  skipped; `Duplicate`/`InProgress` answers are unaffected. A
  claim abandoned past its lease (handler crashed) is taken over
  by a redelivery under a higher fencing token, fencing the
  stale claim out. This is at-least-once delivery with duplicate
  suppression, not exactly-once execution: size the lease to
  the handler and keep handlers idempotent or transactional on
  the event id. Retention is the replay horizon and no floor is
  enforced: a one-second retention deliberately lets the same
  event be claimed and handled again one second later (pruned or
  not), and ends the different-payload alarm for that id, so
  size retention to the provider's redelivery horizon (often
  days). Only an event older than `MAX_EVENT_AGE_SECONDS` stays
  refused after retention.

## Idempotency

Keys are 8 to 255 characters of `[A-Za-z0-9._:-]`.
`derive_idempotency_key(principal, scope, fields)` builds a
stable key from a principal (tenant/account/user reference), a
scope label, and request fields, so a retry after a crash
derives the same key instead of starting a second operation,
while a different principal derives a different key for the same
fields. At least one field is required: with none, every
operation of the principal in that scope would derive the same
key. Fields are bounded (`MAX_IDEMPOTENCY_DERIVE_FIELDS` = 64,
each at most `MAX_IDEMPOTENCY_DERIVE_FIELD_BYTES` = 1024):
fingerprint a large request first and pass the fingerprint.
Principal and scope are case-sensitive labels; use one canonical
spelling per endpoint (lowercase by convention), or `Checkout`
and `checkout` namespace apart.

The store is keyed by `(principal, key)` only -- it has no
endpoint dimension -- so the same client-supplied key presented
to two endpoints with the same raw fingerprint (for example
`fingerprint_text` of an identical body) replays the first
endpoint's result at the second. Domain-separate fingerprints
per endpoint: `checkout_fingerprint` and `refund_fingerprint`
already carry distinct tags and conflict under a shared key, and
`scoped_fingerprint(scope, fingerprint)` does the same for any
other request shape. Prefer `store.begin_scoped(principal, key,
scope, fingerprint, now, ttl)`, which scopes and claims in one
call so the separation cannot be forgotten at one endpoint;
pick one path per endpoint, since `begin_scoped` over an
already domain-tagged fingerprint double-scopes and conflicts
(never replays) against a plain `begin` of it. Store records are likewise keyed by `(principal, key)`:
the same key under two principals is two independent claims, and
no principal can replay, block, or complete another's operation.
The principal is an opaque reference id, not personal data.
`fingerprint_fields` hashes length-prefixed fields, so field
boundaries cannot be shifted to forge a collision.

`IdempotencyStore.new(secret)` takes a secret of at least 32
bytes from your secret manager (a near-repetition of a
pattern at most half its length, a sequential run, an
algebraic sequence (bytes modulo 256 or letters modulo
26), a separator-grouped form of any refused shape, a
digits-only secret of at most 38 digits, a hex-only
secret under 32 characters, or a tiny
alphabet under 128 bits of capacity is refused as degenerate,
however long; the same check guards `EventStore`). It keys
the lease tokens below,
so knowing a key and fingerprint is not enough to forge a
lease. Rotating the secret invalidates outstanding leases (see
recovery below); completed records still replay.

`IdempotencyStore` models the claim lifecycle:

| `begin(principal, key, fingerprint, now, lease_ttl)` outcome | Meaning |
|---|---|
| `Started(lease)` | this caller owns the operation |
| `Replay(result_ref)` | the same request already finished; return the recorded result |
| `InProgress` | the same request is claimed |
| `Conflict` | the key was already used for a different request |

The lease returned with `Started` is the fencing token for the
claim: it carries a generation that increases with every claim
the store grants and is never reused, plus a token derived from
the store secret, principal, key, fingerprint, and generation. Treat it as
a bearer credential and persist it with the operation.

- `complete(lease, result_ref, now, retention_ttl)` records the
  outcome. Only the lease holder may complete, only before the
  lease deadline; the completed record then replays for the
  retention window. Retention is the replay horizon with no
  floor enforced: a one-second retention reopens the key one
  second later, so set it at least as long as the provider's
  retry window for the operation. Repeating the same completion inside
  retention is harmless, a different result is refused.
  `complete`/`renew`/`release` (in both stores) also refuse a
  `now` earlier than the claim was created, so a rolled-back
  clock cannot revive or extend a claim.
- `renew(lease, now, ttl)` is the heartbeat for long operations:
  it extends the lease deadline (never shortens it) and returns
  the updated lease. An expired lease cannot be revived.
- `release(lease, now)` drops an unfinished claim so a retry can
  start again. Only the holder may release, and completed
  records are never released.
- An in-progress claim is **never** taken over or pruned merely
  because its lease deadline passed: `begin` keeps answering
  `InProgress` (or `Conflict` for a different fingerprint),
  because the original operation may still have run. The stale
  holder can no longer complete, renew, or release.
- `force_expire_claim(principal, key, now)` is the explicit recovery path
  for such a claim. Call it only after verifying with the
  payment provider, by idempotency key, that the original
  operation did not and will not execute; the next claim then
  starts under a higher fencing token, which fences the stale
  lease out of the store. Fencing protects the store, not the
  provider: expiring a claim whose operation actually ran
  reopens the door to a duplicate charge or refund.
- `prune(now)` removes completed records past retention, and
  nothing else. Only a completed record past retention is
  treated as absent by `begin`.

Fingerprints and lease token hashes are compared in constant
time. A hand-built lease or event claim is shape-checked
(valid principal/key, bounded fingerprint, 64-char hex token)
before anything is hashed, so megabyte fields are refused
for the cost of the length checks; `lookup` answers `None`
for an invalid principal/key shape the same way. Persisting
this in a database means: a unique constraint on
`(principal, key)` (and `(principal, event_id)` for event
records, with the payload hash stored beside it),
claim/complete/renew/release as compare-and-swap
updates guarded by the fencing generation and token hash,
retention at least as long as the provider's retry window, a
fencing generation counter persisted with the records and
never reset (a reset counter plus the same secret would
re-mint an old lease token), and no expiry job that deletes
in-progress rows.

## Refunds

`Refund.new` requires a positive amount and validates its ids,
reason, and idempotency key. A refund starts `pending` and
settles to `succeeded`, `failed`, or `canceled`; settled refunds
keep their outcome. Transitions re-validate first, so a
hand-built or mutated invalid refund cannot settle. Free-text
fields (reason, line item names, metadata) refuse ASCII and
Unicode controls -- C1, soft hyphen, Arabic letter mark,
zero-width space, word joiner, bidi overrides/marks, line
separators, BOM, invisible math operators, deprecated format
controls, interlinear annotation anchors, the tag block
(which also refuses subdivision-flag emoji sequences in
these fields), every variation selector (U+FE00-U+FE0F,
U+E0100-U+E01EF, U+180B-U+180F; emoji presentation
sequences are refused, the base character stays valid), and
the rest of the Unicode default-ignorable set (Hangul/Khmer
fillers, specials, shorthand/musical format controls, the
unassigned tag plane) -- so stored text displays as what it
contains (ZWNJ/ZWJ joining inside text stays allowed; at
the edges of a name/reason it is invisible padding and is
trimmed, and an event type refuses joiners outright). The
reason is stored and fingerprinted trimmed of ASCII and
Unicode whitespace, like line item names; encoding
the reason for HTML, logs, or a provider API remains the
caller's job.

`RefundLedger` tracks every refund against one captured payment.
The captured amount and payment reference are set at
construction and read back through `captured()` and
`payment_ref()`; they are not assignable fields, so the cap
cannot be raised after refunds have been recorded against it:

- Pending and succeeded refunds reserve their amount, so
  `refundable_amount()` is the captured amount minus the
  reserved total.
- `add(refund)` requires an idempotency key and returns
  `RefundAddOutcome`: `Added(refund)` for a new reservation the
  caller may execute, or `Replay(refund)` when the key was
  already recorded with the same refund fingerprint (payment,
  amount with currency, reason, and the refund's own
  idempotency key under the `refund-v2` tag; the refund id and
  timestamp are excluded, so a retry that mints a fresh id
  under the same key still replays, while a refund whose key
  was mutated after creation no longer matches a fingerprint
  stored at creation). A replay reserves nothing again, whatever state the
  recorded refund settled into, and it is answered before the
  status, payment, currency, id, and refundable-cap checks, so
  a retry rebuilt from a settled record -- or one that consumed
  the whole capture -- still replays instead of erroring into a
  new-key second refund. The same key with a different
  fingerprint is a conflict; a genuinely new attempt after a
  failed refund must mint a new key. Recorded refunds carry the
  normalized currency and trimmed reason.
- Adding a refund beyond the refundable amount is refused, as
  are a repeated refund id under another key, a currency
  change, a refund for a different payment, and a missing
  idempotency key.
- `refund_by_idempotency_key(key)` and `refund_by_id(id)`
  recover the recorded refund, for example after a crash
  between reserving and answering.
- `settle(refund_id, outcome)` settles a ledger refund; failed
  and canceled refunds release their reservation. Settling
  again with the same outcome is a harmless no-op (duplicate
  provider webhooks); a different outcome is refused.
- `refunded_total()`, `reserved_total()`, and
  `is_fully_refunded()` report the ledger state. Cumulative
  partial refunds cannot overflow the capture: each `add` is
  admitted only up to the refundable amount, so pending plus
  succeeded never exceeds the captured amount, however many
  partial refunds split it. At most `MAX_REFUNDS_PER_LEDGER`
  (1000) refunds are recorded per capture, settled or not:
  `add`/`settle`/lookups scan the recorded refunds and failed
  refunds release their reservation, so an uncapped ledger
  could be grown without bound by repeated failed attempts.
  The cap is checked after the replay answer, so a retry of a
  recorded key still replays (or conflicts) at the cap; only a
  genuinely new refund is refused. `len()` reports the count
  without cloning the list.

There is no dispute/chargeback model. A chargeback is the bank
reversing the capture outside this ledger: it is not a refund,
does not settle a pending refund, and `refundable_amount()`
does not subtract it. When a dispute opens, freeze new refunds
for that payment in your own layer until it resolves --
refunding a payment the bank already clawed back pays the
customer twice -- and reconcile the captured amount there.
Dispute webhook events parse through the generic envelope.

## Persistent store and local provider adapter

`PersistentStore.open(path)` / `open_with_cap(path, max_records)`
is a durable single-file store for idempotency claims and webhook
event claims. Every mutation rewrites the file through a sibling
temp file with fsync, atomic rename, and parent-directory fsync
(`SyncMode.Stable`); each record carries a SHA-256 checksum and
the trailer a count plus a whole-file checksum. Opening a
truncated, tampered, duplicated, or otherwise corrupt file fails
closed -- nothing is partially loaded or silently repaired.
Caps: `DEFAULT_PERSISTENT_MAX_RECORDS` (10000, hard ceiling
100000) and a 16 MiB file cap; at the cap new claims fail closed
while replays still answer, and nothing is evicted.

`persistent_idempotency_begin` fsyncs the in-progress claim
before returning `Started`, so a crash reopens as `InProgress`,
never as a fresh charge. Complete, release, and explicit
force-expire after the lease deadline mirror the in-memory
semantics. `persistent_webhook_handle` verifies the HMAC
signature and replay window, strict-parses the event, and claims
its id durably before the handler runs; redeliveries answer
`Duplicate`/`InProgress`, and the same id with a different
payload is an error.

`provider_charge` / `provider_refund` POST to `/v1/charges` /
`/v1/refunds` on a loopback mock (`ProviderConfig { port,
api_key, max_attempts, timeout_seconds }`, attempts capped at 5,
timeout at 30s, response at 64 KiB). Retries cover only
429/500/502/503/504 and transport/malformed failures, always
with the same `Idempotency-Key`; a 4xx rejection is never
retried. `provider_charge_idempotent` /
`provider_refund_idempotent` combine durable claim, provider
call, and durable completion: a replay answers from disk with
`attempts: 0` without touching the provider, and a provider
failure releases the claim for retry. There is no host field by
design, so this adapter cannot reach a public endpoint or do
TLS -- that transport remains the application's job.

## Scope and responsibilities

- No real charges and no card data; the only network I/O is the
  loopback mock adapter above. Collect payment details through
  your payment service's hosted fields or redirect flow, and
  keep only references in these models.
- The in-memory stores are reference semantics; `PersistentStore`
  is the single-process durable version. Multi-process
  deployments still need their own database with a uniqueness
  constraint on idempotency keys and event ids so concurrent
  processes agree (the file store takes no inter-process lock).
  For in-memory idempotency records that also means
  compare-and-swap updates guarded by the fencing generation and
  lease token hash, and no expiry job that deletes in-progress
  claims (see Idempotency).
- Time is explicit: callers pass unix seconds wherever a decision
  depends on it. The stores trust that clock: a `now` in
  milliseconds (or any far-future value) prunes completed
  records and frees idempotency keys early, so convert units
  at the edge. The in-memory stores are capped by default
  (`DEFAULT_STORE_MAX_RECORDS` = 100000 records; there is no
  unbounded constructor; a cap of 0 or above
  `MAX_STORE_MAX_RECORDS` = 1000000 is refused): size
  the cap to your retention window with
  `IdempotencyStore.new_with_cap(secret, max_records)` /
  `EventStore.new_with_cap(secret, max_records)`, and still
  bound growth (rate limits, retention, database quotas) in
  the persistence layer, since in-progress claims are never
  pruned. At the cap a genuinely new claim fails closed
  with an error, recorded keys and events still answer
  (replay, duplicate, conflict, takeover, retention
  reclaim), and nothing is evicted to make room.
- Amounts are bounded by signed 64-bit minor units; arithmetic
  past that bound is an error.
- This code is unaudited. Review it before handling real orders.

## Development

```bash
blood check
blood test    # 110 tests
cd examples && blood run     # checkout, idempotency replay, webhook, refund example
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with
the language.

## License

MIT.
