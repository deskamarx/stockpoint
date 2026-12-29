# Stockpoint v2.2 — Mohammadpur Stock Point

A fresh, single-file, offline-first counter app for **Mohammadpur Stock Point** (DXN products): point of sale, order
fulfilment, inventory, customers, reports, a PV planner and shop settings.

**v2.2 courier automation:** Steadfast, Pathao and SCS API adapters — create consignments from packed orders, auto-dispatch paid orders, sync delivery statuses (manual or every 2 minutes), check balances, load Pathao stores/cities/zones, send cancellation requests, and record every event in the order timeline and notification log.

**v2.1 redesign:** deep teal-green canvas, marigold headers and CTAs, cream high-radius cards, category tiles, warm
orange prices, green Add buttons on product cards and a floating dark pill mobile navigation — inspired by the supplied
mobile food-ordering UI reference.

v2.1 enhancements: order share menu (WhatsApp / SMS / Email / copy), ship-order modal with courier/tracking/note, tracking edit + "Send update" message, in-app notification log (persisted, unread badge) for shipped/delivered events, order history stats (total revenue, average order, cancellations), customer email/SMS actions, and print services for receipts, order lists, and sales reports.

- **Live web app:** https://deskamarx.github.io/stockpoint/
- **Android APK (signed release):** https://github.com/deskamarx/stockpoint/releases/tag/v2.2.0

The shipped app is two identical standalone files:

| File | Purpose |
| --- | --- |
| `../index.html` | Primary build — open this in any modern browser |
| `../dxn-stockpoint.html` | Same file under a named copy, handy for sharing |

Everything (CSS, JavaScript, the 3 embedded WOFF2 fonts, the DXN catalogue and all 47 product photos) is inlined.
There is **no build step needed to run it** — just open the HTML file. The app works fully offline by default, and
all shop data lives in this browser's `localStorage`. When you configure courier API credentials in Settings → Courier
APIs, the app calls the chosen courier directly to create shipments, check status/balance and look up stores/cities/zones.
Courier keys are stored only on this device; nothing is sent to the live shop API unless you configure it.

---

## What's inside

| Route | Screen | Highlights |
| --- | --- | --- |
| `#/dashboard` | Overview | Greeting hero with today's revenue vs yesterday, month PV goal ring, today's takings, month revenue, average order, pending dues, 7/30-day revenue bars, low-stock list, recent orders |
| `#/pos` | Point of Sale | Searchable product grid with photos, category chips, Stock／Out states, member/retail pricing, cart with quantity steppers, extra discount (৳ or %), cash／bKash／Nagad／Card／Due, cash-change calculator, hold & resume carts, customer quick-add, checkout with receipt modal (print / WhatsApp share / POS print) |
| `#/orders` | Orders | Status chips (New, Packed, Shipped, Delivered, Due, Cancelled), search, order history stats (total revenue, average order, cancellations), order drawer with timeline, tracking, share menu (WhatsApp / SMS / Email / copy), print, mark paid / packed / shipped (with tracking) / delivered, cancel (restocks items), "Sell again", WhatsApp updates, CSV export |
| `#/inventory` | Inventory | SKU count, units, stock value, low/out highlights, catalogue and movement ledger tabs, search/category/status filters, stock adjust modal (set or add/remove) with reason and preview, restock-needed list, add／edit product, duplicate-SKU guard, CSV export |
| `#/customers` | Customers | Search, tier badges (New／Regular／VIP by lifetime spend), points, due amount, drawer with history, add／edit customer, "New sale" from a customer |
| `#/reports` | Reports | 7D／30D／90D ranges with period-over-period deltas, revenue trend chart, payment-method mix, category donut, top products table, CSV export |
| `#/pv` | PV Planner | Month PV progress, editable monthly target (preset chips + saved targets), budget, basis (retail／member), interest-profile picker, three ranked product plans (lowest spend, fewest items, best PV value), add a plan to the cart, copy plan |
| `#/settings` | Settings | Shop identity & receipt details, low-stock threshold, PV defaults, theme choice (light／dark／system), Courier APIs (Steadfast／Pathao／SCS credentials, auto-send, auto-sync, balance & catalog lookups), service connection info, backup export／import, reset demo data |

