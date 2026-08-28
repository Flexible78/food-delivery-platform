# 🍕 Order Service — what it is and how it works

> A document for people who do NOT code but want to understand what happens inside.
> No code. Only real-world analogies and plain words.

---

## 📊 Visual overview of the full flow (at a glance)

> 🧭 **How to read this diagram:**
> 1. Scan **top-to-bottom** along the **bold `==>` arrows** — that is the happy path of an order.
> 2. 🟡 **Yellow blocks with dashed borders** are things that are **planned** (stubs, future work).
> 3. Dashed side arrows (`.->`) show where the recipe talks to external systems: for prices — the Menu Service, for data — the Supabase database.
> 4. **The large central frame** is the **"recipe" (Step Functions)** that drives an order through steps in strict order.
> 5. 🔴 **Red block** — stop with an error.
> 🟢 **Green block** — everything went through successfully.

```mermaid
flowchart TD
    %% Node styles
    classDef mainFlow fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef future fill:#fff3cd,stroke:#ffc107,stroke-width:2px,stroke-dasharray:5 5;
    classDef failNode fill:#f8d7da,stroke:#dc3545,stroke-width:2px;
    classDef dbNode fill:#e2e3e5,stroke:#6c757d,stroke-width:2px;

    %% Nodes outside the recipe
    Client[🧑‍💻 Client<br/>App / Web]
    APIGW[🚪 API Gateway<br/>Service door]
    LambdaCreate[👨‍🍳 Order intake<br/>create_order]:::future

    Client -->|"tap «Order»"| APIGW
    APIGW ==>|"HTTP POST"| LambdaCreate

    %% Step Functions grouping
    subgraph SF ["📋 Step-by-step order recipe (Step Functions)"]
        direction TB

        StepValidate["🥬 1. Validate cart<br/>✅ Done"]:::mainFlow
        Choice{"🚦 Everything available?"}
        FailCart["❌ Error: Cart rejected<br/>🚫 END"]:::failNode
        StepAddress["📍 2. Prepare address<br/>✅ Done"]:::mainFlow
        StepCreate["📦 3. Create order<br/>✅ Done"]:::mainFlow
        StepPayment["💳 4. Payment request<br/>⏳ Planned"]:::future

        StepValidate ==> Choice
        Choice ==>|"Yes, valid=true"| StepAddress
        Choice -->|"No"| FailCart
        StepAddress ==> StepCreate
        StepCreate ==> StepPayment
    end

    EndSuccess(["🎉 Order saved:<br/>PENDING_PAYMENT"]):::mainFlow
    StepPayment ==> EndSuccess

    LambdaCreate -.->|"IN THE FUTURE:<br/>will start the recipe"| StepValidate

    %% External dependencies
    MenuAPI[["📜 Menu Service<br/>External service"]]
    Database[("🗄️ Database<br/>Supabase")]:::dbNode

    %% Interaction (dashed)
    StepValidate -.->|"HTTP: asks for prices"| MenuAPI
    StepAddress -.->|"SQL: finds / creates<br/>in addresses"| Database
    StepCreate -.->|"RPC: writes to 3 tables<br/>orders, items, history"| Database
```

> 💡 This diagram **renders automatically on GitHub** (and in any Mermaid viewer). If you open the document in a Markdown editor without Mermaid support — you'll just see a code block, and that's fine.

---

## 0. What is all this anyway?

**Order Service** is the "brain" of a food delivery service. Every customer order lives
here from the moment of "I want pizza" to "the courier delivered, thanks".

Think of a regular delivery restaurant. It has:

- 📞 **a manager** — answers the phone and takes the order;
- 👨‍🍳 **a cook** — prepares the food;
- 💰 **a cashier** — handles the money;
- 🛵 **a courier** — delivers;
- 🗄️ **a card catalogue** — where all orders and addresses are recorded.

In our case, instead of people, small programs — "workers" — do the job, and instead of a
card catalogue we have a cloud database. Order Service is exactly that "virtual kitchen".

---

## 1. 🗣️ The main characters — glossary of terms

So we don't trip up later, here's a table: the engineer says "Lambda", we say "worker".

