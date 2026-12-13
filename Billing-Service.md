# Billing Service

`BillingService` in `app/billing_service.py` turns an invoice into a payment. It validates the input, charges the gateway, and returns the result as a plain dictionary.

## `BillingService(gateway=None)`

Creates the service. If `gateway` is not given, it uses a new `PaymentGatewayClient`.

`gateway` can be any object with a `charge(request)` method that takes a `PaymentRequest` and returns a `PaymentReceipt`. This makes it easy to use a fake gateway in tests:

```python
from app.billing_service import BillingService
from app.payment_gateway import PaymentReceipt


class FakeGateway:
    def charge(self, request):
        return PaymentReceipt(transaction_id="fake_tx", amount_cents=request.amount_cents, currency="USD")


service = BillingService(gateway=FakeGateway())
```

## `process_invoice(customer_id, amount_cents, currency="EUR")`

Charges an invoice and returns the result.

| Parameter      | Type | Description |
| -------------- | ---- | ----------- |
| `customer_id`  | str  | The customer being charged. |
| `amount_cents` | int  | Amount in cents. Must be greater than 0. |
| `currency`     | str  | Currency code. Defaults to `"EUR"`. Must not be empty. |

### Returns

```python
{
    "invoice_status": "paid",
    "transaction_id": "pay_1a2b3c4d",
    "charged_amount": 2500,
    "currency": "EUR",
}
```

The values come from the `PaymentReceipt` the gateway returns: `transaction_id` from `receipt.transaction_id`, `charged_amount` from `receipt.amount_cents` and `currency` from `receipt.currency`.

### Errors

| Condition | Exception |
| --------- | --------- |
| `amount_cents` is 0 or negative | `ValueError("Payment failed: invalid_amount")` |
| `currency` is empty or only whitespace | `ValueError("Payment failed: invalid_currency")` |

When validation fails, the gateway is not called. The original validation error from `PaymentRequest` is kept as the exception's cause (`__cause__`).

### Example

```python
from app.billing_service import BillingService

service = BillingService()
result = service.process_invoice("cus_123", 2500, "eur")
print(result["transaction_id"], result["charged_amount"], result["currency"])
```
