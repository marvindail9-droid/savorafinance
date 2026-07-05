# SavoraFinance V13 — Fast Indexed Search Build

Upload the entire extracted folder to Cloudflare as your next deployment.

## What's new in V13
- Site-wide search bar on all pages.
- Full `/search.html` page with filters.
- Static search index at `/assets/search-index.json`.
- GA4 remains installed with `G-129G58G3CG`.
- Search results page is `noindex,follow` for AdSense/SEO safety.

# SavoraFinance v12 Audited Deployment

This package is based on the last v11 Analytics build and includes GA4 Measurement ID `G-129G58G3CG` on all HTML pages.

## Upload to Cloudflare
1. Extract this ZIP.
2. Open Cloudflare → Workers & Pages → your SavoraFinance project.
3. Open Deployments.
4. Create/upload a new deployment using the extracted folder.
5. Visit https://savorafinance.com in a private window.
6. In Google Analytics, open Reports → Realtime and confirm 1 active user.

## Search Console
Your sitemap has already been accepted. After uploading v12, inspect these URLs and request indexing if needed:
- https://savorafinance.com/
- https://savorafinance.com/calculators/
- https://savorafinance.com/banking/
- https://savorafinance.com/savings/
- https://savorafinance.com/debt/
- https://savorafinance.com/credit/
- https://savorafinance.com/mortgage/
- https://savorafinance.com/retirement/

## Before AdSense
- Confirm Analytics realtime works.
- Confirm Search Console sitemap remains successful.
- Manually click the homepage, top hubs, calculators, legal pages, and 10 guide pages.
- Confirm no pages look unfinished.
- Apply only after the live site matches this package.
