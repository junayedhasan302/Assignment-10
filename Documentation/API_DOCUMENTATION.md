# API Documentation — Assignment-10

Base URL: `http://localhost:5000`

## Health & Auth
- `GET /api/health` — Server, MongoDB ping, and Better Auth status
- `POST /api/auth/sign-up/email` — Buyer registration (Better Auth)
- `POST /api/auth/sign-in/email` — Login (Better Auth)
- `POST /api/auth/sign-out` — Logout (Better Auth)
- `GET /api/auth/token` — Issue JWT (Better Auth JWT plugin)
- `GET /api/auth/jwks` — Public JWKS keys (Better Auth)
- `GET /api/auth/providers` — Reports enabled authentication providers (`emailAndPassword`, `google`)
- `POST /api/auth/register-seller` — Seller registration (`role='seller'`, `sellerStatus='pending'`)
- `GET /api/auth/me` — Live authenticated user (`Bearer` JWT)

## Users & Seller Applications
- `GET /api/users/profile`, `PATCH /api/users/profile` — Profile management
- `POST /api/users/profile/avatar` — Upload/update authenticated user's profile image (JPEG/PNG/WebP up to 2MB or valid http/https URL)
- `GET /api/users/wishlist`, `POST /api/users/wishlist/:listingId` — Wishlist management
- `GET /api/users/:id/public` — Public seller profile, listing count, and average rating summary
- `GET /api/users/sellers/stats` — Admin seller directory with listing, order, and revenue stats
- `GET /api/users`, `PATCH /api/users/:id/ban`, `PATCH /api/users/:id/promote-seller`, `PATCH /api/users/:id/suspend-seller` — Admin user controls
- `POST /api/seller-applications`, `GET /api/seller-applications/my` — User seller application
- `GET /api/seller-applications`, `PATCH /api/seller-applications/:id/review` — Admin application review

## Categories & Listings
- `GET /api/categories`, `GET /api/categories/:id` — Public categories
- `POST /api/categories`, `PATCH /api/categories/:id`, `DELETE /api/categories/:id` — Admin category CRUD (`409` if listings attached)
- `GET /api/listings` — Public search, filter (`categoryId`, `minPrice`, `maxPrice`, `condition`, `location`, `featured`), sort (`newest`, `price_asc`, `price_desc`, `popular`), pagination (`page`, `limit`)
- `GET /api/listings/:id` — Listing details + view counter
- `GET /api/listings/seller/my`, `POST /api/listings`, `PATCH /api/listings/:id`, `DELETE /api/listings/:id` — Approved seller CRUD
- `GET /api/listings/admin/all`, `PATCH /api/listings/:id/moderate` — Admin listing moderation

## Orders, Payments, Reviews, Analytics & AI
- `POST /api/orders`, `GET /api/orders/my`, `GET /api/orders/:id`, `PATCH /api/orders/:id/deliver`, `PATCH /api/orders/:id/cancel` — Buyer orders
- `GET /api/orders/seller/my`, `PATCH /api/orders/:id/ship` — Seller orders
- `GET /api/orders`, `PATCH /api/orders/:id/refund` — Admin order management
- `POST /api/payments/create-checkout-session`, `POST /api/payments/checkout-verify` — Stripe Checkout & idempotent verification
- `GET /api/payments` — Admin transaction list
- `GET /api/reviews/listing/:listingId`, `GET /api/reviews/seller/:sellerId`, `GET /api/reviews/my`, `POST /api/reviews`, `GET /api/reviews`, `DELETE /api/reviews/:id` — Reviews
- `GET /api/analytics/user`, `GET /api/analytics/seller`, `GET /api/analytics/admin` — Aggregation analytics
- `POST /api/ai/assistant` — Gemini AI Shopping Assistant
- `GET /api/notifications`, `PATCH /api/notifications/read-all`, `PATCH /api/notifications/:id/read` — Persistent event notifications