**Keyboard shortcuts**

- `F2` — jump to Point of Sale
- `/` — focus the current screen's search box (POS, Orders, Inventory, Customers)
- `Ctrl`／`⌘` + `K` — open the command palette (products, orders, customers, screens); `↑`／`↓` and `Enter` to pick, `Esc` to close
- `Esc` — close the top-most sheet, modal, drawer, palette or mobile sidebar

**Mobile**: below 1080 px the sidebar becomes a slide-in drawer; below 820 px a bottom tab bar and a sticky POS cart bar
appear, and order rows switch from a table to cards. The layout respects safe-area insets.

---

## Courier API setup (v2.2)

Open **Settings → Courier APIs**, enable dispatch, pick a default service and fill in the credentials for the couriers you use. Keys are masked and stored only in `localStorage["stockpoint.v2.state"]`.

| Service | Required fields | Default endpoints used |
| --- | --- | --- |
| **Steadfast** | Base URL (`https://portal.packzy.com/api/v1`), Api-Key, Secret-Key | `POST /create_order`, `GET /status_by_cid/{cid}` or `/status_by_invoice/{invoice}`, `GET /get_balance`, `POST /cancel_order` |
| **Pathao** | Base URL (`https://api-hermes.pathao.com`), Client ID, Client Secret, merchant username & password (or an existing access token), Store/City/Zone IDs | `POST /aladdin/api/v1/issue-token`, `POST /aladdin/api/v1/orders`, `GET /aladdin/api/v1/orders/{id}`, `GET /aladdin/api/v1/stores`, `GET /aladdin/api/v1/countries/1/city-list`, `GET /aladdin/api/v1/cities/{cityId}/zone-list`, `POST /aladdin/api/v1/orders/{id}/cancel` |
| **SCS** | Your SCS API base URL + API key/secret/merchant ID and your provider's create/status/balance/cancel paths | `POST /create-order`, `GET /status/{tracking}`, `GET /balance`, `POST /cancel/{tracking}` (all path overrides editable) |

Each provider card has **Test connection**, **Check balance**, and (for Pathao) **Load stores / cities / zones** with one-tap ID apply. Paths can be overridden per provider if your merchant account uses different routes.

**Order flow:** when a paid order is checked out with *Auto-send paid orders* on, it is dispatched immediately to the default service. Otherwise, mark it packed and tap **Ship order → Send to courier** to choose Steadfast, Pathao, SCS or Manual. The returned tracking/consignment ID is saved on the order, a notification is logged, and **Sync status** (per order or **Sync tracking** on Orders/Settings) maps remote statuses to Placed / Packed / Shipped / Delivered / Cancelled, restocks returned items on cancellation and sends a cancellation request to the courier. With *Auto-sync delivery status* enabled, shipments are polled every 2 minutes while the app is open.

**Browser CORS note:** courier APIs must permit browser cross-origin requests from your origin. If a provider blocks browser CORS, point Base URL at a proxy you control, or use the Android app (which allows direct HTTPS requests from its bundled WebView). Steadfast, Pathao and SCS credentials are never sent to the Stockpoint service API.

---

## Data & privacy

- `localStorage["stockpoint.v2.state"]` stores products, orders, customers, held carts, stock movements, cart, PV settings and shop settings.
- `localStorage["stockpoint.v2.theme"]` stores the theme preference (`light`, `dark` or `system`).
- `localStorage["stockpoint.v2.state.onboard"]` is a small launch counter (unused for gating; kept for continuity).
- First launch seeds a realistic demo shop **relative to today** (47 DXN products with opening stock, roughly three months of orders, 9 customers, stock movements), so the dashboard is never empty.
- If storage is unavailable or the saved state is corrupt, the app falls back to the seed data rather than failing to boot.
- The theme honours the OS `prefers-color-scheme` setting while in `system` mode.

**Integration config.** Settings → Integration displays the supplied service configuration. Keys are masked by default with reveal and copy buttons:

