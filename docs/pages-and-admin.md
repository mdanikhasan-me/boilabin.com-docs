# Pages and admin guide

Boilabin groups its Next.js App Router pages by job so the storefront, checkout, customer account, and `/admin` dashboard stay separated and easy to follow.

## Storefront browsing

### Home (`/`)

The homepage opens with promotional banners and sections for featured products, best sellers, new arrivals, and department shortcuts.

### Categories and departments (`/category` and `/category/[slug]`)

`/category` lists the full department directory across Electronics, Fashion, Home & Appliances, Beauty & Health, Sports & Fitness, Books & Stationery, Gaming, and Toys & Collectibles. Opening any department or subcategory at `/category/[slug]` shows filtered product grids with sorting, price limits, rating filters, and stock filters.

### New arrivals (`/new-arrivals`) and search (`/search`)

`/new-arrivals` collects recently added catalog items. `/search` handles full catalog search with URL backed filter state, sorting, pagination at 24 products per page, recent searches, and header autocomplete suggestions.

### Product pages (`/products/[slug]`)

Each product page combines the image gallery, variant picker (updating price, SKU, photo, and stock per option), purchase actions, product details and specification table, customer reviews (10 per page), and related products.

## Shopping lists and checkout

### Cart (`/cart`), wishlist (`/wishlist`), and compare (`/compare`)

Shoppers can review items inside the slide out cart drawer from anywhere on the site or open the full `/cart` page to adjust quantities (up to 10 per item) and test coupon codes. `/wishlist` holds saved items, and `/compare` lines up to 4 products next to each other across price, availability, and specs.

### Checkout (`/checkout`)

Checkout uses its own stripped down layout so the main header navigation does not get in the way. Customers pick a saved delivery address or enter a new one, choose delivery details, apply a coupon code, review totals, pick an available payment option, and submit the order. Browser drafts save per account and browser tab for 24 hours and clear automatically after checkout or sign out.

### Order confirmation and lookup (`/order/[orderNumber]/confirmation` and `/track-order`)

After placing an order, customers land on a confirmation screen with their order summary and invoice link. `/track-order` lets buyers check order progress using their order details.

## Customer account and authentication

### Login and signup (`/auth/login` and `/auth/register`)

Accounts support email and password credentials alongside Google sign in, using shared normalization and password rules across registration and login.

### Account area (`/account`)

Protected by session middleware, the account section includes:

* `/account` overview and navigation.
* `/account/profile` personal profile settings.
* `/account/addresses` saved Bangladesh delivery addresses with default address selection.
* `/account/orders` order history list.
* `/account/orders/[id]` full order timeline, status updates, and return request controls.
* `/account/orders/[id]/invoice` invoice view and downloadable single page PDF invoice.

## Help and policy pages

Support and policy pages have their own routes: `/about`, `/articles`, `/contact`, `/faq`, `/help`, `/payments`, `/shipping`, `/returns`, `/privacy`, and `/terms`.

## Admin workspace (`/admin`)

The `/admin` area uses its own sidebar layout, strict role checks, and no cache headers. Every major store job has a dedicated section:

* Overview and analytics: `/admin/dashboard` shows store totals and trends, and `/admin/reports` provides deeper sales breakdowns and exports.
* Catalog and stock: `/admin/products` (list, create, edit with gallery and variant editor), `/admin/categories` (hierarchy and media), and `/admin/inventory` (stock tracking and adjustments).
* Orders and returns: `/admin/orders` (filtering, manual order creation at `/admin/orders/new`, status and payment updates at `/admin/orders/[id]`) and `/admin/returns` (reviewing and updating customer return requests).
* Customers and feedback: `/admin/users` (account management and role checks) and `/admin/reviews` (moderating pending, approved, and rejected customer reviews).
* Promotions and content: `/admin/banners` (homepage hero artwork), `/admin/coupons` (percentage or fixed discount rules and eligible categories), `/admin/content` (homepage sections), and `/admin/notifications` (composing and managing notifications).
* Store control: `/admin/settings` (shipping rates and shop configuration) and `/admin/profile` (signed in admin profile).
