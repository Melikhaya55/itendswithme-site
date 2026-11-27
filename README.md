# It Ends With Me — site

Static site. No build step, no framework, no external requests (fonts and images are local — it loads fast on mobile data and keeps working if a CDN goes down).

## Files
- index.html — the whole landing page (hero, book, author, read, launch line, order, FAQ)
- chapter-one.html — chapter one as a web page (SEO + free sample)
- privacy.html, terms.html, delivery-refunds.html — legal pages
- 404.html — not-found page
- assets/css/styles.css — ALL styling. Design tokens (colours, fonts) are at the top in `:root`
- assets/js/main.js — mobile menu only (~20 lines)
- assets/img/ — cover, jacket, author photos (webp + jpg), favicon.svg, og-cover.jpg (social share card)
- assets/fonts/ — Plus Jakarta Sans (400/500/600/700) + JetBrains Mono 400 (latin subsets; JetBrains Mono is for badges/labels/numbers only)

## To change things that move (price, dates, number)
Search all files for the value and replace — e.g.:
- Price "R300" → index.html (hero, order, FAQ, terms, delivery-refunds)
- WhatsApp "27735539710" (in wa.me links) and "073 553 9710" (displayed)
- Launch date "28 November 2026" → index.html
- Bank details are inside the `<details class="bank-box">` on index.html (kept behind a tap on purpose)

## To restyle
Edit the tokens in `assets/css/styles.css`:
  --gold, --gold-bright (accents) · --ivory (text) · --muted (secondary text) · --bg / --surface
  --serif (display face) · --sans (body face) · --script (the "Me" accent)

## Preview locally
    python3 -m http.server 8901        # then open http://localhost:8901

## Deploy
GitHub Pages from this folder (see publish-site skill). Tag every deploy:
    git add -A && git commit -m "deploy: <what>" && git tag deploy-YYYYMMDD-HHMM
Custom domain: CNAME file already contains itendswithme.co.za (DNS at Cloudflare).