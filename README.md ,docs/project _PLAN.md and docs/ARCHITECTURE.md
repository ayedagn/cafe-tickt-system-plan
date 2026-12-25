Absolutely. I'll prepare all five complete files first, so you can copy and paste them into GitHub.

One important clarification: these are Markdown documentation files (`.md`), not executable program code. Each one has its own filename and location in the repository.

Do not paste all five into one GitHub file. Create five separate files using the exact filenames below.

Your repository structure will look like this:

```text
cafe-tickt-system-plan/
│
├── README.md
│
└── docs/
    ├── PROJECT_PLAN.md
    ├── ARCHITECTURE.md
    ├── DATA_MODEL_AND_API.md
    └── SECURITY_OPERATIONS.md
```

### File 1 — `README.md`

In the filename box on your current GitHub screen, enter `README.md`. Paste this entire content into the editor:

````markdown
# Cafe Ticket System

A practical, modular point-of-sale and kitchen ticketing platform for cafés, coffee shops, and small restaurants. The system coordinates front-of-house ordering, table service, payment recording, kitchen preparation, and operational reporting.

> **Repository status:** planning and architecture documentation. This repository intentionally starts with specifications, not a deployed application.

## Product goals

- Capture dine-in, takeaway, and delivery orders quickly.
- Route order items to the correct preparation station.
- Give kitchen staff a live Kitchen Display System (KDS).
- Track tables, tabs, ticket progress, and order history.
- Support split payments, discounts, voids, and refunds with audit trails.
- Provide sales, cashier, product, and shift reports.
- Work well on phones and tablets, with graceful recovery from temporary network loss.

## Proposed technology

| Layer | Proposed choice |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript |
| UI | Tailwind CSS, accessible component primitives |
| Backend | Next.js route handlers initially; extract services if scale requires |
| Database | PostgreSQL |
| ORM / migrations | Prisma |
| Authentication | Secure server-side sessions; role-based access control |
| Realtime | WebSocket/SSE abstraction; polling fallback |
| Testing | Vitest, React Testing Library, Playwright |
| Hosting | Vercel or another Node-compatible host; managed PostgreSQL |
| Observability | Structured logs, error monitoring, health checks |

The choices are recommendations, not existing implementation facts. Confirm hosting, payment provider, printer model, and tax rules before implementation.

## Core workflows

1. A cashier opens a shift and selects a table or takeaway mode.
2. The cashier adds products, modifiers, quantities, and item notes.
3. Submitting the order creates an immutable ticket snapshot and routes items to preparation stations.
4. Kitchen staff acknowledge, start, and complete ticket items on the KDS.
5. Front-of-house staff see ready items and serve the order.
6. A cashier records one or more payments and closes the ticket.
7. Managers review shift totals, discounts, voids, and audit events.

## Documentation

- [Project plan](docs/PROJECT_PLAN.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Data model and API](docs/DATA_MODEL_AND_API.md)
- [Security, operations, and delivery](docs/SECURITY_OPERATIONS.md)

## Scope

### MVP
- Staff login and role permissions
- Product categories, products, modifiers, and station routing
- Dine-in and takeaway orders
- Table status and open tickets
- Ticket creation, item status, kitchen display, ready notifications
- Cash payment recording in ETB, receipts, shift opening/closing
- Basic sales and activity reports
- Audit log and backup/restore procedure

### Later releases
- Card/mobile-money integrations after provider selection
- Delivery dispatch and customer ordering
- Inventory and recipe-level stock deduction
- Loyalty, promotions, customer profiles
- Multi-branch operations and consolidated reporting
- Fiscal-device / e-invoice integrations where legally required

## Local development (target implementation)

These commands describe the intended future setup; they will work after the application scaffold is added.

