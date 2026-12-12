# restaurant-menu

An interactive restaurant menu for a fictional restaurant, *Saffron & Sage*. It is one self-contained `index.html` with no build step and no external dependencies.

## Features

- Sticky toolbar with search, sort (price, rating, calories) and dietary filter chips (vegan, vegetarian, gluten-free, spicy, under $15, …)
- Category tabs that track your scroll position, plus a "Chef's picks" carousel
- Item detail dialog with required and optional modifiers (spice level, rice, protein add-ons, size), quantity and special instructions; the price updates live
- Order drawer: per-line quantity editing, pickup or delivery, tip presets, tax and total
- Light and dark theme (follows the system setting, with a manual toggle), responsive layout down to phone width, keyboard support, reduced-motion support
- The cart, tip, order mode and theme persist in `localStorage`

## Deploy on OpenShift

Deploy it the same way as `html-helloworld`, with the Apache httpd S2I builder:

```sh
oc new-app --name restaurant-menu \
  httpd~https://github.com/<you>/DO288-apps \
  --context-dir restaurant-menu
oc expose svc/restaurant-menu
```

## Run locally

```sh
cd restaurant-menu && python3 -m http.server 8080
```
