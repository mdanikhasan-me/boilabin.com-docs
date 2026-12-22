# Platform architecture

Boilabin is built as a single Next.js 15 application backed by PostgreSQL and Prisma, paired with a lightweight static export that powers the public preview on `boilabin.com` while full production hosting is finalized.

## Core stack

* Framework and UI: Next.js 15 (App Router), React 18, TypeScript, Tailwind CSS, Lucide icons.
* Forms, state, and validation: Zustand for cart, wishlist, and comparison state; React Hook Form with Zod schemas shared between browser forms and API handlers.
* Auth, data, and media: NextAuth v5 for sessions, PostgreSQL managed through Prisma, and Sharp for image processing.
* Infrastructure and checks: Docker for local PostgreSQL setup and GitHub Actions for automated validation and builds.

## Codebase layout

Inside the private source repository (`boilabin.com-source`), application code is split into four main folders:

* `src/app/` holds Next.js routes, layouts, and API endpoints grouped into `(store)`, `(checkout)`, `(admin)`, and `api/`. Route handlers stay thin: they verify auth, validate inputs, call a backend service, and return HTTP responses.
* `src/frontend/` keeps browser UI, hooks, styles, and stores grouped by feature (`account`, `admin`, `auth`, `banner`, `cart`, `checkout`, `content`, `home`, `product`, `saved-products`, and `search`), alongside shared `layout/` and `ui/` pieces.
* `src/backend/` owns database queries, transactions, authentication, catalog search and caching, order creation, PDF invoices, queued emails, media cleanup, security helpers, SEO generators, and admin operations.
* `src/shared/` holds pure rules and types safe for both browser and server, such as Bangladesh address and phone validation, Dhaka and outside Dhaka delivery fee math, coupon math, invoice labels, and public store config.

An automated structure checker runs in CI (`npm run check:structure`) to make sure no browser file accidentally imports database clients, server auth helpers, or private environment variables.

## Database schema

The Prisma schema defines 38 models and 11 enums (49 total definitions) in PostgreSQL, grouped into six domains:

1. Identity and delivery: `User`, `Account`, `Session`, `VerificationToken`, `PasswordResetToken`, `Address`, plus the `Role` enum (`CUSTOMER`, `SELLER`, `ADMIN`, `SUPER_ADMIN`).
2. Catalog: `Seller`, `Category`, `Brand`, `Product`, `ProductImage`, `ProductVariant`, `VariantOption`, `ProductAttribute`, `ProductSpec`, and `SellerStatus`.
3. Browsing and saved lists: `ProductView`, `Cart`, `CartItem`, `Wishlist`, `WishlistItem`, `CompareItem`, `RecentlyViewed`.
4. Orders, payments, and returns: `Order`, `OrderItem`, `OrderStatusHistory`, `Payment`, `ReturnRequest`, with enums for `OrderStatus`, `PaymentStatus`, `PaymentMethod` (`CASH_ON_DELIVERY`, `BKASH`, `NAGAD`, `STRIPE`, `BANK_TRANSFER`), and `ReturnStatus`.
5. Customer content and promotions: `Review`, `Coupon`, `Banner`, `HomepageSection`, `ContactMessage`, plus `ReviewStatus` and `CouponType`.
6. Operations: `EmailOutbox`, `ShippingZone`, `ShippingSettings`, `Notification`, `Setting`, `AuditLog`, and enums for notifications and email outbox events.

## Order safety and stock locking

Browser totals are treated strictly as a display preview. When an order request hits the server, the order creation pipeline runs in stages:

1. Load visible products and chosen variants from PostgreSQL, verify availability, and snapshot trusted prices.
2. Validate any coupon code against active dates, category restrictions, minimum totals, and usage caps.
3. Run a single database transaction that reserves both product stock and variant stock using conditional database writes, resolves and validates the delivery address and Bangladesh phone number, saves the order and payment record, increments coupon usage, and inserts the outgoing email events into `EmailOutbox`.

If an admin disables a variant or another shopper buys the last item a split second earlier, the conditional stock write fails, the whole transaction rolls back cleanly with a conflict response, and earlier stock deductions are restored.

## Invoices and queued emails

Invoices are generated on the server as single page PDFs using custom text wrapping, table layout, and PDF serialization modules, without spawning Chromium or a heavy external rendering service. Both the confirmation screen and the customer order page check order ownership before serving an invoice.

Order placement, payment confirmation, status changes, and return updates write events to `EmailOutbox` inside the same database transaction as the order change itself, using deduplication keys so retries never spam duplicate messages. A queue processor sends pending mail through Brevo, and a verified webhook endpoint records delivery statuses back to the database.

## Security, caching, and search metadata

Middleware (`src/middleware.ts`) checks session cookies on `/account` and `/admin` routes and attaches Content Security Policy headers across responses. API endpoints enforce request origin checks, body size limits, rate limits, and active user status checks against PostgreSQL. Account, checkout, order, and admin pages set strict no cache headers so private data is never cached in shared layers.

SEO helpers in `src/backend/seo/` generate canonical URLs, `robots.txt` rules, sitemaps, and JSON LD structured data for products, prices, stock availability, categories, breadcrumbs, and visible FAQs directly from real catalog data.

## Automated quality checks

Every pull request and push to `main` in the private source repository runs a GitHub Actions workflow against a disposable PostgreSQL 16 service container. It installs locked dependencies, runs static type, lint, and folder boundary checks, executes unit tests for delivery rules, coupons, and stock locking, runs `npm audit` on production dependencies, applies Prisma migrations cleanly, and compiles a full production build.

## Static preview vs production launch

Right now `boilabin.com` runs a static Next.js export (`output: 'export'`) hosted through GitHub Pages from a catalog snapshot. That lets visitors, testers, and partners explore the real storefront UI on phones and desktops without running a live database or exposing private code.

When dedicated application hosting and managed PostgreSQL go live on `boilabin.com`, the same storefront switches over from the static snapshot to live API routes, real customer accounts, saved addresses, live checkout, emails, invoices, order tracking, and the `/admin` dashboard.