```bash
pnpm install
cp .env.example .env
pnpm prisma migrate dev
pnpm dev
````

Required environment variables should include a database URL, session secret, and any explicitly selected payment or messaging provider credentials. Never commit secrets.

### Product principles

* Ticket integrity: a submitted ticket is never silently rewritten; corrections are explicit amendments or voids.

* Operational clarity: every ticket and item has a visible state and responsible role.

* Resilience: network interruptions must not create duplicate orders or duplicate payments.

* Least privilege: staff see only the functions needed for their role.

* Local readiness: configure currency, timezone, language, receipt format, and tax settings per business location.

### Status and contribution

The project is in the planning stage. Build in small vertical slices, preserve working deployments, and require automated tests for ticket lifecycle, payment allocation, permissions, and concurrent updates. See `docs/PROJECT_PLAN.md` for milestones and acceptance criteria.

````

After pasting, tap **Commit changes**. Use this commit message:

```text
Add project README
````

### File 2 — `docs/PROJECT_PLAN.md`

Create a new file. In the filename box, enter:

```text
docs/PROJECT_PLAN.md
```

GitHub will create the `docs` folder automatically when you use the slash in the filename.

Paste:

```markdown
# Project Plan — Cafe Ticket System

## 1. Executive summary

Build a browser-based café operations system that links cashier ordering, table management, kitchen preparation, payment recording, and manager reporting. The first release targets one café location and a small team using phones, tablets, and a counter workstation.

The project begins with documentation and validated workflows. No assumptions are made about a specific café, printer, payment gateway, or statutory fiscal integration.

## 2. Outcomes and success measures

| Outcome | Initial measure |
|---|---|
| Faster order capture | Median order entry time measured during pilot; target set after baseline |
| Fewer order mistakes | Track item corrections and void reasons per 100 tickets |
| Kitchen visibility | Every submitted item appears in the correct station queue |
| Ticket traceability | 100% of ticket state changes attributable to a staff account |
| Payment integrity | No duplicate successful payment records in acceptance tests |
| Operational reporting | Shift close reconciles recorded cash and non-cash payments |

## 3. Users and permissions

- **Owner / Super Admin:** business settings, branches, staff, reports, audit access.
- **Manager:** products, tables, shifts, discounts within limits, void approvals, reports.
- **Cashier / Waiter:** create and edit draft orders, submit tickets, record permitted payments, serve items.
- **Kitchen Staff:** view assigned stations and update preparation status; no payment access.
- **Read-only Auditor:** view tickets, payments, shifts, and audit history without changing records.

Permissions must be enforced on the server, not only hidden in the interface.

## 4. Functional requirements

### 4.1 Menu and configuration
- Categories, products, descriptions, prices, availability, and tax classification.
- Modifier groups (e.g. milk choice, size, extras) with required/optional selections.
- Preparation stations such as espresso, hot kitchen, cold drinks, and bakery.
- Product price and name snapshots on submitted ticket items so later menu edits do not alter old receipts.
- Business settings: currency (default display ETB for initial Ethiopia-oriented setup), timezone, receipt header, service charge, tax configuration.

### 4.2 Orders and tickets
- Order types: dine-in, takeaway; delivery is later scope.
- Ticket number unique per business and business day (or a monotonic sequence).
- Draft, submitted, in-preparation, partially-ready, ready, served, paid, cancelled states.
- Item-level states: queued, accepted, preparing, ready, served, cancelled.
- Item notes, modifiers, quantity, price snapshot, station, and timestamps.
- Idempotency key on order submission to prevent duplicate tickets after retries.
- Amendments after submission create explicit audit events and, where needed, follow-up kitchen tickets.
- Cancellation/void requires reason; manager approval can be configured above a threshold.

### 4.3 Tables and tabs
- Configurable table list grouped by area.
- Table states: available, occupied, reserved (optional), needs-cleaning.
- One active dine-in tab per table by default; manager may enable multiple tabs.
- Transfer or merge tickets with explicit audit history.
- Closing a table requires all associated tickets to be closed or deliberately transferred.

### 4.4 Kitchen Display System
- Station-specific live queue, sorted by priority and submission time.
- Large, high-contrast cards suitable for a tablet mounted in the kitchen.
- Show elapsed time, order number, table/takeaway label, item modifiers, and notes.
- Staff actions: accept, start, mark ready; role-restricted.
- Sound/visual alert for new tickets, with user-controlled mute.
- Reconnect behavior: refresh from server and reconcile current state; do not trust stale client state.

### 4.5 POS and payments
- Item subtotal, discounts, tax/service charge, total, paid amount, and balance due.
- Multiple payment records per ticket to support split tender.
- MVP: record cash and manually confirmed non-cash payments; integrate a provider only after selection.
- Change due for cash; receipt reprint; refund/void represented as reversal records, never destructive deletion.
- Payment status: unpaid, partially paid, paid, refunded/partially refunded.
- Payment amount must be validated server-side against outstanding balance and permitted refund rules.

### 4.6 Shifts and reporting
- Cashier shift open/close with opening float, expected cash, counted cash, variance, and notes.
- Reports: sales by day/shift, payment method, product, category, cashier, void/discount, and preparation time.
- Export CSV for authorized roles.
- Reports use a defined business timezone and business-day boundary.

## 5. Non-functional requirements

- Responsive from small Android phones to kitchen tablets and desktop.
- Accessibility: keyboard operation, clear focus, labels, contrast, and status not conveyed by color alone.
- Target p95 API response under 500 ms for common local operations under pilot load (validate with measurement).
- Atomic ticket submission and payment allocation.
- Realtime updates with polling fallback.
- Backups, restore drills, structured logs, and health checks.
- Secure session handling, rate limits, input validation, and least-privilege authorization.
- Do not store raw card data; use a compliant payment provider if card acceptance is added.

## 6. MVP boundaries and assumptions

**Included:** one location, dine-in and takeaway, tables, menu, tickets, KDS, cash/manual payment records, shifts, basic reports, audit log.

**Excluded from MVP:** online customer ordering, delivery fleet, loyalty, advanced inventory, payroll, accounting integrations, multi-branch consolidation, automatic mobile-money confirmation, fiscal-device certification.

**Assumptions to validate:** number of terminals, kitchen stations, printer requirements, connectivity reliability, tax/service-charge rules, receipt language, payment methods, and whether the business requires fiscal invoicing.

## 7. Delivery roadmap

### Phase 0 — Discovery and workflow validation
- Interview owner, cashier, waiter, and kitchen staff.
- Map dine-in, takeaway, split payment, cancellation, refund, and shift-close flows.
- Confirm tax, receipt, currency, language, printer, and connectivity requirements.
- Produce signed-off wireframes and acceptance scenarios.

**Exit:** workflows and operating rules approved; unresolved legal/payment dependencies documented.

### Phase 1 — Foundation
- Create Next.js/TypeScript application and PostgreSQL/Prisma schema.
- Implement environments, migrations, authentication, roles, audit events, and test pipeline.
- Seed development data and create health checks.

**Exit:** staff can sign in; permission tests pass; migration and backup procedures documented.

### Phase 2 — Menu, tables, and order entry
- CRUD for menu, modifiers, stations, and tables.
- Build responsive POS order composer and draft handling.
- Implement atomic ticket submission, ticket numbering, and idempotency.

**Exit:** cashier can create dine-in/takeaway ticket and see correct totals and snapshots.

### Phase 3 — Kitchen display and service
- Station routing and live KDS.
- Item-level workflow, ready state, and front-of-house status.
- Reconnect and duplicate-event handling.

**Exit:** submitted items reach the right station once and can be tracked to served.

### Phase 4 — Payments and shifts
- Cash/manual payment allocation, split tender, receipts, reversals.
- Shift opening/closing and reconciliation.
- Manager approval flows.

**Exit:** payment and shift totals reconcile in automated tests and pilot scenarios.

### Phase 5 — Reports, hardening, and pilot
- Operational reports, CSV export, accessibility and security review.
- Load, recovery, backup restore, and device testing.
- Pilot with one location; capture baseline and feedback.

**Exit:** owner accepts pilot, critical defects closed, runbook and support ownership assigned.

## 8. Acceptance test scenarios

1. Submit one dine-in ticket: exactly one ticket exists after a client retry.
2. Ticket with items for two stations: each station sees only its assigned items.
3. Kitchen marks one item ready: front-of-house sees partial readiness.
4. Cashier records split cash payments: balance reaches zero exactly once.
5. Unauthorized kitchen account attempts payment endpoint: server returns forbidden.
6. Manager voids a submitted item: reason and actor are recorded; original event remains.
7. Network drops during submission: retry with same idempotency key does not duplicate ticket.
8. Menu price changes after sale: historical ticket retains original price snapshot.
9. Shift closes: expected cash and counted cash variance are recorded.
10. Concurrent updates to the same item: stale update is rejected or safely reconciled.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Unreliable connectivity | Reconnect strategy, visible offline state, idempotent retries; only add offline writes after conflict design |
| Duplicate tickets/payments | Idempotency keys, database constraints, transactional writes |
| Kitchen misses orders | Station routing tests, audible/visual alert, queue reconciliation |
| Unauthorized discounts/voids | Server-side permission checks, thresholds, audit events |
| Tax/fiscal non-compliance | Confirm local requirements before production; isolate tax configuration |
| Printer incompatibility | Identify printer model/protocol during discovery; keep browser receipt fallback |
| Scope expansion | Protect MVP boundary; schedule integrations as separate phases |

## 10. Definition of done

A feature is done when requirements are documented, permissions are enforced server-side, validation and error states are present, automated tests pass, audit behavior is defined, responsive behavior is checked on target devices, and operational documentation is updated.
```

