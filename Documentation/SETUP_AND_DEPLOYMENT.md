# Setup & Deployment Guide — Assignment-10

## Local Development
1. **Backend (`server/`):**
   - `cd server && npm install`
   - Copy `.env.example` to `.env` and fill `MONGODB_URI`, `MONGODB_DB_NAME`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `CLIENT_URL`, `STRIPE_SECRET_KEY`, `GEMINI_API_KEY`.
   - Run `npm run dev` (starts on `http://localhost:5000`).
2. **Frontend (`client/`):**
   - `cd client && npm install`
   - Copy `.env.example` to `.env.local` and set `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_BETTER_AUTH_URL`, `NEXT_PUBLIC_APP_NAME`.
   - Run `npm run dev` (starts on `http://localhost:3000`).

## Production Deployment Notes
- Deploy `client/` to Vercel and `server/` to a Node.js host (Render/Railway/Fly.io).
- Set `CLIENT_URL` on `server/` to the deployed Vercel URL and `NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_BETTER_AUTH_URL` on `client/` to the deployed backend URL.
