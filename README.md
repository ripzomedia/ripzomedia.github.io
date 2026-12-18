# NexaFit Store - GitHub Pages

Static single-file storefront for NexaFit (nexafitbd.com), hosted free on GitHub Pages.
No build step, no server, no database. Orders are sent as a WhatsApp message to the
business number from the checkout form.

## Files

- `index.html` - the whole store: markup, CSS and JavaScript in one file.
  The logo is embedded as a base64 data URI, so there are no binary assets.

## Updating products and prices

Open `index.html` and find the `PRODUCTS` array near the top of the `<script>` block
(search for `NexaFit store data`). Each product is one line:

```js
{id:5, name:"Wrist Wraps", price:449, compare:0, cat:"Support", stock:"in", badge:"BEST SELLER", img:"1583454110551-21f2fa2afe61"}
```

- `price` - selling price in taka.
- `compare` - struck-through old price; set `0` for no discount. The SAVE badge and
  red sale price appear automatically when `compare` is higher than `price`.
- `cat` - one of `Kits`, `Lifting`, `Support`, `Accessories`, `Apparel`.
- `stock` - `"in"`, `"low"` (shows the low-stock note) or `"out"` (greyed card,
  STOCK OUT badge, NOTIFY ME button).
- `badge` - small label such as `"BEST SELLER"` or `"BUNDLE & SAVE"`, or `""` for none.
- `img` - Unsplash photo id, loaded from `images.unsplash.com`. Replace with a real
  product photo URL later by editing the `IMG` helper above the array.

Other settings in the same block: `BELT_ADDON` (kit belt add-on price),
`WA_NUMBER` (order WhatsApp number), `FREE_OVER` (free delivery threshold, 1999).
Delivery charges (Dhaka 60 / outside 120) are set in the `deliveryFee` function and
in the checkout form labels - change both places together.

Best Sellers carousel order is the `BEST_IDS` list below the product data.

## Publishing

1. Push `index.html` (and this README) to the `main` branch of the public repository.
2. Repository Settings - Pages - Source: Deploy from a branch, `main`, `/ (root)`.
3. Custom domain: set `nexafitbd.com` in Pages settings, then at the domain registrar
   point the apex A records to GitHub Pages (185.199.108.153, 185.199.109.153,
   185.199.110.153, 185.199.111.153) and `www` CNAME to `<username>.github.io`.
   Keep existing MX/SPF records so email keeps working.
4. Enable "Enforce HTTPS" once the certificate is issued.

Every push to `main` republishes the site automatically within a minute or two.

## Notes

- Copy rule: no Roman Banglish anywhere. English headings and buttons, Bengali
  script for delivery, FAQ and form text. Hyphen "-" only.
- Product photos are reference images until real sample photos replace them.
- When hosting is bought later, this design moves to WooCommerce for a real
  admin backend and saved orders.