### File 3 — `docs/ARCHITECTURE.md`

Create another new file named:

```text
docs/ARCHITECTURE.md
```

Paste:

````markdown
# Architecture — Cafe Ticket System

## 1. Architecture overview

Use a modular monolith for the first release. It is simpler to deploy and operate than microservices while keeping clear domain boundaries so high-load modules can be extracted later if necessary.

```mermaid
flowchart TD
  POS[POS / Cashier UI]
  KDS[Kitchen Display UI]
  ADMIN[Manager UI]
  WEB[Next.js Application]
  AUTH[Auth & RBAC]
  ORDER[Order & Ticket Module]
  MENU[Menu & Pricing Module]
  TABLE[Table & Tab Module]
  KITCHEN[Kitchen Workflow Module]
  PAY[Payment & Shift Module]
  REPORT[Reporting Module]
  AUDIT[Audit Module]
  DB[(PostgreSQL)]
  EVENTS[Realtime event channel]
  POS --> WEB
  KDS --> WEB
  ADMIN --> WEB
  WEB --> AUTH
  WEB --> ORDER
  WEB --> MENU
  WEB --> TABLE
  WEB --> KITCHEN
  WEB --> PAY
  WEB --> REPORT
  WEB --> AUDIT
  ORDER --> DB
  MENU --> DB
  TABLE --> DB
  KITCHEN --> DB
  PAY --> DB
  REPORT --> DB
  AUDIT --> DB
  ORDER --> EVENTS
  KITCHEN --> EVENTS
  EVENTS --> KDS
  EVENTS --> POS
````

### 2\. Deployment shape

* Browser clients: POS, KDS, and manager views.

* Application: one Next.js deployment with server-side route handlers and domain services.

* Database: managed PostgreSQL with automated backups and TLS.

* Realtime: managed WebSocket service or server-sent events where hosting supports it; otherwise short-interval polling as a fallback.

* Optional integrations: receipt printer bridge, payment provider, SMS/WhatsApp notifications. Keep each behind an adapter and outside core order logic.

Do not make the browser connect directly to PostgreSQL. All writes pass through authenticated server endpoints and domain services.

### 3\. Domain modules

### Identity and access

Authentication, session lifecycle, staff membership, role assignments, permission evaluation.

### Catalog

Categories, products, modifier groups/options, availability, tax classification, and station assignment.

### Floor

Areas, tables, table state, reservations (later), active tabs, transfer/merge.

### Orders and tickets

Order lifecycle, ticket number allocation, item snapshots, amendments, cancellation, totals.

### Kitchen

Station queues, item preparation lifecycle, timing, ready notifications, station display preferences.

### Payments and shifts

Payment records, allocations, reversals, cash drawer sessions, shift reconciliation, receipts.

### Reporting

Read-optimized queries and exports. Reports must use the configured business timezone and a documented business-day cutoff.

### Audit

Append-only record of sensitive and operational changes. Audit writes should occur in the same database transaction as the action they describe.

### 4\. Key design decisions

* Modular monolith: one deployable application, domain-separated service modules.

* PostgreSQL as source of truth: ticket and payment state are persisted before events are broadcast.

* Immutable sale snapshots: submitted line items preserve product name, SKU, unit price, modifiers, and tax basis at sale time.

* Item-level kitchen state: a ticket can be partially ready; station queues operate on assigned items.

* Idempotent commands: ticket submission and payment creation accept client-generated idempotency keys.

* Transactional outbox: persist domain event records in the same transaction as state changes; a worker publishes them. This prevents lost notifications after a successful database commit.

* Optimistic concurrency: include a version number on mutable records; reject stale updates with a conflict response.

* Money precision: store amounts as integer minor units or fixed-precision decimal, never binary floating point. Currency exponent must be configurable.

* Time discipline: persist timestamps in UTC; render and aggregate in the business timezone.

* No destructive financial edits: refunds, voids, and corrections are compensating records with reasons and actor identity.

### 5\. Ticket lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Submitted
  Draft --> Cancelled
  Submitted --> InPreparation
  Submitted --> PartiallyReady
  InPreparation --> PartiallyReady
  InPreparation --> Ready
  PartiallyReady --> Ready
  Ready --> Served
  Served --> PartiallyPaid
  Served --> Paid
  PartiallyPaid --> Paid
  Submitted --> Cancelled: authorized cancellation
  InPreparation --> Cancelled: authorized cancellation
  Paid --> [*]
  Cancelled --> [*]
```

