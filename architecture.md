# Architecture: Dropshipping Website

**Scope:** System design for the custom stack in `tech_stack.md` (Next.js + Medusa + PostgreSQL). Path A (Shopify) maps onto the same components; see [Section 9](#9-shopify-path-mapping).

---

## 1. System Overview

```mermaid
flowchart TD
    C[Customer Browser] --> CDN[CDN / Edge - Vercel]
    CDN --> FE[Next.js Storefront]
    FE -->|REST / Store API| BE[Medusa Backend]
    BE --> DB[(PostgreSQL)]
    BE --> RD[(Redis)]
    BE --> PAY[Payment Gateway - Stripe / Razorpay]
    BE --> SUP[Supplier API - CJ / AliExpress]
    BE --> MAIL[Email - Resend / Postmark]
    BE --> SRCH[Search - Meilisearch]
    BE --> OBJ[(Object Storage - R2 / S3)]
    PAY -->|Webhooks| BE
    SUP -->|Tracking / stock webhooks| BE
    RD --> W[Background Workers - BullMQ]
    W --> SUP
    W --> MAIL
```

---

## 2. Components

| Component | Responsibility | Tech |
|---|---|---|
| Storefront | Rendering, SEO, cart UI, checkout UI | Next.js, TypeScript, Tailwind |
| Commerce API | Products, carts, orders, customers, discounts | Medusa.js |
| Database | Source of truth for all entities | PostgreSQL |
| Queue / cache | Job queue, session and rate-limit cache | Redis, BullMQ |
| Workers | Order forwarding, stock/price sync, emails | Node.js processes |
| Payments | Charge, refund, webhook confirmation | Stripe / Razorpay |
| Supplier integration | Place orders, fetch tracking, sync catalog | Supplier API adapter |
| Search | Product search and filtering | Meilisearch |
| Media | Product images | Cloudflare R2 / S3 + CDN |

---

## 3. Core Flows

### 3.1 Checkout and fulfillment

```mermaid
sequenceDiagram
    participant C as Customer
    participant FE as Storefront
    participant BE as Medusa API
    participant P as Payment Gateway
    participant Q as Queue/Worker
    participant S as Supplier API

    C->>FE: Place order
    FE->>BE: Create cart, add shipping, init payment
    BE->>P: Create payment session
    P-->>C: Hosted payment page
    C->>P: Pay
    P-->>BE: Webhook: payment succeeded
    BE->>BE: Mark order paid
    BE->>Q: Enqueue forward-order job
    Q->>S: Place order with supplier
    S-->>Q: Supplier order ID
    S-->>BE: Webhook: tracking number
    BE->>C: Email tracking link
```

### 3.2 Catalog and stock sync

1. Scheduled worker (every 1-6 hours) pulls supplier catalog changes
2. Adapter normalizes fields (title, variants, price, stock, images)
3. Price rule applied: `retail = supplier_cost x markup + shipping buffer`
4. Out-of-stock variants are auto-hidden; price changes are logged

### 3.3 Refunds and cancellations

1. Admin or customer triggers a refund request
2. Backend checks supplier order status
3. If not shipped: cancel at supplier, then refund via gateway
4. If shipped: open a return/dispute case, refund per policy

---

## 4. Data Model (Core Entities)

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER ||--o| PAYMENT : has
    ORDER ||--o| SUPPLIER_ORDER : fulfilled_by
    PRODUCT ||--|{ VARIANT : has
    VARIANT ||--o{ ORDER_ITEM : referenced_by
    PRODUCT }o--|| SUPPLIER : sourced_from
    SUPPLIER ||--o{ SUPPLIER_ORDER : receives
```

### Custom fields to add

| Entity | Field | Purpose |
|---|---|---|
| Product / Variant | `supplier_id`, `supplier_sku` | Map to supplier catalog |
| Variant | `supplier_cost`, `markup_rule` | Margin calculation |
| Order | `fulfillment_status` | `pending`, `forwarded`, `shipped`, `delivered`, `failed` |
| SupplierOrder | `supplier_order_id`, `tracking_number`, `carrier`, `raw_response` | Traceability |

---

## 5. Integration Design

### Supplier adapter pattern

Wrap each supplier behind one interface so suppliers are swappable.

```ts
interface SupplierAdapter {
  fetchCatalog(since?: Date): Promise<SupplierProduct[]>;
  getStock(sku: string): Promise<number>;
  placeOrder(order: ForwardOrderInput): Promise<SupplierOrderResult>;
  getTracking(supplierOrderId: string): Promise<TrackingInfo>;
  cancelOrder(supplierOrderId: string): Promise<void>;
}
```

### Webhook handling rules
- Verify signatures on every webhook (payment and supplier)
- Make handlers **idempotent**: store event IDs, ignore duplicates
- Return `2xx` fast; do heavy work in the queue
- Retry with exponential backoff; dead-letter after N failures

---

## 6. Deployment Topology

```mermaid
flowchart LR
    GH[GitHub] -->|Actions CI/CD| V[Vercel - Storefront]
    GH -->|Actions CI/CD| R[Railway/Render - Medusa + Workers]
    R --> N[(Neon/Supabase Postgres)]
    R --> U[(Managed Redis)]
```

| Environment | Purpose | Notes |
|---|---|---|
| `local` | Development | Docker Compose: Postgres + Redis |
| `staging` | Pre-release testing | Payment gateway in test mode, sandbox supplier |
| `production` | Live | Backups on, monitoring on |

---

## 7. Security

- **PCI scope:** use hosted checkout / Stripe Elements / Razorpay Checkout; never store card data
- **Secrets:** environment variables only; rotate on exposure
- **Auth:** hashed passwords, httpOnly secure cookies, admin behind separate route + MFA
- **Input safety:** validate with Zod, parameterized queries, rate-limit auth and checkout endpoints
- **Transport:** HTTPS everywhere, HSTS enabled
- **Backups:** daily DB snapshots, tested restore
- **Privacy:** cookie consent for tracking pixels; policies published (privacy, refund, shipping, terms)

---

## 8. Observability and Reliability

| Concern | Tool | Alert on |
|---|---|---|
| Errors | Sentry | New error spikes |
| Uptime | UptimeRobot | Storefront or API down |
| Queue health | BullMQ dashboard | Failed or stuck jobs |
| Business metrics | GA4 + custom dashboard | Conversion drop, refund spike |
| Fulfillment | Custom report | Orders `paid` but not `forwarded` after 30 min |

**Failure handling**
- Supplier API down: jobs retry; orders stay `paid`, admin alerted after threshold
- Payment webhook missed: reconciliation job compares gateway charges to DB hourly
- Stock mismatch at order time: auto-cancel + refund + apology email

---

## 9. Shopify Path Mapping

| Custom component | Shopify equivalent |
|---|---|
| Next.js storefront | Shopify theme (Dawn) |
| Medusa backend + Postgres | Shopify core |
| Payment integration | Shopify Payments / gateway apps |
| Supplier adapter + workers | DSers / CJ / Zendrop app |
| Email worker | Shopify Email / Klaviyo |
| Search | Shopify search / Search & Discovery app |

Migrate to the custom architecture only when you need logic the apps cannot provide (custom pricing rules, multi-supplier routing, bespoke checkout).

---

## 10. Build Order

1. Local setup: Medusa + Next.js starter + Postgres + Redis
2. Catalog import from one supplier + pricing rules
3. Checkout with payment gateway (test mode) + webhooks
4. Order forwarding worker + tracking emails
5. Admin dashboard views for failed/stuck orders
6. Staging deploy, end-to-end test orders
7. Policies, analytics, monitoring, then production launch
