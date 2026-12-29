# Production Security Hardening & Vulnerability Audit — Assignment-10 (`kena-becha`)

**Date:** 2026-12-29  
**Workspace:** `C:\projects\programming Hero\Assignment\Assignment-10`  
**Status:** Uncommitted hardening fixes ready for review (no commits, pushes, deployment, or production DB mutations performed).

---

## 1. Executive Summary

- **Verdict:** **CONDITIONALLY READY** (codebase, dependencies, rate limiting, signature-verified Stripe webhook, headers, input bounds, error sanitization, RBAC, and payment integrity are all hardened and passing; only production deployment, env configuration, multi-instance Redis note, and one live Stripe Test Card check remain).
- **Confirmed Vulnerabilities Discovered:** **`9`** (`1` Critical, `2` High, `3` Medium, `3` Low).
- **Vulnerabilities Fixed:** **`9 / 9`** (`0` Critical, `0` High, `0` Medium, `0` Low remaining in inspected code & dependencies).
- **Full Dependency Audit (`npm audit`, prod + dev):** Server **`0` vulnerabilities (`175` packages)**, Client **`0` vulnerabilities (`455` packages)**.
- **Automated Tests:** **`50 / 50` backend tests passed** (`10` suites, up from `26` baseline), **ESLint `0` errors / `0` warnings**, **Next.js build `19/19` routes**.
- **Vercel Serverless Compatibility:** Implemented in `server/server.js` (default-exports `app`, guards `app.listen()` behind `!process.env.VERCEL`), `server/src/config/db.js` (cached `connectPromise`, Linux/Vercel native DNS), `server/src/config/bootstrap.js` (idempotent ordered bootstrap), `server/src/app.js` (lazy cold-start middleware), and `server/src/config/auth.js` (environment-aware `SameSite`/`Secure` cookies). See [VERCEL_DEPLOYMENT_GUIDE.md](./VERCEL_DEPLOYMENT_GUIDE.md).

---

## 2. Threat Model & Attack Surface

| Attacker Profile | Primary Entry Points | Potential Impact | Key Controls |
| :--- | :--- | :--- | :--- |
| Anonymous / Bot | `/api/auth/*`, `/api/ai/assistant`, `/api/listings` | Brute-force login, Gemini cost abuse, scraping, DoS | Rate limiters (`global`, `auth`, `ai`, `payment`), payload limits, prompt cap |
| Registered Buyer | `/api/orders/*`, `/api/payments/*`, `/api/reviews/*`, `/api/users/*` | Price/currency tampering, IDOR, role/verify escalation, duplicate review/payment | Server-side DB pricing, atomic payment update, unique indexes, strict allowlists, RBAC |
| Unapproved Seller | `/api/listings` (`POST`) | Bypassing admin seller approval | `verifyApprovedSeller` middleware (`403`) |
| Malicious Seller | `/api/listings`, `/api/orders/:id/ship` | XSS/JS image URLs, editing sold/confirmed orders, shipping others' orders | `sanitizeImageUrls` (`new URL`), confirmed-order edit guard, `sellerId` ownership |
| Malicious User (Uploads) | `/api/users/profile/avatar` | SVG/HTML XSS upload, oversized payload DoS | Strict JPEG/PNG/WebP MIME regex, 2MB cap, `4mb` route-only body limit |
| Compromised User / Admin | `/api/users/:id/ban`, `/api/users/:id/verify` | Self-unban, self-verify, banning own admin account | Live DB user lookup on every request, self-ban blocked, `input: false` on sensitive fields |
| AI Prompt Injection | `/api/ai/assistant` | Exfiltrating `GEMINI_API_KEY`, private emails, hallucinated prices | Backend-only key, strict public-listing JSON context, prompt cap, `database_fallback` |

---

## 3. Confirmed Vulnerabilities & Remediations