The aggregate ticket state is derived from item states and payment balance, with explicit rules. A ticket may be served before it is paid if the café's policy allows it. Do not assume a single linear path for every service model.

### 6\. Order submission sequence

```mermaid
sequenceDiagram
  actor Cashier
  participant UI as POS
  participant API as Order API
  participant DB as PostgreSQL
  participant Outbox as Outbox Publisher
  participant KDS as Kitchen Display
  Cashier->>UI: Submit order
  UI->>API: POST /orders (idempotency key)
  API->>DB: Begin transaction
  API->>DB: Validate menu, prices, permissions, table
  API->>DB: Create ticket + item snapshots + outbox events
  API->>DB: Commit
  API-->>UI: Ticket number and current state
  Outbox->>DB: Read unpublished events
  Outbox->>KDS: Publish station ticket events
  KDS-->>UI: Queue updates via realtime channel
```

### 7\. Realtime and recovery

* Treat realtime messages as hints that data changed, not as the only copy of state.

* Each event has a unique ID, aggregate ID, aggregate version, event type, and timestamp.

* Clients ignore duplicate or older versions.

* On reconnect, clients fetch the authoritative current queue and reconcile.

* Polling fallback should use cursor/version-based updates to avoid full reloads.

* Display connection state clearly. In MVP, do not allow ambiguous offline payment completion.

