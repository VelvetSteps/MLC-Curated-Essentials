# Jan's Curated Essentials — Flare-Day Shop landing page

A standalone page for your MLC Flare Essentials Amazon list, styled to match `mlc-and-me.higgsfield.app` (cream/plum/rust/teal, Inter, pill buttons). Built as one self-contained `index.html` — no build step, no dependencies.

## Adding or updating products

Open `index.html` and find the `PRODUCTS` array near the bottom (search for `EDIT ME`). Each product is one line:

```js
{ category: "drink", icon: "🧃", image: "images/your-product.jpg", name: "Your product name", blurb: "One line on why it helps.", link: "https://amzn.to/..." },
```

- `category` must be one of: `drink`, `eat`, `comfort`, `accessories`
- `image` is a relative path into the `images/` folder sitting next to `index.html`. Drop the product photo in there (any reasonable size — the CSS contains/scales it automatically) and point `image` at it.
- `icon` is an emoji fallback — shown only if `image` is left out, or if the image file fails to load. Keep it even when you add a photo; it's free insurance.
- `link` — the direct Amazon product link (or the full list link if you don't have one yet).
- Add as many objects as you like per category — the grid lays itself out automatically (3 columns → 2 → 1 on mobile).

**Important:** when you deploy, the `images/` folder has to go up to GitHub alongside `index.html` — it's not optional. If a product's `image` path doesn't resolve after deploying, the emoji fallback kicks in automatically rather than showing a broken image icon.

All 25 products currently on the page have real product photos.

## The Amazon list link

The list URL is stored once, at the top of the `<script>` block, as `AMAZON_LIST_URL`. Every button and card on the page reads from that one variable — if the list URL ever changes, you only need to update it in one place.

Current link: `https://www.amazon.co.uk/shop/sedgysminimedoggiedevotion/list/1A2JJ0MM6GW94?ref_=aipsflist`

## Deploying to Vercel

Same approach as your existing standalone site:

1. Push this folder to a new GitHub repo (e.g. `mlc-flare-essentials-shop`) — **including the `images/` subfolder**, not just `index.html`.
2. In Vercel, "Add New Project" → import that repo → deploy (no framework, no build settings needed — it's static HTML).
3. You'll get a `*.vercel.app` URL you can link to from Higgsfield and the handbook, same pattern as `mlc-microscopic-colitis.vercel.app`.

Every time you edit `index.html` and push to GitHub, Vercel redeploys automatically.

## Linking it in from Higgsfield / the handbook

Once deployed, add the Vercel URL as an external link — a nav item, a button in the Resources section, or a card near the newsletter CTA, matching how Reg's book link works now. Happy to help wire that up once you have the live URL.
