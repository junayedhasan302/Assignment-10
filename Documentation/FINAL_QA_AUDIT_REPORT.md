# Final QA, Functional Testing & Security Audit Report — Assignment-10 (`kena-becha`)

**Date:** 2026-12-29  
**Workspace:** `C:\projects\programming Hero\Assignment\Assignment-10`  
**Live Local Targets:** Frontend `http://localhost:3000` | Backend `http://localhost:5000` | MongoDB `kena_becha`  
**Repositories:**
- Main: `https://github.com/junayedhasan302/Assignment-10` (`master`, commit `e37e229`)
- Client: `https://github.com/junayedhasan302/Assignment-10-client` (`master`, commit `65ea403`)
- Server: `https://github.com/junayedhasan302/Assignment-10-server` (`master`, commit `6a70038`)

> **Uncommitted fix produced by this audit:** `server/src/module/ai/ai.controller.js` (AI stop-words, Gemini FAQ context, and graceful `503`/upstream error fallback). Not yet committed or pushed per instructions.

---

## Status Legend

- **PASS** — Actually executed and passed.
- **FAIL** — Executed and failed (see Bugs Found & Fixes).
- **BLOCKED** — Could not execute due to an external/session/safety limitation.
- **NOT TESTED** — Not executed in this pass.

---

## 1. Executive Summary

A full end-to-end automated QA matrix (`19/19` scenarios passing against an **isolated `kena_becha_qa` database** via `mongodb-memory-server`), all existing backend test suites (`23/23` passing), live HTTP security header & CORS checks, real Gemini AI probes, read-only `kena_becha` MongoDB consistency audits, ESLint (`0` errors, `0` warnings), Next.js production build (`19/19` routes), and read-only browser QA across desktop (`1280×800`) and mobile (`390×844`) were executed.

**Three real AI bugs were discovered and fixed during the audit (`server/src/module/ai/ai.controller.js`, uncommitted):**
1. Missing `"available"` stop-word caused `"Show me available products"` to return `0` listings even though `3` approved listings existed.
2. Live Gemini system prompt lacked marketplace FAQ context (payments, Stripe, moderation, reviews, refunds).
3. Upstream Gemini `503 UNAVAILABLE` error JSON leaked raw into the `/assistant` chat bubble instead of falling back gracefully to `database_fallback` mode.

**Deployment Readiness:** **READY (with documented hosted-Stripe manual check)** — zero critical or high-severity blockers remain. Historical `kena_becha` MongoDB records were strictly untouched.

---

## 2. Test Account Roles (Credentials Masked)

| Role | Source | Credentials |
| :--- | :--- | :--- |
| **Buyer** | Isolated `mongodb-memory-server` test suites (`e2e`, `security`, `currency`, `edge`, `auth`) | Unique synthetic test emails (`****@test.com`), ephemeral passwords |
| **Seller** | Isolated `mongodb-memory-server` test suites | Unique synthetic test emails (`****@test.com`), ephemeral passwords |
| **Admin** | Existing live DB session (`PA Platform Admin`, read-only browser QA) + isolated test suites | Masked (never printed or committed) |

*Historical `kena_becha` MongoDB records were strictly preserved (read-only audit only).*

---

## 3. Automated Test & Build Results

| Check | Command | Result | Status |
| :--- | :--- | :--- | :--- |
| Backend test suite (6 suites) | `npm.cmd --prefix server test` | `26` passed, `0` failed (`4.68s`) | **PASS** |
| Isolated `kena_becha_qa` full E2E suite | `node scratch/qa_full_e2e_kena_becha_qa.mjs` | `19` passed, `0` failed | **PASS** |
| Frontend ESLint | `npm.cmd --prefix client run lint` | `0` errors, `0` warnings | **PASS** |
| Frontend production build | `npm.cmd --prefix client run build` | Next.js `16.5.3` (Turbopack), `19/19` routes | **PASS** |
| Production missing `BETTER_AUTH_SECRET` guard | Isolated Node probe (`NODE_ENV=production`) | Throws `"BETTER_AUTH_SECRET must be set in production."` | **PASS** |
| Secret / `.env` hygiene scan | `git ls-files "*.env*"` + regex scan | Only `.env.example` tracked; 0 hardcoded secrets | **PASS** |

---

## 4. Buyer, Seller & Admin Journey Results