### 8\. Security boundaries

* Every endpoint authenticates the session and authorizes the requested action.

* Scope every query by business/location membership.

* Validate all monetary values and product availability on the server.

* Use CSRF protection where cookie-based sessions require it; secure, HttpOnly, SameSite cookies.

* Apply rate limits to login and sensitive endpoints.

* Keep secrets in environment configuration, never in source control.

* Use database constraints for uniqueness and referential integrity.

* Record manager overrides, refunds, discounts, voids, and permission changes.

### 9\. Scaling path

Start with one application and one PostgreSQL database. If measured load requires it:

* move realtime delivery to a dedicated broker/service;

* add read replicas or reporting projections;

* move report generation to background jobs;

* split integration adapters into workers;

* extract a domain service only when operational evidence justifies the added complexity.

### 10\. Architecture decisions to validate

* Hosting provider and supported persistent realtime mechanism.

* Receipt printer make/model and browser/USB/network protocol.

* Payment provider and confirmation model.

* Fiscal receipt / e-invoice obligations.

* Offline ordering requirements and conflict policy.

* Multi-branch and multi-tenant requirements.

````

## File 4 — `docs/DATA_MODEL_AND_API.md`

Create a new file named:

```text
docs/DATA_MODEL_AND_API.md
````

Paste:

````markdown
# Data Model and API Outline

This document is a logical starting point. Convert it into Prisma models only after discovery confirms business rules.

## 1. Core entities

| Entity | Purpose | Important fields / constraints |
|---|---|---|
| Business | Tenant / café owner | id, name, currency, timezone, business-day cutoff |
| Location | Physical branch | business_id, name, address, active |
| User | Staff identity | email/phone, password hash or identity provider subject, active |
| Membership | User's access to a location | user_id, location_id, role |
| Role / Permission | Authorization policy | stable permission keys |
| Category | Menu grouping | location_id, name, sort_order, active |
| Product | Sellable menu item | category_id, name, SKU, active, current price |
| ModifierGroup | Choice group | name, min_select, max_select, required |
| ModifierOption | Choice option | group_id, name, price_delta, active |
| ProductModifierGroup | Product-to-modifier link | product_id, group_id |
| Station | Preparation destination | location_id, name |
| ProductStation | Product routing | product_id, station_id |
| DiningArea | Floor grouping | location_id, name |
| DiningTable | Table | area_id, label, capacity, status, version |
| Ticket | Customer order / tab | number, type, status, table_id, totals, version |
| TicketItem | Ordered line snapshot | product_name, unit_price, qty, tax snapshot, station_id, status |
| TicketItemModifier | Selected option snapshot | option_name, price_delta |
| TicketEvent | Ticket history | ticket_id, event_type, actor_id, payload, created_at |
| Payment | Payment or reversal | method, amount, status, external_reference, idempotency_key |
| PaymentAllocation | Payment amount applied to ticket | payment_id, ticket_id, amount |
| Shift | Cashier session | opened_by, opening_float, closed_by, counted_cash, variance |
| AuditEvent | Append-only audit | actor_id, action, entity, entity_id, before/after metadata |
| OutboxEvent | Reliable event publication | event_id, aggregate_id, version, payload, published_at |

## 2. Relationship notes

- A business has one or more locations.
- A user can have memberships at multiple locations; authorization is evaluated for the active location.
- A ticket belongs to one location and optionally one table.
- A ticket has many items; each item may route to one station in MVP.
- A ticket has many payment allocations. A payment can be allocated to one or more tickets only if the business explicitly supports that flow; MVP can constrain payment to one ticket.
- Financial records reference the actor and shift where applicable.
- Historical ticket item fields are snapshots, not live joins to current product pricing.

## 3. Suggested indexes and constraints

- Unique `(location_id, business_day, ticket_sequence)` for ticket numbering.
- Unique `(location_id, idempotency_key)` for order submission.
- Unique `(location_id, payment_idempotency_key)` for payment creation.
- Index tickets by `(location_id, status, created_at)`.
- Index ticket items by `(station_id, status, created_at)`.
- Index payments by `(location_id, created_at, status)`.
- Check quantities are positive and monetary values are non-negative except explicitly modeled reversals.
- Use foreign keys and transactions for ticket/payment integrity.
- Use a version column for optimistic concurrency.

## 4. API conventions

- JSON over HTTPS.
- Version endpoints under `/api/v1`.
- Return consistent errors: `code`, `message`, optional `fieldErrors`, and `requestId`.
- Use ISO-8601 timestamps in UTC.
- Use integer minor units or fixed-precision strings for money.
- Mutating requests include an idempotency key where retries could create duplicate financial or ticket records.
- Server calculates totals; client totals are display estimates only.

## 5. Initial endpoint map

| Method and path | Purpose | Permission |
|---|---|---|
| `GET /api/v1/session` | Current user and location context | authenticated |
| `GET /api/v1/menu` | Active menu and modifiers | order.read |
| `POST /api/v1/orders` | Submit a ticket | order.create |
| `GET /api/v1/orders/:id` | Ticket details and state | order.read |
| `PATCH /api/v1/orders/:id/items/:itemId` | Amend permitted item state/details | order.update |
| `POST /api/v1/orders/:id/cancel` | Cancel ticket with reason | order.cancel |
| `GET /api/v1/tables` | Floor and table state | table.read |
| `PATCH /api/v1/tables/:id` | Update table state | table.manage |
| `GET /api/v1/kitchen/queue?stationId=...` | Station queue | kitchen.read |
| `POST /api/v1/kitchen/items/:id/status` | Advance item state | kitchen.update |
| `POST /api/v1/orders/:id/payments` | Record payment | payment.create |
| `POST /api/v1/payments/:id/refund` | Record refund/reversal | payment.refund |
| `POST /api/v1/shifts/open` | Open cashier shift | shift.open |
| `POST /api/v1/shifts/:id/close` | Close shift | shift.close |
| `GET /api/v1/reports/sales` | Sales report | report.read |

## 6. Example order submission

```json
{
  "idempotencyKey": "client-generated-uuid",
  "locationId": "loc_123",
  "type": "DINE_IN",
  "tableId": "table_12",
  "items": [
    {
      "productId": "prod_espresso",
      "quantity": 2,
      "modifierOptionIds": [],
      "note": "Serve together"
    },
    {
      "productId": "prod_latte",
      "quantity": 1,
      "modifierOptionIds": ["mod_oat_milk"],
      "note": "No sugar"
    }
  ]
}
````

