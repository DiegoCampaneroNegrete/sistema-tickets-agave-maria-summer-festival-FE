<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Project

Next.js 16 + React 19 PWA / POS system for Agave María Summer Festival. All data is local (IndexedDB via Dexie.js) — no backend server.

## Commands

```
npm run dev       # Dev server (Turbopack)
npm run build     # Static export → .next/out
npm start         # Serve production build
npm run lint      # ESLint
npm run cap-build # Build + Capacitor copy/sync for Android
npm run cap-open-android  # Open Android Studio via Capacitor
```

## Key Architecture

- **Static export** — `output: 'export'` in next.config.ts. This is fully static, not SSR/SSG. `dynamic = 'force-static'` is set in root layout.
- **Path alias** — `@/*` maps to `./app/*` (not `./src/*`).
- **State** — Jotai atoms in `app/store/` (cart, toast, bluetooth).
- **Database** — Dexie.js (IndexedDB) in `app/lib/db.ts`. All data persists client-side only.
- **Bluetooth/Printing** — Capacitor Bluetooth Serial plugin (`@e-is/capacitor-bluetooth-serial`) for thermal printer. Store in `app/store/bluetoothStore.ts`, logic in `app/lib/bluetooth.ts`.
- **PWA** — Manual service worker at `public/sw.js`, registered client-side in `app/components/ServiceWorkerRegister.tsx` (production only). Manifest at `public/manifest.json`.

## Styling

- Tailwind CSS v4 with `@import "tailwindcss"` in `app/globals.css` (v4 syntax, not the old `@tailwind` directives).
- Custom component classes defined in `tailwind.config.js` plugins (e.g. `.btn-primary`, `.card-dark`, `.flex-between`). Use these instead of repeating utility strings.
- Dark theme is default (prefers-color-scheme).

## Capacitor (Android native builds)

- `webDir: 'out'` in capacitor.config.ts — Capacitor reads from the static export directory.
- Run `npm run cap-build` after any code change before opening Android Studio.
- Images are unoptimized in Next.js config (`images.unoptimized: true`) because static export + Capacitor cannot use Next.js image optimization.

## Conventions

- `trailingSlash: true` — all routes end with `/`.
- `compiler.removeConsole` strips console in production.
- No test framework is configured. Do not add test files unless explicitly requested.
- All pages use client components (no API routes, no server-side data fetching).
