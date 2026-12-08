# Product Requirements Document: Dropshipping Store

| Field | Value |
|---|---|
| **Product** | [Store Name] |
| **Version** | 0.1 (MVP draft) |
| **Owner** | [Your Name] |
| **Status** | Draft |
| **Last updated** | 2026-12-07 |

> Replace every `[bracketed]` placeholder with your own details. Items marked **(assumption)** are defaults you should confirm or change.

---

## 1. Overview

### 1.1 Summary
A web storefront that sells products fulfilled directly by third-party suppliers. The store holds no inventory: when a customer orders, the order is forwarded to the supplier, who ships to the customer.

### 1.2 Problem
- Small sellers can't afford to stock inventory up front.
- Shoppers want a simple, trustworthy store with clear shipping times and easy returns.

### 1.3 Goals
- Launch a working store where a customer can browse, add to cart, pay, and receive an order confirmation.
- Forward paid orders to suppliers with minimal manual work.
- Validate demand for [niche/category] before investing in more features.

### 1.4 Non-Goals (MVP)
- Multi-vendor marketplace
- Native mobile apps
- Loyalty/rewards program
- Multi-currency and multi-language support
- Custom recommendation engine

---

## 2. Target Users

| Persona | Description | Key Needs |
|---|---|---|
| **Shopper** | Buys [category] products online, mostly on mobile | Fast browsing, clear price + shipping, safe checkout, order tracking |
| **Store Admin** (you) | Runs the store solo | Manage products, view orders, forward to suppliers, handle refunds |

---

## 3. Success Metrics

| Metric | MVP Target |
|---|---|
| Visitor → add-to-cart rate | ≥ 8% |
| Cart → checkout completion | ≥ 30% |
| Overall conversion rate | ≥ 1.5% |
| Page load (LCP, mobile) | < 2.5 s |
| Order forwarding errors | < 2% |
| Support tickets per 100 orders | < 10 |

---

## 4. User Stories & Requirements

Priority: **P0** = required for launch, **P1** = soon after, **P2** = later.

### 4.1 Storefront

| ID | User Story | Priority |
|---|---|---|
| S-1 | As a shopper, I can see a homepage with featured products and categories | P0 |
| S-2 | As a shopper, I can browse a product listing page with pagination | P0 |
| S-3 | As a shopper, I can filter by category and sort by price | P0 |
| S-4 | As a shopper, I can search products by keyword | P1 |
| S-5 | As a shopper, I can view a product page with images, description, price, variants, and estimated delivery | P0 |
| S-6 | As a shopper, I can read reviews on product pages | P2 |

### 4.2 Cart & Checkout

| ID | User Story | Priority |
|---|---|---|
| C-1 | As a shopper, I can add/remove items and change quantity in a cart | P0 |
| C-2 | As a shopper, I can check out as a guest | P0 |
| C-3 | As a shopper, I can enter shipping address and see shipping cost before paying | P0 |
| C-4 | As a shopper, I can pay via [Stripe / Razorpay / PayPal] **(assumption)** | P0 |
| C-5 | As a shopper, I receive an order confirmation email | P0 |
| C-6 | As a shopper, I can apply a discount code | P1 |

### 4.3 Accounts & Orders

| ID | User Story | Priority |
|---|---|---|
| A-1 | As a shopper, I can create an account / log in | P1 |
| A-2 | As a shopper, I can view order history and status | P1 |
| A-3 | As a shopper, I get a tracking link once the supplier ships | P0 |

### 4.4 Admin & Fulfillment

| ID | User Story | Priority |
|---|---|---|
| M-1 | As an admin, I can create/edit/delete products, variants, images, and prices | P0 |
| M-2 | As an admin, I can import products from a supplier (CSV or API) | P1 |
| M-3 | As an admin, I can view and filter orders by status | P0 |
| M-4 | As an admin, paid orders are automatically forwarded to the supplier (or exported for manual placement in MVP) | P0 |
| M-5 | As an admin, I can enter/update tracking numbers and trigger customer emails | P0 |
| M-6 | As an admin, I can issue full/partial refunds | P0 |
| M-7 | As an admin, I can set price markup rules (e.g., cost × 1.8) | P1 |
| M-8 | As an admin, I get notified when a supplier marks an item out of stock | P1 |

### 4.5 Content & Legal Pages

All **P0**:
- About, Contact, FAQ
- Shipping Policy (with realistic delivery windows)
- Return & Refund Policy
- Privacy Policy, Terms of Service