The server must load current product and modifier prices, validate availability and permissions, calculate tax/discounts, create snapshots, allocate ticket number, and persist the ticket plus outbox events in one transaction.

### 7\. Example response shape

```json
{
  "id": "ticket_123",
  "number": "T-0042",
  "status": "SUBMITTED",
  "currency": "ETB",
  "subtotalMinor": 18500,
  "taxMinor": 0,
  "discountMinor": 0,
  "totalMinor": 18500,
  "paidMinor": 0,
  "balanceMinor": 18500,
  "version": 1,
  "createdAt": "2026-12-25T00:00:00.000Z"
}
```

The numeric example is illustrative only. Tax and currency exponent must be configured and validated for the actual business.

### 8\. Event catalog

* `ticket.submitted`

* `ticket.amended`

* `ticket.cancelled`

* `ticket.item.accepted`

* `ticket.item.preparing`

* `ticket.item.ready`

* `ticket.item.served`

* `payment.recorded`

* `payment.reversed`

* `shift.opened`

* `shift.closed`

* `table.status_changed`

Events are delivered at least once. Consumers must be idempotent and use event IDs/aggregate versions to deduplicate.

````

## File 5 — `docs/SECURITY_OPERATIONS.md`

Create the final new file named:

```text
docs/SECURITY_OPERATIONS.md
````

Paste:

````markdown
# Security, Operations, and Delivery

## 1. Roles and authorization

Use permission keys rather than scattered role-name checks. Example keys:

- `menu.read`, `menu.manage`
- `order.read`, `order.create`, `order.update`, `order.cancel`
- `table.read`, `table.manage`
- `kitchen.read`, `kitchen.update`
- `payment.create`, `payment.refund`
- `discount.apply`, `discount.override`
- `shift.open`, `shift.close`
- `report.read`, `audit.read`
- `staff.manage`, `settings.manage`

Role-to-permission mapping is configurable by the owner, with protected system permissions. Check permissions in server-side services for every mutation.

## 2. Security checklist

- Hash passwords with a modern password hashing algorithm; never store plaintext passwords.
- Use secure, HttpOnly, SameSite session cookies and rotate sessions after login/privilege changes.
- Enforce HTTPS in production.
- Validate request bodies with schemas at the API boundary.
- Scope all reads/writes to the user's authorized business and location.
- Apply login throttling and rate limits to sensitive actions.
- Protect cookie-authenticated mutations against CSRF.
- Escape/render user notes safely to prevent stored XSS.
- Keep secrets in host secret storage; rotate compromised credentials.
- Do not store card numbers, CVV, or other raw payment credentials.
- Record audit events for login/security events, discounts, voids, refunds, shift close, staff role changes, and settings changes.
- Define retention and access policies for customer/staff data.

## 3. Financial integrity

- Use a single server-side money calculation module.
- Store money using integer minor units or fixed-precision decimals.
- Keep price, tax, modifier, and discount snapshots on the ticket.
- Never delete completed payment records.
- Model refunds and corrections as reversals linked to the original transaction.
- Require a reason and appropriate permission for voids/refunds.
- Reconcile shift cash against opening float, cash sales, cash refunds, paid-ins/paid-outs, and counted cash.
- Treat a payment as confirmed only when the responsible provider or authorized cashier confirms it.

## 4. Environment strategy

- `development`: local database and seeded test accounts.
- `preview/staging`: isolated database and test credentials; no real payments.
- `production`: restricted access, backups, monitoring, TLS, and managed secrets.

Suggested environment variables (names are illustrative):

```dotenv
DATABASE_URL=
SESSION_SECRET=
APP_BASE_URL=
BUSINESS_DEFAULT_TIMEZONE=Africa/Addis_Ababa
````

