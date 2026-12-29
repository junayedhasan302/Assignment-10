# Assignment-10 Requirement Tracker

> **Last Audited:** 2026-12-29 — See [FINAL_REQUIREMENT_MATCHING_AUDIT.md](./FINAL_REQUIREMENT_MATCHING_AUDIT.md) and [FINAL_QA_AUDIT_REPORT.md](./FINAL_QA_AUDIT_REPORT.md) for full evidence, weighted completion percentages (`98.5%` implementation, `89.0%` verification, `60.0%` deployment/submission), and Challenge verdicts (`4/4` Challenges **FULL PASS**).
> **Source of Truth:** Assignment-10_CAT_004 Official Brief.
> **Statuses:** `Not Started` | `In Progress` | `Implemented` | `Tested` | `Blocked by External Input`

---

## 1. Foundation & Architecture
| ID | Requirement | Planned Implementation | Relevant Files | Implementation Status | Testing Status | Limitation / Notes |
|---|---|---|---|---|---|---|
| F-01 | Independent client & server repos | Separate `.git/` in `client/` and `server/`, no root `.git/` | `client/.git/`, `server/.git/` | Implemented | Tested | GitHub remote URLs pending |
| F-02 | Next.js App Router (JS, Tailwind, ESLint) | Next.js 16 App Router in JavaScript | `client/package.json`, `client/next.config.mjs` | Implemented | Tested | None |
| F-03 | Express ES Modules Modular Pattern | Modular `src/module/`, `config/`, `middleware/`, `utils/` | `server/server.js`, `server/src/app.js` | Implemented | Tested | None |
| F-04 | Configurable temporary branding | Centralized brand config & env vars (`Assignment-10`) | `client/src/lib/config.js`, `client/.env.example` | Implemented | Tested | Final brand name/domain pending |

## 2. Authentication, RBAC & Better Auth
| ID | Requirement | Planned Implementation | Relevant Files | Implementation Status | Testing Status | Limitation / Notes |
|---|---|---|---|---|---|---|
| A-01 | Better Auth + MongoDB Adapter + JWT Plugin | `better-auth` with `mongodbAdapter` and `jwt()` plugin | `server/src/config/auth.js`, `server/src/app.js` | Implemented | Tested | Tested with in-memory MongoDB; Atlas URI pending |
| A-02 | JWKS-based JWT verification on Express | `jose` (`createLocalJWKSet`) in `verifyToken.js` | `server/src/middleware/verifyToken.js` | Implemented | Tested | None |
| A-03 | Role & Seller Status RBAC (`admin`, `user`, `seller`) | `verifyRole.js`, `verifyApprovedSeller`, ownership checks | `server/src/middleware/verifyRole.js` | Implemented | Tested | None |
| A-04 | Buyer & Seller registration rules | Buyer -> `user`; Seller -> `seller` (`pending`); block self-admin | `server/src/module/auth/`, `client/src/app/register/page.js` | Implemented | Tested | None |

## 3. Database & Backend Modules
| ID | Requirement | Planned Implementation | Relevant Files | Implementation Status | Testing Status | Limitation / Notes |
|---|---|---|---|---|---|---|
| D-01 | 7 Core MongoDB collections + indexes | `users`, `categories`, `listings`, `orders`, `payments`, `reviews`, `sellerApplications` | `server/src/config/indexes.js` | Implemented | Tested | Spec mentions 8 but defines 7; documented |
| D-02 | User & Profile module | Profile, wishlist toggle, admin user list/ban/promote | `server/src/module/user/` | Implemented | Tested | None |
| D-03 | Seller Application module | Apply as seller, admin approve/reject/list | `server/src/module/sellerApplication/` | Implemented | Tested | None |
| D-04 | Category module | CRUD + prevent delete when listings attached | `server/src/module/category/` | Implemented | Tested | None |
| D-05 | Listing module | CRUD (starts `pending`), moderation, view count, archive on delete | `server/src/module/listing/` | Implemented | Tested | None |
| D-06 | Search, Filter, Sort & Pagination | MongoDB queries with title/desc, category, price, condition, location, sort, pagination | `server/src/module/listing/` | Implemented | Tested | None |
| D-07 | Order module | Order creation, `confirmed`->`shipped`->`delivered`, refunds | `server/src/module/order/` | Implemented | Tested | None |
| D-08 | Review module | Only delivered orders, 1 review per order, admin moderation | `server/src/module/review/` | Implemented | Tested | None |
| D-09 | Analytics module | MongoDB aggregation (`$match`, `$group`, `$project`, `$lookup`, `$sort`) | `server/src/module/analytics/` | Implemented | Tested | None |

