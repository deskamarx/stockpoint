# Stockpoint — Mohammadpur Stock Point

Single-file, offline-first counter app for **Mohammadpur Stock Point** (DXN products): point of sale,
orders, inventory, customers, reports, a PV planner and shop settings.

- **Live app:** https://deskamarx.github.io/stockpoint/
- **Signed Android APK (v2.1.0):** https://github.com/deskamarx/stockpoint/releases/tag/v2.1.0

## v2.1 redesign

Deep teal-green canvas, marigold headers and CTAs, cream high-radius cards, category tiles,
warm orange prices, green Add buttons, floating cart bar and a dark pill mobile navigation.

## Features

- 47 DXN products and 43 embedded product photos; 3 embedded fonts; zero network calls at runtime.
- Dashboard with today's sales, monthly PV ring, category tiles, low stock and recent orders.
- POS with category tiles, member/retail pricing, cart, discounts, cash/bKash/Nagad/Card/Due,
  cash change, hold/resume and printable receipt.
- Orders, inventory with movement ledger and stock adjust, customers, reports, PV planner,
  settings with integration config and JSON backup/restore.
- All data stays in browser `localStorage`; demonstration data is seeded relative to today.

The `index.html` file in this repository is the complete production app. The APK wraps the same
build in a native WebView and adds Android back/theme/file-save bridges.

_Built for Mohammadpur Stock Point · DXN. Wealth through health._
