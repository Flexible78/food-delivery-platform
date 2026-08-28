# Scripts

Development and operational helpers for the Order Service.

| Script | Purpose |
|---|---|
| [invoke_local.py](invoke_local.py) | Run a Lambda handler locally with a fixture event: `python scripts/invoke_local.py get_order_by_id tests/fixtures/events/get-order-by-id.json` |
| [package_lambdas.py](package_lambdas.py) | Package every Lambda plus the shared dependency layer for deployment (used by CI) |
| [check_secrets.py](check_secrets.py) | Verify that no credentials leaked into the repo / env — a CI guardrail |
| [order_items_rpc.sql](order_items_rpc.sql) | Reference SQL for the order/items persistence operations |

All scripts are plain Python 3.12 with no additional dependencies beyond the project's
`requirements.txt`.
