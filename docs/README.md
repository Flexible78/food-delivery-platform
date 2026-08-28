# Documentation

Technical reference for the Food Delivery Platform and, in detail, for the Order Service.
Written to be readable by an engineer who has never seen the project.

## Index

| Document | What it covers |
|---|---|
| [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) | The full reference: context, Order Service architecture, both flows, data model, configuration & secrets, error handling, deployment, testing, status and roadmap |
| [FLOW-EXPLAINED.md](FLOW-EXPLAINED.md) | Step-by-step walkthrough of the order-creation and payment-confirmation state machines |
| [openapi.yaml](openapi.yaml) | Machine-readable OpenAPI specification of the HTTP API |
| [deployment.md](deployment.md) | How the GitHub Actions pipeline deploys Lambdas, layers, state machines and the HTTP API |
| [payment-e2e-runbook.md](payment-e2e-runbook.md) | End-to-end payment verification runbook |
| [defense/](defense/) | Interview / defense materials: presentation outline, slides (RU/HE/EN), QA prep, diagrams |

## Suggested reading order

1. **README.md** (repo root) — what the platform is and what the Order Service does
2. **PROJECT_DOCUMENTATION.md** — the complete technical story
3. **FLOW-EXPLAINED.md** — deep dive into the two state machine flows
4. **src/README.md** — where the code lives and how it is layered
5. **tests/README.md** — how the suite is organised and run
