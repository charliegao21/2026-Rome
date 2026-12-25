# 罗马圣诞行程 Rome Christmas Trip 2026

A bilingual (Chinese / English) itinerary web app for 12/25–12/30 2026, with an Italian ordering menu. It works offline as a PWA.

- `index.html` — the app: day tabs, timeline, schematic map, ordering menu, trip info. Self-contained, no build step.
- `sw.js` — service worker that caches the app so it opens without a connection.
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` — lets you add it to your phone's home screen.
- `rome-places-google-my-maps.csv` — all places, for importing into Google My Maps.

## Use it offline

1. Open https://charlieg21.com/2026-Rome/ once while online.
2. iPhone (Safari): Share → Add to Home Screen. Android (Chrome): ⋮ → Add to Home screen / Install app.
3. Open it from the home-screen icon; it works without a connection. The "导航 Map" buttons still need internet.

This copy has booking numbers, seats and names removed.
