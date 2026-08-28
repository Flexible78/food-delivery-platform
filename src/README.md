# Source code — Order Service

Python 3.12 AWS Lambda handlers orchestrated by two Step Functions state machines,
with PostgreSQL persistence, PayPal payments and EventBridge domain events.

## Layout

```text
src/
  lambdas/     one folder per Lambda entry point (handler.py + schema.py)
  modules/     feature modules, each split by layer:
                 api          request/response DTOs and mappers
                 model        domain dataclasses
                 service      business logic and orchestration
                 repository   SQLAlchemy Core data access
                 validation   business rules (e.g. cart validation)
                 client       HTTP clients to other services (Menu, PayPal)
                 state_machine  payload builders for Step Functions
  shared/      cross-cutting infrastructure:
                 config       env + Secrets Manager resolution
                 db           SQLAlchemy engine
                 errors       AppError (HTTP status, code, message)
                 http         API response helpers
                 aws          DynamoDB, SNS, SQS, Step Functions clients
                 events       EventBridge publisher
                 payments     PayPal client, models, repository, validators
                 utils        ids, validation helpers
```

## Conventions

- Handlers stay thin: validate the event with a Pydantic schema, delegate to a service,
  return a structured response. Business logic never lives in a handler.
- Dependency direction is inward: handler → service → repository. `shared/` is used by all
  modules, never the other way around.
- Every Lambda input is validated by a Pydantic v2 schema at the boundary.
- Failures surface as `AppError(status, code, message)` — a business rejection and a
  dependency failure carry different HTTP statuses so only the latter is retried.

## Lambda handlers

| Handler | Trigger | Responsibility |
|---|---|---|
| `create_order` | API Gateway POST | Accepts the request, starts the order-creation state machine |
| `validate_order` | Step Functions | Validates the cart against the Menu Service |
| `resolve_delivery_address` | Step Functions | Creates or verifies the delivery address |
| `create_order_step` | Step Functions | Persists order, items and first status history entry |
| `create_payment_session` | Step Functions | Creates the PayPal payment session |
| `paypal_webhook` | API Gateway POST | Verifies the PayPal signature, starts the payment state machine |
| `verify_payment` | Step Functions | Reconciles the provider payment with the stored session |
| `mark_payment_result` | Step Functions | Idempotent transition to PAID or FAILED |
| `publish_order_event` | Step Functions | Publishes the domain event to EventBridge |
| `get_customer_orders` | API Gateway GET | Lists a customer's orders |
| `get_order_by_id` | API Gateway GET | Returns one order |

> Note: `cancel_order`, `get_order_status` and `process_inbound_event` are present as
> stubs — cancellation and order status endpoints are on the roadmap (see
> [`docs/PROJECT_DOCUMENTATION.md`](../docs/PROJECT_DOCUMENTATION.md)).
