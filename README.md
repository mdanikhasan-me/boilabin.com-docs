<a id="boilabin"></a>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./public/assets/brand/identity/v20260722/svg/boilabin-logo-light-transparent.svg" />
    <img src="./public/assets/brand/identity/v20260722/svg/boilabin-logo-dark-transparent.svg" alt="Boilabin" width="260" />
  </picture>

  <p>Public documentation for <a href="https://boilabin.com">boilabin.com</a>, an online marketplace built from scratch in Bangladesh.</p>

  <p>
    <a href="https://boilabin.com"><strong>Visit boilabin.com</strong></a>
    &nbsp;·&nbsp;
    <a href="#why-i-built-boilabin">About</a>
    &nbsp;·&nbsp;
    <a href="#how-the-store-works">How it works</a>
    &nbsp;·&nbsp;
    <a href="./docs/README.md">Docs</a>
    &nbsp;·&nbsp;
    <a href="./docs/roadmap.md">Roadmap</a>
    &nbsp;·&nbsp;
    <a href="#license">License</a>
  </p>
</div>

<br />

<div align="center">
  <img src="./.github/assets/boilabin-preview.webp" alt="Boilabin storefront screens on mobile and desktop" width="100%" />
  <p><sub>Boilabin mobile and desktop storefront preview.</sub></p>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,prisma,postgres,docker,githubactions&theme=dark" />
    <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,prisma,postgres,docker,githubactions&theme=light" alt="Next.js, React, TypeScript, Tailwind CSS, Prisma, PostgreSQL, Docker, and GitHub Actions" />
  </picture>
</div>

This repository holds the public documentation for [boilabin.com](https://boilabin.com). The application code, database migrations, supplier details, and store records live in a separate private repository.

## Why I built Boilabin

Boilabin is my own online store in Bangladesh. I wanted to build both the shopping site customers browse and the `/admin` dashboard I open every day, so I could grow my own brand and run the shop my own way without bolting together five different tools.

In pure coding difficulty, an online store does not look scary on day one. The first couple of weeks move quickly once product cards and a basic cart appear on screen. The real weight shows up later when variants, preorders, coupons, shipping zones, invoices, returns, and stock counts all start leaning on each other. Change one assumption on a product page and something breaks in checkout or the order list.

Building the admin side changed my priorities fast. When you are the person using that dashboard every day, slow tables and extra clicks get annoying right away. Most of the work ended up going into practical details: keeping category browsing quick, locking stock safely inside database transactions when someone orders, normalizing local Bangladesh phone numbers, and making sure account, order, and checkout pages never serve stale cached data.

I wrote up [what happens when two people order the last item](https://mdanikhasan.com/work/boilabin/). For the transaction steps, see [order safety and stock locking](./docs/platform-architecture.md#order-safety-and-stock-locking).

## How the store works

### Browsing and deciding

Shoppers can jump in from homepage collections (featured items, best sellers, and new arrivals) or browse eight main departments: Electronics, Fashion, Home & Appliances, Beauty & Health, Sports & Fitness, Books & Stationery, Gaming, and Toys & Collectibles.

Search and category listings filter by keyword, category, price in BDT (`Tk`), stock status, and rating, showing 24 products per page. Product pages include image galleries, color, size, or storage variants, stock badges, spec tables, related items, and reviews. If someone is still deciding, they can save products to a wishlist, compare up to 4 items side by side, or leave items in the cart drawer with live subtotals and coupon codes.

### Checkout and Bangladesh delivery

Checkout is built around how people actually order in Bangladesh. Prices stay in BDT (`Tk`). Phone inputs accept local `013` to `019` mobile numbers even when pasted with `+88`, spaces, or Bengali digits, and clean them up using the same rule on both the form and the server.

Standard delivery costs Tk 100 inside Dhaka and Tk 150 outside Dhaka, and orders of Tk 5,000 or more qualify for free standard delivery. Checkout saves your form draft per account and browser tab for 24 hours so an accidental refresh does not wipe out your address. Cash on Delivery is active by default, while bKash, Nagad, and card gateways stay behind environment flags until merchant onboarding finishes.

When a buyer places an order, the server ignores browser totals and recalculates item prices, coupon rules, and delivery fees inside one PostgreSQL transaction. If a product or variant runs out of stock mid checkout, the transaction rolls back instead of overselling.

### After an order is placed

Customers can check order status from `/track-order` or inside `/account/orders`, manage saved delivery addresses, and download a single page PDF invoice generated directly on the server. If something goes wrong with a delivery, buyers can submit a return request that tracks through approval, pickup, inspection, and refund. Order and return updates are written into an `EmailOutbox` table in the same transaction so emails retry cleanly if the mail provider has a hiccup.

### Running the shop from `/admin`

The private `/admin` dashboard puts daily store work in one place. From there I can add or edit products, upload photos, adjust variant stock, create manual orders, update order and payment statuses, handle returns, moderate customer reviews, manage coupons and homepage banners, send customer notifications, check sales reports, edit store settings, and review audit logs.

## Live preview right now

Right now [boilabin.com](https://boilabin.com) serves a static export of the storefront UI so anyone can click through the homepage, departments, categories, search and filters, product pages, variants, wishlist, comparison screen, cart drawer, and help pages on desktop or phone. Live accounts, real checkout, emails, invoices, and the `/admin` workspace turn on once production backend hosting and PostgreSQL go live.

## Documentation

Read the guides in `docs/` for the full breakdown:

1. [Documentation index](./docs/README.md) lists every guide in this repository.
2. [Product overview](./docs/overview.md) covers the shopping flow, local delivery rules, and daily store tools.
3. [Pages and admin guide](./docs/pages-and-admin.md) walks through every storefront route and admin screen.
4. [Platform architecture](./docs/platform-architecture.md) explains the Next.js codebase layout, the 49 database definitions, stock locking, invoices, email queueing, security, and static preview setup.
5. [Launch roadmap](./docs/roadmap.md) shows what is live on `boilabin.com` today and what comes next.

## License

This repository is public so people can read the documentation and follow the project. You may not copy, reuse, modify, redistribute, host, or use the text, design, images, or brand assets without written permission. Read the full [Restricted Viewing License](./LICENSE) for details.

## Contact

* Storefront: [boilabin.com](https://boilabin.com)
* Author: [MD Anik Hasan](https://mdanikhasan.com/about/)
* GitHub: [@mdanikhasan-me](https://github.com/mdanikhasan-me)
