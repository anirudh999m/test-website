# Work Division: Dropshipping Website (4 Members)

**Team:** 2 frontend (F1, F2) + 2 backend (B1, B2). Task order follows `architecture.md`; stack follows `tech_stack.md`.

---

## 1. Roles at a Glance

| Member | Name | Primary ownership | Secondary ownership |
|---|---|---|---|
| **B1** | `TBD` | Medusa core, DB schema, payments, webhooks, auth, API contract, security | Policies (shipping, refund, privacy, terms) |
| **B2** | `TBD` | Supplier adapter, catalog sync, queues/workers, order forwarding, CI/CD, hosting, monitoring | Supplier selection, sample orders, pricing rules |
| **F1** | `TBD` | Storefront browsing (home, collection, product, search), design system, SEO, performance | Branding, product copy and images |
| **F2** | `TBD` | Cart, checkout, account, order tracking page, admin dashboard UI | Analytics/pixels, email templates, customer support flow |

**Pairs:** B1 + F2 (checkout and payments) | B2 + F1 (catalog and product data) | B1 + B2 (API and infra) | F1 + F2 (shared UI components)

---

## 2. Ownership Matrix

**O** = Owner | **C** = Consulted | **R** = Reviews

| Deliverable | B1 | B2 | F1 | F2 |
|---|---|---|---|---|
| Repo, branching rules, environments | C | O | C | C |
| CI/CD, hosting, secrets | R | O | | |
| Medusa setup and DB schema | O | C | | |
| API contract (endpoints and response shapes) | O | C | C | C |
| Auth and customer accounts (API) | O | | | C |
| Payment gateway and webhooks | O | R | | C |
| Supplier selection and sample orders | C | O | | |
| Supplier adapter and catalog import | C | O | C | |
| Pricing and margin rules | C | O | C | |
| Stock/price sync and auto-hide out-of-stock | | O | C | |
| Order forwarding worker, retries, tracking updates | R | O | | |
| Shared UI kit (buttons, forms, layout, tokens) | | | O | C |
| Home, collection, product, search pages | | C | O | |
| SEO, metadata, sitemap, page speed | | | O | |
| Cart UI and state | C | | C | O |
| Checkout UI and payment flow | R | | | O |
| Account and order tracking pages | C | C | | O |
| Admin UI for failed/stuck orders | C | R | C | O |
| Brand, product copy, images | | C | O | C |
| Policies and legal pages (content) | O | | R | C |
| Analytics, pixels, email templates | C | C | C | O |
| Monitoring, alerts, backups | R | O | | |
| End-to-end test orders | O | O | R | R |
| Security review | O | R | | |

---

## 3. 8-Week Plan

### Week 1-2: Foundation
| Member | Tasks |
|---|---|
| **B1** | Medusa project, Postgres schema, draft API contract (OpenAPI) |
| **B2** | Repo, Docker Compose (Postgres + Redis), staging environment, CI pipeline; choose supplier, order samples |
| **F1** | Next.js + Tailwind setup, design tokens, shared UI kit, brand palette and logo |
| **F2** | Routing structure, cart state design, mock API layer based on the draft contract |

**Exit:** Everyone runs the full stack locally; API contract v1 agreed and published.

### Week 3-4: Core Features
| Member | Tasks |
|---|---|
| **B1** | Cart, order and customer endpoints; payment sessions (test mode); webhook handlers with signature checks and idempotency |
| **B2** | Supplier adapter, catalog import, price rules; seed 20+ products into staging |
| **F1** | Home, collection, product pages wired to real API; search and filters |
| **F2** | Cart UI, checkout flow, hosted payment redirect, confirmation page |

**Exit:** A test customer can browse, add to cart, pay (test mode), and the order appears in the backend.

### Week 5-6: Fulfillment and Polish
| Member | Tasks |
|---|---|
| **B1** | Auth and accounts, refund endpoints, reconciliation job (gateway charges vs DB) |
| **B2** | BullMQ order-forwarding worker, tracking sync, stock/price sync schedule, retries and dead-letter queue |
| **F1** | SEO (metadata, sitemap, structured data), image optimization, mobile polish, LCP under 2.5s |
| **F2** | Account and order tracking pages, admin UI for failed/stuck orders, email templates, GA4 and Meta pixel |

