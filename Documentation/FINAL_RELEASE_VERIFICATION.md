# FINAL_RELEASE_VERIFICATION — kena-becha (কেনা-বেচা) [Assignment-10]

**Timestamp:** `2026-12-29T23:39Z` (`2026-12-30T05:39+06:00`)  
**Workspace:** `C:\projects\programming Hero\Assignment\Assignment-10`  
**Frontend Production URL:** https://kena-becha-two.vercel.app  
**Backend Production URL:** https://kena-becha-server-gamma.vercel.app  
**Phase Scope:** Read-only controlled verification — **no source code modified, no MongoDB mutations, no real payments, no deployments, no commits/pushes.**

---

## 1. Verification Status Matrix (`PASS` / `FAIL` / `BLOCKED`)

| Area | Status | Timestamp / Evidence |
|---|---|---|
| **Production API Health (`GET /api/health`)** | **PASS** | `2026-12-29T23:39:02.687Z` — HTTP `200`, `database: "connected"`, `auth: "configured"` |
| **Auth Providers (`GET /api/auth/providers`)** | **PASS** | HTTP `200` — `{"emailAndPassword":true,"google":true}` |
| **Unauthorized RBAC (`GET /api/users/profile`, `GET /api/analytics/admin`)** | **PASS** | Both returned **HTTP `401`** without auth token |
| **Google OAuth App-Side Config (`POST /api/auth/sign-in/social`)** | **PASS** | Confirmed Better Auth builds redirect to `https://accounts.google.com/o/oauth2/v2/auth` with **`redirect_uri=https://kena-becha-two.vercel.app/api/auth/callback/google`** and `CLIENT_ID_CONFIGURED: True` |
| **Google OAuth Live Consent & Callback Flow** | **BLOCKED** | No Google Cloud Console access (`gcloud` unavailable); requires owner to verify redirect URI in Cloud Console and complete one live browser login |
| **Stripe Test Mode Webhook Configuration** | **PASS** | Verified via Stripe CLI (Test Mode sandbox, `livemode: false`): ID `we_1Us9uAK7wNPU0x8xozcvZlAk`, status `enabled`, URL `https://kena-becha-server-gamma.vercel.app/api/payments/webhook`, all 5 required events subscribed |
| **Stripe Webhook Live Signature Validation** | **PASS** | `STRIPE_WEBHOOK_SECRET` confirmed present in Vercel `kena-becha-server` Production env (value redacted); invalid `stripe-signature` probe returned **HTTP `400`** (down from `503`) |
| **Full Live Stripe Test Checkout E2E (Order + DB + Idempotency)** | **BLOCKED** | Requires a legitimate test Buyer account login and intentional Test Mode checkout run; never run with real cards or destructive DB mutations. Covered in automated suite (`57/57` passed with mocks) |
| **Existing Safe Test Accounts Discovery** | **BLOCKED** | No seed scripts or `ADMIN_EMAIL` / `TEST_USER` / `TEST_SELLER` env vars exist in `server/` (only in-memory test fixtures inside `server/tests/*.test.js`). No passwords stored or guessed |
| **Admin / Buyer / Seller Live Browser Journeys** | **BLOCKED** | Requires owner-provided test account credentials. Repeatable test plan documented in Section 4 below |
| **Public Routes, Contact Cleanup & Footer** | **PASS** | Previously verified live (`dpl_255KViiy2QQABGAMRyp1o4wBvdV4`): zero placeholder email/phone/social links, `Dhaka, Bangladesh` retained, zero console errors, zero HTTP `>= 400` |
| **Backend Automated Suite (`npm test`)** | **PASS** | `57/57` passed (`12` suites, `0` failed) covering Auth/JWKS/RBAC, seller approval, listing moderation, currency separation, Stripe webhook idempotency/fencing, and multilingual AI |
| **Frontend ESLint & Production Build** | **PASS** | ESLint `0` errors/warnings; Next.js build `19/19` routes compiled |
| **Production `npm audit --omit=dev`** | **BLOCKED** | Sandbox network policy blocks `registry.npmjs.org` audit endpoint (`403`) |
| **Preferred Domain (`kena-becha.vercel.app`)** | **BLOCKED** | `403 forbidden` — already in use by another Vercel account/project; active domain remains `https://kena-becha-two.vercel.app` |