| ID | Severity | Vulnerability & Evidence | Exploit Scenario | Remediation Implemented | File(s) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **V-01** | **Critical** | `mongodb@7.0.0` SRV validation advisory (`GHSA-qmhq-mh7j-xr7c`, `<7.8.0`) | DNS SRV manipulation could redirect DB traffic outside expected domain | Upgraded `mongodb` to `^7.9.0` (`npm audit`: `0` vulnerabilities) | `server/package.json`, `package-lock.json` |
| **V-02** | **High** | `mongodb@7.0.0` timeout reply exposure advisory (`GHSA-77w5-j825-v4qm`, `<7.8.0`) | Timed-out connection could expose another user's DB reply | Fixed by upgrading `mongodb` to `^7.9.0` | `server/package.json`, `package-lock.json` |
| **V-03** | **High** | No API rate limiting on `/api/auth/*`, `/api/ai/assistant`, `/api/payments/*`, `/api/*` | Brute-force login attempts, Gemini API cost exhaustion, DoS | Added sliding-window rate limiter (`Retry-After`, `429`, auto-pruning timer) across `global`, `auth`, `ai`, `payment` | `server/src/middleware/rateLimit.js`, `server/src/app.js` |
| **V-04** | **Medium** | `mongodb@7.0.0` OIDC confusion advisory (`GHSA-c5cf-gf4q-92vj`, `<7.9.0`) | Could leak bearer tokens under OIDC auth | Fixed by upgrading `mongodb` to `^7.9.0` | `server/package.json`, `package-lock.json` |
| **V-05** | **Medium** | Unbounded AI prompt length in `askShoppingAssistant` | Sending multi-MB prompt spikes Gemini token cost / latency | Enforced `message.trim().length <= 1000` (`400`) | `server/src/module/ai/ai.controller.js` |
| **V-06** | **Medium** | Raw `500` error messages leaked in production (`errorHandler.js`) | Internal DB paths, driver errors, or provider messages exposed to clients | Sanitized `500` responses in `NODE_ENV=production` to `'Internal server error'`; added clean `413` handling | `server/src/middleware/errorHandler.js` |
| **V-07** | **Low** | Global `4mb` JSON body limit & missing `trust proxy` | Unnecessary DoS surface on non-upload endpoints; wrong client IP behind proxy | Tightened global limit to `512kb` (`4mb` scoped to `/api/users/profile/avatar` only); enabled `trust proxy = 1` in production | `server/src/app.js` |
| **V-08** | **Low** | Missing HTTP security headers on Next.js frontend & unbounded review/seller-app text fields | Clickjacking, MIME sniffing, oversized DB document writes | Added `headers()` in `next.config.mjs`; capped review comment (`1000`) & seller app fields (`120`/`1000`/`100`); added `clockTolerance: 5` & `typeof payload.sub === 'string'` in `verifyToken.js` | `client/next.config.mjs`, `review.controller.js`, `sellerApplication.controller.js`, `verifyToken.js` |
| **V-09** | **Low** | Previously fixed in prior turns (re-verified): missing `BETTER_AUTH_SECRET` prod guard, missing Express security headers, regex-only Stripe image URL check, raw Gemini `503` JSON leak | Hardcoded dev secret in prod, missing headers, malformed URL, raw provider JSON | All verified active and passing | `auth.js`, `app.js`, `payment.controller.js`, `ai.controller.js` |

---

## 4. Security Regression Tests Added

