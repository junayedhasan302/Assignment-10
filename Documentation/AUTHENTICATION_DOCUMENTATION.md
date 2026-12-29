# Authentication & RBAC Documentation

## Architecture
- **Provider:** Better Auth (`server/src/config/auth.js`) with `mongodbAdapter` (`users` collection) and `jwt()` plugin.
- **Verification:** `server/src/middleware/verifyToken.js` extracts `Authorization: Bearer <jwt>`, verifies cryptographic signatures using `jose` (`createLocalJWKSet` from `auth.api.getJwks()`), and fetches the **live** user record from MongoDB so role changes, seller approvals, and bans take effect immediately.
- **RBAC Middleware:** `verifyRole(...roles)` and `verifyApprovedSeller` in `server/src/middleware/verifyRole.js`.

## Google OAuth & Account Linking
- **Backend (`server/src/config/auth.js`):** Configured Better Auth `socialProviders.google` (using `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` env vars) with `accountLinking` enabled for `google`.
- **Provider Discovery:** `GET /api/auth/providers` reports `{ emailAndPassword: true, google: boolean }` so the UI handles missing Google credentials gracefully without breaking email/password auth.
- **Role Safety:** New Google OAuth users always receive `role: 'user'` (`input: false` on `role`, `sellerStatus`, `isBanned`); Google sign-in never grants Admin or approved Seller privileges automatically.
- **Frontend UI:** `GoogleAuthButton.jsx` and `PasswordInput.jsx` (accessible Eye/EyeOff toggle) are integrated into `/login` and `/register`.

## Security Guarantees
- `role`, `sellerStatus`, `isBanned`, and `wishlist` have `input: false` in Better Auth's user schema, preventing self-assignment of `admin` or `approved` seller status.
- Missing/invalid tokens return `401 Unauthorized`; insufficient role, pending seller status, or banned accounts return `403 Forbidden`.