Do not commit `.env` files. Provide `.env.example` with blank placeholders only.

### 5\. Backup and recovery

* Enable automated database backups and point-in-time recovery where available.

* Define recovery point objective (RPO) and recovery time objective (RTO) with the café owner.

* Perform a restore drill before pilot and on a recurring schedule.

* Export critical reports regularly if the business requires an independent copy.

* Document who can initiate restore and how staff are notified.

* Test recovery of both database records and uploaded assets, if any.

### 6\. Monitoring

Track:

* API error rate and latency;

* database connection saturation and slow queries;

* order submission failures and idempotency conflicts;

* payment creation/reversal failures;

* outbox backlog and event delivery lag;

* KDS connection/reconnect rate;

* shift-close variance and unusual void/refund patterns.

Use structured logs with request IDs. Avoid logging passwords, session tokens, payment secrets, or unnecessary personal data.

### 7\. Test strategy

* Unit tests: totals, tax/discount calculations, state transitions, permission policies.

* Integration tests: transaction boundaries, ticket numbering, idempotency, payment allocation, outbox publishing.

* End-to-end tests: cashier-to-kitchen-to-service-to-payment workflows.

* Security tests: cross-location access, role escalation, invalid state transitions, CSRF/XSS input handling.

* Resilience tests: duplicate requests, dropped realtime connection, stale versions, database restart.

