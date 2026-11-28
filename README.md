# Gold Calculator

Single-file calculator (`index.html`, no build step) that works out jewellery cost price and the listed selling price in INR and USD.

- Cost price: 24K gold rate x purity (10K / 14K / 18K), labour per gram, CVD and moissanite stones, shipping.
- Selling price: profit margin, platform fee, product discount and capped coupon, with the pricing engine tested against seven known cases (open "ફોર્મ્યુલા ટેસ્ટ" at the bottom of the page).
- Live gold, silver and USD/INR rates from public APIs, with a manual override per field. Everything you type is saved in the browser (localStorage).

## Deploy

Static site. On Netlify: Add new site, Import from GitHub, pick this repo, leave the build command empty and the publish directory as `.`.
