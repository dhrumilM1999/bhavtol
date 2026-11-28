# CLAUDE.md

Project guide for working on the Gold Calculator. Read this before changing anything.

## What this is

A single-file web app (`index.html`, no build step, no dependencies except Google Fonts) used by a jeweller in Gujarat, India, who sells on a US marketplace. It answers two questions:

1. What does one piece cost me (cost price, in USD large with INR small beneath)?
2. What listed price do I put on the marketplace (selling price, in USD with INR beneath) so I still earn my profit margin after platform fee, discount and a seller-funded coupon?

All user-facing text is in **English** (the owner asked for this on 28 Nov 2026; it was Gujarati before). All prices are shown in USD large with INR small beneath (rate inputs stay in INR). Numbers use Latin digits (Indian grouping for rupees, US grouping for dollars). The share image is `og-image-v2.png` (English, graphite).

## Files

- `index.html`: the whole app (CSS, HTML, two `<script>` blocks) plus all SEO tags.
- `404.html`: English not-found page (`noindex`), served automatically by Netlify.
- `_headers`: Netlify security headers (including the Content Security Policy) and cache rules.
- `robots.txt`, `sitemap.xml`, `site.webmanifest`: crawler and PWA metadata.
- `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`: icons (graphite square, white gem). `og-image-v2.png`: 1200x630 share image. Images are cached for a week, so a changed image gets a new file name (that is why it is `-v2`).
- `README.md`, `CLAUDE.md`: docs.

Deployment: Netlify (`https://bhavtol.netlify.app/`, out of build credits on 28 Nov 2026) and **GitHub Pages** (`https://dhrumilm1999.github.io/gold-calculator/`, Settings → Pages → Deploy from branch `main`, folder `/`). Both serve the repo root with no build. Because Pages serves from a sub-folder, every local link (icons, manifest, 404 link) is **relative**, never starting with `/`. `.nojekyll` stops GitHub's Jekyll step. GitHub Pages ignores `_headers`, so the CSP and security headers only apply on Netlify. Canonical/OG URLs still point to Netlify.

## Architecture

`index.html` has two scripts, in this order:

1. `<script id="engine">` sets `window.PricingEngine`. **Pure functions, no DOM access.**
   - `DEFAULT_CONFIG`: the only place the default percentages live (margin 20%, platform fee 17%, product discount 20%, coupon 8%, coupon cap $100).
   - `validateConfig(config)`: returns a list of English error strings.
   - `calculateSellingPrice(cost, config)`: the selling price formula (see below). Its tail calls `evaluateSellingPrice`.
   - `evaluateSellingPrice(price, cost, config)`: works forward from ANY listed price (recommended or typed by hand) and returns fee, coupon, seller net, profit and margin. Single source of truth for the breakdown.
   - `reverseCost(sellingPrice, config)`: works back to the highest cost the price supports; used by the self-test.
   - `runTests(config)`: runs the 7 known cases and 8 checks per case (the 8th, `evaluate`, proves the typed-price path agrees and that the recommended price is the lowest cent that reaches the margin).
2. The UI script (an IIFE) reads inputs, calls the engine, renders HTML strings into `#kCost`, `#kProfit`, `#costBox`, `#sellBox`, `#bar`, `#testOut`, and saves state. `renderResults` handles the three answer cards. The selling price input `#sellPrice` is **editable**: empty/untouched = auto (shows the recommended price), typed = manual (`priceManual`, saved as `pm`), evaluated with `evaluateSellingPrice`; the break-even price reuses `calculateSellingPrice` with margin 0.

3. A third `<script>` holds the **guided tour** for first-time visitors. Steps live in the `STEPS` array (11 steps) (`sel` is the element to highlight, optional `up` is a `closest()` selector, `title` and `body` are English; a step with no `sel` is a centred message). It opens automatically once (flag `gc-tour-seen` in `localStorage`) and again from the "? Guide" button. It supports Esc, arrow keys, a Tab focus trap and restores focus on close. If you add, remove or rename an input, update the matching step selector.

Keep the split: calculation logic stays in the engine, the UI script only formats and renders. Do not hardcode percentages anywhere else; read them from the inputs or `DEFAULT_CONFIG`.