* Device tests: Android phone, cashier tablet/desktop, kitchen tablet, target printer if selected.

### 8\. Release checklist

* Requirements and local tax/receipt obligations confirmed.

* Database migration reviewed and backup verified.

* Production secrets configured outside source control.

* Staff roles and initial accounts reviewed.

* HTTPS and session settings verified.

* Payment provider is test-mode or manual-only until approved.

* KDS reconnect and queue reconciliation tested.

* Idempotency and financial integrity tests pass.

* Restore procedure tested.

* Staff training and support contact documented.

* Pilot sign-off recorded.

### 9\. Operational runbook outline

### Start of day

* Verify internet, POS, kitchen display, and printer (if configured).

* Confirm menu availability and prices.

* Open cashier shift and record opening float.

* Confirm kitchen station displays are connected.

### During service

* Use the same ticket for amendments; do not create duplicate tickets for retries.

* Escalate missing kitchen tickets to manager; check connection and refresh authoritative queue.

* Record void/refund reasons at the time of action.

* Do not mark an external payment paid until confirmed.

### End of shift

* Stop new orders for the closing cashier.

* Reconcile payment methods and cash drawer.

* Record counted cash and variance explanation.

* Close shift and review exceptions.

* Confirm open tickets are served, transferred, or explicitly carried forward.

### Incident response

* Identify whether the issue is client, network, application, or database.

* Avoid repeated payment attempts until transaction status is checked.

* Preserve ticket IDs, timestamps, and request IDs for investigation.

* Notify the designated manager.

* Restore from backup only under the approved recovery procedure.

```

---

## How to upload the five files

You are currently on GitHub's **Create new file** screen.

Follow this order:

| Order | Filename | Action |
|---|---|---|
| 1 | `README.md` | Create and commit |
| 2 | `docs/PROJECT_PLAN.md` | Create and commit |
| 3 | `docs/ARCHITECTURE.md` | Create and commit |
| 4 | `docs/DATA_MODEL_AND_API.md` | Create and commit |
| 5 | `docs/SECURITY_OPERATIONS.md` | Create and commit |

For each file:

1. Enter its exact filename.
2. Paste only that file's content.
3. Tap **Commit changes**.
4. Return to the repository and repeat for the next file.

**Important:** These documents describe the proposed system. They do not mean the software itself has been built yet.

Let's start with `README.md`. Once you commit it, send me a screenshot and I'll help you check it before moving on.
```
