# AB Hardware

Responsive React + TypeScript digital showroom for AB Hardware, Harare, Zimbabwe.

## Develop

Requires Node.js 22 or later. Run npm ci, then npm run dev. Open the printed URL under /ab-hardware/.
Run npm run build to type-check and create dist/. Run npm run preview to inspect the production build.

## GitHub Pages

Production URL: https://andrewmadume.github.io/ab-hardware/
Vite base: /ab-hardware/. Hash routes preserve product/cart/page navigation on static hosting and direct refresh.
The main branch triggers .github/workflows/deploy.yml, which installs locked dependencies, type-checks, builds, uploads dist/ and deploys to the github-pages environment using OIDC. In repository Settings > Pages, set the source to GitHub Actions. No deployment secrets are required.

## Working frontend features

- Responsive navigation, category menu and product search suggestions
- Ten categories and twenty clearly labelled demonstration catalogue entries
- Search by name, category, SKU and type; category/type/availability/verified-price filters
- Sort controls, product detail views, related products and comparison of three products
- Quantity controls and a cart persisted in localStorage
- Bulk quote, contact and order-enquiry draft forms with validation
- Optional attachment checks (allowed extension and 5 MB maximum); files never leave the device
- Unique local draft reference and downloadable request; no misleading submission confirmation
- About, brands, offers, FAQ, privacy, terms and friendly not-found views
- SEO metadata, local-business JSON-LD, robots.txt and sitemap

## Business information to verify before launch

Confirm street address, phone, WhatsApp, email, hours, social links, delivery areas, manufacturer relationships, actual product imagery, specifications, prices and availability. All catalogue entries and SKUs are illustrative; category photography is from Unsplash. No testimonials, ratings, discounts, guarantees or distributor claims are invented. Brand and promotions pages deliberately show an honest empty state until verified data exists.

## Backend integration still required

GitHub Pages is static. Forms currently create downloadable text drafts entirely in the browser and DO NOT send enquiries. References are locally generated and are not server-side order records. Files are validated locally but neither read nor uploaded. A configured backend must add secure validation, rate limiting/spam controls, safe uploads, durable enquiry records, notification email and confirmed WhatsApp contact. Add business details before enabling call/WhatsApp links or an exact map.

Admin architecture: src/data.ts provides typed structured catalogue data with nullable price, brand and availability fields. Replace this source with a backend repository/API adapter for products, categories/subcategories, brands, promotions and stock. Keep privileged CRUD, actual inventory movements, enquiry statuses/notes and role checks on a server. No admin dashboard or mock stock tracking is exposed as a real management system. Secure authentication and role-based access, CMS, newsletter and payment integration remain future backend work. Never place service credentials in browser code.

No analytics or marketing cookies are used. Local cart storage contains only product IDs and quantities. External image and font providers receive browser requests. Review final privacy and sales terms with the business before collecting personal data server-side.

## Content maintenance

Edit src/data.ts for categories/products. Sample product names, SKUs and images remain clearly marked until verified replacements are supplied. Each Product includes id, name, category, type, sku, image, nullable price, nullable brand, nullable available and description. Price sorting/verified filters produce an honest state while prices remain unknown. Do not set an availability flag without business confirmation.
