# Architecture

Guide d'architecture pour un projet web TypeScript.

## Table des matières

| Section | Description |
|---------|-------------|
| [Frontend](./frontend.md) | Architecture React, dossiers, composants, hooks, services |
| [Backend](./backend.md) | Architecture Hono, routes, validation, auth JWT |
| [Typage](./typing.md) | Stratégie d'inférence de types DB → Backend → Frontend |
| [Tests](./tests.md) | Tests E2E Playwright, authentification, seed, patterns |
| [Outils](./tools.md) | Vite, ESLint, Prettier, Knip, dotenvx |

## Conventions de langue

| Élément | Langue |
|---------|--------|
| Code (tables DB, champs, variables, fonctions) | **Anglais** |
| Documentation | **Français** |
| UI (labels, messages) | **Français** (via `locales/fr-CA.ts`, objet typé, import direct) |

## Stack technique

| Couche | Technologie |
|--------|-------------|
| Runtime | Bun |
| Langage | TypeScript strict |
| Frontend | React 19 + Vite 7 |
| CSS | Tailwind CSS v4 (`@tailwindcss/vite`) |
| Routing | React Router v7 (`createBrowserRouter`) |
| Data fetching | TanStack Query v5 |
| Backend | Hono (single Netlify Function) + Zod (`@hono/zod-validator`) |
| Client API | Hono RPC (`hono/client`) — types inférés des routes |
| DB | Neon PostgreSQL (`@netlify/neon`) + Drizzle ORM |
| Auth | JWT (jose, HS256) |
| Hosting | Netlify (functions, blobs, scheduled functions) |

## Pour commencer

- **Développement frontend ?** Voir [Frontend](./frontend.md)
- **Développement backend ?** Voir [Backend](./backend.md)
- **Comprendre le typage ?** Voir [Typage](./typing.md)

## Commandes essentielles

```bash
bun run dev      # Démarre le dev server (port 5173)
bun run check    # format + lint + typecheck + knip + build
bun run build    # Build production
```

---

**Navigation** : [Frontend](./frontend.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Tests](./tests.md) | [Outils](./tools.md)
