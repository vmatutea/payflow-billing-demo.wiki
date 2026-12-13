# Legacy Migration

The billing service used to charge payments through `LegacyPaymentClient` in `app/legacy_gateway.py`. It now uses `PaymentGatewayClient` instead. The legacy client is still in the repository so the migration can be audited for backwards compatibility. Nothing in the application calls it, and it will be removed later.

## The legacy client

`LegacyPaymentClient.charge_card(customer_id, amount_cents, currency)` returns a loosely structured dictionary.

On success:

```python
{"ok": True, "tx_id": "legacy_1a2b3c4d", "customer": "cus_123", "amount": 2500, "currency": "EUR"}
```

On failure (only when `amount_cents <= 0`):

```python
{"ok": False, "error": "invalid_amount"}
```

The caller had to check `ok` and read the right keys, and nothing stopped an empty currency from being charged.

## Old and new compared

| Aspect | `LegacyPaymentClient` | `PaymentGatewayClient` |
| ------ | --------------------- | ---------------------- |
| Method | `charge_card(customer_id, amount_cents, currency)` | `charge(request: PaymentRequest)` |
| Input | Separate arguments, not validated | `PaymentRequest`, validated when created |
| Result | Dictionary with `ok`, `tx_id`, `amount` and other keys | `PaymentReceipt` dataclass |
| Invalid amount | Returns `{"ok": False, "error": "invalid_amount"}` | `PaymentRequest` raises `ValueError("invalid_amount")` |
| Empty currency | Accepted | `PaymentRequest` raises `ValueError("invalid_currency")` |
| Transaction ID | `legacy_` + 8 hex characters | `pay_` + 8 hex characters |

## What stayed the same

`BillingService.process_invoice` kept its signature and its behavior for callers:

- The same result keys: `invoice_status`, `transaction_id`, `charged_amount`, `currency`.
- The same `EUR` default currency.
- Currencies returned in upper case.
- The same error for an invalid amount: `ValueError("Payment failed: invalid_amount")`.

## What changed

- Transaction IDs start with `pay_` instead of `legacy_`.
- An empty currency is now rejected with `ValueError("Payment failed: invalid_currency")`. The legacy client accepted it.

## Removing the legacy client

When the audit is complete, delete `app/legacy_gateway.py`. No code imports it, so nothing else needs to change apart from the documentation that mentions it.
