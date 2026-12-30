# kena-becha (কেনা-বেচা) — Community Buy & Sell Marketplace

> **Status:** Deployed & Verified in Production  
> **Brand Name:** `kena-becha` (`কেনা-বেচা`)  
> **Internal Assignment Identifier:** `Assignment-10`

---

## Live Demo & Repositories

- **Primary Frontend URL:** https://kena-becha-bd.vercel.app *(fallback: https://kena-becha-two.vercel.app)*
- **Live Backend API URL:** https://kena-becha-server-gamma.vercel.app
- **Main Repository:** https://github.com/junayedhasan302/Assignment-10
- **Client Repository:** https://github.com/junayedhasan302/Assignment-10-client
- **Server Repository:** https://github.com/junayedhasan302/Assignment-10-server

---

## Project Overview

`kena-becha` (`কেনা-বেচা`) is a full-stack, community-based Buy & Sell Marketplace for pre-owned products. It provides authenticated role-based workflows (**Buyer**, **Seller**, **Admin**), MongoDB persistence and aggregation analytics, Stripe Checkout payment verification with multi-currency safety, verified post-delivery buyer reviews, and a backend-controlled multilingual Google Gemini AI Shopping Assistant.

---

## Repository Structure

This parent repository holds project-level documentation and references the independent Client and Server repositories as **Git submodules**:

```text
Assignment-10/
├── client/                  # Submodule -> junayedhasan302/Assignment-10-client (Next.js App Router)
├── server/                  # Submodule -> junayedhasan302/Assignment-10-server (Express.js ES Modules)
├── Documentation/           # Architecture, API, DB schema, auth, payment, AI, testing & audit docs
├── AGENTS.md                # Engineering conventions and architecture guidelines
├── FINAL_PROJECT_REPORT.md  # Comprehensive final project report
├── README.md                # Project overview, packages, search params, setup guide
└── .gitignore               # Excludes secrets, dependencies, build artifacts, and temp files
```

### Documentation Index (`Documentation/`)
- `PROJECT_ARCHITECTURE.md`
- `API_DOCUMENTATION.md`
- `DATABASE_SCHEMA.md`
- `AUTHENTICATION_DOCUMENTATION.md`
- `PAYMENT_DOCUMENTATION.md`
- `AI_ASSISTANT_DOCUMENTATION.md`
- `DESIGN_SYSTEM.md`
- `SETUP_AND_DEPLOYMENT.md`
- `TESTING_REPORT.md`
- `REQUIREMENT_TRACKER.md`
- `PRE_SUBMISSION_AUDIT.md`
- `FINAL_RELEASE_VERIFICATION.md`

---

## Key Features

- **Public Marketplace:** Home, Browse Listings, Listing Details, Categories, About, Contact, Login, Register (Buyer/Seller), Become a Seller, AI Assistant, 404, and Unauthorized pages
- **Page-Specific Shimmer Skeletons:** Theme-adaptive left-to-right shimmer loaders across routes with `prefers-reduced-motion` support
- **Automatic Debounced Search:** 400ms debounced search & location inputs with Enter/Search button immediate trigger, Clear button, URL query sync, and `AbortController` stale-response protection
- **Cross-Tab Session Synchronization:** Secret-free `BroadcastChannel` + `storage` event sync with per-tab JWT cache invalidation and live role re-verification
- **Role-Based Dashboards:**
  - Buyer (`/dashboard/user`): overview stats, orders with visual progress timeline, mark delivered, eligible post-delivery reviews (`Reviewed · X/5` state), wishlist, profile & avatar upload
  - Seller (`/dashboard/seller`): approved-seller gate, overview charts, listing CRUD, moderation statuses, sales/shipping timeline, purchases, business profile
  - Admin (`/dashboard/admin`): aggregated platform analytics & monthly trends, user search/ban/verify/promote, seller application approval/rejection/suspension, listing moderation/featuring, category CRUD, order refunds, transactions, and review moderation
- **Stripe Checkout & Multi-Currency Safety:** Server-side price fetch, idempotent verification, webhook signature check, BDT default, legacy USD enrichment, and currency-separated analytics
- **Multilingual Gemini AI Shopping Assistant:** Bangla, Banglish, Mixed, English, Hindi, Urdu, and Arabic grounded strictly in approved MongoDB listings with graceful `database_fallback` mode
- **Notifications & Theme:** Persistent event notifications (`NotificationBell`), Light/Dark mode persistence, responsive mobile/tablet/desktop layouts, and footer newsletter UI preview + all 6 developer social links (including X)

---

## Technology Stack & Key npm Packages

