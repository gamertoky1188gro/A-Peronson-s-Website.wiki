# Glossary

Terms used across GarTexHub docs, UI and the mirrored `Docs-*`/`History-*` pages.

| Term | Meaning |
|---|---|
| **Buying House** | An intermediary that sources on behalf of brands; coordinates factories and handles RFQs and purchase orders. |
| **RFQ** | Request for Quotation — a buyer's structured price/availability request to factories. |
| **MOQ** | Minimum Order Quantity required by a factory. |
| **FOB / CIF / CMT** | Common incoterm/costing shorthand: Free On Board, Cost-Insurance-Freight, Cut-Make-Trim. |
| **LC** | Letter of Credit; in this codebase, the "LC Type" field on orders/contracts. |
| **Lead** | A matched buyer↔factory opportunity in the CRM pipeline. |
| **Verification tier** | How thoroughly a supplier/buyer identity was checked; gates contract signing and premium features. |
| **Contract Vault** | The signed-contract store; artifacts and signatures are party-scoped. |
| **Boost** | Paid promoted listing/ranking duration for a supplier or product. |
| **Subscription / premium** | Org-level plan that lifts seat limits (free = 3 agents) and unlocks premium features. |
| **Boost details** | Server-computed boost pricing page (never trust client math). |
| **Viewport-locked shell** | `/owner`, `/contracts`, `/leads`, `/verification` — fixed viewport height, internal scrolling; mobile hides the stacked footer. |
| **Signed file URL** | Short-lived HMAC URL for private uploads; presented to `/api/files/content`. Not a public link. |
| **Document registry** | `Document` rows anchoring authorization for private files (uploader + entity parties). |
| **React 19 / Vite** | Frontend stack. **Express 5 / Prisma**: API + ORM. **Tailwind v4**: styling. |
| **Lenis** | Smooth-scroll library; can intercept wheel events — use `data-lenis-prevent` on independent scroll areas. |
| **Route manifest** | `src/lib/routeHealthCheck.js` — list of valid routes and dynamic-route patterns. |
| **Role guard** | `server/middleware/auth.js` + `src/App.jsx` route table — hide nav and block direct URLs. |
| **Wiki mirrors** | `Docs-*` / `History-*` pages, generated and pruned by `scripts/sync-wiki.mjs` from the repo. |
