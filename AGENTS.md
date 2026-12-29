# AGENTS.md — Assignment-10 Engineering Guide

This file defines the persistent architecture, conventions, security rules, and development workflow for **Assignment-10**. Read this file and inspect the actual codebase before continuing work in any session.

---

## 1. Project Overview

- **Internal Project Name:** `Assignment-10` (final brand name and domain will be provided later by the user)
- **Concept:** Full-stack community Buy & Sell Marketplace for pre-owned products.
- **Reference:** `https://bechedaw.vercel.app` is a **functional/conceptual reference only**. Do NOT copy its color palette, typography, layout, hero, cards, navbar, footer, or overall visual identity.
- **Scope:** Completely new project, independent of VoteDin, Assignment 9, Assignment 8, or any other project. Never modify files outside `C:\projects\programming Hero\Assignment\Assignment-10`.

---

## 2. Repository & Workspace Structure

```text
Assignment-10/
├── client/                  # Independent Git repo (.git/) — Next.js App Router (JavaScript)
├── server/                  # Independent Git repo (.git/) — Express.js (ES Modules)
├── README.md
└── AGENTS.md
```

### Git Rules
- `client/` and `server/` are **independent Git repositories**.
- **Do NOT initialize a root `.git` repository** in `Assignment-10/`.
- Never create fake commits or invent GitHub remote URLs.
- Never commit `node_modules/`, `.env`, `.env.local`, secrets, build outputs, or temporary files.
- Target at least 20 meaningful client commits and 12 meaningful server commits across development.

---

## 3. Tech Stack (Fixed)

- **Frontend:** Next.js (App Router), JavaScript (no TypeScript), React, Tailwind CSS, Shadcn/ui (where useful), Lucide React, Motion/Framer Motion, ESLint.
- **Backend:** Node.js, Express.js, JavaScript ES Modules (`"type": "module"`), MongoDB official Node.js driver.
- **Auth:** Better Auth + MongoDB adapter + JWT plugin, with JWKS-based verification on Express.
- **Payments:** Stripe Checkout with server-side verification.
- **AI:** Google Gemini API (all calls through Express backend only).

---

## 4. Backend Modular Pattern (`server/src/`)

```text
server/
├── server.js                # Loads dotenv, connects MongoDB, starts HTTP server
└── src/
    ├── app.js               # Express app, CORS, body parsers, routes, 404 & errorHandler
    ├── config/              # db.js, auth.js (when added)
    ├── middleware/          # verifyToken.js, verifyRole.js, errorHandler.js
    ├── utils/               # response.js and shared helpers
    └── module/              # Feature modules: auth, user, category, listing, order, payment, review, sellerApplication, analytics
```

### Separation of Responsibilities
- **Routes:** Define HTTP endpoints and attach middleware.
- **Controllers:** Handle request/response logic, input checks, and call models/services.
- **Models / Data Access:** Handle MongoDB queries, aggregations, and indexes.
- **Middleware:** Handle authentication, RBAC, seller approval checks, and error handling.
- **Utilities:** Shared helpers (e.g., `sendSuccess`, `sendError`).
- Do not put business logic or the entire backend into `server.js`.
- Do not create empty placeholder files just to fill directories.

---

## 5. Frontend Conventions (`client/src/`)

- Use Next.js App Router with JavaScript (`.js` / `.jsx`).
- Organize cleanly under `src/app/`, `src/components/`, and `src/lib/`.
- Load dynamic data from the backend; provide skeleton loaders, empty states, and error states.
- Use confirmation dialogs for destructive actions and toast notifications for feedback.
- Use the new X logo (not the old Twitter bird) in the footer.
- Never expose server-only secrets (`STRIPE_SECRET_KEY`, `GEMINI_API_KEY`, `BETTER_AUTH_SECRET`, etc.) in client code.

---

## 6. Database Design (MongoDB)

Core logical collections:
1. `users` — `name`, `email`, `profileImage`, `phone`, `address`, `role`, `sellerStatus`, `businessName`, `businessDescription`, `isBanned`, `wishlist`, `createdAt`, `updatedAt`
2. `categories` — `name`, `description`, `image`, `isActive`, `createdAt`
3. `listings` — `title`, `description`, `images`, `price`, `categoryId`, `condition`, `location`, `sellerId`, `status`, `isFeatured`, `views`, `createdAt`, `updatedAt`
4. `orders` — `buyerId`, `sellerId`, `listingId`, `amount`, `status`, `paymentStatus`, `shippingAddress`, `createdAt`, `updatedAt`
5. `payments` — `orderId`, `transactionId` (unique), `amount`, `method`, `status`, `gatewayResponse`, `createdAt`
6. `reviews` — `orderId` (unique), `reviewerId`, `sellerId`, `listingId`, `rating`, `comment`, `createdAt`
7. `sellerApplications` — `userId`, `businessName`, `businessDescription`, `nidOrDocument`, `status`, `reviewedBy`, `reviewedAt`, `createdAt`

Better Auth's internal collections are managed by its MongoDB adapter without duplicating user records unnecessarily.

---

## 7. Authentication, RBAC & Security Rules

- **Roles:** `admin`, `user` (Buyer), `seller`.
- **Seller Status:** `pending`, `approved`, `rejected`.
- Buyer registration sets `role = 'user'` (active immediately).
- Seller registration sets `role = 'seller'`, `sellerStatus = 'pending'` (can log in, cannot create listings until approved).
- **Never** allow users to self-assign `admin`.
- **Never** trust role, price, or ownership fields sent by the frontend.
- Verify JWTs centrally via middleware (`401 Unauthorized` for missing/invalid auth, `403 Forbidden` for insufficient role/ownership).
- Always verify resource ownership (`buyerId`, `sellerId`, `userId`) on private endpoints.
- Stripe payments must fetch actual prices from MongoDB and verify sessions directly with Stripe (idempotent verification).
- Gemini AI requests must go through Express, query real MongoDB data, never invent products/prices, and never send private user data to Gemini.

---

## 8. Development & Testing Workflow

1. Work step by step; do not implement unrelated features all at once.
2. Inspect existing files before modifying them.
3. Keep environment variables in `.env` / `.env.local` (never committed) and document keys in `.env.example`.
4. After each change:
   - Run relevant lint, build, or server checks.
   - Report changed files, dependencies added, exact check results, and any unresolved issues honestly.
