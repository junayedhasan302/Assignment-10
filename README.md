# kena-becha (কেনা-বেচা) — Community Buy & Sell Marketplace

> **Status:** Deployed & Verified in Production (external webhook/OAuth dashboard settings noted below)  
> **Brand Name:** `kena-becha` (`কেনা-বেচা`)  
> **Internal Assignment Identifier:** `Assignment-10`

---

## Live Demo & Repositories

- **Live Frontend URL:** https://kena-becha-bd.vercel.app *(fallback: https://kena-becha-two.vercel.app)*
- **Live Backend API URL:** https://kena-becha-server-gamma.vercel.app
- **Main Repository:** https://github.com/junayedhasan302/Assignment-10
- **Client Repository:** https://github.com/junayedhasan302/Assignment-10-client
- **Server Repository:** https://github.com/junayedhasan302/Assignment-10-server

---

## Project Overview

`kena-becha` (`কেনা-বেচা`) is a full-stack, community-based Buy & Sell Marketplace for pre-owned products. It features real authentication, role-based access control (Buyer, Seller, Admin), MongoDB persistence and aggregation analytics, Stripe Checkout payment verification with multi-currency safety, and a backend-controlled Google Gemini AI Shopping Assistant.

---

## Repository Structure

This main repository holds project-level documentation and references the independent Client and Server repositories as **Git submodules**:

```text
Assignment-10/
├── client/                  # Submodule -> junayedhasan302/Assignment-10-client (Next.js App Router)
├── server/                  # Submodule -> junayedhasan302/Assignment-10-server (Express.js ES Modules)
├── Documentation/           # Architecture, API, DB schema, auth, payment, AI, testing & setup docs
├── AGENTS.md                # Engineering conventions and architecture guidelines
├── FINAL_PROJECT_REPORT.md  # Comprehensive final project report
├── README.md                # Project overview and setup guide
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

---

## Technology Stack

### Frontend (`client/`)
- **Framework:** Next.js `16` (App Router, Turbopack)
- **Language:** JavaScript (React `19`)
- **Styling:** Tailwind CSS `4`, Lucide React, Framer Motion
- **Auth Client:** Better Auth
- **Linting:** ESLint

### Backend (`server/`)
- **Runtime:** Node.js (ES Modules)
- **Framework:** Express.js `5`
- **Database:** MongoDB (official `mongodb` Node.js driver)
- **Authentication:** Better Auth (MongoDB adapter + JWT plugin) with JWKS verification
- **Payments:** Stripe Checkout with idempotent server-side verification & BDT default
- **AI Assistant:** Google Gemini API (`@google/genai`, backend-only)

---

## Key Features

- Public marketplace browsing with search, category/price/condition filters, sorting, and pagination
- Role-based dashboards: Buyer (`/dashboard/user`), Seller (`/dashboard/seller`), Admin (`/dashboard/admin`)
- Seller application, approval, suspension, and listing moderation workflows
- Wishlist, orders, order status lifecycle, and verified post-delivery reviews
- Stripe Checkout integration with:
  - BDT default for new orders & payments
  - Non-mutating legacy currency enrichment (preserving historical USD records)
  - Currency-separated analytics totals & charts (no FX mixing)
  - Product image thumbnails & fallbacks on Checkout Success and Order Details
- Multilingual Gemini AI Shopping Assistant (Bangla, Banglish, Mixed, English, Hindi, Urdu, Arabic) grounded in real MongoDB listings, with prompt-leak/mixed-script guards, exact-vs-alternative labeling, and safe database fallback mode
- Automated backend tests (`node --test` + `mongodb-memory-server`)

---

## Local Setup Instructions

### Prerequisites
- Node.js (v20+ recommended)
- npm
- MongoDB (local instance or MongoDB Atlas URI)
- Stripe Test Mode keys (optional for local payment testing)
- Google Gemini API key (optional; assistant falls back safely if unset)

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
# Fill in MongoDB URI, Better Auth, Stripe, and Gemini values in .env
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
- `npm test` — Run backend test suite (`57/57` passing across `12` suites)

### Frontend (`client/`)
- `npm run dev` — Start Next.js development server (`http://localhost:3000`)
- `npm run lint` — Run ESLint
- `npm run build` — Create production build
- `npm start` — Start production server

---

## Environment Variables (Summary)

- **Client (`client/.env.local` / Vercel):** `NEXT_PUBLIC_API_URL` (local dev), `BACKEND_API_URL` (Vercel same-origin `/api/*` proxy), `NEXT_PUBLIC_APP_NAME`, `NEXT_PUBLIC_BETTER_AUTH_URL`
- **Server (`server/.env`):** `PORT`, `NODE_ENV`, `MONGODB_URI`, `MONGODB_DB_NAME`, `CLIENT_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY`, `GEMINI_API_KEY`

*(Never commit `.env` or `.env.local` files; see each repo's `.env.example`.)*
