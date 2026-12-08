# Matías Moreno — Portfolio (v1 archive)

[![CI](https://github.com/matiasmorenog/mmoreno-portfolio-v1/actions/workflows/ci.yml/badge.svg)](https://github.com/matiasmorenog/mmoreno-portfolio-v1/actions/workflows/ci.yml)

Archived v1 of the portfolio (Next.js + Material UI). Full git history preserved after rename from `mmoreno-portfolio`.

## Live

- Production (until cutover): [mmoreno-portfolio.vercel.app](https://mmoreno-portfolio.vercel.app/)
- v1 archive alias: [mmoreno-portfolio-v1.vercel.app](https://mmoreno-portfolio-v1.vercel.app/)
- Rewrite placeholder repo: [matiasmorenog/mmoreno-portfolio](https://github.com/matiasmorenog/mmoreno-portfolio)

## Tech Stack

- Next.js
- React 18
- Material UI (MUI)
- Vitest + Testing Library
- GitHub Actions

## Features

- Professional portfolio layout with light/dark mode
- Projects grid with advanced filtering (query, category, level, status)
- CV links (LinkedIn + PDF backup)
- Reusable components and custom hook (`useProjectFilters`)
- Automated CI: test + build on every push/PR

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build production bundle
- `npm run start` - Run production server
- `npm run preview` - Alias of `npm run start`
- `npm test` - Run tests once
- `npm run test:watch` - Run tests in watch mode

## CI

Workflow file:

- `.github/workflows/ci.yml`

Pipeline steps:

1. Install dependencies (`npm ci`)
2. Run tests (`npm test`)
3. Build app (`npm run build`)

## Setup

```bash
npm install
npm run dev
```

## Deployment (Vercel)

Vercel project `mmoreno-portfolio` (team `tutemorenos-projects`) serves this codebase on:

- https://mmoreno-portfolio.vercel.app (production until cutover)
- https://mmoreno-portfolio-v1.vercel.app (explicit v1 archive)

Linked GitHub repo after archive rename: `matiasmorenog/mmoreno-portfolio-v1`. Every push to `main` should deploy automatically once Git integration points at this repo.

## Badge Setup

`https://github.com/matiasmorenog/mmoreno-portfolio-v1/actions/workflows/ci.yml/badge.svg`
