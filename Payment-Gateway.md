# Payment Gateway

`app/payment_gateway.py` defines the types the billing service uses to talk to the payment gateway, and the gateway client itself.

## `PaymentRequest`

A frozen (immutable) dataclass describing a charge to make.

| Field          | Type | Rule |
| -------------- | ---- | ---- |
| `customer_id`  | str  | No rule. |
| `amount_cents` | int  | Must be greater than 0. |
| `currency`     | str  | Must not be empty or only whitespace. |

The rules are checked when the object is created, in `__post_init__`:

| Condition | Exception |
| --------- | --------- |
| `amount_cents <= 0` | `ValueError("invalid_amount")` |
| `currency` is empty or only whitespace | `ValueError("invalid_currency")` |

The amount is checked first, so a request with both problems raises `invalid_amount`.

```python
from app.payment_gateway import PaymentRequest

PaymentRequest(customer_id="cus_123", amount_cents=2500, currency="eur")  # valid
PaymentRequest(customer_id="cus_123", amount_cents=0, currency="EUR")     # ValueError: invalid_amount
```

## `PaymentReceipt`

A frozen dataclass describing a successful charge.

| Field            | Type | Description |
| ---------------- | ---- | ----------- |
| `transaction_id` | str  | Unique ID of the charge. |
| `amount_cents`   | int  | The amount charged, in cents. |
| `currency`       | str  | The currency charged. |

## `PaymentGatewayClient`

### `charge(request: PaymentRequest) -> PaymentReceipt`

Charges the request and returns a receipt.

- `transaction_id` is `pay_` followed by the first 8 hexadecimal characters of a random UUID, for example `pay_1a2b3c4d`.
- `amount_cents` is copied from the request.
- `currency` is the request's currency in upper case.

The client is a simulation: it makes no network calls and always succeeds for a valid request. A real gateway integration would replace the body of `charge` and keep the same types.