| Technical term | Plain-language explanation | Real-world analogy |
|---|---|---|
| **AWS Lambda** | A small worker-program. A command arrives — the Lambda does its job and leaves. It sleeps until it's called. | A waiter: stands in the corner until a new customer arrives. |
| **Step Functions** | The instruction/recipe by which several Lambdas work one after another. If one step fails, the recipe halts. | A dish recipe in the kitchen: "step 1 — chop, step 2 — fry, step 3 — serve". |
| **API Gateway** | The door through which clients (website, app) knock on our service. | The restaurant's front door. |
| **Lambda handler** | The specific code that runs when a Lambda "wakes up". This is what the worker does during its shift. | What exactly the waiter does when he is called over. |
| **SNS (Simple Notification Service)** | A loudspeaker in the kitchen. Shouts news to everyone who is subscribed. | The dispatcher's radio: to all stations — "order ready!". |
| **SQS (Simple Queue Service)** | A mailbox where messages are stored to be read later. Guarantees no message is lost. | The postal "Inbox". |
| **AWS Secrets Manager** | A safe where passwords and keys are stored. We open it when we need to connect to a database or an external service. | The key safe in the supply closet. |
| **SERVICE_SECRET_ARN** | The safe's number in the cloud. The key itself is inside the safe — nobody sees it. | The safe's address, but not the code to open it. |
| **Supabase / Postgres** | The database — our "fridge" with paper cards. | The card catalogue in the restaurant basement. |
| **DB (database)** | A big electronic spreadsheet where all orders are stored. | The same cards, but inside a computer. |
| **Table** | One type of card. For example, the "order card" or the "address card". | Cards of one color for one type of record. |
| **PostgREST / Resource embedding** | A clever way to fetch an order plus its items plus its history in a single request. | Asking "Give me order №5 along with all its dishes and the waiter's notes". |
| **dataclass / DTO** | A card template. What must be present: "order", "customer name", "address"... | A form blank: name, address, phone. |
| **Pydantic** | A guard at the entrance. It checks that the form is filled correctly and doesn't let nonsense through. | The ticket inspector at the gate — no ticket, no entry. |
| **idempotent** | A property: you can run the action many times and the result stays the same. | An idempotent recipe: baked a pizza → took it out → baked again → still one pizza. |
| **RPC (Remote Procedure Call)** | A way to go to the database and ask it to run a piece of code on its side. | Passing a note through the window: "take all cards from drawer X and do this". |
| **ON CONFLICT** | "If such a record already exists — update it, don't complain." | Stamping a document a second time — the stamp just refreshes. |
| **JSONB** | JSON data inside the database. Convenient for storing lists and nested things. | A box that holds other boxes inside. |
| **Snapshot** | A "photo" of the data at purchase time. Price and name are fixed — even if they change in the menu later. | Writing "pizza 45 NIS" on the receipt. If the pizza costs 50 tomorrow, the receipt won't change. |
| **Stub** | Code that isn't written yet. Right now it answers "not ready". | A "Closed" sign in the shop window — work is still going on inside. |
| **cart** | The list of dishes a customer wants to order. | A supermarket basket. |
| **subtotal** | The sum of all dish prices, not including delivery. | The price of groceries on the receipt, without delivery cost. |
| **line_total** | The price of one position: price × quantity. | "2 pizzas at 45 = 90 NIS". |
| **status (order status)** | What stage the order is at right now. | Readiness stage: "awaiting payment", "paid", "preparing", "delivered". |
| **delivery_address** | Where to deliver the order. | The address on the pizza box. |
| **JWT / authorizer** | The customer's electronic pass, by which the service understands who is knocking. | An employee badge. |
| **HTTP POST / GET** | A way to "push data" or "ask for data" through the API door. | "Send a letter" (POST) and "read the notice" (GET). |
| **ResultPath** | The path/address in the "recipe" — **where** to put a step's result so the next step can see it. | A sign on the wall saying "chopped vegetables here" — you put the cut ingredients in the right place, and the next cook knows where to find them. |

---

## 2. 🍕 The full order-creation flow (the main story)

This is the scenario from "pressing the button" to "an order recorded".

### Step 0. The customer tapped «Order»

In the mobile app or on the website, the customer tapped «Order delivery». The app
collected the data (what they ordered, the address) and sends a request to us.

