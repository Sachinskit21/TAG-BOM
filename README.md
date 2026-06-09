# BOM Comparison SPA

Pure client-side React + TypeScript + Vite + Tailwind. No SSR, no server functions.

## Develop

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output: `dist/` (contains `index.html` + static assets).

## Deploy on Netlify (from GitHub)

1. Push this folder to a GitHub repo.
2. In Netlify: **Add new site → Import from Git** → pick the repo.
3. Build settings (auto-detected from `netlify.toml`):
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Deploy. Done.

The included `netlify.toml` and `public/_redirects` set up the SPA fallback so
React Router routes (e.g. `/about`) work on direct page loads / refreshes.

## Structure

```
src/
  components/   # FileUpload, ResultsTable, SummaryCards
  pages/        # ComparePage, AboutPage
  lib/          # parseBom.ts, compareBoms.ts  (pure logic, easy to reuse)
  types/        # bom.ts  (shared TypeScript types)
  App.tsx
  main.tsx
  index.css
```

All comparison logic lives in `src/lib/compareBoms.ts` as a pure function
operating on typed `BomRow[]` — drop it into another project as-is.
