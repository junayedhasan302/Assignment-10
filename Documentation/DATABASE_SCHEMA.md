# Database Schema — Assignment-10

> **Note on Collection Count:** The Assignment-10 specification mentions "eight collections" in an overview sentence while explicitly defining **seven** business collections below. Per project rules, no arbitrary eighth business collection was invented. Better Auth also manages its own internal `session`, `account`, `verification`, and `jwks` collections in MongoDB.

## Business Collections

1. **`users`**
   - Fields: `name`, `email` (unique index), `profileImage`, `phone`, `address`, `role` (`user` | `seller` | `admin`), `sellerStatus` (`null` | `pending` | `approved` | `rejected`), `businessName`, `businessDescription`, `isBanned`, `isVerified`, `wishlist` (`string[]`), `createdAt`, `updatedAt`.
2. **`categories`**
   - Fields: `name` (unique index), `description`, `image`, `isActive`, `createdAt`.
3. **`listings`**
   - Fields: `title`, `description`, `images`, `price`, `categoryId`, `condition` (`new` | `like-new` | `good` | `fair` | `used`), `location`, `sellerId`, `status` (`pending` | `approved` | `rejected` | `removed`), `isFeatured`, `views`, `createdAt`, `updatedAt`.
   - Indexes: `{ status: 1, isFeatured: -1, createdAt: -1 }`, `{ categoryId: 1, status: 1 }`, `{ sellerId: 1, createdAt: -1 }`, text index on `{ title: 'text', description: 'text' }`.
4. **`orders`**
   - Fields: `buyerId`, `sellerId`, `listingId`, `listingTitle`, `amount`, `status` (`pending` | `confirmed` | `shipped` | `delivered` | `cancelled` | `refunded`), `paymentStatus` (`unpaid` | `paid` | `failed` | `refunded`), `shippingAddress`, `createdAt`, `updatedAt`.
5. **`payments`**
   - Fields: `orderId`, `buyerId`, `sellerId`, `transactionId` (unique index), `amount`, `currency`, `method`, `status` (`unpaid` | `paid` | `failed` | `refunded`), `stripeSessionId` (unique sparse index), `gatewayResponse`, `createdAt`.
6. **`reviews`**
   - Fields: `orderId` (unique index), `reviewerId`, `reviewerName`, `sellerId`, `listingId`, `rating` (`1..5`), `comment`, `createdAt`.
7. **`sellerApplications`**
   - Fields: `userId`, `businessName`, `businessDescription`, `nidOrDocument`, `status` (`pending` | `approved` | `rejected`), `reviewedBy`, `reviewedAt`, `createdAt`.
8. **`notifications`** *(Added for Phase 9 persistent event notifications)*
   - Fields: `userId`, `type` (`seller_application` | `listing_moderation` | `order_new` | `payment_success` | `order_status` | `account_verification`), `title`, `message`, `link`, `isRead`, `createdAt`.
   - Index: `{ userId: 1, createdAt: -1 }`.
