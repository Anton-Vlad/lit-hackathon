# Agentic E-Commerce — Architecture

## High-Level Diagram

```
User Input (natural language prompt)
        │
        ▼
┌───────────────────┐
│   Orchestrator    │  ← Claude LLM
│   (AI Agent)      │    Plans and calls tools in sequence
└───────┬───────────┘
        │ calls tools
        ▼
┌───────────────────────────────────────┐
│              Tool Layer               │
│  ┌──────────────┐  ┌───────────────┐  │
│  │ search_      │  │  add_to_cart  │  │
│  │ products()   │  │  checkout()   │  │
│  └──────────────┘  └───────────────┘  │
│  ┌──────────────┐  ┌───────────────┐  │
│  │ get_product_ │  │  confirm_     │  │
│  │ details()    │  │  gate()       │  │
│  └──────────────┘  └───────────────┘  │
└───────────────────────────────────────┘
        │
        ▼
   External APIs
(Amazon, eBay, retailer APIs, etc.)
```

---

## Components

### 1. Orchestrator (Agent Brain)
- Powered by Claude via the Anthropic API
- Receives the user's natural language message
- Decides which tools to call and in what order
- Maintains conversation history for multi-turn context
- Never executes a purchase without passing through the confirmation gate

### 2. Tool Layer

| Tool                  | Description                                               |
|-----------------------|-----------------------------------------------------------|
| `search_products`     | Takes a query + filters, returns a list of products       |
| `get_product_details` | Fetches full details for a specific product ID            |
| `add_to_cart`         | Adds a product to a session cart                          |
| `checkout`            | Executes the purchase (only after user confirmation)      |
| `confirm_gate`        | Presents a summary and waits for explicit user approval   |

### 3. Interface Layer
- **MVP:** CLI — a terminal readline loop
- User types prompts, agent responds in the same terminal
- Future: local desktop app or web UI

### 4. External APIs
- Product search and data: RapidAPI (Amazon/eBay scrapers) or official retailer APIs
- Payment/checkout: Stripe API (see dedicated section below)

### 5. State / Session
- Conversation history held in memory for the duration of a session
- Cart state managed per session
- No persistent storage required for MVP

---

## Payment Architecture — Stripe

### Why Stripe

Stripe is the right fit for this project for three reasons:

1. **We never touch raw card data.** Stripe tokenizes card details client-side, so the agent only ever holds a `customer_id` and a `payment_method_id` — never a card number, CVV, or expiry. This keeps the project PCI-compliant by design.
2. **Saved payment methods.** Stripe's Customer object lets us store a card once and reuse it across sessions with a single token. The agent calls `charge_saved_card(amount, currency)` and Stripe handles the rest.
3. **Test mode.** Stripe provides a full sandbox with test card numbers. The entire purchase flow can be built and validated without real money changing hands.

---

### Stripe Concepts Used

| Stripe Object      | Role in this project                                              |
|--------------------|-------------------------------------------------------------------|
| `Customer`         | Represents the user. Created once, stored locally by ID.         |
| `PaymentMethod`    | Tokenized card attached to the Customer.                          |
| `PaymentIntent`    | A single charge attempt for a specific amount.                    |
| `SetupIntent`      | Used to save a card without charging it (first-time setup).       |

---

### Card Setup Flow (First Time)

This runs once before any shopping session. The user's card is saved as a Stripe token.

```
1. CLI prompts: "No card on file. Enter card details to save for purchases."
2. User enters: card number, expiry, CVV
3. App calls Stripe SetupIntent API → card is tokenized by Stripe
4. Stripe returns: customer_id + payment_method_id
5. App saves both to local .env / credentials file (never the raw card)
6. Future sessions skip this step entirely
```

The raw card number is sent **directly to Stripe's API over HTTPS** and never stored or logged locally.

---

### Purchase Flow (Every Session)

Once a card is on file, the `checkout` tool uses the stored token to charge.