| Field | Value |
| --- | --- |
| Service | `helpdesk_dxn-stockpoint` |
| API key | `ji6wrbt1fdbpzv8ypzrtgbx4l0ggmmby` (masked in UI) |
| Secret key | `9sflina8my2rnwmwzfuveov4` (masked in UI) |
| Webhook URL | `https://deskamarx.github.io/api/v1/courier/webhook` |
| Status | `ACTIVE` |
| Webhook | `CONFIGURED` |
| API base | `https://dxn-stockpoint-api.helpdesk-amarx.workers.dev` |

These values are display-only constants in `js/data.js` (`INTEGRATION`). The app makes no network requests on load or
while you work; outbound URLs are opened only by user actions (WhatsApp share links, or courier API calls once configured
in Settings → Courier APIs).

**Backup / restore.** Settings → Backup exports the whole state as a JSON file (`stockpoint-backup-YYYY-MM-DD.json`).
Import accepts that file (or a raw saved state), validates it, keeps your current theme, and re-renders. "Reset demo
data" replaces everything except the theme with a freshly generated sample shop.

All money is in BDT and formatted with the `৳` symbol and `en-IN` digit grouping (whole taka for totals, up to two
decimals where needed).

---

## Building from source

Source lives in this folder. The build is a zero-dependency Node script.

```bash
cd stockpoint-src
node build.mjs
# -> Built index.html + dxn-stockpoint.html — 3795 KB (47 products, 47 SKUs using 43 embedded photos)
```

`build.mjs` inlines, in order:

1. `vendor/*.woff2` → `@font-face` rules (Instrument Serif regular + italic, Plus Jakarta Sans variable).
2. `assets/catalog.json` → `CATALOG_SEED`, merged with opening stock from `FALLBACK_STOCK` (skus missing from the map default to 14 units).
3. `assets/products/*` → unique images stored once as `IMG_FILES`, with `IMG_SKU` mapping each SKU to its file and `IMG[sku]` resolving to the data URL (several SKUs share one photo).
4. `styles/01-foundation.css` … `styles/07-redesign.css` (the v2.1 marigold/teal redesign layer).
5. `js/data.js`, `js/core.js`, `js/courier.js`, `js/ui.js`, `js/views.js`, `js/actions.js`, `js/drawers.js` — wrapped in one IIFE.

It then writes the same HTML to `../index.html` and `../dxn-stockpoint.html`.

### Source map

| Path | What it holds |
| --- | --- |
| `index.template.html` | App shell: sidebar, topbar, view container, footer, mobile nav, overlay roots |
| `build.mjs` | Bundler (fonts, catalogue, images, CSS, JS) |
| `js/data.js` | Constants, `INTEGRATION`, `DEFAULT_SETTINGS`, route metadata, SVG icon set, seeded customers／orders／movement generator |
| `js/core.js` | State load/save/hydration, formatters, phone/WhatsApp helpers, stats & series, badges, receipts, CSV/backup export, PV plan solver, charts |
| `js/ui.js` | Icons, overlays (modal／drawer／sheet／palette), toasts, notifications, quick guide, "More" sheet, command palette, sidebar |
| `js/views.js` | The eight screen renderers and shared view helpers |
| `js/actions.js` | Cart & checkout logic, order lifecycle, inventory actions, customers, PV controls, settings, backup／import／reset, helper utilities |
| `js/drawers.js` | Receipt, discount, adjust-stock, restock, product and customer forms, customer drawer, held-carts modal, the action dispatcher, delegated event handlers, keyboard shortcuts, `boot()` |
| `styles/01-foundation.css` | Design tokens (light + dark themes), reset, typography, buttons, forms, chips, tables, badges |
| `styles/02-shell.css` | Sidebar, topbar, mobile nav, dashboard, hero, goal card, charts |
| `styles/03-pages.css` | POS, orders, inventory, customers, reports, PV, settings, receipts |
| `styles/04-overlays.css` | Modals, drawers, bottom sheets, palette, toasts, print rules |
| `styles/05-responsive.css` | Breakpoints from 1240 px down to 390 px |
| `styles/06-fixes.css` | Targeted refinements (mobile tables, toolbars, small-screen polish) |
| `styles/07-redesign.css` | v2.1 visual redesign: marigold/teal tokens, hero, category tiles, product cards, cart, pill mobile nav |
| `assets/catalog.json` | The 47-product DXN catalogue: SKU, name, category, retail/member price, PV, source image |
| `assets/products/` | Product photographs (43 unique files) |
| `vendor/` | Embedded fonts |
| `js/courier.js` | Steadfast, Pathao & SCS API adapters, auth/token handling, status mapping |
| `test/smoke.cjs` | End-to-end DOM test harness (184 checks) |
| `test/textscan.cjs` | Scans every route and overlay for stray `undefined`, `NaN`, `[object Object]`, `null` text |