| Scenario | Verified Via | Status |
| :--- | :--- | :--- |
| Buyer registration (`role=user`, ignores self-assigned `admin`), JWT/JWKS verification | Isolated backend suite (`auth`) | **PASS** |
| Seller registration (`role=seller`, `sellerStatus=pending`) + `sellerApplication` creation | Isolated backend suite (`auth`) | **PASS** |
| Google login availability (`GET /api/auth/providers`) & `/login` button visibility | Live API + Browser QA | **PASS** |
| Password visibility toggle on `/login` | Browser QA | **PASS** |
| Public browsing (`/`), categories (`/categories`, 6 cards) | Browser QA + Live API | **PASS** |
| Search, category, location, price range, condition, sorting, Reset Filters (`/listings`) | Browser QA | **PASS** |
| Pagination controls across 15 listings (page 1 = 12, page 2 = 3) | Isolated `kena_becha_qa` E2E suite | **PASS** |
| Pagination controls on live browser `/listings` | Live `kena_becha` has only 3 approved listings | **BLOCKED** (insufficient live data) |
| Wishlist add/remove, order placement, lifecycle (`confirmed` → `shipped` → `delivered`), single review & duplicate review block (`409`) | Isolated `kena_becha_qa` E2E suite | **PASS** |
| Pending seller listing creation blocked (`403`); Admin approve & reject seller applications | Isolated `kena_becha_qa` E2E suite | **PASS** |
| Seller creates 15 listings (sanitizes `javascript:` & `data:` image URLs), edits listing, validation rejects negative price (`400`) | Isolated `kena_becha_qa` E2E suite | **PASS** |
| MongoDB pure aggregation analytics (BDT-only, USD-only, mixed, legacy USD, missing payment `'unknown'`, refunded excluded, empty dataset) & Admin user verification (`PATCH /api/users/:id/verify`) | `server/tests/analytics_and_verification.test.js` | **PASS** |
| Pending & rejected listings hidden publicly (`404`); approved listings visible in browse/search | Isolated `kena_becha_qa` E2E suite | **PASS** |
| Category CRUD (create, list, update, delete) | Isolated `kena_becha_qa` E2E suite | **PASS** |
| Admin-only endpoint RBAC (`403` for buyer on `/api/analytics/admin`, `/api/users`, `/api/orders`, `/api/payments`, `/api/seller-applications`), banned user blocking (`403`), IDOR checks (`403`) | Isolated `kena_becha_qa` E2E suite | **PASS** |
| Unauthorized buyer redirect `/dashboard/seller` → `/unauthorized` | Browser QA (prior buyer session) | **PASS** |
| Unauthorized buyer redirect `/dashboard/admin` → `/unauthorized` | Browser QA (current browser session was Admin) | **BLOCKED** |
| Seller Create Listing live browser tab-switch, reload draft restoration & draft clear on submit | Live DB mutation avoided per audit safety rules | **NOT TESTED** (live browser) |
| Buyer Order Details `onError` image fallback with broken URL | Code added; live DB not mutated to inject broken URL | **NOT TESTED** (live browser) |
| Live Stripe-hosted Checkout card entry (`checkout.stripe.com`) | Browser agent blocks payment hosts | **BLOCKED** |

---

## 5. Payment & Currency Audit (`kena_becha` read-only + isolated suites)

| Check | Evidence | Status |
| :--- | :--- | :--- |
| New orders & payments default to `bdt` | `currency_regression.test.js` + live DB (`3` paid `bdt` payments) | **PASS** |
| Legacy USD order without `order.currency` resolves to `usd` without DB mutation | `currency_regression.test.js` + live DB (`6` legacy orders still lack `currency`) | **PASS** |
| Explicit `order.currency` overrides payment fallback | `currency_regression.test.js` | **PASS** |
| Missing payment record resolves to `null` (never assumed `bdt`) | `currency_regression.test.js` | **PASS** |
| Mixed USD/BDT analytics never sum across currencies (`total* === null`, `*Currency === 'mixed'`) | `currency_regression.test.js` (user, seller, admin, seller stats) | **PASS** |
| Stripe amount/currency mismatch & unpaid session rejected (`400`) | `validation_ai_payment.test.js` | **PASS** |
| Duplicate checkout verification idempotent | `e2e` + `currency_regression.test.js` | **PASS** |
| Listing image URL filtering (`sanitizeImageUrls`) & Stripe session probe | `payment.controller.js` + Stripe API Test Mode probe | **PASS** |
| Historical USD `Canon 250D` order/payment preserved untouched | Read-only MongoDB check (`1` paid `usd` payment preserved) | **PASS** |

---

## 6. AI Assistant Audit (Live Gemini + Isolated Suite)

