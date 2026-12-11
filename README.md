# Royal Global Network

Website for Royal Global Network, a mobile phone repair shop in Zone 1, Abuja.
Static React site (Vite + React Router). No backend, no login, no database.

## Run it

```bash
npm install
npm run dev      # local site
npm run build    # production build into dist/
```

## Deploy

Push to `main`. Vercel builds with `npm run build` and serves `dist/` (see `vercel.json`).

## Things you will want to edit

| What | File |
| --- | --- |
| Phone catalogue, prices, conditions, photos | `src/data/phones.js` |
| Gallery photos, Google reviews, Google rating | `src/data/gallery.js` |
| Services, hours, delivery cities | `src/data/site.js` |
| Phone number, WhatsApp, address, Google link | `src/lib/links.js` |

Put photo files in `public/photos/` and reference them as `/photos/name.jpg`.
Prices set to `null` show "Price on request".

## Animations

- Home opens with a short restoration sequence (3D on desktop, a light SVG version on phones). It plays once per visit and has a Skip button.
- Other pages have a short intro (under 1 second) with a Skip button.
- Everything respects the reduced-motion setting.
