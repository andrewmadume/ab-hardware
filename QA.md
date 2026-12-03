# Verification — 3 December 2026

## Build and deployment
- TypeScript no-emit check and Vite production build passed.
- npm dependency audit reported zero vulnerabilities at installation.
- First GitHub Actions build/deploy run succeeded: https://github.com/andrewmadume/ab-hardware/actions/runs/47094097114
- GitHub Pages configured with GitHub Actions as source.
- Opened the actual published homepage at https://andrewmadume.github.io/ab-hardware/.

## Browser checks completed
- Homepage and real category/tool photography loaded.
- Ten category cards on category directory.
- Category filter and product-name/SKU searches returned expected results.
- Product detail page and hash-route refresh loaded correctly.
- Added products, changed quantity, and verified cart survived refresh.
- Comparison retained the active category/search filter after selection.
- Order-enquiry form produced an explicit unsent local draft with a unique reference.
- Contact form blocked an empty submission, then produced a local draft; download succeeded.
- Bulk quote form exposed a required address for delivery requests and prepared a draft.
- FAQ disclosure displayed the correct delivery limitations.
- No browser console errors observed during the tested flows.
- Desktop layout checked at 1440 px. Initial narrow in-app preview exposed a hero heading overflow; corrected it using viewport-relative typography. The browser viewport override did not reliably switch back to narrow width for a final mobile retest; device/cross-browser QA remains advisable.

## Explicit limits
- No backend is configured: submissions, uploads, notifications, payments, authentication and inventory are not live.
- Contact details and real product data remain unverified placeholders.
- External Unsplash photos and Google Fonts require internet access. Product photography is illustrative category imagery.
- Hash routing supports refresh on GitHub Pages; sitemap currently lists the canonical homepage only.
