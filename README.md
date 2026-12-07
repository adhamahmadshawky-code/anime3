# The Anime House

An anime merchandise storefront for Egypt: a catalogue with category, search and
price filters, a cart drawer, and a checkout that hands the order to WhatsApp
instead of taking payment. React 18 + TypeScript + Vite + Tailwind. No backend,
no database: the app is the whole product.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # tsc --noEmit && vite build  ->  dist/
npm run preview
```

## Where things live

```
src/data/products.ts        the catalogue: 10 products, prices in EGP
src/types.ts                Product / CartItem / filter types
src/App.tsx                 storefront state: filters, sort, cart, checkout, dashboard switch
src/context/CartContext.tsx cart state
src/components/             Navbar, Hero, ProductCard, ProductModal, CartDrawer,
                            CheckoutModal, AdminDashboard, FeaturedCollections, ...
tailwind.config.js          brand colours (orange #F47A20 on near-black)
```

## Before this can go live

- `src/components/WhatsAppButton.tsx` still points at `https://wa.me/201000000000`,
  a placeholder. The real number has to go there, or orders go nowhere.
- Product photos are Unsplash stock; the real photos belong in the catalogue.
- The dashboard behind the "Store Dashboard" link in the top bar is a client-side
  view over local state: no login, no persistence. It shows the admin screens,
  it is not a working back office.
- Checkout takes no payment. It builds a WhatsApp message. Shipping is free over
  1500 EGP and 80 EGP below that (`src/components/CartDrawer.tsx`).

## Tests

None. `npm run build` type-checks the whole tree with `tsc --noEmit` first, which
is the only automated check in the repo.
