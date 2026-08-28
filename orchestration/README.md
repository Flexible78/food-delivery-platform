# Orchestration — Step Functions definitions

Versioned Amazon States Language (ASL) definitions of the two state machines that drive
the Order Service. Sequencing between Lambda handlers is orchestrated here, not in code.

| File | State machine | Flow |
|---|---|---|
| [order-creation-state-machine.asl.json](order-creation-state-machine.asl.json) | `order-creation` | `validate_order` → `resolve_delivery_address` → `create_order_step` → `create_payment_session` |
| [payment-confirmation-state-machine.asl.json](payment-confirmation-state-machine.asl.json) | `payment-confirmation` | `verify_payment` → `mark_payment_result` → `publish_order_event` |

At deploy time the workflow renders both definitions, replacing Lambda ARN placeholders
with the real deployed functions (see [`docs/deployment.md`](../docs/deployment.md)).

The Mermaid versions of these flows live in
[`docs/defense/diagrams/`](../docs/defense/diagrams/).
