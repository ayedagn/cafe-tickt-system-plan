
# Cafe Ticket System

A modular point-of-sale and kitchen ticketing platform for cafés, coffee shops, and small restaurants.

## Project Status

Planning and documentation stage. This repository currently contains the system specifications and architecture plan, not a completed application.

## Product Vision

Build a reliable café management platform that connects:

- Cashier point-of-sale operations
- Customer orders and ticket management
- Kitchen Display System (KDS)
- Table and takeaway management
- Payment recording
- Staff shifts and reporting
- Security and audit management

## Main Objectives

1. Simplify order creation and management.
2. Reduce mistakes between cashiers and kitchen staff.
3. Track orders from submission to completion.
4. Support reliable payment recording.
5. Improve operational visibility for managers.
6. Provide a responsive interface for phones, tablets, and computers.

## Proposed Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js and React |
| Programming language | TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js server-side services |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | Secure sessions and RBAC |
| Realtime | WebSockets or Server-Sent Events |
| Testing | Vitest and Playwright |
| Deployment | Vercel or compatible hosting |

These are proposed technologies, not yet implemented components.

## Main System Modules

### 1. Point of Sale
- Create customer orders.
- Select products and quantities.
- Add modifiers and special instructions.
- Calculate order totals.

### 2. Menu Management
- Manage product categories.
- Add and update products.
- Configure prices and availability.
- Assign preparation stations.

### 3. Table Management
- Register dining tables.
- Track table availability.
- Associate orders with tables.

### 4. Ticket Management
- Generate ticket numbers.
- Track order progress.
- Manage amendments and cancellations.
- Maintain ticket history.

### 5. Kitchen Display System
- Receive submitted orders.
- Display preparation queues.
- Update item preparation status.
- Notify staff when orders are ready.

### 6. Payment Management
- Record cash payments.
- Support split payments.
- Record refunds and adjustments.
- Generate payment receipts.

### 7. Staff and Shift Management
- Manage staff accounts and roles.
- Open and close cashier shifts.
- Record cash balances and variances.

### 8. Reporting and Audit
- Daily sales reports.
- Product performance.
- Cashier performance.
- Payment summaries.
- Audit history.

## Proposed User Roles

- Owner / Super Admin
- Manager
- Cashier / Waiter
- Kitchen Staff
- Read-only Auditor

Permissions will be enforced on the server.

## Initial MVP Scope

The first release targets one café location and includes:

- Authentication and staff permissions
- Product and category management
- Table management
- Dine-in and takeaway orders
- Ticket generation
- Kitchen display
- Cash and manually confirmed payment recording
- Shift management
- Basic reports
- Audit logging

## Future Development

Possible future improvements include:

- Mobile-money payment integration
- Receipt printer integration
- Inventory management
- Customer loyalty
- Online ordering
- Delivery management
- Multi-branch management

## Documentation

The project documentation is organized into five files:

1. README.md — Project overview
2. docs/PROJECT_PLAN.md — Requirements and development roadmap
3. docs/ARCHITECTURE.md — Technical architecture
4. docs/DATA_MODEL_AND_API.md — Database and API design
5. docs/SECURITY_OPERATIONS.md — Security and operations

## Product Principles

- Security and privacy by design.
- Reliable order and payment records.
- Responsive mobile-first interfaces.
- Clear permissions and accountability.
- Incremental development and testing.
- Preserve existing successful work.

## Implementation Status

This repository is currently a planning project. Actual software implementation will begin after requirements and architecture are reviewed and approved.