| Check | Result | Status |
| :--- | :--- | :--- |
| Query for existing products (`"Show me available products"`) | After stop-word fix: `aiMode: "gemini"`, returned all `3` real approved listings accurately | **PASS** |
| Query for non-existent product (`"Do you have a Tesla Cybertruck for sale?"`) | `aiMode: "gemini"`, `recsCount: 0`, honestly stated not found, zero hallucinations | **PASS** |
| FAQ query (`"How do payments and Stripe checkout work?"`) | After FAQ prompt fix: `aiMode: "gemini"`, accurate Stripe/BDT answer | **PASS** |
| Upstream Gemini `503 UNAVAILABLE` handling | After fix: falls back gracefully to `database_fallback` without exposing raw error JSON | **PASS** |
| `429` rate-limit handling & offline `database_fallback` mode | `validation_ai_payment.test.js` | **PASS** |
| `GEMINI_API_KEY` exposed to client | Zero references in `client/src/` | **PASS** |

---

## 7. Security Audit Findings by Severity

| Severity | Finding | Status |
| :--- | :--- | :--- |
| **Critical** | None found | — |
| **High** | None found | — |
| **Medium** | Raw Gemini upstream `503` error JSON leaked to client chat UI (`ai.controller.js`) | **Fixed** (graceful `database_fallback`) |
| **Medium** | `BETTER_AUTH_SECRET` hardcoded fallback previously usable in production | **Fixed** (throws in `NODE_ENV=production`) |
| **Low** | Missing HTTP security headers (`nosniff`, `DENY`, `Referrer-Policy`, `Permissions-Policy`, `x-powered-by`) | **Fixed** (`server/src/app.js`) |
| **Low** | Stripe `product_data.images` previously used regex instead of `URL` parser | **Fixed** (reuses `sanitizeImageUrls`) |
| **Low** | `server/.env` has `STRIPE_CURRENCY` unset locally (safely defaults to `bdt`) | **Documented** |

**Verified Controls (PASS):**
- Security headers present on `http://localhost:5000`: `x-powered-by` removed, `x-content-type-options: nosniff`, `x-frame-options: DENY`, `referrer-policy: strict-origin-when-cross-origin`, `permissions-policy: camera=(), microphone=(), geolocation=()`, `x-dns-prefetch-control: off`.
- CORS restricted to `http://localhost:3000`.
- Missing/invalid Bearer JWT → `401` (`GET /api/users/profile`, `GET /api/analytics/admin`).
- Invalid ObjectId (`GET /api/listings/not-a-valid-objectid`) → `404` cleanly.
- XSS/regex-DoS search inputs safely escaped (`200`, zero crashes).

---

## 8. Browser & Responsive Results (`http://localhost:3000`)

| Area | Viewport | Result | Status |
| :--- | :--- | :--- | :--- |
| Homepage (`/`) | `1280×800` & `390×844` | HTTP 200, no horizontal overflow, mobile menu drawer works | **PASS** |
| Listings (`/listings`) | `1280×800` & `390×844` | HTTP 200, no overflow, all filters & sorting work | **PASS** |
| Categories (`/categories`) | `1280×800` | HTTP 200, 6 category cards rendered | **PASS** |
| Dark / Light Theme toggle | `1280×800` | Clean switch between light and `html.dark` | **PASS** |
| Static pages (`/about`, `/contact`, `/login`, `/register`) | `1280×800` | All HTTP 200, no overflow, password toggle & Google button present | **PASS** |
| Buyer Dashboard (`/dashboard/user`) | `1280×800` | All 5 tabs switch cleanly; tab-switch preserves state without blank page | **PASS** |
| Admin Dashboard (`/dashboard/admin`) | `1280×800` | Loaded `Admin Control Center` under Admin session | **PASS** |
| Console errors / hydration warnings | All visited routes | `0` JS console errors or hydration warnings | **PASS** |
| Assistant (`/assistant`) initial test | `1280×800` | Previously leaked raw Gemini `503` JSON | **FAIL → Fixed in `ai.controller.js`** |

---

## 9. Remaining Limitations & Recommended Next Steps

1. **Commit & push the uncommitted `ai.controller.js` fix + this report** (after your review) across `server/` and Main `Assignment-10`.
2. **Manual quick check on `localhost:3000`:**
   - Sign in as an approved Seller → type into **Create Listing** → switch browser tabs → reload to confirm draft restore → submit a test listing to confirm draft clears.
   - Verify `/assistant` in the browser now returns a clean answer even if Gemini returns `503`.
3. **Production deployment checklist:** set `NODE_ENV=production`, strong `BETTER_AUTH_SECRET`, `STRIPE_CURRENCY=bdt`, production `CLIENT_URL`, `BETTER_AUTH_URL`, and `NEXT_PUBLIC_API_URL`.