**Exit:** Order flows from payment to supplier to tracking email without manual steps.

### Week 7: Hardening
| Member | Tasks |
|---|---|
| **B1** | Security review, rate limiting, input validation, policy and legal content |
| **B2** | Monitoring (Sentry, uptime), backups and restore test, alerts for `paid` but not `forwarded` after 30 min |
| **F1** | Cross-browser and device testing, accessibility pass, performance audit |
| **F2** | Checkout edge cases (failed payment, address errors, out-of-stock at checkout), error states |
| **All** | 3+ real low-value test orders end to end |

**Exit:** Test orders delivered; no stuck orders; Lighthouse mobile score 85+.

### Week 8: Launch
| Member | Tasks |
|---|---|
| **B1** | Switch gateway to live mode, verify live webhooks |
| **B2** | Production deploy, DNS, final monitoring check |
| **F1** | Final content and SEO check, launch-day performance watch |
| **F2** | Live analytics verification, support inbox and refund flow ready |
| **All** | Daily order review for the first two weeks |

---

## 4. Interfaces and Handoffs

| From | To | Artifact | When |
|---|---|---|---|
| B1 | F1, F2 | API contract (OpenAPI spec) and a mock server | End of Week 1 |
| B2 | F1 | Seeded catalog on staging | Week 3 |
| B1 | F2 | Payment session and webhook behavior doc | Week 3 |
| F1 | F2 | Shared UI kit published in the repo | Week 2 |
| B2 | B1 | Supplier order and tracking data shape | Week 4 |
| F2 | B2 | Admin UI requirements for failed orders (what data is needed) | Week 4 |

**Rule:** Frontend never waits on backend. Build against the mock server, then swap to the real API.

---

## 5. Working Agreements

- **Repo layout:** monorepo with `/apps/storefront`, `/apps/backend`, `/packages/ui`, `/docs`
- **Branching:** `main` always deployable; branches named `feature/<member>-<task>`; merge by pull request
- **Review rules:** frontend PRs reviewed by the other frontend member; backend PRs by the other backend member; payment and webhook changes need both backend members
- **Conflict avoidance:** each member owns their directories; changes in shared areas (`/packages/ui`, API contract) need a heads-up in chat before merging
- **Standup:** 15 minutes, Mon/Wed/Fri (done, next, blocked)
- **Weekly sync:** 45 minutes on Friday: demo, contract changes, next week's plan
- **Task board:** GitHub Projects with `Backlog`, `In Progress`, `Review`, `Done`
- **Decision log:** record supplier, pricing and stack decisions in `/docs/decisions.md`
- **Definition of done:** works on staging, tested on mobile, no console errors, reviewed, docs updated

---

## 6. Cross-Training (Avoid Single Points of Failure)

| Area | Primary | Backup |
|---|---|---|
| Payments and webhooks | B1 | B2 |
| Supplier integration | B2 | B1 |
| Deploys and infra | B2 | B1 |
| Storefront pages and SEO | F1 | F2 |
| Checkout and admin UI | F2 | F1 |

Backup members shadow one PR review per week in the area they back up.

---

## 7. Risks

| Risk | Owner | Mitigation |
|---|---|---|
| API contract changes break the frontend | B1 | Version the spec; announce changes at least 1 day ahead |
| Supplier API slow or limited | B2 | Adapter interface allows a second supplier; cache catalog data |
| Payment gateway account delays | B1 | Submit business details and policies in Week 2, not Week 7 |
| Frontend/backend imbalance in Week 1-2 | F1, F2 | Use the mock server; frontend also drafts policy pages and brand assets |
| Lost orders from webhook bugs | B1, B2 | Idempotent handlers, reconciliation job, stuck-order alert |
| Merge conflicts in shared UI kit | F1 | F1 owns `/packages/ui`; F2 requests changes via PR |