### Step 1. 🚪 The door (API Gateway) receives the request

The request arrives at our "door" — **API Gateway**. Behind the door right now is
**Lambda `create_order`**, but it's still a **stub**: it answers
*"Order creation — in development, come back later"* (HTTP code 501).

> 🛠️ In the **future** this Lambda must **start Step Functions** — that is, kick off the
> recipe. The recipe itself (`order-creation-state-machine.asl.json`) currently sits in the
> repository as a **placeholder** (a blueprint); the real state machine lives in AWS (created
> by a deploy). When the recipe starts, its very first step is `ValidateCart` (not
> `create_order` itself). So the chain is: **API Gateway → `create_order` (starts) →
> Step Functions → `ValidateCart` → and onward through the recipe**.

### Step 2. 📋 The recipe (Step Functions) starts

Once `create_order` is finished, the recipe will drive each new order through several
workers one at a time. Here's what's inside the recipe
(`orchestration/order-creation-state-machine.asl.json`):

```
ValidateCart → CartValidChoice → ResolveAddress → CreateOrderStep → ProcessPayment
```

#### 2.1 🥬 ValidateCart — `validate_order`

- Takes from the request the **venue id** and the **cart** (a list of dishes with quantities).
- Calls the **Menu Service** over HTTP (another program that knows all menus):
  *"Hey, do you have pizza `item-001`? How much is it?"*.
- The Menu Service replies with **fresh prices and availability**.
- Returns a result: `valid: true` with the list of dishes and prices, or `valid: false`
  with a message saying what's wrong.

> 🍳 Analogy: before taking the order, the waiter ran to the kitchen and
> checked that everything is in stock. And also copied the current prices
> from the up-to-date menu.

#### 2.2 🚦 CartValidChoice (can we accept it?)

This is an automatic fork inside the recipe:

- If `valid: true` — we move on.
- If `valid: false` — the recipe IMMEDIATELY stops with the error
  `CART_VALIDATION_FAILED` (the order is not accepted).

> 🍳 Analogy: the manager decided: "Order OK — let's run it" or "the customer will
> have to pick different dishes".

#### 2.3 📍 ResolveAddress — `resolve_delivery_address`

This is the step needed to sort out the address BEFORE creating the order. It
has two branches:

- If the customer sent a **new address** (no ID) — the Lambda **creates** a new
  address card in the DB and binds it to the customer.
- If the customer sent an **existing address ID** — the Lambda **checks**:
  - does the address even exist? → otherwise error 404 `ADDRESS_NOT_FOUND`;
  - does the address belong to this exact customer? → otherwise error 403 `ADDRESS_FORBIDDEN`.

The result is placed at the configured spot in the recipe (`ResultPath: $.delivery_address`).

> 🍳 Analogy: the administrator looks in the card catalogue: "Do we already have your
> address, or should we create a new one?" And also checks that nobody can sneak in
> someone else's address.

#### 2.4 📦 CreateOrderStep — `create_order_step`

The key moment: this is where the **order record** in the DB is born.

- On input: the validated cart + the ready address + the customer ID.
- At the gate stands **Pydantic**: it checks that all fields are filled, the formats
  are correct, and the cart is not empty.
- Then the **service** `order_create_service` does the magic:
  1. For each position it takes a **snapshot** — records the name and price "as they are
     right now". Even if the menu price changes tomorrow, the order keeps the old one.
  2. It computes **`line_total`** = price × quantity.
  3. It computes the overall **`subtotal`** = the sum of all `line_total`s.
  4. It creates an `Order` object with status **`PENDING_PAYMENT`** (waiting for payment).
- Then it goes to the DB via **RPC `upsert_order_with_items`** — a single
  transaction that atomically writes (all or nothing) into three tables at once:
  - `orders` — the order itself (id, customer, venue, address, status, subtotal…);
  - `order_items` — the positions (what was ordered);
  - `order_status_history` — "order created, awaiting payment".
- The transaction is **idempotent**: if the same recipe step accidentally runs again —
  nothing breaks, no duplicates appear.
- The Lambda returns the assembled order so the next step can see it.

> 🍳 Analogy: the cook took the recipe, put the ingredients onto the "Order",
> "Order items" and "History: created, awaiting payment" cards. Now it's an official
> restaurant order. If someone accidentally asks to repeat it — you get the same
> result, not two orders.

