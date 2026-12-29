# Testing Report — Assignment-10

## 1. Backend Automated Integration Tests (`server/npm test`)
- **Environment:** Node.js `node:test` + `mongodb-memory-server` (real MongoDB queries, indexes, aggregations, Better Auth + JWKS verification).
- **Mock vs Live Distinction:** MongoDB, Express HTTP routing, Better Auth, and `jose` JWKS verification ran against real in-memory MongoDB instances. Stripe Checkout (`setStripeClient`) and Gemini AI (`setGeminiClient`) used injected test doubles because live `STRIPE_SECRET_KEY` and `GEMINI_API_KEY` are external credentials not yet configured.
- **Results:** **17/17 tests passed (0 failures)** across 4 suites:
  1. `tests/auth.test.js` (4/4 passed): Health check, buyer registration & JWT/JWKS verification (blocking self-assigned `admin`), seller registration (`pending`), and `401` on missing/invalid Bearer tokens.
  2. `tests/marketplace.test.js` (5/5 passed): Pending seller `403` restriction, admin seller approval, pending-to-approved listing moderation, cross-seller `403`, category delete `409` protection, search/filter/sort/2-page pagination, Stripe price-tampering protection, idempotent `checkout-verify`, `confirmed` -> `shipped` -> `delivered` -> single review (`409` on duplicate), User/Seller/Admin aggregations, and Gemini AI recommendation flow.
  3. `tests/security.test.js` (4/4 passed): Non-admin `403` across all admin endpoints, banned user `403` with valid JWT, outsider order access `403`, confirmed-order listing edit `409` protection, admin refund (`refunded`), listing archive-on-delete (`removed`), and persistent notifications + mark-all-read.
  4. `tests/validation_ai_payment.test.js` (5/5 passed): Listing image URL sanitization (`javascript:` blocked), Stripe unpaid session & `amount_total` mismatch rejections (`400`), AI empty message `400`, `database_fallback` mode, `429` rate-limit handling, public seller profile / admin seller stats endpoints, `GET /api/auth/providers`, and `POST /api/users/profile/avatar` validation without role escalation.

## 2. Real Browser E2E Verification (`http://localhost:3000` + `http://localhost:5000`)
- Executed against `next dev`/`next start` + Express with `mongodb-memory-server` and live MongoDB Atlas.
- **Verified Flows:**
  - Light Mode & Dark Mode toggle + reload persistence across `/`, `/login`, `/register`, and `/dashboard/admin` with zero JS console errors.
  - `kena-becha (কেনা-বেচা)` SVG logo in Navbar & Footer, `PasswordInput` Eye/EyeOff toggle preserving input, `GoogleAuthButton` rendering, and `ProfileImageUploader` in Admin/Buyer/Seller profiles and `/register`.
  - Home page categories & listings, `/listings` search & filter reset, `/listings/[id]` details & seller info, `/assistant` recommendations, Buyer registration & auto-redirect, Wishlist, Seller login auto-redirect & listing creation, Admin login auto-redirect & moderation, and mobile (`390x844`) / tablet (`958x800`) responsiveness.

## 3. Frontend Checks (`client/`)
- **ESLint (`npm run lint`):** Passed (`0` errors, `0` warnings).
- **Production Build (`npm run build`):** Passed cleanly (`20` App Router routes generated, including `/icon.svg`).

## 4. External Limitations
- Live MongoDB Atlas, live Stripe test-mode Checkout redirects, and live Gemini API responses could not be executed without user-provided credentials in `.env`.
