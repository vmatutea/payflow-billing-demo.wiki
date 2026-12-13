# payflow-billing-demo

payflow-billing-demo is a small Python service that charges customer invoices through a payment gateway and exposes it over HTTP with FastAPI. It also shows a migration from an untyped legacy payment client to a typed, validated one.

The payment gateway is simulated. No network calls are made and no money moves; each charge returns a randomly generated transaction ID.

> This wiki documents the code on the `main` branch.

## Pages

- [Architecture](Architecture): components, how a request flows through them, and the project layout.
- [HTTP API](HTTP-API): the `POST /invoices` endpoint, its request body and responses.
- [Billing Service](Billing-Service): `BillingService`, which turns an invoice into a charge.
- [Payment Gateway](Payment-Gateway): `PaymentRequest`, `PaymentReceipt` and `PaymentGatewayClient`.
- [Legacy Migration](Legacy-Migration): the old `LegacyPaymentClient` and what changed when the service moved off it.
- [Development](Development): setup, running the server, and the test suite.

## Quick start

```sh
python3 -m venv .venv
.venv/bin/pip install fastapi uvicorn httpx pytest
.venv/bin/uvicorn app.api:app --reload
```

```sh
curl -X POST http://127.0.0.1:8000/invoices \
  -H "Content-Type: application/json" \
  -d '{"customer_id": "cus_123", "amount_cents": 2500, "currency": "eur"}'
```

```json
{"invoice_status": "paid", "transaction_id": "pay_1a2b3c4d", "charged_amount": 2500, "currency": "EUR"}
```
