# AI Travel Platform

A travel planning and booking platform with filter-based search, tabbed results (flights, hotels, sightseeing), visual sightseeing view with zoom/3D, and a tour summary page with video.

## Pages

1. **Landing (Page 1)** — Filters: dates (from/to), locations (from/to), number of adults and children, booking type (Flight, Hotels, Sight seeing as multi-select).
2. **Results (Page 2)** — Tabbed view: Flights, Hotels/Stay, Day-wise sight seeing; booking summary and confirm booking.
3. **Sightseeing visual (Page 2.1)** — Thumbnail grid of sightseeing with zoom slider and 3D view toggle; click to open zoomable detail.
4. **Tour summary (Page 3)** — Video embed for tour summary plus highlights list.

## Run locally

```bash
npm install
npm run dev
```

Open the URL shown (e.g. http://localhost:5173).

## Tech stack

- React 18 + TypeScript
- Vite
- React Router

Search is currently mocked (simulated AI delay). Replace `mockAISearch` in `src/context/SearchContext.tsx` with your AI/API integration. Replace the YouTube embed on the Tour summary page with your own tour recap video URL or generated video endpoint.
