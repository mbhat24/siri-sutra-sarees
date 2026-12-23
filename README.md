# Siri Sutra — Sarees from Sirsi, Karnataka

A complete, production-ready storefront for a home-run saree boutique in Sirsi, Uttara Kannada, Karnataka.

**Live site:** https://mbhat24.github.io/siri-sutra-sarees/

**Brand:** Siri Sutra (ಸಿರಿ ಸೂತ್ರ)  
**Tagline:** Woven with grace. Chosen with love.

## What's included

- Editorial, mobile-first brand experience with custom logo mark, favicons, PWA icons and Open Graph image.
- Handpicked catalogue of 13 sarees across Silk, Cotton, Festive and Handloom collections.
- Search, category filters, saved sarees, sorting and quick-view product details.
- Persistent shopping bag with quantities, free-shipping progress and order summary.
- Checkout that collects delivery details and opens a ready-to-send order in email — or WhatsApp when a number is configured.
- Personal styling request form that opens a pre-filled email.
- FAQ accordion, shipping/exchange/care/privacy policies, 404 page, sitemap, robots.txt, JSON-LD structured data.
- Self-hosted fonts and local imagery; no build step and no third-party tracking.
- PWA manifest and service worker for installable/offline-friendly browsing.
- GitHub Pages-ready static site with `.nojekyll`.

## Run locally

No build step is required.

```bash
cd siri-sutra
python3 -m http.server 8080
```

Open http://localhost:8080.

## Personalise before launch

### 1. Contact and ordering settings

Edit `assets/js/config.js`:

```js
window.SIRI_SUTRA = Object.freeze({
  brandName: "Siri Sutra",
  email: "mbhat24@gmail.com",
  whatsappNumber: "", // e.g. "919876543210" — enables WhatsApp order buttons
  instagramUrl: "",   // e.g. "https://instagram.com/your-handle"
  freeShippingThreshold: 2999,
  flatShippingRate: 99,
  siteUrl: "https://mbhat24.github.io/siri-sutra-sarees/"
});
```

- **Email** is used for order requests, styling requests and policy contact.
- **WhatsApp** is optional. Add the number in international format without `+` and the checkout will show a “Send on WhatsApp” button. Without it, orders are sent by email.
- **Instagram** is optional and only shown where a link is wired in.

### 2. Products and pricing

Edit `assets/js/products.js`. Each product supports:

`id`, `name`, `category`, `price`, `mrp`, `image`, `alt`, `badge`, `fabric`, `color`, `border`, `blouse`, `occasion`, `care`, `description`, `details`.

The current catalogue, prices and descriptions are demo content. Replace them with real stock and accurate details before accepting orders.

### 3. Real product photos

Replace images in `assets/images/`:

- Product images: `720 × 900` (4:5), JPG.
- Hero image: `1400 × 1750` (4:5), JPG.
- Collection cards: `760 × 950` (4:5), JPG.
- Story/craft images: `900 × 1125` or `1100 × 825`, JPG.

Keep the filenames or update the paths in `assets/js/products.js` and `index.html`. Current photography is illustrative stock imagery — see `CREDITS.md`.

### 4. Business details

- Update the email and WhatsApp details in `assets/js/config.js`.
- Update the address/area in `index.html`, `policies.html` and the JSON-LD block in `index.html` if needed. The site intentionally avoids publishing a home street address; keep home visits by appointment only.
- Update canonical/Open Graph URLs in `index.html`, `policies.html`, `sitemap.xml` and `robots.txt` if you add a custom domain.
- Review shipping, exchange, payment and privacy language in `policies.html` against your actual practices.
- Replace the illustrative hero and product imagery with your mother's own saree photos.

## How ordering works

This is a static site, so there is no payment gateway or server. The order flow is intentionally personal:

1. Customer adds sarees to the bag.
2. Customer opens “Complete order”, fills in delivery details and reviews the order summary.
3. The order opens in the customer's email app (or WhatsApp if configured) as a ready-to-send message.
4. The boutique confirms availability, shares UPI/bank transfer details, and arranges dispatch.

Nothing is stored on the website. The bag and saved sarees live only in the visitor's browser using `localStorage`.

## Deployment

The site is deployed with GitHub Pages from the `main` branch root.

- Repository: https://github.com/mbhat24/siri-sutra-sarees
- URL: https://mbhat24.github.io/siri-sutra-sarees/

Any push to `main` updates the live site automatically. `.nojekyll` is included so GitHub Pages serves the static files directly.

## Project structure

```
siri-sutra/
├── index.html
├── policies.html
├── 404.html
├── manifest.webmanifest
├── sw.js
├── robots.txt
├── sitemap.xml
├── favicon.svg
├── icon-192.png
├── icon-512.png
├── apple-touch-icon.png
├── assets/
│   ├── css/styles.css
│   ├── fonts/
│   ├── images/
│   └── js/
│       ├── config.js
│       ├── products.js
│       ├── ui.js
│       └── shop.js
├── scripts/validate.mjs
├── .github/workflows/validate.yml
├── CREDITS.md
└── README.md
```

Run `node scripts/validate.mjs` to check local links, anchors, images, product IDs and JavaScript syntax. The same check runs in GitHub Actions on every push and pull request.

## Launch checklist

- [ ] Add the real business email and WhatsApp number in `assets/js/config.js`.
- [ ] Replace demo products, prices and descriptions with real stock.
- [ ] Replace stock photography with real saree photos.
- [ ] Confirm shipping charges, delivery timelines, exchange terms and payment methods.
- [ ] Add Instagram or other social links if available.
- [ ] Test an order end-to-end on a phone.
- [ ] Set up a custom domain (optional) and update canonical/sitemap URLs.
- [ ] Never commit API keys or GitHub tokens to this repository. If a token is ever shared in chat or logs, revoke and rotate it immediately.

## Image credits

Photography is used under the Unsplash License as illustrative styling imagery. Full credits are in [CREDITS.md](CREDITS.md) and on `policies.html#credits`.
