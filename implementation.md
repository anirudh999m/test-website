# Implementation Guide: Dropshipping Website

**Scope:** Step-by-step build of the custom stack (Next.js + Medusa + PostgreSQL + Redis). Companion to `tech_stack.md`, `architecture.md`, and `work_division.md`.

> **Note:** Medusa's APIs and CLI change between versions. Treat the code below as the intended shape, and check the current Medusa docs for exact signatures before copying.

**Owner tags:** `[B1]` `[B2]` `[F1]` `[F2]` match the roles in `work_division.md`.

---

## 1. Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20 LTS or newer | Runtime |
| pnpm or npm | latest | Package manager |
| Docker + Docker Compose | latest | Local Postgres and Redis |
| Git + GitHub account | | Repo and CI |
| Stripe and/or Razorpay account | test mode | Payments |
| Supplier account | CJdropshipping / AliExpress DS | Catalog and fulfillment |

---

## 2. Repository Setup `[B2]`

### 2.1 Structure

```
dropship/
├── apps/
│   ├── backend/        # Medusa
│   └── storefront/     # Next.js
├── packages/
│   └── ui/             # Shared components (F1 owns)
├── docs/
│   ├── api-contract.yaml
│   └── decisions.md
├── docker-compose.yml
├── .github/workflows/ci.yml
└── .env.example
```

### 2.2 Local services

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: medusa
      POSTGRES_PASSWORD: medusa
      POSTGRES_DB: medusa
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7
    ports: ["6379:6379"]
volumes:
  pgdata:
```

```bash
docker compose up -d
```

### 2.3 Environment variables

```bash
# .env.example (never commit real values)
DATABASE_URL=postgres://medusa:medusa@localhost:5432/medusa
REDIS_URL=redis://localhost:6379
STORE_CORS=http://localhost:8000
ADMIN_CORS=http://localhost:9000
JWT_SECRET=change-me
COOKIE_SECRET=change-me

STRIPE_API_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
RAZORPAY_KEY_ID=rzp_test_xxx
RAZORPAY_KEY_SECRET=xxx

SUPPLIER_API_BASE=https://supplier.example/api
SUPPLIER_API_KEY=xxx
MARKUP_MULTIPLIER=2.2
SHIPPING_BUFFER=3.00
```

### 2.4 CI (minimum)

```yaml
# .github/workflows/ci.yml
name: CI
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run lint --workspaces --if-present
      - run: npm run build --workspaces --if-present
      - run: npm test --workspaces --if-present
```

**Done when:** `docker compose up` works for all four members and CI passes on an empty PR.

---

## 3. Backend `[B1, B2]`

### 3.1 Bootstrap Medusa `[B1]`

```bash
cd apps
npx create-medusa-app@latest backend
# point it at the Postgres from docker-compose when prompted
cd backend && npm run dev
```

Verify:
- Admin dashboard loads (create the first admin user)
- Store API responds
- Create a **region** (your selling currency and country), a **sales channel**, and a **shipping option**

### 3.2 Publish the API contract `[B1]`

Before any frontend work, write `docs/api-contract.yaml` (OpenAPI) covering at minimum:

| Area | Endpoints the frontend needs |
|---|---|
| Catalog | list products, product by handle, categories |
| Cart | create, add/update/remove line item, set address, set shipping |
| Checkout | create payment session, complete cart |
| Customer | register, login, profile, order history |
| Orders | order by ID (confirmation), tracking info |

Run a mock server from the spec (e.g. Prism) so `[F1]` and `[F2]` can start immediately.

```bash
npx @stoplight/prism-cli mock docs/api-contract.yaml -p 4010
```

### 3.3 Supplier data on products `[B2]`

Start simple: store supplier mapping in **variant metadata** (move to a custom module only if you need queries over it).

| Metadata key | Example | Purpose |
|---|---|---|
| `supplier` | `cj` | Which adapter handles it |
| `supplier_sku` | `CJ-12345-RED-M` | Supplier variant ID |
| `supplier_cost` | `6.40` | Cost price, used for margin |

### 3.4 Supplier adapter `[B2]`

```ts
// apps/backend/src/lib/suppliers/types.ts
export interface SupplierProduct {
  supplierSku: string;
  title: string;
  description: string;
  images: string[];
  cost: number;
  stock: number;
  variants: { sku: string; options: Record<string, string>; cost: number; stock: number }[];
}