### Layout

One-screen design (fits 1280x800 without scrolling; the SEO "how it works" text sits below the fold). Header card with the three live rates (`#rates`: USD/INR, gold, silver, each with auto/manual), "⚙ Settings" and "? Guide". Then `.work`: "This piece" (weight, shipping, karat, stones, collapsed cost override, "New piece" button that clears only per-piece inputs), and the results (see below). Set-once values (labour, Indian premium, purity, stone rates, selling parameters, reset, formula test) live in the slide-in `#drawer` ("Settings"), opened by `#settingsBtn`, closed by Esc, the scrim or Close. The tour opens it through a `gc-drawer` document event for steps with `drawer: true`. On a phone a fixed bottom bar (`#bar`) keeps price and profit visible.

Visual style: flat and minimal (1px hairlines, small radii, Inter font, no floating soft cards, no numbered circles or heavy pills). `.work` is one bordered panel: left column "This piece" (the inputs, filled first), right column `.results` = the three answers strip (`.kpis`: making cost, editable selling price, profit) on top and `.bk` below it with the cost breakdown + margin check (`#checkBox`) and the selling breakdown, all divided by hairlines. On a phone the order is piece, answers, breakdowns.

Theme: one final light theme, **graphite** (black accent `#26262B` on warm grey `#F4F4F2`), chosen by the owner on 28 Nov 2026. Tokens live on `:root` only; there is no theme switcher and no dark mode. Favicon, app icons, manifest, `theme-color`, 404 page and the share image all use these colours.

## Calculation rules

Cost price (INR). The metal is 10K, 14K, 18K gold or Silver 925 (key `s925`):

```
metal   = weight x purity% x metal rate per gram   // 24K gold rate, or the silver rate for Silver 925
labour  = weight x labour rate per gram            // gold labour (800) or silver labour (`labourSilver`, 150, a placeholder)
stones  = sum(carats x rate per carat)    // CVD and moissanite, per-stone rate overrides the default
cost    = gold + labour + stones + shipping
```

Purity defaults: 10K 42%, 14K 59%, 18K 76%, Silver 92.5% (editable). The silver rate uses the same Indian premium % as gold, which may not match silver duty exactly. There is no 22K and no wax calculation any more; both were removed on purpose.

Selling price (USD): the engine's `calculateSellingPrice`, with `cost_usd = cost_inr / usd_inr`:

```
requiredNet  = cost / (1 - profitMargin)
uncapped     = requiredNet / (1 - platformFee - couponDiscount)
preCoupon    = uncapped if uncapped x coupon% <= couponMax
               else (requiredNet + couponMax) / (1 - platformFee)
listed       = ceil(preCoupon / (1 - productDiscount), to the cent)
```

Rules baked into the formula (not configurable): the seller pays 100% of the coupon, and the platform fee is charged on the price after product discount, before the coupon. Profit margin is `profit / sellerNet`, not `profit / cost`.

### Expected results (default config)

| Product cost | Listed price |
|---:|---:|
| $100 | $208.34 |
| $200 | $416.67 |
| $300 | $625.00 |
| $500 | $1,041.67 |
| $750 | $1,562.50 |
| $1,000 | $2,033.14 |
| $2,000 | $3,915.67 |

These must always pass. Do not change the formula without re-running them.

## Live rates and saving

- Rates refresh on load, every 5 minutes, on returning to the tab, and from the refresh button.
  - USD/INR: `https://open.er-api.com/v6/latest/USD`, fallback `https://api.frankfurter.dev/v1/latest?from=USD&to=INR`.
  - Gold and silver (USD per troy ounce): `https://api.gold-api.com/price/XAU` and `/XAG`.
- INR per gram = `USD per oz x usd_inr / 31.1035 x (1 + premium%)`. The "Indian premium" (default 16%) covers import duty, GST and local premium; it was calibrated to a Gujarat 24K rate of Rs 12,688 on 25 Nov 2026 and must be adjusted by the user.
- Each of the three rate fields has an **auto / manual** toggle. Typing in a field switches it to manual so live data never overwrites it.
- If a fetch fails, the last saved values stay in use and the status line turns red. Never block the calculation on a network call.
- All inputs, karat, purity, stone list and toggles persist in `localStorage` under the key `gc3-state` (older `gc2-*` keys are read once as a fallback). Persistence is per browser, not shared between devices.
- Every `localStorage` access is wrapped in try/catch; the page must render correctly without it.