#### 2.5 💳 ProcessPayment — `process_payment`

⏳ **Half done**: the slot in the ASL recipe is **already reserved** (see the last
step in `order-creation-state-machine.asl.json` — it refers to a Lambda named
`process_payment`), but **the Lambda itself isn't written yet** and isn't added to the
`DEPLOYABLE` list in `scripts/package_lambdas.py`. When it appears — the plan is:

- We go to the **Payment Service** (the payment gateway).
- The customer is shown the payment screen.
- We get a response: `succeeded` or `failed`.
- If success → the status becomes `PAID`.
- If failure → the status becomes `FAILED`, and we record the reason.

> 🍳 Analogy: the cashier processed the payment. If all good — the receipt says "Paid".

---

## 3. 📖 The order-viewing flow (reading)

These are actions the customer does in the app: look at "what I ordered" or
"what's happening with my last order".

### 3.1 GET `/orders?customerId=…` — a customer's list of orders

- The request comes through **API Gateway**.
- Lambda **`get_customer_orders`** pulls the customer ID from the request **by
  priority**: first from `?customerId=...` in the URL, and if not set — from the **sub**
  claim of the **JWT** authorization token (`requestContext.authorizer.claims.sub`).
  This matters for security: you can't just substitute someone else's ID and get
  their orders.
- It goes to the Supabase DB and calls
  `client.table("orders").select("*, order_items(*), order_status_history(*)")` —
  that's **resource embedding**: in one request it fetches the orders,
  the items, and the status history in a single go.
- It returns a JSON array.

> 🍳 Analogy: "Give me all my orders from the last six months with the details."
> And entry is only with a badge (JWT) — otherwise the door stays closed.

### 3.2 GET `/orders/{orderId}` — one order by ID

- Lambda **`get_order_by_id`**.
- It takes the ID from the URL (path parameter).
- It goes to the DB and fetches exactly one order (with all its items and history).
- If not found → error `ORDER_NOT_FOUND` (HTTP 404).

> 🍳 Analogy: "Give me specifically order №5 with all the details."

---

## 4. 🚧 Stubs — what's still NOT done

Some Lambdas still answer with **501 NOT_IMPLEMENTED** — like a "Closed for
renovation" sign.

| Endpoint / Lambda | State | What it does now |
|---|---|---|
| `POST /api/v1/orders` (`create_order`) | Stub | "Order creation — in development." Future: starting Step Functions. |
| `POST /api/v1/orders/{id}/cancel` (`cancel_order`) | Stub | "Cancellation — in development." Future: moving an order to `CANCELLED`. |
| `GET /api/v1/orders/{id}/status` (`get_order_status`) | Stub | "Status — in development." Future: a short response with the status. |
| `process_inbound_event` (SQS consumer) | Stub | Currently **returns 200 OK** with the text "processed N messages", but doesn't actually **parse them**. Future: real processing of inbound events. |

---

## 5. 📨 Inbound events (when neighbors send us mail)

We have **`process_inbound_event`** — a "mailman" that takes messages out of the
**SQS** queue. Neighboring services send us notifications when something happens in
their world.

Right now the mailman just counts messages and returns 200 OK with a number — no real
processing. In the future it will sort them and update order statuses.

The types of messages we expect (documented in the `events/model/` models):

| Message type | From | What it means |
|---|---|---|
| `payment.succeeded` | Payment Service | The customer paid for the order. Status → `PAID`. |
| `payment.failed` | Payment Service | Payment didn't go through (card declined, no funds). Status → `FAILED`. |
| `delivery.courier_assigned` | Delivery Service | A courier picked up the order. |
| `delivery.status_changed` | Delivery Service | The courier arrived / delivered / couldn't deliver. Status → `PICKED_UP` / `DELIVERED` / `FAILED`. |

And outgoing (once `events/publisher/` is finished) will fly `order.*` events to
**SNS**: "order created", "order paid", "order cancelled" — other platform services
are subscribed to them.

> 🍳 Analogy: the neighboring kitchens and the delivery service send us notes: "pizza paid",
> "courier picked it up", "delivered at 18:35". We collect them and update the order
> card on our wall.

---