export interface ForwardOrderInput {
  externalOrderId: string;
  items: { supplierSku: string; quantity: number }[];
  shipping: { name: string; phone: string; address1: string; city: string; province: string; postalCode: string; country: string };
}

export interface SupplierAdapter {
  fetchCatalog(since?: Date): Promise<SupplierProduct[]>;
  getStock(supplierSku: string): Promise<number>;
  placeOrder(input: ForwardOrderInput): Promise<{ supplierOrderId: string }>;
  getTracking(supplierOrderId: string): Promise<{ carrier?: string; trackingNumber?: string; status: string }>;
  cancelOrder(supplierOrderId: string): Promise<void>;
}
```

Implement `CjAdapter implements SupplierAdapter` first. Keep all supplier HTTP calls inside the adapter, with:
- request timeout (10-15s)
- retry on 5xx and network errors (exponential backoff)
- raw responses logged for debugging (strip secrets)

### 3.5 Pricing rule `[B2]`

```ts
// retail = cost x multiplier + shipping buffer, rounded to .99
export function retailPrice(cost: number): number {
  const m = Number(process.env.MARKUP_MULTIPLIER ?? 2.2);
  const buffer = Number(process.env.SHIPPING_BUFFER ?? 3);
  const raw = cost * m + buffer;
  return Math.floor(raw) + 0.99;
}
```

Margin check: reject any product where
`retail - cost - payment_fee - est_shipping_cost < min_margin`.

### 3.6 Catalog sync job `[B2]`

Scheduled job that runs every few hours.

```ts
// apps/backend/src/jobs/sync-catalog.ts
import { MedusaContainer } from "@medusajs/framework/types";
import { getAdapter } from "../lib/suppliers";

export default async function syncCatalog(container: MedusaContainer) {
  const adapter = getAdapter("cj");
  const products = await adapter.fetchCatalog();
  // for each product: upsert via Medusa product workflows,
  // set variant prices with retailPrice(), write supplier metadata,
  // set inventory; hide variants with stock = 0
}

export const config = {
  name: "sync-catalog",
  schedule: "0 */4 * * *", // every 4 hours
};
```

**Done when:** 20+ real products appear in the admin with prices, images, and supplier metadata; re-running the job does not create duplicates.

### 3.7 Payments `[B1]`

1. Install the payment provider plugin for Stripe (and/or Razorpay) and register it in `medusa-config.ts`
2. Enable the provider on your region in the admin
3. Use **hosted** checkout (Stripe Checkout/Elements or Razorpay Checkout) so card data never touches your servers
4. Add webhook route for the gateway

Webhook rules (non-negotiable):

```ts
// pseudo-flow for every webhook
// 1. verify signature with the gateway secret; reject on failure (400)
// 2. check processed_events for event.id; if seen, return 200 immediately
// 3. enqueue work (do not do heavy work inline)
// 4. record event.id as processed
// 5. return 200 fast
```

Create a small `processed_events` table (`event_id` unique, `source`, `received_at`) to guarantee idempotency.

### 3.8 Order forwarding `[B2]`

Trigger on `order.placed` (after payment is confirmed), enqueue a job, and forward to the supplier.

```ts
// apps/backend/src/subscribers/order-placed.ts
import type { SubscriberArgs, SubscriberConfig } from "@medusajs/framework";
import { forwardQueue } from "../lib/queues";

export default async function orderPlaced({ event }: SubscriberArgs<{ id: string }>) {
  await forwardQueue.add(
    "forward-order",
    { orderId: event.data.id },
    { attempts: 5, backoff: { type: "exponential", delay: 30_000 }, jobId: `forward:${event.data.id}` }
  );
}

