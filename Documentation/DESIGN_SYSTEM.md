# Design System — kena-becha (কেনা-বেচা)

## 1. Brand Color Families
- **Orange (Primary Brand & Interactive):** `#EA580C` (Light) / `#F97316` (Dark) — primary buttons, active dashboard tabs, price highlights, brand icon background.
- **Red (Important & Destructive Actions):** `#DC2626` (Light) / `#EF4444` (Dark) — delete/ban/remove actions, wishlist heart active state, unread notification badges.
- **Yellow (Highlights & Secondary Accents):** `#EAB308` (Light) / `#FACC15` (Dark) — featured listing badges, AI Finder pill, star ratings, Stripe highlight icon.
- **Green (Success & Verified Status):** `#16A34A` (Light) / `#22C55E` (Dark) — verified sellers, approved status, delivered orders, circular reuse callouts.

## 2. Light & Dark Mode Palettes
Defined in `client/src/app/globals.css` using Tailwind CSS v4 `@custom-variant dark (&:where(.dark, .dark *));`:
- **Light Mode:** Canvas `#FFFBF7`, Surface `#FFFFFF`, Muted `#FFF4EC`, Ink `#1C1917`, Border `#E7E0D8`.
- **Dark Mode:** Canvas `#110F0E`, Surface `#1C1917`, Muted `#26211E`, Ink `#FAF7F5`, Border `#2E2925`.
- **Anti-Flash Persistence:** An inline script in `client/src/app/layout.js` reads `localStorage.getItem('kenabecha-theme')` (or `prefers-color-scheme`) before hydration.

## 3. Typography
Loaded via `next/font/google` in `client/src/app/layout.js`:
- **Headings:** `Manrope` (`--font-manrope`)
- **Body:** `DM Sans` (`--font-dm-sans`)
- **Bengali Script:** `Noto Sans Bengali` (`--font-bengali`)

## 4. Logo & Favicon
- **Vector Logo:** `client/src/components/ui/BrandLogo.jsx` (`BrandIcon` + `BrandLogo` with light/dark/inverted variants) combining a marketplace price tag with circular exchange arcs.
- **Favicon:** `client/src/app/icon.svg` (served automatically by Next.js App Router).