---

## 5. Order Lifecycle

```
Cart → Checkout → Payment Authorized → Order Created
     → Forwarded to Supplier → Shipped (tracking added)
     → Delivered → (Optional) Return/Refund
```

| Status | Trigger |
|---|---|
| `pending_payment` | Checkout started |
| `paid` | Payment webhook confirmed |
| `sent_to_supplier` | Order forwarded successfully |
| `shipped` | Tracking number added |
| `delivered` | Carrier confirms delivery |
| `cancelled` / `refunded` | Admin or customer action |

---

## 6. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Performance** | LCP < 2.5 s on 4G mobile; images lazy-loaded and served in WebP/AVIF |
| **Responsiveness** | Mobile-first; usable from 360 px width up |
| **Security** | HTTPS only; no card data stored on our servers (use hosted payment fields); hashed passwords; admin behind auth |
| **Reliability** | Payment webhooks idempotent; failed supplier forwards retried and logged |
| **SEO** | Clean URLs, meta tags, sitemap, structured data (`Product`) |
| **Accessibility** | WCAG 2.1 AA basics: alt text, contrast, keyboard navigation |
| **Privacy** | Cookie consent where required; data deletion on request |

---

## 7. Technical Approach (Assumption)

| Layer | Option |
|---|---|
| **Frontend** | Next.js / React + Tailwind CSS |
| **Backend** | Node.js (API routes) or a headless commerce backend |
| **Database** | PostgreSQL |
| **Payments** | Stripe or Razorpay |
| **Email** | Resend / SendGrid |
| **Hosting** | Vercel (frontend) + managed Postgres |
| **Supplier integration** | Supplier API (e.g., CJ Dropshipping) or CSV export in MVP |

**Alternative:** use Shopify/WooCommerce with a dropshipping plugin if speed to launch matters more than custom code.

### 7.1 Core Data Model

```
Product      (id, title, description, images[], category_id, supplier_id, supplier_sku, cost, price, status)
Variant      (id, product_id, option_values, sku, price, stock_status)
Category     (id, name, slug)
Customer     (id, email, name, created_at)
Order        (id, customer_id, status, subtotal, shipping, tax, total, payment_id, shipping_address, created_at)
OrderItem    (id, order_id, variant_id, qty, unit_price, unit_cost)
Shipment     (id, order_id, carrier, tracking_number, tracking_url, shipped_at)
Supplier     (id, name, contact, api_config, avg_ship_days)
```

---

## 8. Key Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Long supplier shipping times | Bad reviews, chargebacks | Show honest delivery estimates; pick suppliers with local/regional warehouses |
| Supplier stock-outs after payment | Unfulfillable orders | Sync stock regularly; auto-refund or notify within 24 h |
| Thin margins | Unprofitable | Enforce minimum markup; track per-order profit |
| Chargebacks / fraud | Revenue loss | Use payment provider fraud tools; clear policies |
| Low trust in new store | Low conversion | Policy pages, contact info, secure checkout badges, reviews |
| Product quality inconsistency | Returns | Order samples before listing |

---

## 9. Milestones

| Phase | Scope | Target |
|---|---|---|
| **M0 – Setup** | Pick niche + supplier, finalize PRD, design wireframes | Week 1 |
| **M1 – Core Store** | Catalog, product pages, cart | Weeks 2–3 |
| **M2 – Checkout & Payments** | Checkout, payment, confirmation emails | Week 4 |
| **M3 – Admin & Fulfillment** | Product/order management, supplier forwarding, tracking | Weeks 5–6 |
| **M4 – Polish & Launch** | Policy pages, SEO, performance, testing | Week 7 |
| **M5 – Post-launch** | Analytics review, P1 features | Week 8+ |

---

## 10. Open Questions

- [ ] What niche/category will the store focus on?
- [ ] Which supplier(s) and do they offer an API?
- [ ] Which regions will you ship to at launch?
- [ ] Which payment provider is available for your business setup?
- [ ] Will order forwarding be automated or manual in the MVP?
- [ ] What is the return policy (who pays return shipping)?
- [ ] Budget for ads/marketing?

---

## 11. Out of Scope / Future Ideas

- Product reviews with photos
- Abandoned cart emails
- Upsells / bundles
- Multi-supplier routing by cost or speed
- Analytics dashboard (profit per product)
- Subscription products