## 4. Payments (Stripe Checkout)
| ID | Requirement | Planned Implementation | Relevant Files | Implementation Status | Testing Status | Limitation / Notes |
|---|---|---|---|---|---|---|
| P-01 | Create Stripe Checkout Session (server-side price) | Fetch price from MongoDB, create pending order/payment & session | `server/src/module/payment/` | Implemented | Tested (Mocked) | Needs live `STRIPE_SECRET_KEY` |
| P-02 | `POST /payments/checkout-verify` (idempotent) | Verify session `complete` + `paid`, amount/currency, ownership | `server/src/module/payment/` | Implemented | Tested (Mocked) | Needs live `STRIPE_SECRET_KEY` |
| P-03 | Frontend Checkout, Success & Cancel pages | Wait for backend verification before showing confirmed | `client/src/app/checkout/` | Implemented | Tested (Build) | Live Stripe redirect untested without keys |

## 5. Gemini AI Marketplace Assistant
| ID | Requirement | Planned Implementation | Relevant Files | Implementation Status | Testing Status | Limitation / Notes |
|---|---|---|---|---|---|---|
| AI-01 | Backend Gemini AI endpoint | `@google/genai` on Express, queries approved listings in MongoDB | `server/src/module/ai/` | Implemented | Tested (Mocked) | Needs live `GEMINI_API_KEY` |
| AI-02 | Frontend AI Chat Assistant UI | Chat interface with history, suggested prompts, loading/error states | `client/src/components/ai/AiAssistantWidget.jsx` | Implemented | Tested (Build) | Live Gemini response untested without key |

## 6. Frontend Pages, Dashboards & UX
| ID | Requirement | Planned Implementation | Relevant Files | Implementation Status | Testing Status | Limitation / Notes |
|---|---|---|---|---|---|---|
| UI-01 | Design system, Navbar, Footer (X logo), Toast, Dialogs | Editorial marketplace theme, responsive nav, X SVG logo | `client/src/components/` | Implemented | Tested (Lint/Build) | Final brand logo/colors pending |
| UI-02 | Public pages (Home, Browse, Details, Categories, About, Contact, 404, Unauthorized) | Dynamic backend data, skeletons, empty/error states | `client/src/app/` | Implemented | Tested (Lint/Build) | None |
| UI-03 | Auth pages (Login, Register, Become a Seller) | Form validation, Better Auth client, role-aware redirects | `client/src/app/login/`, `register/`, `become-seller/` | Implemented | Tested (Lint/Build) | None |
| UI-04 | Buyer Dashboard (`/dashboard/user`) | Overview, Orders, Wishlist, Reviews, Profile | `client/src/app/dashboard/user/page.js` | Implemented | Tested (Lint/Build) | None |
| UI-05 | Seller Dashboard (`/dashboard/seller`) | Approved-seller gated overview, Listings CRUD, Sales, Purchases | `client/src/app/dashboard/seller/page.js` | Implemented | Tested (Lint/Build) | None |
| UI-06 | Admin Dashboard (`/dashboard/admin`) | Overview, Users, Sellers, Listings, Categories, Orders, Transactions, Reviews | `client/src/app/dashboard/admin/page.js` | Implemented | Tested (Lint/Build) | None |
| UI-07 | Persistent Event Notifications | Backend `notifications` module + Navbar `NotificationBell` | `server/src/module/notification/`, `client/src/components/layout/NotificationBell.jsx` | Implemented | Tested | None |
| EN-01 | Red/Orange/Yellow/Green Redesign & Dark/Light Mode | Semantic palette, `ThemeProvider`, `ThemeToggle`, anti-flash script, `Manrope`/`DM Sans`/`Noto Sans Bengali` | `client/src/app/globals.css`, `layout.js`, `ThemeProvider.jsx` | Implemented | Tested (Browser) | None |
| EN-02 | Vector Logo & Favicon | Custom SVG `BrandLogo` & `icon.svg` favicon | `client/src/components/ui/BrandLogo.jsx`, `client/src/app/icon.svg` | Implemented | Tested (Build/Browser) | None |
| EN-03 | Profile Image Upload (All Roles) | `POST /api/users/profile/avatar` + `ProfileImageUploader` on Buyer, Seller, Admin & Register | `server/src/module/user/`, `client/src/components/ui/ProfileImageUploader.jsx` | Implemented | Tested | None |
| EN-04 | Password Visibility Toggle | Accessible Eye/EyeOff toggle (`PasswordInput`) | `client/src/components/ui/PasswordInput.jsx` | Implemented | Tested (Browser) | None |
| EN-05 | Google OAuth (Better Auth) | `socialProviders.google` + `GoogleAuthButton` + `/api/auth/providers` | `server/src/config/auth.js`, `client/src/components/auth/GoogleAuthButton.jsx` | Implemented | Tested (UI/API) | Live OAuth redirect needs `GOOGLE_CLIENT_ID` & `GOOGLE_CLIENT_SECRET` |
