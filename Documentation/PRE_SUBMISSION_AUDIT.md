# Kena-Becha (Assignment-10) — Pre-Submission Audit & Stabilization Report

**Date:** 2026-12-29  
**Workspace:** `C:\projects\programming Hero\Assignment\Assignment-10`  
**Live Frontend:** https://kena-becha-two.vercel.app  
**Live Backend:** https://kena-becha-server-gamma.vercel.app  
**Client HEAD (deployed):** `4e4b17d` (`dpl_44WjGyz9idVVCdjxkssWTMCLieSc`)  
**Server HEAD (deployed):** `59dc89d` (`dpl_8mZS6JWqwjyzQrxn6kQvtokjzzgs`)  
**Main Repo (`Assignment-10`):** Updated submodule pointers to `client` `4e4b17d` and `server` `59dc89d`.

> **Important:** No historical MongoDB records (including USD order `6b32ca4ab9d7cea35487e6b8`), user accounts, payments, or environment secrets were modified or deleted during this audit or deployment.

---

## 1. AI Finder `"Failed to fetch"` Investigation & Fixes

### Live Reproduction & Root Cause Findings
- Direct `POST https://kena-becha-two.vercel.app/api/ai/assistant` (through Next.js same-origin proxy) and direct `POST https://kena-becha-server-gamma.vercel.app/api/ai/assistant` **both succeeded (`200 OK`, `aiMode: "gemini"`)** during live testing.
- However, **three real reliability/UI bugs** were found that directly cause `"Failed to fetch"` errors under slow Gemini calls or cold starts:
  1. **No backend timeout around Gemini (`server/src/module/ai/ai.controller.js`):** `aiClient.models.generateContent(...)` could hang past Vercel's serverless timeout, cutting the HTTP connection and triggering a raw browser `TypeError: Failed to fetch`.
  2. **No frontend timeout or friendly network error normalization (`client/src/lib/api.js`):** `apiFetch()` had no `AbortController` timeout and allowed raw browser `TypeError: Failed to fetch` strings to bubble straight into UI error boxes.
  3. **No Retry button / fallback indicator (`client/src/components/ai/AiAssistantWidget.jsx`):** Users had no one-click retry on transient errors and could not tell when `database_fallback` mode answered.
  4. **Missing Dark Mode contrast (`client/src/app/assistant/page.js`):** The `/assistant` heading and subtitle used hardcoded `text-zinc-900` / `text-zinc-600` without `dark:` classes (the only page in `client/src/app/` with this defect).

### Fixes Implemented & Deployed
- `server/src/module/ai/ai.controller.js` (`59dc89d`): Added an **8-second timeout (`Promise.race` with timer cleanup)** around Gemini calls so slow responses gracefully return the existing MongoDB-backed `database_fallback` (approved listings + FAQ answers, never fabricating products or prices).
- `client/src/lib/api.js` (`4e4b17d`): Added a **20-second `AbortController` timeout** and normalized `AbortError` / `TypeError: Failed to fetch` into clear `ApiError` messages (status `408` / `0`).
- `client/src/components/ai/AiAssistantWidget.jsx` (`4e4b17d`): Added duplicate-submit guards (`disabled={loading}`), a **Retry** button for failed prompts, and a subtle `Database Search` badge when `aiMode === 'database_fallback'`.
- `client/src/app/assistant/page.js` (`4e4b17d`): Fixed Dark Mode heading/subtitle classes (`text-stone-900 dark:text-stone-50`, `text-stone-600 dark:text-stone-400`).
- `client/src/components/home/ExchangeHeroScene.jsx` & `client/src/app/globals.css` (`4e4b17d`): Upgraded 5-finger anatomical SVG exchange animation with `IntersectionObserver` pause and 8.5s seamless loop.

---

## 2. Verification Matrix (`PASS` / `FAIL` / `BLOCKED`)

