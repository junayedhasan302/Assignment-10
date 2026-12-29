# Vercel Deployment Guide — Assignment-10 (`kena-becha`)

Both **Frontend (`Assignment-10-client`)** and **Backend (`Assignment-10-server`)** deploy as **two independent Vercel projects**. The **Main (`Assignment-10`)** repository coordinates documentation and submodule pointers only.

---

## 1. Backend Vercel Project (`Assignment-10-server`)

- **Entry Point:** `server/server.js` (default-exports the Express `app`; `startServer()` runs only when `!process.env.VERCEL`, preserving local `npm run dev` / `npm start` without `app.listen()` on Vercel).
- **Cold-Start Bootstrap:** Lazy, idempotent `ensureAppInitialized()` middleware in `src/app.js` runs strictly in order on the first `/api/*` request per warm instance:
  1. `connectDB()` (caches both `MongoClient` and in-flight `connectPromise`; clears on failure; skips Windows DNS override on Linux/Vercel).
  2. `ensureIndexes(db)` (runs once per warm instance, never on every request).
  3. `initAuth()` (Better Auth + MongoDB adapter + JWT plugin).
- **Vercel Dashboard Settings:**
  - **Git Repository:** `junayedhasan302/Assignment-10-server`
  - **Branch:** `master`
  - **Root Directory:** `.`
  - **Framework Preset:** `Express`
  - **Install Command:** `npm install`
  - **Build Command:** *(default / none)*

### Backend Environment Variables

| Variable | Value / Notes | Secret? |
| :--- | :--- | :--- |
| `NODE_ENV` | `production` | No |
| `TRUST_PROXY` | `1` (verify `req.ip` behind Next.js rewrite on Vercel before changing) | No |
| `MONGODB_URI` | MongoDB Atlas replica-set URI | **Yes** |
| `MONGODB_DB_NAME` | `kena_becha` | No |
| `CLIENT_URL` | `https://<your-frontend>.vercel.app` (no trailing slash) | No |
| `BETTER_AUTH_URL` | `https://<your-frontend>.vercel.app` *(same as frontend for first-party cookies & OAuth callback via proxy!)* | No |
| `BETTER_AUTH_SECRET` | Random ≥32-byte secret (required in production) | **Yes** |
| `GOOGLE_CLIENT_ID` | Google Cloud OAuth Client ID | No |
| `GOOGLE_CLIENT_SECRET` | Google Cloud OAuth Client Secret | **Yes** |
| `STRIPE_SECRET_KEY` | `sk_test_...` (or live key when launching) | **Yes** |
| `STRIPE_WEBHOOK_SECRET` | `whsec_...` from Stripe Dashboard webhook | **Yes** |
| `STRIPE_CURRENCY` | `bdt` | No |
| `GEMINI_API_KEY` | Google Gemini API key | **Yes** |
| `IMGBB_API_KEY` | Optional ImgBB key for avatar uploads | **Yes** |

---

## 2. Frontend Vercel Project (`Assignment-10-client`)

- **Vercel Dashboard Settings:**
  - **Git Repository:** `junayedhasan302/Assignment-10-client`
  - **Branch:** `master`
  - **Root Directory:** `.`
  - **Framework Preset:** `Next.js`
  - **Install Command:** `npm install`
  - **Build Command:** `npm run build`
  - **Output Directory:** `.next` (auto)

### Frontend Environment Variables

| Variable | Value / Notes |
| :--- | :--- |
| `BACKEND_API_URL` | `https://<your-backend>.vercel.app` *(server-only build-time var for Next.js `rewrites()`; DO NOT prefix with `NEXT_PUBLIC_`)* |
| `NEXT_PUBLIC_API_URL` | *(omit or leave empty → relative same-origin `/api/*`)* |
| `NEXT_PUBLIC_BETTER_AUTH_URL` | `https://<your-frontend>.vercel.app` *(optional; defaults to `window.location.origin`)* |
| `NEXT_PUBLIC_APP_NAME` | `kena-becha` |

---

## 3. Better Auth Cookie Architecture (Same-Origin Proxy)

- In production, the browser sends `/api/*` requests directly to **`https://<your-frontend>.vercel.app/api/*`**, and Next.js proxies them to `BACKEND_API_URL`.
- Set **both** `CLIENT_URL` and `BETTER_AUTH_URL` on the backend to `https://<your-frontend>.vercel.app`.
- Because both origins match, `src/config/auth.js` automatically sets **first-party** cookies: `SameSite=Lax; Secure; HttpOnly` (no unnecessary `Domain` attribute, works across Safari/Chrome without third-party cookie blocking).
- Local development (`localhost:3000` ↔ `localhost:5000`) stays completely unchanged.

---

## 4. External Webhook & OAuth Callbacks

- **Google OAuth Authorized Redirect URI (via frontend proxy):**
  `https://<your-frontend>.vercel.app/api/auth/callback/google`
- **Stripe Webhook Endpoint (DIRECT to backend — never via frontend proxy):**
  `https://<your-backend>.vercel.app/api/payments/webhook`
  Subscribe to:
  - `checkout.session.completed`
  - `checkout.session.async_payment_succeeded`
  - `checkout.session.expired`
  - `checkout.session.async_payment_failed`
  - `charge.refunded`

---

## 5. Rate Limiter Decision (Upstash Redis)

- **Current state:** Zero-dependency in-memory sliding-window limiter (`server/src/middleware/rateLimit.js`).
- **Limitation on Vercel:** Limits are enforced **per warm serverless container**, NOT globally across autoscaled instances.
- **Upgrade path:** Add `@upstash/ratelimit` + `@upstash/redis` with `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` if global cross-instance rate limiting is required.
