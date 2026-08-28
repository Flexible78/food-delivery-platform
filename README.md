# Food Delivery Platform

> 🌐 **English** · [Русский](README.ru.md)

[![Python CI](https://github.com/Flexible78/food-delivery-platform/actions/workflows/python-ci.yml/badge.svg)](https://github.com/Flexible78/food-delivery-platform/actions/workflows/python-ci.yml)

A distributed food ordering and delivery platform built as a multi-service system on AWS.

This repository is the **portfolio entry point**: the platform overview, the complete
technical documentation, the serverless **Order Service** implementation (my main
contribution), and the interview / defense materials.

---

## What is inside

| Path | Contents |
|---|---|
| [`docs/`](docs/) | Full technical documentation: architecture, flows, data model, deployment, OpenAPI |
| [`docs/defense/`](docs/defense/) | Interview / defense materials: presentation outline, slides (RU/HE/EN), QA prep, diagrams |
| [`src/`](src/) | **Order Service** source code — Python 3.12 AWS Lambda handlers, feature modules, shared infra |
| [`orchestration/`](orchestration/) | AWS Step Functions state machine definitions (ASL) |
| [`scripts/`](scripts/) | Local invoke, Lambda packaging, secrets check, SQL |
| [`tests/`](tests/) | pytest unit tests for handlers, schemas and state machine definitions |

## System overview

The platform has three user roles — customer, courier and restaurant — each with its own
web frontend. Behind them sit backend services, each owning its own data and deployed
independently. Communication is synchronous HTTP for request/response and EventBridge /
SNS / SQS for asynchronous domain events. No service reads another service's database.

| Layer | Service | Runtime |
|---|---|---|
| Backend | **Order Service** *(this repo)* | Python 3.12, AWS Lambda + Step Functions |
| Backend | Menu / Restaurant Service | Node.js, container |
| Backend | Delivery Service | Python FastAPI, ECS Fargate |
| Backend | Recommendation agents | Python, container |
| Frontend | Customer / Courier / Restaurant apps | Next.js, TypeScript |

## Order Service — my contribution

Serverless by design: every unit of work is a Lambda handler; sequencing between handlers
is Step Functions, not code.

```mermaid
flowchart LR
  A[HTTP API] --> B[create_order]
  B --> C[SF: order-creation]
  C --> D[validate_order]
  D --> E[resolve_delivery_address]
  E --> F[create_order_step]
  F --> G[create_payment_session]
  G --> H[PayPal approval link]
  H -. webhook .-> I[paypal_webhook]
  I --> J[SF: payment-confirmation]
  J --> K[verify_payment]
  K --> L[mark_payment_result]
  L --> M[publish_order_event]
  M --> N[EventBridge order.paid / order.payment_failed]
```

**Order creation flow** — `validate_order` (cart against the Menu Service) →
`resolve_delivery_address` (create-or-verify) → `create_order_step` (price snapshot,
subtotal, persistence of order + items + first status history entry) →
`create_payment_session` (PayPal approval link).

**Payment confirmation flow** — `paypal_webhook` (signature verified first) →
`verify_payment` (reconcile provider order against stored session) →
`mark_payment_result` (idempotent PAID / FAILED) → `publish_order_event` (domain events
to EventBridge for delivery, notification and analytics services).

### Engineering highlights

- **Clean layering** — thin Lambda handlers; business logic in feature modules split into
  `api`, `model`, `service`, `repository`, `validation`, `client`.
- **Explicit persistence** — SQLAlchemy Core with an idempotent upsert of order, items and
  status history; deliberately migrated off a vendor SDK to plain SQL for control and testability.
- **Configuration vs secrets** — one entry point resolves config from AWS Secrets Manager
  first and the environment second. Credentials never reach env vars, logs or CI output;
  only the secret ARN is passed around.
- **Validation at the boundary** — Pydantic v2 schemas on every Lambda input, with a
  structured `AppError` carrying HTTP status, error code and message.
- **Idempotency by design** — payment transitions and status history writes tolerate the
  retries that Step Functions and webhooks inevitably produce.
- **Infrastructure as code** — both state machines are versioned ASL definitions rendered
  with real Lambda ARNs at deploy time.

## Repository layout

```text
src/
  lambdas/     one folder per Lambda entry point
  modules/     feature modules: orders, payments, menu, events, orchestration
  shared/      config, db, errors, http, aws clients, utils
orchestration/ Step Functions ASL definitions
scripts/       local invoke and Lambda packaging
tests/         pytest unit tests and event fixtures
docs/          documentation and defense materials
```

See [`docs/`](docs/) for the full documentation index.

## Local development

```bash
python -m venv .venv
.venv/Scripts/activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
python scripts/invoke_local.py get_order_by_id tests/fixtures/events/get-order-by-id.json
```

## Tests and quality

```bash
pytest -q
ruff format src scripts
ruff check src scripts
```

The suite runs offline in seconds — AWS calls are mocked.

## CI/CD

GitHub Actions packages every Lambda plus a shared dependency layer, assumes an AWS role
through OIDC (no long-lived keys), renders both state machine definitions with the
deployed Lambda ARNs, and wires HTTP API routes and invoke permissions. The workflow is
manual-only: the AWS environment was decommissioned after the MVP demo to avoid running
costs and can be recreated on demand from this repository.

## Tech stack

**Python 3.12 · AWS Lambda · Step Functions · API Gateway · EventBridge · Secrets Manager ·
PostgreSQL · SQLAlchemy Core · Pydantic v2 · PayPal REST API · pytest · ruff · GitHub Actions**

## Project status

The MVP was delivered and demonstrated end to end; the AWS environment was then
intentionally decommissioned. Known gaps (documented in
[`docs/PROJECT_DOCUMENTATION.md`](docs/PROJECT_DOCUMENTATION.md)): no API authorizer yet,
no integration tests against a real database, cancellation and order status endpoints are
stubs, and there are no CloudWatch alarms on failed executions.

## Documentation

- [Documentation index](docs/) — architecture, flows, data model, configuration, deployment, testing
- [Project documentation](docs/PROJECT_DOCUMENTATION.md) — the full technical reference
- [Flow explained](docs/FLOW-EXPLAINED.md) — step-by-step walkthrough of both state machines
- [OpenAPI spec](docs/openapi.yaml) — machine-readable API contract
- [Defense materials](docs/defense/) — presentation outline, slides (RU/HE/EN), QA prep