## SEO and production setup

The page is meant to be found in Google, so it is indexable (`robots: index, follow`). It carries an English title and description (English), canonical, Open Graph and Twitter card tags, a `WebApplication` JSON-LD block, icons, a manifest, a static "how it works" section, and a `<noscript>` message.

**The absolute site URL appears in several places. If the domain changes (for example a custom domain), update all of them together:**

- `index.html`: `canonical`, `og:url`, `og:image`, `twitter:image`, and `url` and `image` inside the JSON-LD.
- `robots.txt`: the `Sitemap:` line.
- `sitemap.xml`: `<loc>` (and refresh `<lastmod>` when content changes).
- `og-image-v2.png`: the URL text drawn at the bottom right of the image (regenerate it).

**Content Security Policy** (in `_headers`) allows only: own files, inline scripts and styles, Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`) and the three rate APIs (`open.er-api.com`, `api.frankfurter.dev`, `api.gold-api.com`). Any new external host (a new API, font or analytics script) must be added to the policy or the browser will silently block it.

Other headers set: `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`. Images and icons are cached for a week, so rename a file when its content changes.

Share previews are cached by WhatsApp, Facebook and others. After changing the share image or the title, refresh them with the Facebook Sharing Debugger.

## Testing

There is no test framework. Two quick checks:

1. Engine only (Node): extract the `<script id="engine">` block, set `global.window = global`, eval it, and print `PricingEngine.runTests(PricingEngine.DEFAULT_CONFIG)`. Expect 7 of 7 passing.
2. UI (Playwright): load `index.html`, intercept the three API hosts to return fixed JSON, then check persistence across a reload, the auto/manual toggles, offline fallback, no horizontal scroll at 400px, and no console errors. Real API responses have not been verified from a browser, only mocked ones.

The page also has a built-in "Formula test" panel at the bottom that runs the same 7 cases.

## Conventions

- One file, no build tooling, no frameworks. Plain JS (ES5-style `var` and function expressions are used throughout), keep it that way unless asked.
- Reuse the existing helper functions (`num`, `money`, `usdFmt`, `rowsHtml`, `usdCell`, `costCell`); do not duplicate formatting logic.
- Handle empty, zero, negative and invalid input explicitly. `num()` returns `null` for anything that is not a non-negative number.
- Currency: all figures shown as whole numbers (rupees and dollars). The suggested price is the engine's cent-exact price rounded UP to the next whole dollar, so the margin never drops below target. Only the Formula test panel shows cents (`usdFmt2`); the engine itself stays cent-exact.
- A typed selling price is a what-if for one piece: it is never saved, and it resets to the suggested price whenever weight, shipping, karat, stones or the cost override change (`pieceSig` in `update`).
- Respect `prefers-reduced-motion` and keep keyboard focus visible. Keep the layout working at 400px width with no horizontal scroll.

## Working with the owner

The owner wants to grow as a developer, not just receive code:

- Before a major change, say which parts of the app it touches and the risks.
- After a significant change, summarise what changed, why this approach, what to learn from it, what to test, and any technical debt.
- Challenge poor approaches and say plainly when unsure instead of guessing.
- Reply to the owner in Gujarati unless asked otherwise (the app itself is English).

## Known gaps

- Silver labour default (Rs 150/g) is a placeholder, not a market figure.
- Stone defaults (CVD Rs 14,000 per carat, moissanite Rs 1,800 per carat) are rough wholesale listing estimates for fancy shapes; smaller or round stones are cheaper.
- The two USD/INR sources can differ by a rupee or two; the field is editable.
- Settings are not shared across devices. Sharing would need a small backend or database.
- The public site has no login and is indexable. Anyone can open it and the default margin, fee and rate values in the source are visible.
- Lighthouse and Google Search Console have not been run yet; submit `sitemap.xml` in Search Console once the site is live.
