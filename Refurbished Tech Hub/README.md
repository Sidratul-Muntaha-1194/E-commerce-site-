# Refurbished Tech Hub — Static Build

Bangladesh's trust-centric marketplace for verified refurbished tech.
Pure HTML / CSS / JavaScript — **no build step, no backend, no PHP required.**
All data (auth, cart, orders, disputes, wishlist) is stored in `localStorage`.

## What's inside

```
refurbished-tech-hub/
├── index.html              ← Homepage (hero, featured products, categories, escrow timeline)
├── css/style.css           ← Full design system (dark theme, glass, gradients)
├── js/data.js              ← Mock catalog, categories, escrow flow, grading engine
├── js/app.js               ← Auth, cart, wishlist, orders, header/footer, icons
├── assets/                 ← (drop your own images here)
└── pages/
    ├── products.html             ← Shop with filters + sort
    ├── product.html              ← Detail (gallery, grading report, escrow timeline)
    ├── categories.html           ← All categories grid
    ├── category.html             ← Single category
    ├── search.html               ← Live search
    ├── cart.html                 ← Cart with totals + escrow fee
    ├── checkout.html             ← Multi-step checkout
    ├── order-success.html        ← Confirmation
    ├── order.html                ← Order detail + escrow timeline + actions
    ├── wishlist.html             ← Saved items
    ├── login.html / register.html / forgot-password.html / reset-password.html
    ├── buyer-dashboard.html / buyer-orders.html / buyer-disputes.html / buyer-profile.html
    ├── seller-dashboard.html / seller-list-product.html / seller-products.html
    ├── seller-orders.html / seller-analytics.html
    ├── admin.html / admin-users.html / admin-listings.html / admin-escrow.html / admin-disputes.html
    └── about.html / contact.html / faq.html / terms.html / privacy.html
```

## Run it

**Option 1 — open directly**
Double-click `index.html`. Done.

**Option 2 — XAMPP / Apache**
1. Install XAMPP from https://www.apachefriends.org/
2. Copy this folder into `C:\xampp\htdocs\refurbished-tech-hub\` (Windows) or `/Applications/XAMPP/htdocs/refurbished-tech-hub/` (macOS).
3. Start Apache from the XAMPP control panel.
4. Open http://localhost/refurbished-tech-hub/

**Option 3 — any static server**
```bash
cd refurbished-tech-hub
python3 -m http.server 8000
# open http://localhost:8000
```

## Demo accounts (auto-seeded in localStorage)

| Role   | Email           | Password   |
|--------|-----------------|------------|
| Admin  | admin@rth.bd    | admin123   |
| Seller | seller@rth.bd   | seller123  |
| Buyer  | buyer@rth.bd    | buyer123   |

## Features implemented

- ✅ Premium dark UI matching the React version (Space Grotesk + Inter, glass, gradients)
- ✅ Product catalog with category / grade / price filters and sort
- ✅ Product detail with image gallery, grading report, escrow timeline
- ✅ Cart, wishlist, multi-step checkout, bKash/Nagad/Card simulation
- ✅ Order tracking with 6-stage escrow state machine
- ✅ Auth (register / login / logout / forgot / reset) with role-based redirects
- ✅ Buyer dashboard (orders, wishlist, disputes, profile)
- ✅ Seller hub (live auto-grading on listing form, products, orders, analytics SVG chart)
- ✅ Admin panel (users, listings, escrow control with force-release/refund, dispute resolution)
- ✅ Static pages: About (how escrow works), Contact, FAQ, Terms, Privacy
- ✅ Fully responsive

## Reset data

Open DevTools → Application → Local Storage → clear everything. Demo accounts re-seed on next load.
