# Architecture

The application has three layers. The HTTP layer receives requests, the billing service applies the invoice rules, and the payment gateway performs the charge.

| Layer           | File                     | Main types                                                 |
| --------------- | ------------------------ | ---------------------------------------------------------- |
| HTTP API        | `app/api.py`             | `app` (FastAPI), `InvoiceRequest`                          |
| Billing service | `app/billing_service.py` | `BillingService`                                           |
| Payment gateway | `app/payment_gateway.py` | `PaymentRequest`, `PaymentReceipt`, `PaymentGatewayClient` |
| Legacy client   | `app/legacy_gateway.py`  | `LegacyPaymentClient` (not used)                           |

## Components

```mermaid
flowchart LR
    caller(["HTTP client"])
    ok[/"HTTP 200<br/>invoice_status, transaction_id,<br/>charged_amount, currency"/]
    bad[/"HTTP 400<br/>detail: Payment failed: invalid_amount<br/>or Payment failed: invalid_currency"/]

    subgraph app["app/"]
        api["FastAPI app<br/>api.py<br/>POST /invoices"]
        billing["BillingService<br/>billing_service.py"]

        subgraph gateway["payment_gateway.py"]
            request["PaymentRequest<br/>validates amount and currency"]
            client["PaymentGatewayClient<br/>charge(request)"]
            receipt["PaymentReceipt<br/>transaction_id, amount_cents, currency"]
        end

        legacy["LegacyPaymentClient<br/>legacy_gateway.py<br/>not used, kept for audit"]
    end

    caller -->|"POST /invoices"| api
    api -->|"process_invoice()"| billing
    billing -->|"1. builds"| request
    billing -->|"2. charge(request)"| client
    client -->|"3. returns"| receipt
    api -->|"result"| ok
    api -.->|"ValueError"| bad

    classDef unused stroke-dasharray: 5 5,color:#888
    class legacy unused
```

Solid arrows show a successful charge and the dotted arrow shows the error path. `LegacyPaymentClient` has a dashed border because nothing calls it anymore.

## Request flow

```mermaid
sequenceDiagram
    participant C as HTTP client
    participant A as api.py
    participant B as BillingService
    participant R as PaymentRequest
    participant G as PaymentGatewayClient

    C->>A: POST /invoices (JSON)
    A->>A: Validate body shape (Pydantic)
    A->>B: process_invoice(customer_id, amount_cents, currency)
    B->>R: Create and validate
    alt amount or currency invalid
        R-->>B: ValueError (invalid_amount or invalid_currency)
        B-->>A: ValueError (Payment failed: ...)
        A-->>C: 400 with detail
    else valid
        B->>G: charge(request)
        G-->>B: PaymentReceipt
        B-->>A: invoice result dict
        A-->>C: 200 with invoice result
    end
```

1. FastAPI checks the body against `InvoiceRequest`. A missing field or wrong type is rejected with HTTP 422 before the endpoint runs.
2. The endpoint creates a `BillingService` and calls `process_invoice`.
3. `BillingService` builds a `PaymentRequest`, which validates the amount and currency. If validation fails, the service raises `ValueError("Payment failed: <code>")` and the gateway is never called.
4. The service calls `PaymentGatewayClient.charge`, which returns a `PaymentReceipt`.
5. The service turns the receipt into the invoice result dictionary, and the API returns it as JSON.

## Design notes

- **Validation lives in the request type.** `PaymentRequest` checks its own fields when it is created, so any code holding a `PaymentRequest` can rely on it being valid.
- **Immutable data.** `PaymentRequest` and `PaymentReceipt` are frozen dataclasses, so they cannot change after creation.
- **Injectable gateway.** `BillingService` takes an optional `gateway` argument. Tests use this to pass a fake gateway and check exactly what is charged.
- **Stable error messages.** `invalid_amount` is the same code the legacy client returned, so callers see the same error text for an invalid amount after the migration. `invalid_currency` is new.

## Project layout

```
app/
  api.py               FastAPI app with the POST /invoices endpoint
  billing_service.py   BillingService: processes invoices through a payment gateway
  payment_gateway.py   PaymentRequest, PaymentReceipt and PaymentGatewayClient
  legacy_gateway.py    LegacyPaymentClient (old client, kept for the migration audit)
tests/
  test_api.py          HTTP tests for POST /invoices using FastAPI's TestClient
  test_billing.py      Tests for the gateway types, client and billing service
pytest.ini             Puts the repository root on the import path for pytest
```
