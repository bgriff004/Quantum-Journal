# Quantum Journal MVP (Vite + React + Tailwind)

This is a minimal offline‑first web MVP for the **Quantum Journal**. It implements:

- WAVE entry flow
- Branch Canvas
- Evidence feed
- BECOMING Builder + JSON export
- Local persistence (localStorage)
- Basic metrics (Possibility Index, Agency Momentum, etc.)

## Quickstart

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Tech

- React + Vite
- Zustand (state) with localStorage persistence
- Tailwind for styling

## Notes

- Data is stored locally in the browser (`localStorage`). No backend required.
- Export iBuild starter profile from the BECOMING tab.
- This is a foundation; move to a real backend (e.g., Supabase or Firebase) for multi‑device sync and auth.