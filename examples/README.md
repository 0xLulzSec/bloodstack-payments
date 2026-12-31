# Example

`main.blood` in the package root is the runnable example. It
builds a two-item checkout session, derives and claims an
idempotency key, shows a retry replaying the recorded result,
completes the session, verifies a signed webhook delivery and
parses its event envelope, then records a partial refund against
the captured amount. Everything runs locally: no network calls
and no real charge.

Run it from the package root:

```bash
cd examples && blood run
```

Expected output:

```text
session cs_example_1001: USD 29.99 (open)
idempotency key: checkout_3bc16a013559ec7bc912c65abbf2c0b8
first attempt: started
retry after crash: replay of cs_example_1001
session status: complete
webhook verified at 1767225660
event evt_1001: checkout_session.completed
refunded: USD 4.99
still refundable: USD 25.00
parsed price: USD 12.34 (1234 minor)
```
