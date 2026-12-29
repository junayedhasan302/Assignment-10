# Payment Documentation (Stripe Checkout)

## Currency Handling
- Default currency is `bdt` (`STRIPE_CURRENCY=bdt` in `server/.env.example`, defaulting to `'bdt'` in code).
- Stripe Checkout Sessions use minor units (`Math.round(Number(order.amount) * 100)`), e.g., `45,000 BDT` -> `4500000`.
- Both new `orders` and new `payments` explicitly persist `currency`.
- Verification checks `session.currency` against `payment.currency || order.currency || 'bdt'` so historical records (such as an earlier Test Mode `usd` payment) remain intact and are never mislabeled.
- UI uses `formatPrice(amount, currency)` so historical non-BDT records display their original recorded currency.

## Workflow
1. Authenticated buyer calls `POST /api/payments/create-checkout-session` with `listingId` + `shippingAddress` (or an existing unpaid `orderId`).
2. Backend fetches the **actual price from MongoDB** (any client-supplied price is ignored), creates a `pending` order and `unpaid` payment record with a unique `transactionId` and persisted `currency` (`bdt`), and creates a Stripe Checkout Session.
3. Buyer completes payment on Stripe and returns to `/checkout/success?session_id=...`.
4. Frontend calls `POST /api/payments/checkout-verify` with `{ sessionId }`.
5. Backend verifies:
   - Authenticated buyer owns the order (`403` otherwise)
   - Order is not cancelled/refunded
   - Idempotency: if already `paid`, returns `200` with `alreadyVerified: true`
   - Stripe session `status === 'complete'` and `payment_status === 'paid'`
   - `amount_total` and `currency` match database records
6. Only then does `payments.status` become `paid`, `orders.paymentStatus` become `paid`, and `orders.status` become `confirmed`.
