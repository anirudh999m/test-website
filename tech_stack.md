# Tech Stack: Dropshipping Website

**Recommendation:** Launch on **Shopify + a dropshipping app** (fastest path to revenue). Move to the **custom stack** (Next.js + Medusa) only if you need full control or want the build to double as an engineering project.

---

## 1. Decision Summary

| Layer | Path A: Hosted (recommended to launch) | Path B: Custom build |
|---|---|---|
| Storefront | Shopify theme (Dawn / Liquid) | Next.js (React, TypeScript) |
| Commerce backend | Shopify | Medusa.js (Node.js) |
| Database | Managed by Shopify | PostgreSQL |
| Payments | Shopify Payments / Razorpay / Stripe | Stripe / Razorpay |
| Supplier automation | DSers, CJdropshipping, Zendrop | Supplier APIs + custom workers |
| Hosting | Shopify | Vercel (frontend) + Railway/Render (backend) |
| Cost to start | ~$30-40/mo | ~$0-25/mo + your time |
| Time to launch | Days | 4-8 weeks |

---

## 2. Path A: Hosted Stack

### Core
- **Platform:** Shopify (Basic plan)
- **Theme:** Dawn (free, fast) with light customization
- **Domain:** Namecheap / GoDaddy / Cloudflare Registrar

### Dropshipping
- **Product sourcing and order routing:** DSers (AliExpress), CJdropshipping, or Zendrop
- **Price/stock sync:** handled by the app, set auto-sync on

### Payments
- Shopify Payments (where supported), otherwise **Razorpay** or **Stripe**
- Add **PayPal** for international buyers
- Add **COD** only if your market needs it (higher return risk)

### Marketing and Analytics
- **Email/SMS:** Klaviyo or Shopify Email
- **Analytics:** GA4 + Meta Pixel + Shopify Analytics
- **Reviews:** Judge.me or Loox
- **SEO:** built-in + Smart SEO app

---

## 3. Path B: Custom Stack

### Frontend
- **Framework:** Next.js (App Router) + TypeScript
- **Styling:** Tailwind CSS
- **State/data fetching:** TanStack Query
- **Hosting:** Vercel

### Backend
- **Commerce engine:** Medusa.js (products, carts, orders, discounts)
- **Runtime:** Node.js
- **Database:** PostgreSQL (Neon / Supabase / Railway)
- **Cache/queues:** Redis + BullMQ (order forwarding, stock sync jobs)
- **Search:** Meilisearch or Algolia

### Integrations
- **Payments:** Stripe / Razorpay (webhooks for order confirmation)
- **Supplier:** CJdropshipping API or AliExpress DS API
- **Email:** Resend or Postmark
- **File/image storage:** Cloudflare R2 or S3 + CDN
- **Auth:** Medusa built-in or Auth.js

### DevOps
- **Repo:** GitHub
- **CI/CD:** GitHub Actions
- **Monitoring:** Sentry (errors), UptimeRobot (uptime)
- **Secrets:** environment variables via host dashboard (never commit)

---

## 4. Architecture (Custom Path)

```
Customer
   │
Next.js storefront (Vercel)
   │  REST/GraphQL
Medusa backend (Railway/Render)
   ├── PostgreSQL   (products, orders, customers)
   ├── Redis/BullMQ (background jobs)
   ├── Stripe/Razorpay (payments + webhooks)
   └── Supplier API (order forwarding, stock/price sync)
```

### Core order flow
1. Customer pays → payment webhook confirms
2. Order saved in DB, status `paid`
3. Background job forwards order to supplier API
4. Supplier returns tracking → saved to order
5. Customer emailed tracking link

---

## 5. Must-Have Pages and Features

- Home, collection, product, cart, checkout
- Shipping policy, refund policy, privacy policy, terms (required for payment gateways)
- Contact page + support email
- Order tracking page
- Mobile-first layout (most dropshipping traffic is mobile)
- Page speed target: LCP under 2.5s

---

## 6. Estimated Monthly Costs

| Item | Path A | Path B |
|---|---|---|
| Platform / hosting | $29-39 | $0-25 |
| Domain | ~$1 | ~$1 |
| Supplier app | $0-20 | $0 |
| Email tool | $0-20 | $0-20 |
| Payment fees | ~2-3% + fixed per sale | ~2-3% + fixed per sale |

---

## 7. Risks and Notes

- **Supplier reliability:** slow shipping and stockouts are the top cause of refunds; test-order every product
- **Margins:** price in payment fees, ad costs, and refunds before choosing products
- **Compliance:** display accurate shipping times; follow consumer laws of your target market
- **Custom path:** you own security, PCI scope (use hosted checkout from Stripe/Razorpay), and maintenance

---

## 8. Suggested Rollout

1. Validate with **Path A** (1-2 weeks, 5-10 products)
2. Run small paid tests; track conversion and refund rate
3. If the business works and needs custom logic, migrate to **Path B**