## 6. 🗄️ Where things are stored (the card catalogue = Postgres/Supabase)

We have **4 main tables** in the DB. Remember them — they're like 4 colors of cards
in the catalogue.

### 6.1 `orders` — the main order card

Each record = **one order**.

Fields (the most important):

- `id` — order UUID;
- `customer_id` — who ordered;
- `venue_id` — which restaurant;
- `delivery_address_id` — a **reference** to the address (in the `addresses` table);
- `status` — the current status;
- `subtotal`, `delivery_fee`, `total` — money;
- `currency` — currency (default ILS / shekels);
- `created_at`, `updated_at` — dates.

### 6.2 `order_items` — the dishes in the order

Each record = **one position** (for example, "Margherita × 2").

- `order_id` — reference to the order;
- `menu_item_id` — the dish's ID;
- `menu_item_name` — the name (**snapshot** — fixed);
- `unit_price`, `quantity`, `line_total` — money and quantity.

### 6.3 `order_status_history` — the change history

Each record = **one status change** (for example, "created → awaiting payment").

- `order_id` — reference;
- `from_status`, `to_status` — which status it was and which it became;
- `created_at` — when;
- `note` — a comment (for example, "card declined").

### 6.4 `addresses` — customer addresses

> 💡 Addresses live in a **separate table** (decision FDS-25), not inside the order card.
> `orders` only stores a **reference** `delivery_address_id` → `addresses`.
> It's like a separate address catalogue on the wall, to which orders are attached
> with a paper clip.

Fields:

- `address_id` — ID;
- `customer_id` — whose address;
- `street`, `city`, `postal_code` — where to deliver;
- `latitude`, `longitude` — coordinates;
- `notes` — comments ("intercom doesn't work, call 5 times");
- `created_at` — when it was created.

> 🍳 Analogy: 4 colors of cards hanging on the wall — orders (blue), items
> (white, pinned to the blue ones), history (yellow), addresses (green).

### How we write an order to the DB (in one go)

We use the **RPC** `upsert_order_with_items` — a "magic procedure" inside the DB.
In a single call it:

1. **Creates or updates** a card in `orders` (`ON CONFLICT` → update).
2. **Deletes the old** items in `order_items` and **inserts new ones**
   (delete-then-insert).
3. **Adds a record** to `order_status_history` only if it isn't there yet
   (with a `NOT EXISTS` guard so no duplicate is created).

All of this is **atomic** — either everything happens or nothing changes.
Thanks to this, it's safe to re-run a recipe step if something hiccups.

> 🍳 Analogy: one "record order" operation = take a new blue card, attach the
> white ones, hang up the yellow ones. If anything is off — we write nothing.

---

## 7. 🔐 Where the passwords live (Secrets Manager)

The database and other services require keys and passwords. We **never** write them
into code. We use **AWS Secrets Manager** — a "safe in the cloud".

How it works:

1. In **GitHub Secrets** only the safe's **ARN** (its address) is stored. Not the
   password itself.
2. When a Lambda starts, it takes the ARN from the environment variable
   `SERVICE_SECRET_ARN`.
3. Our program `src/shared/config/secrets.py` **once** during the Lambda
   container's lifetime (on each **"warm start"** — while the container hasn't
   "fallen asleep") opens the safe and puts the keys into memory (a cache). If the
   container sleeps and wakes again — the safe is opened again.