```
1. Agent calls checkout(product_name, amount, currency)
2. Tool reads customer_id + payment_method_id from local credentials
3. Tool calls Stripe: PaymentIntent.create(amount, currency, customer, payment_method)
4. Tool calls Stripe: PaymentIntent.confirm()
5. Stripe processes the charge
6. Tool returns: success / failure + charge ID
7. Agent reports result to user: "Payment of $47.99 confirmed. Charge ID: ch_xxx"
```

---

### Stripe Payment Flow Diagram

```
User confirms purchase
        │
        ▼
┌───────────────────┐
│  checkout() tool  │
│  (src/tools/      │
│   checkout.py)    │
└───────┬───────────┘
        │ reads
        ▼
┌───────────────────┐        ┌──────────────────────────┐
│  Local Creds      │        │        Stripe API         │
│  .env:            │──────► │                          │
│  customer_id      │        │  1. PaymentIntent.create │
│  payment_method_id│        │  2. PaymentIntent.confirm│
└───────────────────┘        │  3. Returns: charge ID   │
                             └──────────────────────────┘
                                        │
                                        ▼
                              charge_id returned to agent
                              Agent reports success to user
```

---

### Credential Storage (MVP)

For the MVP, credentials are stored in a local `.env` file. This is acceptable for a local-only tool.

```
# .env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_CUSTOMER_ID=cus_...
STRIPE_PAYMENT_METHOD_ID=pm_...
```

The `checkout` tool loads these at runtime via environment variables. The `.env` file is never committed to source control (`.gitignore`).

> **Security note:** This is appropriate for a local MVP only. A production system would use a secrets manager and server-side storage.

---

### Updated Tool Table

| Tool                    | Description                                                        |
|-------------------------|--------------------------------------------------------------------|
| `search_products`       | Takes a query + filters, returns a list of products                |
| `get_product_details`   | Fetches full details for a specific product ID                     |
| `add_to_cart`           | Adds a product to a session cart                                   |
| `checkout`              | Creates and confirms a Stripe PaymentIntent using stored card      |
| `confirm_gate`          | Presents order summary and waits for explicit user approval        |
| `setup_payment_method`  | One-time flow: collects card, creates Stripe Customer + saves IDs  |

---

## Conversation State Machine

```
IDLE
  │
  │ user sends prompt
  ▼
SEARCHING
  │
  │ tool returns results
  ▼
PRESENTING OPTIONS
  │
  │ user selects / refines
  ├──────────────────────► SEARCHING  (loop back on refinement)
  │
  │ user says "buy X"
  ▼
CONFIRMING
  │
  │ user says "yes"
  ▼
PURCHASING
  │
  │ order confirmed
  ▼
DONE
```

---

## Key Design Decisions

### Human-in-the-Loop is Mandatory
The confirmation gate is not optional. No purchase is executed without explicit user approval.
This is a hard architectural constraint, not a feature to be toggled.

### Agent Does Not Decide What to Buy
The agent's role is to **fetch and present** options based on user constraints.
It ranks results by relevance and price, but the final selection belongs to the user.

### Tools Are Stateless, Agent Is Stateful
Each tool call is independent and side-effect-free (except `checkout`).
The agent holds all state: conversation history, current cart, selected product.

### Minimal MVP Footprint
Phase 1 targets a single retailer and a single purchase per session.
No database, no user accounts, no persistent history — just the core loop.

---

## File Structure (Planned)

```
agentic-ecommerce/
├── PLAN.md
├── ARCHITECTURE.md
├── .env                  # API keys and credentials (never committed)
├── .env.example          # Template with required variable names (committed)
├── .gitignore
├── src/
│   ├── agent.py          # Orchestrator — conversation loop + Claude API calls
│   ├── tools/
│   │   ├── search.py     # search_products tool
│   │   ├── details.py    # get_product_details tool
│   │   └── checkout.py   # add_to_cart + Stripe checkout tools
│   ├── payments/
│   │   └── stripe_setup.py  # One-time card setup: creates Stripe Customer + PaymentMethod
│   └── interface/
│       └── cli.py        # Terminal readline loop
├── tests/
└── requirements.txt
```
