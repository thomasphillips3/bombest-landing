# Bombest Audio site and store

The Bombest Audio home page and plugin store:

| Where | What | How it's served | Base path |
|---|---|---|---|
| https://bom.best | The Bombest Audio home page | The Cloudflare Worker, on the route `bom.best/*` | `/` |
| https://bom.best/audio | The store | The same Worker (`cloudflare/`) | `/audio/` |
| https://www.bombestaudio.com | The store | GitHub Pages, deployed by `.github/workflows/pages.yml` | `/` |

The rest of bom.best, `/beats` included, stays on S3/CloudFront behind Cloudflare. The Worker answers only the root and `/audio` paths and passes everything else through.

## Layout

| Path | What it is |
|---|---|
| `data/products.json` | Every product in the store. Add an entry here to add a product: the home page lists it and it gets its own page at `/<slug>/` |
| `store.config.json` | `STORE_OPEN` and the live links, two keys per product. A product names which keys it uses (`buyLinkKey`, `installerKey`). See "Adding a product" |
| `site/styles.css`, `site/images/` | Styles and images. The build fingerprints them into `assets/` so they can be cached forever |
| `site/static/` | Copied as-is to both builds (favicon) |
| `site/www-only/` | Copied only to the GitHub Pages build (CNAME, .nojekyll, the original logo URL) |
| `scripts/build.mjs` | Builds `dist/www`, `dist/bom-best/audio` and the bom.best home page at `dist/bom-best/index.html`. No dependencies |
| `scripts/check-config.mjs` | The deploy gate. With the store open it fails while any link is empty, not https, or still `REPLACE_ME`; with the store closed it only fails on a filled-in link that isn't a real https URL. A coming-soon product may leave its links empty |
| `scripts/check-links.mjs` | Checks every internal link in both builds resolves |
| `cloudflare/` | The Worker, `wrangler.jsonc` and its own `package.json` |

## Opening the store

`STORE_OPEN` in `store.config.json` is the switch.

- **`false`**: the store ships as "coming soon". No product page shows a Buy or Download button; each says the beta opens soon and gives the email address. Placeholder links are allowed.
- **`true`** (now): Buy and Download buttons appear, and `scripts/check-config.mjs` refuses every deploy until each product's payment link and installer URL is a real https URL. Coming-soon products are the exception, see below.

To open it: put the notarized installer's URL in `INSTALLER_URL`, set `STORE_OPEN` to `true`, run `node scripts/check-config.mjs` until it says "Ready to deploy", then deploy both places.

## Adding a product

Add an entry to `data/products.json` and two images to `site/images/`: `<slug>-720.jpg` and `<slug>-1440.jpg`. The build fails if either is missing. A product can also name a link preview image with `image.social` (1200x630, in `site/images/`); without one the preview uses the 1440 image.

**Links.** Each product has its own pair of keys in `store.config.json` and names them with `buyLinkKey` and `installerKey`:

| Product | `buyLinkKey` | `installerKey` |
|---|---|---|
| Black Bottom | `STRIPE_PAYMENT_LINK` | `INSTALLER_URL` |
| Overtone | `OVERTONE_STRIPE_PAYMENT_LINK` | `OVERTONE_INSTALLER_URL` |

New products use `<NAME>_STRIPE_PAYMENT_LINK` and `<NAME>_INSTALLER_URL`. Black Bottom keeps the unprefixed keys.

**Coming soon.** `"status": "coming-soon"` on a product is for one that has a page before it has a Stripe link and an installer. It gets its card and its full product page with the price and a "Coming soon" badge. It gets no Buy or Download button and no `/thanks/` or `/download/` page. `check-config.mjs` lets its two links stay empty strings. Both keys still have to exist in `store.config.json`, and a link that is filled in has to be a real https URL.

To release it: put the Stripe Payment Link and the installer URL in its two keys, delete the `status` line, run `node scripts/check-config.mjs`, then deploy. From there it behaves like Black Bottom.

**Copy that is per product.** The pages share one template, so anything that is only true of some plugins lives in the product's entry:

| Field | What it does | Without it |
|---|---|---|
| `controlsIntro` | The line above the Controls list | "Everything is on the face. No menus." |
| `cardNote` | The small note beside the price on the card | "Free trial in the plugin" (nothing while coming soon) |
| `trialNote` | What the trial does, in step 1 of "How the license works" | Step 1 only says to download the trial |
| `moveNote` | How to move a license to a new computer, in step 3 | Left out |
| `betaCodes` | `true` shows the "Beta tester? Add code" note under the Buy button | No note |
| `stage` | The badge beside the price, with `version` ("Beta 0.9.1") | No badge |

The store headline says "Every one has a free trial" only while every product is paid and out. Otherwise it names the ones that are. The bom.best home line "my first, is out now" is always about the first product in the file and takes its stage from that entry.

## Local

```bash
node scripts/build.mjs && node scripts/check-links.mjs
python3 -m http.server 8080 --directory dist/www          # http://127.0.0.1:8080/
cd cloudflare && npm install && npm run dev               # http://127.0.0.1:8787/audio/
```

## Deploying

**GitHub Pages:** Settings > Pages > Source has to be "GitHub Actions" (it used to deploy straight from the root of `main`). After that, every push to `main` runs the config check, builds and deploys. If the check fails, the live site stays as it was.

**Cloudflare Worker**, from the repo root, logged in to the Cloudflare account that has the bom.best zone:

```bash
cd cloudflare && npm install && cd .. && npm run deploy:worker
```

That runs the config check, builds the `/audio/` target and the bom.best home page, and runs `wrangler deploy`.

## Contact

thomas@bom.best

© Bombest LLC