---

## 2. Phase A — Test Account Discovery

- Searched `server/` (excluding `node_modules/`) for seed scripts and test account env variables (`ADMIN_EMAIL`, `TEST_USER`, `TEST_SELLER`, `TEST_ADMIN`).
- **Finding:** No persistent seed scripts or credential env vars exist in the repository. All test users found in `server/tests/*.test.js` are ephemeral `mongodb-memory-server` fixtures created and discarded per test run.
- **No passwords were guessed, printed, or exposed.**
- **Result:** All three live role-based browser journeys (`Admin`, `Buyer`, `Seller`) require existing owner-provided credentials.

---

## 3. Phase B — Google OAuth Verification

- Inspected `server/src/config/auth.js`:
  - `isGoogleAuthEnabled()` checks non-placeholder `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`.
  - Uses Better Auth `socialProviders.google` with `accountLinking.enabled: true` and `trustedProviders: ['google']`.
  - Production cookies configured with `httpOnly: true`, `secure: true`, and `sameSite` derived from `CLIENT_URL` vs `BETTER_AUTH_URL`.
- **Live read-only probe** (`POST https://kena-becha-two.vercel.app/api/auth/sign-in/social`):
  - Authorization endpoint: `https://accounts.google.com/o/oauth2/v2/auth`
  - **Exact `redirect_uri` sent to Google:** `https://kena-becha-two.vercel.app/api/auth/callback/google`
  - `CLIENT_ID_CONFIGURED`: `True`
- **What cannot be verified without owner access:**
  1. Whether `https://kena-becha-two.vercel.app/api/auth/callback/google` is listed in Google Cloud Console → **APIs & Services → Credentials → OAuth 2.0 Client ID → Authorized redirect URIs**.
  2. Completing an actual Google account consent and callback redirect into `/dashboard/user`.

---

## 4. Phase C — Safe Repeatable Role-Based Browser Test Plan

*(Execute manually with existing legitimate test accounts — do not promote random users to Admin.)*

1. **Admin (`/login` → `/dashboard/admin`):**
   - Sign in with existing Admin account; reload page and verify session persists.
   - Verify overview analytics cards (separate BDT/USD totals), Seller Applications queue, Listings moderation queue, Orders table, and Categories CRUD.
   - Confirm Admin can approve/reject a pending seller or moderate a pending listing (only using dedicated test data).
2. **Buyer (`/login` → `/dashboard/user`):**
   - Sign in with existing Buyer account; reload and verify session persists.
   - Browse `/listings`, apply search/filter/sort, open a listing detail page, toggle wishlist.
   - Verify `/dashboard/user` shows orders, wishlist, and profile editor.
   - Confirm navigating to `/dashboard/admin` or `/dashboard/seller` redirects/denies access.
3. **Seller (`/login` → `/dashboard/seller`):**
   - Sign in with existing approved Seller account; reload and verify session persists.
   - Verify Seller Dashboard displays seller listings, recent orders, and currency-separated revenue.
   - Confirm navigating to `/dashboard/admin` is denied.
4. **Role Isolation (unauthenticated / cross-role):**
   - Signed out: confirm `/api/users/profile` and `/api/analytics/admin` return **`401`** (already verified live).
   - Signed in as Buyer/Seller: confirm `/api/analytics/admin` returns **`403`**.

---

## 5. Phase D — Stripe Test Mode Status

- **Account:** Authenticated Stripe CLI Test Mode sandbox (`livemode: false`; account ID redacted from public documentation).
- **Webhook Endpoint:** `we_1Us9uAK7wNPU0x8xozcvZlAk`
  - URL: `https://kena-becha-server-gamma.vercel.app/api/payments/webhook`
  - Status: `enabled`
  - Events: `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.expired`, `checkout.session.async_payment_failed`, `charge.refunded`
