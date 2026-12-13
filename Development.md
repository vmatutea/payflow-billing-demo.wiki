# Development

## Requirements

- Python 3.9 or newer.
- `fastapi`, `uvicorn`, `httpx` and `pytest`. `httpx` is needed by FastAPI's `TestClient` in the API tests.

## Setup

```sh
git clone https://github.com/vmatutea/payflow-billing-demo.git
cd payflow-billing-demo
python3 -m venv .venv
.venv/bin/pip install fastapi uvicorn httpx pytest
```

## Running the server

```sh
.venv/bin/uvicorn app.api:app --reload
```

The server listens on http://127.0.0.1:8000. Open http://127.0.0.1:8000/docs to try the API in the browser. See [HTTP API](HTTP-API) for the endpoint reference.

## Running the tests

```sh
.venv/bin/pytest
```

`pytest.ini` adds the repository root to the import path and points pytest at `tests/`, so `pytest` works from the repository root without installing the package.

| File | What it covers |
| ---- | -------------- |
| `tests/test_billing.py` | `PaymentRequest` validation, `PaymentGatewayClient` receipts and unique transaction IDs, the `BillingService` result format and error messages, injecting a custom gateway, and skipping the gateway when validation fails. |
| `tests/test_api.py` | `POST /invoices` through `TestClient`: a successful charge (200), the default currency, an invalid amount (400) and an empty currency (400). |

## Python 3.9 notes

The code uses `from __future__ import annotations`, so type hints such as `PaymentGatewayClient | None` work on Python 3.9. Pydantic models are different: Pydantic evaluates their annotations at runtime, and `X | None` fails on Python 3.9. Use `Optional[X]` from `typing` in Pydantic models until the project moves to Python 3.10 or newer.

## Conventions

- Keep validation in the types that own the data, such as `PaymentRequest`, rather than in the service or the API.
- `BillingService` reports invalid input as `ValueError("Payment failed: <code>")`, and the API maps any `ValueError` to HTTP 400.
- Pass a fake gateway to `BillingService` in tests rather than patching `PaymentGatewayClient`.