### Common customisations

- **Shop name, address, phone, receipt footer** — defaults in `DEFAULT_SETTINGS` (`js/data.js`) or live in Settings.
- **PV defaults** — `pvTarget`, `pvTargets`, `pvBudget` in `js/data.js`.
- **Opening stock** — `FALLBACK_STOCK` in `build.mjs`; low-stock default is `lowAt: 6` there and editable per product / in Settings.
- **Catalogue** — replace or extend `assets/catalog.json` (fields: `sku`, `name`, `category`, `retail_price`, `member_price`, `pv_points`, `image`) and add photos to `assets/products/`.
- **Integration details** — `INTEGRATION` in `js/data.js`.
- **Colours & type** — CSS custom properties at the top of `styles/01-foundation.css` (`:root` for light, `[data-theme="dark"]` for dark).
- **Copy & screens** — `js/views.js`; behaviour in `js/actions.js` and `js/drawers.js`.

After changing source files, run `node build.mjs` again.

---

## Tests

The tests run the built `index.html` in [happy-dom](https://github.com/capricorn86/happy-dom). They cover the v2.1 redesign too: dashboard category tiles, POS category tile chips with icons, and product card Add actions. They are not needed at
runtime.

```bash
# from stockpoint-src/
npm install --no-save happy-dom          # or point NODE_PATH at an existing install
node test/smoke.cjs                      # 184 checks: 184 passed
node test/textscan.cjs                   # 0 stray values, 0 errors
```

`smoke.cjs` covers all routes; POS add/increment/decrement/discount/cash-change/checkout/receipt print/share; member
checkout, dues and points; order filters, search, drawer lifecycle (paid, packed, shipped, tracking copy, delivered,
cancel with restock, sell again); held carts; the cart bottom sheet; inventory filters, adjust (set/add/remove),
add/edit product, duplicate-SKU guard, movements, restock list, CSV export; customers search/add/edit, new sale, add
from POS; reports ranges and CSV export; PV target/budget/basis, plan-to-cart, copy, reset; settings integration
config, key masking/reveal/copy, theme, shop save, backup export/import, reset; palette search/keys; F2 and `/`
shortcuts; notifications, help, More sheet, sidebar; the skip link and in-page hash guard.

### Verified in this build

- Build freshness: both outputs are byte-identical and rebuilt after the last source edit.
- 184/184 smoke checks pass with zero runtime errors; 7 runtime-only `.js` files pass `node --check`.
- `textscan` reports zero `undefined`／`NaN`／`[object Object]`／`null` text across routes, modals, drawers and sheets.
- Every `<button>` in the template and generated views has an explicit `type`; every `<img>` has `alt`; the template has no duplicate IDs; all CSS custom properties used are defined.
- No missing/external resources: the only URL literals in the output are the SVG namespace, `wa.me` share links, the integration API base and the webhook URL.

### Known environment limits

- No real browser render was captured in the AndCode PRoot sandbox: the bundled headless Chromium aborts with a
  `Trace/breakpoint trap` on launch here, and the in-app Guest Browser was not connected during the build. Layout
  breakpoints, dark-theme tokens and print styles were reviewed statically rather than screenshotted. Open the file in
  a desktop or mobile browser for a final visual pass.
- The app is a single-device demo (localStorage); changes do not sync across devices or to any server.

---

Stockpoint v2.2 — built for Mohammadpur Stock Point · DXN. Wealth through health.
