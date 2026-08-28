# Tests

pytest unit tests for the Order Service. AWS calls are mocked, so the suite runs offline
in seconds.

## Layout

```text
tests/
  lambdas/          handler-level tests (e.g. verify_payment capture)
  shared/           shared infra tests (db engine DSN, paypal capture)
  fixtures/events/  JSON events for local invoke and tests
  test_*.py         schema, handler, payment and state machine tests
```

## Run

```bash
pip install -r requirements.txt
pytest -q
```

## What is covered

- Pydantic schema behaviour for every Lambda input
- Handler behaviour (create_order, paypal_webhook, mark_payment_result, publish_order_event, ...)
- Payment logic: PayPal client, capture verification, payment models and repository
- Structure of both Step Functions ASL definitions (test_payment_confirmation_asl)
- Config resolution and the secrets check script
