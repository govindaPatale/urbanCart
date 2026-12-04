# UrbanCart

A fictional, responsive ecommerce website for Adobe Customer Journey Analytics training. Plain HTML, CSS, and JavaScript. No installation, framework, build step, external fonts, or external image requests.

## Publish on GitHub Pages

1. Create a GitHub repository named `urbancart` (public for the simplest GitHub Free setup).
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root. The `index.html` file must be at the root, not inside an additional `urbancart` directory. If uploading through the GitHub website, use **Add file > Upload files**, then commit. The only required website file is `index.html`.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then Save.
6. Wait for the Pages deployment to succeed. Open the website URL displayed in Settings > Pages, typically `https://YOUR-USERNAME.github.io/urbancart/`.

Reference: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## What works

- All 24 products with the SKU, category, and price values from the UrbanCart training product lookup.
- Category filtering, product search, price/name sorting, product detail dialogs.
- Shopping bag with quantities, item removal, totals, and local persistence.
- Demo checkout with synthetic city selection, confirmation, and unique order ID.
- No payment processing, shipping, account authentication, or real personal details.
- A synthetic shopper ID persists per browser. **Demo shopper** allows switching IDs. Use `UC-P000123` to test a join to the existing training profile dataset. A newly generated `UC-LIVE-...` ID will not match those historical profile rows unless you add a matching row.
- **Reset demo** resets the bag and local event history and creates a fresh shopper. It does not delete data already sent to Adobe after Adobe collection is enabled.
- A collapsible training event log and JSON export.

## Adobe preparation

Adobe collection is intentionally not connected yet. There is no Adobe embed code or SDK in this version.

Every business action emits a native `uc-event` on `document`. Its `detail` object contains the event data. The latest 200 events are available through `window.ucEvents`, `window.UrbanCart.events`, and `window.dataLayer` (entries named `uc-event`). These logs are browser-local and are not a server dataset. They include extra debugging properties that must be explicitly mapped or omitted when constructing XDM against your actual schema.

Events: `page_view`, `product_view`, `add_to_cart`, `remove_from_cart`, `cart_view`, `checkout_start`, `order_completed`, `search`, and `category_view`.

Fields include `_id`, UTC `timestamp`, `eventType`, `personId`, `sessionId`, `eventName`, `eventSource`, `pageName`, `sku`, `productCategory`, `orderId`, `orderValueINR`, and `quantity`.

For purchases, `orderValueINR` is the complete order total and `quantity` is the total units. `products` contains line items: `sku`, `quantity`, and `unitPriceINR`. For multiple-product purchases, the scalar `sku` is blank: map line items into `productListItems` if you need standard product-level reporting. Do not sum the order total once for every product.

Next setup step: add the Adobe Tags development embed code at the marked location in the `<head>`; map the native events to your actual XDM schema; send them through Web SDK to the training datastream and AEP dataset. Choose one collection handler per business event. Handle/replay the initial queued page view after Tags is ready so that the async library does not miss it; do not also create a second page-view event with a different ID.

## Quick website check

1. Open the site and confirm 24 products appear.
2. Open Wireless Earbuds, add it to the bag, then add two Sunscreens.
3. Open the bag: 3 units, total INR 4,797.
4. Continue to checkout, choose a demo city, accept the simulation checkbox, and place the order.
5. Confirm the order total is INR 4,797 and the bag is empty.
6. Expand the training event log; confirm one `order_completed` with that total.
7. Try filters/search and a narrow/mobile viewport.

JavaScript syntax and business logic checks passed for initialization, catalog count, cart totals, quantity limits, successful checkout, duplicate-purchase prevention, event IDs, timestamps, category filtering, and empty search results. Rendered browser QA and GitHub deployment still need checking after upload.