export const config: SubscriberConfig = { event: "order.placed" };
```

```ts
// worker: apps/backend/src/workers/forward-order.ts (runs as a separate process)
// 1. load order, confirm status = paid and not already forwarded
// 2. map items to supplier SKUs via variant metadata
// 3. adapter.placeOrder(...)
// 4. save supplier_order_id + fulfillment_status = "forwarded" on the order (metadata)
// 5. on final failure: set fulfillment_status = "failed", alert admin
```

Using `jobId` = `forward:<orderId>` prevents duplicate forwarding if the event fires twice.

### 3.9 Tracking sync `[B2]`

- Preferred: supplier webhook updates tracking
- Fallback: scheduled job polls `getTracking` for orders in `forwarded` or `shipped`
- On new tracking number: create fulfillment/shipment in Medusa, set `fulfillment_status = "shipped"`, trigger tracking email

### 3.10 Reconciliation and alerts `[B1, B2]`

| Job | Frequency | Action |
|---|---|---|
| Gateway vs DB | hourly | Find charges with no order; alert |
| Stuck orders | every 10 min | Orders `paid` but not `forwarded` after 30 min; alert |
| Stock check | at forward time | If supplier stock is 0: cancel + refund + notify customer |

### 3.11 Auth and security `[B1]`

- Use Medusa's built-in customer auth; set strong `JWT_SECRET` and `COOKIE_SECRET`
- Rate-limit login, cart, and checkout endpoints
- Validate request bodies (Zod)
- Restrict `STORE_CORS` and `ADMIN_CORS` to real origins
- Keep admin on a separate URL with MFA where available

---

## 4. Frontend `[F1, F2]`

### 4.1 Bootstrap `[F1]`

Start from the Medusa Next.js starter storefront, or a fresh app wired to the Medusa JS SDK.

```bash
cd apps
npx create-next-app@latest storefront --typescript --tailwind --app
npm i @medusajs/js-sdk @tanstack/react-query zod
```

```env
# apps/storefront/.env.local
NEXT_PUBLIC_MEDUSA_BACKEND_URL=http://localhost:9000
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=pk_xxx
```

Point the base URL at the Prism mock (`http://localhost:4010`) until the backend endpoints exist.

### 4.2 Shared UI kit `[F1]`

Build in `packages/ui` in Week 1-2:

| Component | Notes |
|---|---|
| Button, Input, Select, Modal | Accessible, keyboard-friendly |
| ProductCard, PriceTag | Handles sale price and out-of-stock |
| Layout (Header, Footer, Nav) | Mobile-first, sticky cart icon |
| Toast, Skeleton, ErrorState | Consistent loading and error UX |

Define design tokens (colors, spacing, type scale) once in the Tailwind config.

### 4.3 Browsing pages `[F1]`

| Route | Rendering | Notes |
|---|---|---|
| `/` | Static + revalidate | Hero, featured collections, trust badges |
| `/collections/[handle]` | ISR | Filters, sort, pagination |
| `/products/[handle]` | ISR | Gallery, variant picker, stock state, shipping estimate |
| `/search` | Client + API | Debounced input, uses Meilisearch if added |

SEO per page: title, description, canonical URL, Open Graph, `Product` JSON-LD, `sitemap.xml`, `robots.txt`. Use `next/image` with correct sizes; target LCP under 2.5s on mobile.

### 4.4 Cart and checkout `[F2]`

| Step | Detail |
|---|---|
| Cart state | Store the cart ID in a cookie; fetch the cart server-side; mutations via the SDK |
| Cart page | Quantity changes, remove item, subtotal, shipping estimate |
| Checkout | Address, shipping method, payment; show totals before pay |
| Payment | Redirect to or embed the gateway's hosted UI; never handle raw card data |
| Confirmation | `/order/[id]/confirmed`, with order summary and email notice |
| Errors | Failed payment, expired cart, out-of-stock at checkout, address validation |

### 4.5 Account and tracking `[F2]`

