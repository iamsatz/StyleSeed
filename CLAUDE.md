# StyleSeed

Design-token and typography studio for AI builders (formerly HuePrint). Users browse curated kits, build custom kits (color picker, Figma variables JSON import, color extraction from a URL), preview them on real UI screens, and export AI-ready context for Claude, v0, Cursor and Replit.

Product detail and roadmap: `PRD.md` and `replit.md`. User-facing overview: `README.md`.

## Stack

- React 18 + Vite 5, React Router 7, mixed TypeScript and JSX (`allowJs`, `strict`)
- Plain CSS files per page/component, Tailwind CSS v4 available through `@tailwindcss/vite`
- Express 5 server (`server.js`) for local dev and production serving
- Vercel deploy (`vercel.json`): static `dist/` plus the serverless route in `api/`
- chroma-js for color math, lucide-react for icons, @dnd-kit for the Canvas builder
- npm (`package-lock.json`)

## Commands

```bash
npm install
npm run dev        # node server.js: Express + Vite middleware, port from $PORT or 5173
npm run typecheck  # tsc --noEmit
npm run build      # vite build -> dist/
npm run check      # typecheck + build
npm run preview    # vite preview of dist/
npm start          # NODE_ENV=production node server.js, serves dist/
```

There is no lint or test script yet. Use `npm run check` as the verification step.

## Folder map

- `src/main.tsx`, `src/App.tsx`: entry and routes (`/`, `/browse`, `/create`, `/canvas`, `/preview`, `/kit/:id`)
- `src/pages/`: one `.jsx` + `.css` per route
- `src/components/<area>/`: UI grouped by area (browse, canvas, create, inspiration, kit, kit-detail, landing, nav)
- `src/lib/`: pure helpers (color scales, font catalogs, export generators, canvas layout/storage, Figma JSON parser)
- `src/context/CustomKitContext.jsx`: custom kit state shared across pages
- `src/types/kit.js`: JSDoc `Kit` type, the shared unit for colors, typography, previews and exports
- `public/kits/`: curated kit JSON files plus `index.json`, the manifest of kit ids that `src/lib/loadKits.js` reads
- `lib/extractUrl.js`: URL color extraction, shared by `server.js` and `api/extract-url.js`
- `api/extract-url.js`: Vercel serverless handler for `POST /api/extract-url`
- `scripts/post-merge.sh`: Replit post-merge install

## Conventions

- A new curated kit needs its `public/kits/<id>.json` file and its id added to `public/kits/index.json`, or it will not load.
- Keep URL extraction logic in `lib/extractUrl.js` so the local server and the Vercel route behave the same.
- Private-network extraction (localhost, 127.0.0.1, LAN) is allowed only by the local dev server (`server.js` in dev, or `STYLESEED_LOCAL_DEV_MODE=true`). The hosted route in `api/extract-url.js` passes `allowPrivateNetwork: false` and must keep it that way, so the public site cannot be used to probe private networks.
- Path aliases: `@/` maps to `src/`.
- Ship features in small chunks, each with at least one verification step, and update the docs when a product capability changes (see "Work Chunk Rule" in `replit.md`).
