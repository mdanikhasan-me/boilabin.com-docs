# Product overview

Boilabin is an online marketplace in Bangladesh built from scratch by MD Anik Hasan. One Next.js application covers both the shopping website customers visit and the `/admin` workspace used every day to manage products, orders, returns, and store settings.

## Shopping experience

Everything starts with finding the right product without wading through clutter. The homepage highlights featured items, best sellers, and new arrivals alongside promotional banners. From the top navigation or mobile drawer, shoppers can browse eight departments: Electronics, Fashion, Home & Appliances, Beauty & Health, Sports & Fitness, Books & Stationery, Gaming, and Toys & Collectibles.

Search and category pages let visitors narrow down results by keyword, category, price range in BDT (`Tk`), stock status, and rating, showing 24 products per page. Search also checks product aliases so common alternate names still surface the right listing.

On a product page, buyers can flip through photo galleries, switch between color, size, or storage variants, see exact stock status, read spec tables, browse related items, and check customer reviews (10 per page).

## Taking time before buying

People rarely buy on the first click, especially on mobile. Boilabin keeps a few simple tools handy while you compare options:

* Wishlist to bookmark items for later.
* Comparison view supporting up to 4 products side by side.
* Cart drawer that stays synced with live subtotals, quantity controls (up to 10 units per item), coupon codes, and a running check toward the free delivery threshold.

## Bangladesh checkout and delivery

Checkout was built around local habits instead of retrofitting a generic foreign template.

All prices display in BDT (`Tk`). When someone types or pastes a Bangladesh mobile number (`013` through `019`), the form and server both normalize `+88`, spaces, parentheses, and Bengali digits automatically so valid local numbers do not get rejected for formatting quirks.

Delivery charges depend on the order subtotal and district:

* Inside Dhaka (`Dhaka`, `Dhaka District`, or `ঢাকা`): Tk 100.
* Outside Dhaka anywhere in Bangladesh: Tk 150.
* Orders of Tk 5,000 or more: free standard delivery.

Checkout also saves an automatic draft per signed in account and browser tab for 24 hours. Refreshing the page does not erase an address you just typed, and drafts clear automatically when you place the order or sign out.

Cash on Delivery is enabled by default. Local mobile banking gateways (`bKash` and `Nagad`) and card payments stay wired into the schema and checkout UI behind environment flags, ready to turn on once live merchant accounts are active.

## Accounts, tracking, and returns

Signed in customers can save multiple Bangladesh delivery addresses, view past orders, track order progress through `/track-order` or `/account/orders`, and download single page PDF invoices directly from their order page.

If an item arrives damaged or needs to go back, customers can open a return request from their order details. Return status moves clearly from requested to approved or rejected, then pickup, inspection, and refund.

## Running the store in `/admin`

Store management happens inside the private `/admin` dashboard. It covers product creation and editing with photo galleries and variants, category organization, quick inventory adjustments, order review and manual order entry, payment and delivery status updates, return handling, review moderation, percentage or fixed coupons with category rules, homepage banners and sections, customer notifications, dashboard charts and reports, store settings, and an audit log of admin actions.