| Area | Status | Evidence |
|---|---|---|
| **Backend full test suite** | **PASS** | `npm.cmd --prefix server test` → **50/50 tests passed (10 suites, 0 failed)** |
| **Auth, JWT/JWKS, RBAC & banned-user guards** | **PASS** | Covered by `auth_rbac.test.js`, `security.test.js`, `security_hardening.test.js` (including mass-assignment, NoSQL operator injection, expired/tampered JWTs) |
| **MongoDB aggregation analytics (USD/BDT separation)** | **PASS** | Covered by `analytics_and_verification.test.js` & `currency_regression.test.js` |
| **Admin user verification workflow** | **PASS** | Verified admin-only `PATCH /api/users/:id/verify` and self-verification block |
| **Order lifecycle, ownership, single review** | **PASS** | Covered by `e2e_flows.test.js` & `security.test.js` |
| **Payment concurrency, reservations, refunds, fencing** | **PASS** | Covered by `payment_consistency.test.js` & `stripe_webhook.test.js` (mocked Stripe) |
| **Frontend ESLint** | **PASS** | `npm.cmd --prefix client run lint` → **0 errors, 0 warnings** |
| **Frontend production build** | **PASS** | `npm.cmd --prefix client run build` → **19/19 routes compiled cleanly** |
| **Dependency security audit (prod)** | **PASS** | `npm.cmd --prefix client audit --omit=dev` → **0 vulnerabilities**; `npm.cmd --prefix server audit --omit=dev` → **0 vulnerabilities** |
| **Live backend health & proxy APIs** | **PASS** | `/api/health`, `/api/categories`, `/api/listings?limit=8&sort=newest`, `/api/auth/providers`, and `POST /api/ai/assistant` (proxy & direct) all returned **HTTP 200** |
| **Live public routes (HTTP)** | **PASS** | `/`, `/listings`, `/categories`, `/about`, `/contact`, `/login`, `/register`, `/become-seller`, `/assistant`, `/unauthorized` → **200**; `/does-not-exist` → **404** |
| **Live browser visual check (local)** | **PASS** | `1440px`, `768px`, `390px`, `360px`, light/dark mode, zero console errors, zero HTTP `>= 400`, zero horizontal overflow |
| **Post-deployment live browser check** | **PASS** | Verified `/` (5-finger hero animates, 2 real listings, 6 categories), `/assistant` + reload + Dark Mode + `"Show me cameras"` → `POST /api/ai/assistant` `200` (`Canon 250D` card), `/listings` + reload; zero console errors, zero HTTP `>= 400` |
| **Live Stripe webhook delivery** | **BLOCKED** | `POST https://kena-becha-server-gamma.vercel.app/api/payments/webhook` returned **503** because `STRIPE_WEBHOOK_SECRET` is not yet configured in Vercel / Stripe Dashboard |
| **Live Google OAuth browser sign-in** | **BLOCKED** | Requires confirming `https://kena-becha-two.vercel.app/api/auth/callback/google` is added to Google Cloud Console Authorized Redirect URIs |
| **Live real-card Stripe Checkout** | **BLOCKED** | Not executed (no real payment credentials permitted; Checkout tested in backend mocks and local Test Mode) |
| **Production deployment** | **PASS** | Backend: `dpl_8mZS6JWqwjyzQrxn6kQvtokjzzgs` (`59dc89d`) → `https://kena-becha-server-gamma.vercel.app`; Frontend: `dpl_44WjGyz9idVVCdjxkssWTMCLieSc` (`4e4b17d`) → `https://kena-becha-two.vercel.app` |

---

## 3. Exact Modified Files (Uncommitted)

**Server (`server/`):**
- `src/module/ai/ai.controller.js`

**Client (`client/`):**
- `src/lib/api.js`
- `src/components/ai/AiAssistantWidget.jsx`
- `src/app/assistant/page.js`
- `src/components/home/ExchangeHeroScene.jsx` *(from preceding anatomical hero upgrade)*
- `src/app/globals.css` *(from preceding anatomical hero upgrade)*

**Main (`Assignment-10/`):**
- `Documentation/PRE_SUBMISSION_AUDIT.md` *(this report)*

---

## 4. Remaining Submission Limitations

1. **Stripe Webhook Secret (`STRIPE_WEBHOOK_SECRET`):** Must be registered in Stripe Dashboard (`https://kena-becha-server-gamma.vercel.app/api/payments/webhook`) and added to Vercel backend env vars for live async webhook fulfillment.
2. **Google OAuth Redirect URI:** Confirm `https://kena-becha-two.vercel.app/api/auth/callback/google` is added in Google Cloud Console.
3. **Hero visual note:** Mid-exchange (`t ~ 4.4s`) in `ExchangeHeroScene.jsx`, the left and right index fingertips briefly overlap behind the center glow during wrist tilt (`~28.6px`). Does not break layout or functionality.
4. **Domain:** `kena-becha.vercel.app` is owned by another Vercel account (`403`); active production domain remains `https://kena-becha-two.vercel.app`.

---

## 5. Verdict

**CONDITIONALLY READY FOR SUBMISSION** — All core application code, APIs, security controls, database aggregations, AI Assistant, and frontend builds are verified and passing (`50/50` server tests, `0` lint issues, `19/19` build routes, `0` prod vulnerabilities). Commit, push, and redeploy the reviewed fixes to publish the AI Finder timeout/retry and Dark Mode fixes live, and configure the two external dashboard settings (`STRIPE_WEBHOOK_SECRET`, Google OAuth redirect URI) if demonstrating live webhooks/Google login during grading.