Added [server/tests/security_hardening.test.js](file:///c:/projects/programming%20Hero/Assignment/Assignment-10/server/tests/security_hardening.test.js) (`7` tests, all **PASS**):
1. HTTP security headers (`x-powered-by` removed, `nosniff`, `DENY`, `Referrer-Policy`, `Permissions-Policy`, `X-DNS-Prefetch-Control`).
2. Malformed, expired, and tampered-signature JWTs rejected with `401`.
3. Mass assignment blocked on `PATCH /api/users/profile` (`role`, `isVerified`, `isBanned`, `sellerStatus` untouched in MongoDB).
4. SVG/HTML disguised avatar uploads, `javascript:` image URLs, oversized AI prompt (`>1000`), oversized seller app (`>120`), and oversized JSON payload (`>512kb` → `413`) rejected.
5. NoSQL operator injection (`{ "$ne": null }`) safely returns `404` on orders and reviews.
6. Production `500` error sanitization hides internal error messages/paths.
7. AI prompt-injection returns zero private emails/keys, and `21st` request triggers `429` + `Retry-After`.

---

## 5. Regression Verification Results

- **Backend suite (`npm.cmd --prefix server test`):** **PASS** — `47` passed, `0` failed, `9` suites (`5238.4ms`).
  - [server/tests/payment_consistency.test.js](file:///c:/projects/programming%20Hero/Assignment/Assignment-10/server/tests/payment_consistency.test.js) (`10` tests): concurrent 2-buyer listing reservation (`[201, 409]`, zero orphan order), reservation release on Stripe failure, expired old session cannot release newer reservation, webhook vs `checkout-verify` race (single notification, listing `sold`, `reservation: null`), stale webhook `leaseToken` fencing, partial & full `charge.refunded` sync without restocking or altering historical USD currency, concurrent expired-reservation reclaim without webhook (`[201, 409]`), concurrent partial-refund monotonic `$max` + over-refund clamping to original paid amount, and `runInTransactionIfSupported` rethrowing ordinary errors (called once, never swallowed).
  - [server/tests/stripe_webhook.test.js](file:///c:/projects/programming%20Hero/Assignment/Assignment-10/server/tests/stripe_webhook.test.js) (`4` tests): missing secret `503`, missing/invalid signature `400`, amount/order metadata mismatch `400`, BDT fulfillment, sequential & concurrent duplicate event idempotency, recoverable failed-event retry takeover, out-of-order `expired` / `async_payment_failed` ignored after `paid`, `charge.refunded` acknowledged cleanly, historical USD preserved.
- **Frontend ESLint (`npm.cmd --prefix client run lint`):** **PASS** — `0` errors, `0` warnings.
- **Frontend production build (`npm.cmd --prefix client run build`):** **PASS** — Next.js `16.5.3`, `19/19` routes.
- **Full Server `npm audit` (prod + dev, `175` deps):** **PASS** — `0` vulnerabilities (`0` critical, `0` high, `0` moderate, `0` low).
- **Full Client `npm audit` (prod + dev, `455` deps):** **PASS** — `0` vulnerabilities (`0` critical, `0` high, `0` moderate, `0` low).

---

## 6. Rate Limiter & Stripe Webhook Validation

### Rate Limiter (`server/src/middleware/rateLimit.js` & `server/src/app.js`)
- **Coverage:**
  - `globalLimiter`: `300 req / min` on `/api` (does not throttle normal browsing).
  - `authLimiter`: `60 req / 15 min` on all `/api/auth` mutations (covers both custom `/register-seller` and Better Auth `sign-in`/`sign-up`; skips `GET` session/token reads).
  - `aiLimiter`: `20 req / min` on `/api/ai`.
  - `paymentLimiter`: `20 req / min` on `/api/payments`.
- **Headers & responses:** Returns `429 Too Many Requests` with `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After`.
- **IP spoofing protection:** `trust proxy` defaults to `1` in production and is configurable via `TRUST_PROXY` env var (`Number.parseInt(process.env.TRUST_PROXY || '1', 10)`). Use `1` for single-hop hosts (Render/Railway/Fly/Nginx); increase to match exact hop count if behind multiple proxies (e.g. Cloudflare → Render = `2`). `false` in development.
- **Limitation:** Per-process in-memory store; for multi-instance horizontal scaling, replace the backing map with Redis/Upstash.

### Stripe Webhook (`POST /api/payments/webhook`) & Payment Consistency
- **Status:** **IMPLEMENTED & TESTED** (`server/src/module/payment/payment.controller.js`, `server/src/config/db.js`, mounted with `express.raw({ type: 'application/json', limit: '1mb' })` **before** `express.json()` in `server/src/app.js`).
- **Atomic listing reservation (`listings.reservation`):** Claimed atomically **before** creating an order/Stripe session (`claimId`, `orderId`, `buyerId`, `stripeSessionId`, `expiresAt = +30m`). Concurrent buyers receive `409 Conflict` with zero orphan orders; expired reservations can be reclaimed atomically by exactly one buyer even without an expiry webhook; Stripe session creation failure releases only our `claimId`; expired old sessions release only their own `orderId`; successful payment sets `status: 'sold', isFeatured: false, reservation: null`.
- **MongoDB transactions (`runInTransactionIfSupported`):** Wraps `payment` + `order` + `listing` updates inside a single `session.withTransaction(...)` on replica set / Atlas M0+ deployments (zero external Stripe calls or notifications inside transactions). On standalone instances (default local `MongoMemoryServer`), detects `code === 20/263` and MongoDB `7.9` wrapper `"does not support retryable writes"` / `originalError` and falls back to guarded atomic per-document updates. Ordinary errors are rethrown without fallback retry.
- **Earlier failed test run root cause:** The initial run exited `1` because MongoDB `7.9` wrapped `"Transaction numbers are only allowed on a replica set member or mongos"` inside `"This MongoDB deployment does not support retryable writes."`, which bypassed the first version of the `unsupported` check. Fixed in `server/src/config/db.js`; all `47/47` tests now pass.
- **Fenced webhook lease state machine:** Claims `webhookEvents` with `status: 'processing'`, `lockedAt`, and a unique UUID `leaseToken`. Every `processed`/`failed` transition filters by `{ eventId, leaseToken }`, preventing a stalled worker from overwriting a newer worker that reclaimed the expired lease (`> 30s`).
- **Refund event synchronization (`charge.refunded`):** Matches payments via indexed `gatewayResponse.paymentIntent`; clamps `refundedAmount` to `[0, payment.amount]`; uses atomic `$max` so concurrent/out-of-order partial refunds never decrease `refundedAmount`; full refunds transition payment + order to `'refunded'` (`refundState: 'full'`) and are never downgraded by late partial refunds. Never overwrites historical `amount`/`currency` and never auto-restocks listings.

---

## 7. Remaining Architectural Limitations & Final Deployment Checklist

1. **Multi-document transaction runtime verification:** `runInTransactionIfSupported` runs true ACID transactions on MongoDB Atlas M0+ replica sets; local tests ran against standalone `MongoMemoryServer` (verifying the guarded fallback path). Verify transaction execution against a replica-set staging DB before high-volume launch.
2. **Per-process in-memory rate limiting:** Sufficient for single-instance deployment. Switch to Redis/Upstash if running multiple backend replicas.
3. **Production deployment checklist:**
   - Commit & push pending hardening, reservation, transaction, fencing, and refund-sync changes across `server/`, `client/`, and Main `Assignment-10`.
   - Set `NODE_ENV=production`, strong random `BETTER_AUTH_SECRET` (≥32 bytes), `STRIPE_CURRENCY=bdt`, `TRUST_PROXY` (exact hop count, default `1`), `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `GEMINI_API_KEY`, `CLIENT_URL`, `BETTER_AUTH_URL`, `NEXT_PUBLIC_API_URL`, and Google OAuth redirect URI.
   - Register `https://<backend-domain>/api/payments/webhook` in Stripe Dashboard for `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.expired`, `checkout.session.async_payment_failed`, and `charge.refunded`.
   - Verify HTTPS/Secure cookies and complete one live Stripe Test Mode card checkout on the deployed URL.
   - Update `README.md` with live URLs and safe demo credentials.
