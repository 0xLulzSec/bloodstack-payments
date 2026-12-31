# bloodstack-payments

A provider-agnostic payment core in **pure Blood Lang**: integer
minor-unit money, checkout sessions, HMAC webhook verification
with a replay window, idempotency keys, and refunds.

This package performs no network I/O and moves no money. It holds
the models and rules that stay the same whichever payment service
an application uses, so the service-specific code stays a thin
adapter at the edge: send the request, store the references,
verify the webhook, settle the refund.

## Install

```bash
blood pkg add github:0xLulzSec/bloodstack-payments@v0.1.0 --name bloodstack_payments
```

Or vendor the package and add it as a path dependency in
`package.blood`. It has no dependencies beyond the Blood standard
library.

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
        "checkout", ["order-1001", "USD 25.00"],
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
  such as JPY and KRW, three-decimal currencies such as KWD and
  BHD, and two decimals for the rest.
- Parsing is exact. Precision beyond the currency exponent is an
  error, never a silent rounding, and thousands separators are
  refused.
- `add`, `sub`, `neg`, `mul_int`, `mul_quantity`, and `compare`
  return `Result<Money, str>`: a currency change or an overflow
  is an error, never a wrap.
- `split(parts)` divides an amount into shares that sum back to
  the original, with the remainder going one minor unit at a time
  to the earliest shares.
- `sum_money(items, currency)` totals a list in one currency.

## Checkout sessions

`CheckoutSession.new` computes `amount_total` from the line items
instead of trusting a caller-supplied total, and validates ids,
references, URLs, the expiry window, the idempotency key, and
metadata.

| Field | Meaning |
|---|---|
| `id` | your session reference |
| `status` | `open`, `complete`, `expired`, or `canceled` |
| `line_items` | name, quantity, and unit amount per item |
| `amount_total` | computed line-item total |
| `customer_ref` | optional customer reference |
| `success_url` / `cancel_url` | https return URLs; http is allowed on loopback only |
| `created_at` / `expires_at` | unix seconds; lifetime up to 30 days |
| `idempotency_key` | optional key for the creation request |
| `payment_ref` | payment reference recorded on completion |
| `metadata` | up to 50 short string entries |

Lifecycle transitions are guarded:

- `complete(now, payment_ref)` moves open to complete, and
  refuses at or past expiry.
- `expire(now)` moves open to expired once expiry is reached.
- `cancel()` moves open to canceled.
- Terminal sessions refuse every further transition.

`checkout_fingerprint(session)` produces a stable request
fingerprint for idempotency checks.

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
  is 300 seconds; the accepted range is 0 to 3600.
- Several `v1` values may be presented, so a sender can rotate
  secrets with an overlap period. Extra header fields are
  ignored.
- Secrets shorter than 16 bytes are refused. Use a long random
  secret per endpoint.
- `sign_webhook` produces a header for senders and tests.
- `parse_webhook_event` reads the envelope of a verified payload:
  string `id` and `type`, integer `created` (or `created_at`),
  with the raw payload kept on the event. Verify first, then
  parse.
- `EventStore.check_and_mark(event_id, now, retention)` returns
  true on first sighting and false for a repeat delivery inside
  the retention window, so handlers can run exactly once per
  event even when deliveries repeat.

## Idempotency

Keys are 8 to 255 characters of `[A-Za-z0-9._:-]`.
`derive_idempotency_key(scope, fields)` builds a stable key from
a scope label and request fields, so a retry after a crash
derives the same key instead of starting a second operation.
`fingerprint_fields` hashes length-prefixed fields, so field
boundaries cannot be shifted to forge a collision.

`IdempotencyStore.new(secret)` takes a secret of at least 32
bytes from your secret manager. It keys the lease tokens below,
so knowing a key and fingerprint is not enough to forge a
lease. Rotating the secret invalidates outstanding leases (see
recovery below); completed records still replay.

`IdempotencyStore` models the claim lifecycle:

| `begin(key, fingerprint, now, lease_ttl)` outcome | Meaning |
|---|---|
| `Started(lease)` | this caller owns the operation |
| `Replay(result_ref)` | the same request already finished; return the recorded result |
| `InProgress` | the same request is claimed |
| `Conflict` | the key was already used for a different request |

The lease returned with `Started` is the fencing token for the
claim: it carries a generation that increases with every claim
the store grants and is never reused, plus a token derived from
the store secret, key, fingerprint, and generation. Treat it as
a bearer credential and persist it with the operation.

- `complete(lease, result_ref, now, retention_ttl)` records the
  outcome. Only the lease holder may complete, only before the
  lease deadline; the completed record then replays for the
  retention window. Repeating the same completion inside
  retention is harmless, a different result is refused.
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
- `force_expire_claim(key, now)` is the explicit recovery path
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
time. Persisting this in a database means: a unique constraint
on the key, claim/complete/renew/release as compare-and-swap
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
keep their outcome.

`RefundLedger` tracks every refund against one captured payment:

- Pending and succeeded refunds reserve their amount, so
  `refundable_amount()` is the captured amount minus the
  reserved total.
- `add(refund)` requires an idempotency key and returns
  `RefundAddOutcome`: `Added(refund)` for a new reservation the
  caller may execute, or `Replay(refund)` when the key was
  already recorded with the same refund fingerprint (payment,
  amount with currency, and reason; the refund id and timestamp
  are excluded, so a retry that mints a fresh id still
  replays). A replay reserves nothing again, whatever state the
  recorded refund settled into, and it is answered before the
  refundable cap, so retrying a refund that consumed the whole
  capture still replays. The same key with a different
  fingerprint is a conflict; a genuinely new attempt after a
  failed refund must mint a new key.
- Adding a refund beyond the refundable amount is refused, as
  are a repeated refund id under another key, a currency
  change, a refund for a different payment, and a missing
  idempotency key.
- `refund_by_idempotency_key(key)` and `refund_by_id(id)`
  recover the recorded refund, for example after a crash
  between reserving and answering.
- `settle(refund_id, outcome)` settles a ledger refund; failed
  and canceled refunds release their reservation.
- `refunded_total()`, `reserved_total()`, and
  `is_fully_refunded()` report the ledger state.

## Scope and responsibilities

- No network I/O, no real charges, and no card data. Collect
  payment details through your payment service's hosted fields
  or redirect flow, and keep only references in these models.
- The stores are in-memory reference semantics. Persist sessions,
  idempotency records, seen event ids, and refunds in your own
  database, with a uniqueness constraint on idempotency keys and
  event ids so concurrent processes agree. For idempotency
  records that also means compare-and-swap updates guarded by
  the fencing generation and lease token hash, and no expiry
  job that deletes in-progress claims (see Idempotency).
- Time is explicit: callers pass unix seconds wherever a decision
  depends on it.
- Amounts are bounded by signed 64-bit minor units; arithmetic
  past that bound is an error.
- This code is unaudited. Review it before handling real orders.

## Development

```bash
blood check
blood test    # 31 tests
cd examples && blood run     # checkout, idempotency replay, webhook, refund example
```

Requires Blood 0.0.28+. Blood is pre-alpha; APIs may change with
the language.

## License

MIT.