4. Locally (when developing on your own machine) the ARN isn't set → regular
   environment variables are used (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`).

What you **must never** do:

- ❌ Write keys directly into code.
- ❌ Write keys into logs.
- ❌ Commit keys to git.
- ❌ Pass the secret's value into the Lambda's ENV.

> 🍳 Analogy: the safe's keys hang on the boss's wall; the code to the safe door is
> held by just one person. The waiters only know the safe's number plate — not
> what's inside.

---

## 8. 💻 How to run locally (without AWS)

If you want to try the system by hand on your own computer:

### Install dependencies

```sh
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Mac / Linux
pip install -r requirements.txt
```

### Run one Lambda manually

```sh
# a customer's list of orders
python scripts/invoke_local.py get_customer_orders tests/fixtures/events/get-customer-orders.json
# a specific order
python scripts/invoke_local.py get_order_by_id tests/fixtures/events/get-order-by-id.json
# the order-creation step
python scripts/invoke_local.py create_order_step tests/fixtures/events/create-order-step.json
```

`scripts/invoke_local.py` loads a Lambda and feeds it a JSON event from the
`tests/fixtures/events/` folder as if it were a real request.

### Check code style

```sh
ruff format src scripts
ruff check --fix src scripts
ruff check src scripts
```

### Package the Lambda for AWS

```sh
python scripts/package_lambdas.py
```

This creates a `build/` folder with three `.zip` files — `validate_order.zip`,
`resolve_delivery_address.zip`, `create_order_step.zip`. You can upload them by hand
to AWS Lambda, or the deploy script does it for you.

---

## 9. 🚀 How all of this gets into AWS (deploy)

When a developer pushes code to the `main` branch (or presses the "Run workflow"
button in GitHub), the **GitHub Actions workflow**
`.github/workflows/deploy-step-functions.yml` runs. It does 6 steps:

1. ✅ **Validates the recipe** — reads the `order-creation-state-machine.asl.json` file
   and makes sure it's valid JSON.
2. 📦 **Packages the Lambdas** — runs `scripts/package_lambdas.py` creating three `.zip`
   files.
3. 🚀 **Creates / updates Lambdas** in AWS for each of the three functions
   (`validate_order`, `resolve_delivery_address`, `create_order_step`).
   If a function already exists — updates its code. If not — creates it from scratch
   (Python 3.12, 30-second timeout, 256 MB memory).
4. 🔐 **Sets the safe's ARN** — sets the `SERVICE_SECRET_ARN` environment variable for
   each Lambda (only the ARN, **not** the secret's value).
5. 🔄 **Substitutes the real Lambda addresses into the recipe** via `jq`. That is, the
   recipe had `arn:aws:lambda:...:function:validate_order` (a placeholder), and now it
   becomes the real ARN.
6. 📋 **Creates or updates the recipe itself** (the state machine) in AWS Step Functions
   and writes a nice summary in the GitHub Actions report.

### What needs to be configured once (see `docs/deployment.md`)

- **GitHub Secrets**: AWS keys, roles, the safe's ARN.
- **The deployer's IAM policy**: so GitHub has the right to upload code.
- **The Lambda executor's IAM policy**: so a Lambda can read the secret and write logs.

> 🍳 Analogy: "posting the recipe on the wall" — press a button, and the recipe with
> all its workers conveniently arranges itself on the shelves.

---

## 10. 📊 The full flow in one paragraph

> The customer taps «Order» → the request flies into **API Gateway** → lands in
> **Lambda `create_order`** (a stub for now, but soon it will start **Step
> Functions**) → the recipe drives the order through **4 workers**:
> **ValidateCart** → **ResolveAddress** → **CreateOrderStep** →
> **ProcessPayment** (the last one is still planned). At each step a "worker"
> checks the data, computes money, confirms the address, and writes the order to the
> DB. If something is off — the recipe halts with a clear error.
> The customer can at any time go through **GET `/orders`** or **`/orders/{id}`**
> and see their orders. Neighboring services (Payment, Delivery) send us messages
> into **SQS**, and our consumer parses them (for now — counts them). Outwardly we
> publish events via **SNS** — but that's also planned.

---

## 11. 🧩 What's still NOT done (open tasks)

To be honest here's what in the project is still an idea or a stub:

- 🔨 **A real `create_order`** (currently 501). Must start Step Functions.
- 🔨 **A real `cancel_order`** (501). Must change the status to `CANCELLED`.
- 🔨 **A real `get_order_status`** (501).
- 🔨 **The `process_payment` Lambda** — the recipe's last step. The slot in the ASL is
  already reserved, all that's left is to write the Lambda and add it to
  `DEPLOYABLE` in `scripts/package_lambdas.py`.
- 🔨 **`process_inbound_event`** — real parsing of inbound messages.
- 🔨 **A state machine for statuses** — the `src/modules/orders/state_machine/` folder
  is empty. Right now statuses are assigned directly in code, without formal
  transition rules.
- 🔨 **`payments/client/`** — an HTTP client for the Payment Service.
- 🔨 **`events/publisher/`** — publishing our events to SNS.
- 🧪 **Tests** — the `tests/` folder is just starting (there are unit tests for the
  schema and config).

Once all of this is written — the system becomes truly end-to-end: an order from the
button to delivery will be fully traceable.

---

## 12. 🧾 Order-status cheat sheet

| Status | Meaning | When it appears |
|---|---|---|
| `CREATED` | "Just created", the default starting value. | This is the default in the `Order` dataclass; in the DB it may appear if the status isn't filled in. Rarely used. |
| `PENDING_PAYMENT` | Written to the DB, awaiting payment. | Right after `CreateOrderStep`. |
| `PAID` | The customer paid. | When `process_payment` is finished. |
| `READY` | The courier can pick it up. | Exists in the `OrderStatus` enum, but Order Service **never sets it itself** — that's part of the restaurant side, not ours. |
| `PICKED_UP` | The courier picked it up and is delivering. | From the `delivery.status_changed` event. |
| `DELIVERED` | The customer received it. | From the `delivery.status_changed` event. |
| `CANCELLED` | Cancelled (by the customer, the restaurant, or because of a payment error). | From a payment event or from `cancel_order`. |
| `FAILED` | Something went wrong (payment, delivery). | Event processing. |

> 🍳 Analogy: a restaurant receipt goes through stages — *"new" → "awaiting payment" →
> "paid" → "preparing" → "with the courier" → "delivered"*.

---

## 13. ❓ Frequently asked questions

### What happens if the cart fails validation in the Menu Service?

`validate_order` returns `valid: false` → the recipe stops at the
`CartInvalidFail` step with the error `CART_VALIDATION_FAILED`. The order isn't written.

### What happens if the address isn't the customer's?

`resolve_delivery_address` checks — if the address ID belongs to a **different**
customer it returns the error `ADDRESS_FORBIDDEN` (HTTP 403). Or, if such an
address doesn't exist at all — `ADDRESS_NOT_FOUND` (HTTP 404).

### What happens if the `CreateOrderStep` step runs twice?

Nothing bad. The `upsert_order_with_items` RPC is **idempotent** — it
rewrites the same data without duplicates. The status history gets a
`NOT EXISTS` guard.

### Where's the money? (`total` vs `delivery_fee`)

Right now `delivery_fee = 0` and `total = subtotal` (a stub). Once delivery-cost
calculation is written, `total = subtotal + delivery_fee`.

### And who computes the `delivery_fee`?

For now — nobody. It's a future task (see `state_machine/`).

### Where's the courier part?

Courier logic belongs to the **Delivery Service** — a separate program.
We only listen to its events (`delivery.courier_assigned`,
`delivery.status_changed`) and update the status.

### Does the restaurant prepare the food itself?

Yes, restaurants are a separate world with their own interface for cooks. The
`Preparing` / `Ready` stages are handled on the restaurant's side; we don't store them.

---

## 14. 🧠 Final cheat sheet: who talks to whom

```
Client (site / app)
        ↓  HTTP request
   API Gateway (door)
        ↓
   Lambda handlers (workers)
        ├─ validate_order       ──HTTP──▶  Menu Service
        ├─ resolve_delivery_address  ──SQL──▶  Supabase (addresses)
        ├─ create_order_step    ──SQL──▶  Supabase (orders+items+history)
        ├─ get_customer_orders  ──SQL──▶  Supabase (orders)
        ├─ get_order_by_id      ──SQL──▶  Supabase (orders)
        ├─ cancel_order         (stub)
        ├─ get_order_status     (stub)
        └─ process_inbound_event ──SQS──▶ ... (stub for now)

   Step Functions (recipe) — orchestrates the first three Lambdas into a chain.

   SNS (loudspeaker)          ──▶ other services learn about our orders
   SQS (mailbox)              ◀── other services send us events
   Secrets Manager            ◀── Lambda takes the DB keys from it
   Supabase (Postgres)        ──▶ our "fridge" with the cards
```

---

**Done.** If after reading something is still unclear — imagine that Order Service is a
small restaurant with one cook (Lambda), one manager (Step Functions), and a large card
catalogue (Supabase). The recipe is written in
`orchestration/order-creation-state-machine.asl.json`, the cards hang in Supabase, and
the passwords are in the AWS Secrets Manager safe.