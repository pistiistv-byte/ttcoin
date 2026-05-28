# TikTok Coins Checkout Demo

Next.js + Tailwind demo oldal a feltöltött `globals.css`, `layout.tsx` és `page.tsx` alapjaira építve.

Fontos: ez csak biztonságos front-end demó. Nem kapcsolódik a TikTokhoz, nem küld valódi coinokat, nem kezel valódi fizetést és nem gyűjt bejelentkezési adatokat.

## Futtatás helyben

```bash
npm install
npm run dev
```

## Render deploy

1. Töltsd fel a mappát GitHubra.
2. Renderben válaszd: **Web Service**.
3. Build command: `npm install && npm run build`
4. Start command: `npm run start`

## Fájlok

- `app/globals.css` — Tailwind + globális CSS
- `app/layout.tsx` — Next layout
- `app/page.tsx` — coin checkout oldal
- `app/payment-complete/page.tsx` — demo sikeroldal