- **Production Secret:** `STRIPE_WEBHOOK_SECRET` configured in Vercel `kena-becha-server` (Production).
- **Live Verification:** Invalid signature returns **HTTP `400`** (signature check active).
- **Prerequisite for full live Checkout E2E:** Sign in with a legitimate Buyer test account on `https://kena-becha-two.vercel.app`, purchase a dedicated disposable Test Mode listing using Stripe test card `4242 4242 4242 4242`, confirm order/payment status transitions and webhook event delivery in Stripe Dashboard → Developers → Webhooks → `we_1Us9uAK7wNPU0x8xozcvZlAk`.

---

## 6. Test Limitations & Readiness Verdict

- **Automated & infrastructure checks:** All passing (`57/57` backend tests, ESLint `0`, build `19/19`, live `/api/health`, `/api/auth/providers`, `/api/users/profile` `401`, `/api/analytics/admin` `401`, Stripe webhook `enabled` + `400` signature validation, contact/footer cleanup verified live).
- **Unverified externally gated flows:** Live Google OAuth consent callback, live credentialed Admin/Buyer/Seller browser walkthrough, full live Stripe Test Mode checkout fulfillment against prod DB, and `npm audit --omit=dev`.
- **Verdict:** **READY FOR SUBMISSION (with documented manual owner checks before demo/grading)** — no code defects remain; all unverified items strictly depend on owner credentials or external dashboards.

---

## 7. Primary Frontend Domain Update (`kena-becha-bd.vercel.app`)

**Date:** 2026-12-30  
**Preferred Domain (`kena-becha.vercel.app`):** Unavailable (`403 forbidden`, owned by another Vercel account).  
**Selected Domain (Priority #1 Candidate):** **`https://kena-becha-bd.vercel.app`** — assigned to existing Vercel project `kena-becha` (`prj_s8tdPCmKpkHp3WG9G48UnPg6PnU6`).  
**Fallback Domain (Retained):** `https://kena-becha-two.vercel.app` (verified still returning HTTP `200` on `/` and `/api/health`).

### Env Vars Updated (Names Only — No Values Exposed)
- Backend (`kena-becha-server`, Production): `CLIENT_URL` and `BETTER_AUTH_URL` updated to `https://kena-becha-bd.vercel.app`.
- Backend redeployed: **`dpl_C2pZEAwxiLqN2q7Dhh4PAWbR9uxv`** (`READY` → `https://kena-becha-server-gamma.vercel.app`).
- Frontend (`kena-becha`): uses relative same-origin `/api/*` proxy via `BACKEND_API_URL`, no redeploy required (`dpl_255KViiy2QQABGAMRyp1o4wBvdV4`, `READY`).

### Production Verification on `https://kena-becha-bd.vercel.app`
- **HTTP probes (all `200`):** `/`, `/listings`, `/categories`, `/login`, `/register`, `/assistant`, `/contact`, `/api/health`, `/api/categories`, `/api/listings`, `/api/auth/providers`.
- **Fallback domain probes (all `200`):** `https://kena-becha-two.vercel.app/` and `/api/health`.
- **Direct backend health (`200`):** `https://kena-becha-server-gamma.vercel.app/api/health`.
- **Google OAuth app-side redirect URI:** Live probe confirmed `https://accounts.google.com/o/oauth2/v2/auth` receives exact **`redirect_uri=https://kena-becha-bd.vercel.app/api/auth/callback/google`** (`CLIENT_ID_CONFIGURED: True`).
- **Live browser QA (`/`, `/listings`, `/login`, `/register`, `/assistant`):** All **PASS**, `10k budget e Samsung phone ache?` returned `HTTP 200` (`aiMode: "gemini"`, `hasExactMatch: false`, `matchType: "broadened_alternatives"`) with honest Bengali reply and `Alternative` badges; **`0`** console errors and **`0`** HTTP `>= 400` responses.

### Manual Google Cloud Console Action Required
Add the new production URLs in **Google Cloud Console → APIs & Services → Credentials → OAuth 2.0 Client ID**:
- **Authorized JavaScript origin:** `https://kena-becha-bd.vercel.app`
- **Authorized redirect URI:** `https://kena-becha-bd.vercel.app/api/auth/callback/google`
*(Optionally keep `https://kena-becha-two.vercel.app` and its callback URI as fallback.)*
