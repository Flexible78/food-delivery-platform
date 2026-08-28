# Project documentation - Food Delivery Platform

Technical reference for the platform and, in detail, for the Order Service.
Written to be readable by an engineer who has never seen the project.

---

## 1. Context

A food ordering and delivery product with three user roles: customer, courier and restaurant.
Each role has its own web frontend. Behind them sit four backend services, each owning its own
data and deployed independently.

| Service | Responsibility | Runtime |
|---|---|---|
| Order Service | Order lifecycle, payments, order events | AWS Lambda plus Step Functions |
| Menu / Restaurant Service | Menu items, prices, restaurant data | Node.js in a container |
| Delivery Service | Courier assignment, GPS, delivery stages, ETA | Python FastAPI on ECS Fargate |
| Recommendation agents | Recommendations backend | Python in a container |

Communication: synchronous HTTP for request and response, EventBridge and SNS or SQS for
asynchronous domain events. No service reads another database directly.

---

## 2. Order Service architecture

Serverless by design. Every unit of work is a Lambda handler; sequencing between handlers is
Step Functions, not code.

### Lambda handlers

| Handler | Trigger | Responsibility |
|---|---|---|
| create_order | API Gateway POST | Accepts the request and starts the order state machine |
| validate_order | Step Functions | Validates the cart against the Menu Service |
| resolve_delivery_address | Step Functions | Create or verify the delivery address |
| create_order_step | Step Functions | Persists order, items and first status history entry |
| create_payment_session | Step Functions | Creates the PayPal payment session |
| paypal_webhook | API Gateway POST | Verifies the PayPal signature and starts the payment state machine |
| verify_payment | Step Functions | Reconciles the provider payment with the stored session |
| mark_payment_result | Step Functions | Idempotent transition to PAID or FAILED |
| publish_order_event | Step Functions | Publishes the domain event to EventBridge |
| get_customer_orders | API Gateway GET | Returns the orders of a customer |
| get_order_by_id | API Gateway GET | Returns one order |

### Internal layering

Feature modules under src/modules are split by layer, and the direction of dependency is
always inward: handler to service to repository.

```text
api          request and response DTOs plus mappers
model        dataclasses describing the domain
service      business logic and orchestration inside one service
repository   SQLAlchemy Core data access
validation   cart validation rules
client       HTTP clients to other services such as Menu and PayPal
```

Shared infrastructure under src/shared holds configuration, database engine, error types,
HTTP response helpers and AWS clients.

---

## 3. Order creation flow

1. POST /api/v1/orders reaches create_order, which starts the state machine.
2. validate_order calls the Menu Service. If the cart is invalid the flow stops with a business error rather than an exception.
3. resolve_delivery_address either creates a new address or verifies an existing address id.
4. create_order_step snapshots item names and prices, computes line totals and subtotal, writes the order with status PENDING_PAYMENT and the first status history record.
5. create_payment_session creates the PayPal session and returns the approval link.

Price snapshotting is deliberate: an order must always show the price the customer agreed to,
independent of later menu changes.

## 4. Payment confirmation flow

1. PayPal posts to the webhook. The signature is verified before the body is trusted.
2. verify_payment loads the stored payment session by provider reference and compares status, amount and currency using decimal arithmetic.
3. mark_payment_result writes PAID or FAILED. Repeated calls return ALREADY_PAID or ALREADY_FAILED instead of writing twice.
4. publish_order_event emits order.paid or order.payment_failed to EventBridge, which downstream services consume.

---

## 5. Data model

| Table | Purpose |
|---|---|
| orders | One row per order: customer, venue, delivery address id, status, subtotal, currency |
| order_items | Snapshot of purchased items with name, price, quantity and line total |
| order_status_history | Append only audit trail of status transitions |
| addresses | Delivery addresses referenced by orders |
| payments | Payment sessions and provider references |

Writes go through one idempotent operation: upsert the order, replace its items, insert the
status history row only when an equivalent row does not already exist.

---

## 6. Configuration and secrets

One entry point resolves configuration. Order of resolution: the AWS Secrets Manager service
secret first, the process environment second.

- Secrets Manager holds credentials only: database user and password, PayPal client id and secret, webhook id.
- The environment holds non secret resource names such as the event bus name and state machine ARNs, which are protected by IAM rather than by secrecy.
- Two bootstrap variables must be environment based by necessity: the secret ARN and the region.
- Missing mandatory configuration raises a structured error with HTTP status 500 and code CONFIGURATION_ERROR.

Consequence: no credential ever appears in a Lambda environment variable, a log line or CI output.

---

## 7. Error handling

A single application error type carries HTTP status, a stable error code and a message.
Validation failures at the Lambda boundary become status 400 with code INVALID_EVENT.
Menu Service rejections become 422 CART_VALIDATION_FAILED, while transport failures become
502 MENU_SERVICE_ERROR. The distinction matters: one is the fault of the request, the other
is the fault of a dependency, and only the second should be retried.

---

## 8. Deployment

GitHub Actions performs the whole deployment:

1. Validates both state machine definitions as JSON.
2. Authenticates to AWS through OIDC role assumption, so no long lived keys exist in GitHub.
3. Packages each Lambda and publishes a shared dependency layer.
4. Creates or updates every function, waiting for each update to become active before changing its configuration.
5. Renders both state machine definitions, replacing placeholders with the real Lambda ARNs.
6. Creates or updates the HTTP API, its routes, integrations, CORS and invoke permissions.

---

## 9. Testing

Unit tests with pytest cover handler behaviour, Pydantic schemas and the structure of both
state machine definitions. AWS calls are mocked, so the suite runs offline in seconds.
Linting and formatting use ruff.

---

## 10. Current status and roadmap

The MVP ran end to end. The AWS environment was then decommissioned to remove running costs,
and the deployment workflow was switched to manual so that a push cannot recreate paid resources.

Known gaps, in priority order:

1. No authorizer on the API routes. JWT validation belongs at the gateway.
2. No integration tests against a real database.
3. No alarms on failed executions and no dead letter queue on the webhook path.
4. Order state transition rules are not yet centralised in a state machine module.
5. Cancellation and order status endpoints are still stubs.
