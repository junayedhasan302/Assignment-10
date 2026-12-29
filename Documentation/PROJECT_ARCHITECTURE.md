# Project Architecture — Assignment-10

## High-Level System Design

```text
[Next.js App Router (client/)]
   ├── Better Auth React Client (Session + JWT)
   └── apiFetch() with Bearer JWT
            │
            ▼ HTTP/REST
[Express.js API (server/)]
   ├── /api/auth/*           (Better Auth + Custom Seller Registration)
   ├── verifyToken (JWKS)    (jose + live MongoDB user lookup)
   ├── verifyRole / Seller   (RBAC + Ownership checks)
   └── Feature Modules       (user, sellerApplication, category, listing,
                              order, payment, review, analytics, ai)
            │
            ├──► MongoDB (7 business collections + Better Auth internal collections)
            ├──► Stripe Checkout API (server-side price & session verification)
            └──► Google Gemini API (server-side only, real DB context)
```

## Repository Separation
- `client/` and `server/` are independent Git repositories.
- No root `.git/` exists in `Assignment-10/`.
- All configuration and branding values are centralized in `client/src/lib/config.js` and environment variables.