- `/account` (profile, addresses), `/account/orders` (history)
- `/track` page: order number + email lookup, shows status and carrier link
- Admin view for stuck orders: table of orders with `fulfillment_status` of `failed` or stale `paid`, with a retry button calling a backend route

### 4.6 Analytics and email `[F2]`

- GA4 and Meta Pixel with events: `view_item`, `add_to_cart`, `begin_checkout`, `purchase`
- Cookie consent banner before firing marketing pixels
- Email templates: order confirmation, shipped (with tracking link), refund issued

### 4.7 Required static pages `[B1, F1]`

Shipping policy, refund policy, privacy policy, terms of service, contact. Payment gateways commonly review these before activating live mode, so publish drafts by Week 2.

---

## 5. Testing

| Level | What | Who |
|---|---|---|
| Unit | Pricing function, adapter response mapping, webhook signature check | B1, B2 |
| Integration | Order placed to job enqueued to supplier call (mocked supplier) | B2 |
| Component | Cart, checkout form validation | F2 |
| E2E | Playwright: browse, add to cart, pay (test card), see confirmation | F1, F2 |
| Real-world | 3+ low-value live orders with a real supplier | All |

### Test checklist before launch

- [ ] Payment success and failure paths
- [ ] Duplicate webhook delivery does not create duplicate orders or supplier orders
- [ ] Supplier API down: order stays `paid`, retries, alert fires
- [ ] Out-of-stock at forward time: cancel + refund works
- [ ] Refund flow end to end
- [ ] Mobile layout on at least one iOS and one Android device
- [ ] Lighthouse mobile performance 85+
- [ ] All policy pages published and linked in footer

---

## 6. Deployment `[B2]`

| Component | Target | Notes |
|---|---|---|
| Storefront | Vercel | Set env vars; production branch = `main` |
| Medusa API | Railway or Render | Separate **web** and **worker** processes |
| Postgres | Neon / Supabase / Railway | Enable daily backups, test a restore |
| Redis | Managed Redis | Same region as the backend |
| Media | Cloudflare R2 / S3 | Configure file provider in Medusa |
| Domain + DNS | Cloudflare | HTTPS enforced, `www` redirect |

### Go-live steps

1. Deploy staging; run the full test checklist with gateway in **test mode**
2. Create production env vars; rotate any secret that was ever shared in chat or committed
3. Deploy production backend, run migrations, create admin user
4. Switch gateway to **live mode**; register the live webhook URL and secret
5. Place one real low-value order and trace it to delivery
6. Turn on monitoring (Sentry, uptime checks, stuck-order alert)
7. Launch ads with a daily spend cap and defined kill criteria

---

## 7. Operations After Launch

| Cadence | Task | Owner |
|---|---|---|
| Daily | Review new orders, failed/stuck orders, support inbox | Rotating (all) |
| Daily | Check ad spend vs orders | F2 |
| Weekly | Review refund rate, supplier delays, margin per product | B2 |
| Weekly | Dependency updates, Sentry error triage | B1 |
| Monthly | Backup restore test, secrets rotation, policy review | B2, B1 |

---

## 8. Milestones Mapped to Weeks

| Week | Milestone | Verified by |
|---|---|---|
| 1-2 | Local stack running; API contract and mock published; UI kit started | Everyone runs `docker compose up` and the apps |
| 3-4 | Catalog seeded; browse to pay (test mode) works | Demo on staging |
| 5-6 | Payment to supplier to tracking email automated | Test order with mocked then real supplier |
| 7 | Hardening, security and performance pass; real test orders | Checklist in Section 5 |
| 8 | Production launch | Live order traced to delivery |

---

## 9. Common Pitfalls

- **Skipping idempotency:** duplicate webhooks cause duplicate supplier orders; always dedupe
- **Pricing without fees:** include gateway fee, shipping, and refunds in margin math
- **Building UI against an unstable API:** freeze and version the contract first
- **Live keys in the repo or chat:** use env vars; rotate if exposed
- **No stuck-order alert:** the silent failure that costs the most money
- **Late policy pages:** gateway approval can stall launch