### Frontend (`client/`)
- **Runtime / Framework:** `next` (`16.5.3`, App Router, Turbopack), `react` (`19.3.1`), `react-dom` (`19.3.1`)
- **Styling & UI:** `tailwindcss` (`4.3.3`), `@tailwindcss/turbopack`, `clsx`, `tailwind-merge`, `lucide-react`, `react-icons`, `framer-motion`
- **Auth Client:** `better-auth` (`^1.7.32`)
- **Linting:** `eslint` (`^10`), `eslint-config-next` (`16.5.3`)

### Backend (`server/`)
- **Runtime / Framework:** Node.js ES Modules, `express` (`^5.3.0`), `cors`, `dotenv`
- **Database:** `mongodb` (`^7.9.0`, official Node.js driver)
- **Authentication:** `better-auth` (`^1.7.32`) with MongoDB adapter + JWT plugin, `jose` (`^6.3.1`) for JWKS verification
- **Payments:** `stripe` (`^23.4.0`)
- **AI Assistant:** `@google/genai` (`^3.12.0`)
- **Testing:** Built-in `node --test` + `mongodb-memory-server` (`^12.1.0`)

---

## Advanced Search Query Parameters (`GET /api/listings`)

All search, filtering, sorting, and pagination are processed server-side via MongoDB queries and synced to the browser URL on `/listings`:

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search` | `string` | `""` | Keyword search across listing title and description |
| `categoryId` | `string` | `""` | Filter listings by MongoDB category ID |
| `minPrice` | `number` | — | Minimum listing price filter |
| `maxPrice` | `number` | — | Maximum listing price filter |
| `condition` | `string` | `""` | Filter by item condition (`new`, `like-new`, `good`, `fair`, `used`) |
| `location` | `string` | `""` | Filter by city/location (case-insensitive) |
| `sort` | `string` | `newest` | Sort order: `newest`, `price_asc`, `price_desc`, or `popular` (most viewed) |
| `page` | `number` | `1` | Page number for pagination (1-indexed) |
| `limit` | `number` | `8` | Number of listings returned per page |

---

## Test Accounts & Credentials Policy

- **Admin credentials:** For security, production **Admin email and password are never committed to GitHub or `README.md`**. They are supplied separately via the private assignment submission form.
- **Buyer account:** Register any new buyer account directly at `/register` (**Buyer Account**) or use **Continue with Google**; buyer accounts are active immediately with `role = 'user'`.
- **Seller account:** Register at `/register` (**Seller Account**) or apply from `/become-seller`. New seller applications start with `sellerStatus = 'pending'` and must be approved by an Admin in `/dashboard/admin` before publishing listings.
- **No fake or placeholder credentials** are listed in this repository. Automated tests create isolated, ephemeral accounts inside `mongodb-memory-server`.

---

## Local Setup Instructions

### Prerequisites
- Node.js (v20+ recommended)
- npm
- MongoDB (local instance or MongoDB Atlas URI)
- Stripe Test Mode keys (optional for local payment testing)
- Google Gemini API key (optional; AI assistant falls back safely to MongoDB search if unset)

### 1. Clone with Submodules

```bash
git clone --recurse-submodules https://github.com/junayedhasan302/Assignment-10.git
cd Assignment-10
```

If already cloned without submodules:

```bash
git submodule update --init --recursive
```

### 2. Setup Backend (`server/`)

```bash
cd server
npm install
cp .env.example .env
# Fill in MongoDB URI, Better Auth, Stripe, Gemini, and optional ImgBB values in .env
npm run dev
```

### 3. Setup Frontend (`client/`)

```bash
cd client
npm install
cp .env.example .env.local
# Set NEXT_PUBLIC_API_URL=http://localhost:5000
npm run dev
```

---

## Verification & Scripts

### Backend (`server/`)
- `npm run dev` — Start Express server with `node --watch`
- `npm start` — Start Express server
- `npm test` — Run backend test suite (`67/67` passing across `13` suites)

### Frontend (`client/`)
- `npm run dev` — Start Next.js development server (`http://localhost:3000`)
- `npm run lint` — Run ESLint
- `npm run build` — Create production build
- `npm start` — Start production server

---

## Environment Variables (Names Only)

- **Client (`client/.env.local` / Vercel):** `NEXT_PUBLIC_API_URL`, `BACKEND_API_URL`, `NEXT_PUBLIC_APP_NAME`, `NEXT_PUBLIC_BETTER_AUTH_URL`
- **Server (`server/.env` / Vercel):** `PORT`, `NODE_ENV`, `TRUST_PROXY`, `MONGODB_URI`, `MONGODB_DB_NAME`, `CLIENT_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY`, `GEMINI_API_KEY`, `IMGBB_API_KEY`

*(Never commit `.env` or `.env.local` files; see each repository's `.env.example`.)*
