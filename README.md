# 02-react-cafe

Café service feedback widget built with React, TypeScript, and Vite. Visitors rate **Sip Happens Café** as Good, Neutral, or Bad and see live vote totals plus the positive feedback rate.

This is homework for the GoIT Full Stack course. Votes live in React state only — they are not saved to a server and reset on page reload.

**Repository:** [github.com/groteskzp/02-react-cafe](https://github.com/groteskzp/02-react-cafe)

## Live demo

[https://02-react-cafe-eta-lime.vercel.app](https://02-react-cafe-eta-lime.vercel.app)

## Features / functionality

- Café heading and a short prompt to rate the service
- Vote buttons: **Good**, **Neutral**, and **Bad**
- **Reset** button, shown only after at least one vote
- Statistics: counts per category, total votes, and positive rate (`good / total`, rounded to a percent)
- Empty state message **No feedback yet** until the first vote
- Client-side state with React `useState` (no API, no persistence)

## Tech stack

- [React](https://react.dev/) 19
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/) 8 with `@vitejs/plugin-react`
- [modern-normalize](https://github.com/sindresorhus/modern-normalize)
- CSS Modules for component styles
- ESLint

Source layout under `src/`:

```
src/
├── components/   # App, CafeInfo, VoteOptions, VoteStats, Notification
├── types/        # Votes and VoteType
├── assets/
├── global.css
└── main.tsx
```

## Getting started

You need Node.js and npm.

```bash
git clone https://github.com/groteskzp/02-react-cafe.git
cd 02-react-cafe
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check with `tsc -b` and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
