# Outils de Développement

Guide des outils de développement.

## Vue d'ensemble

```
Outils de build
├── Vite               # Build frontend + dev server (HMR)
└── TypeScript         # Compilation et typage strict

Outils de qualité de code
├── ESLint             # Linting JavaScript/TypeScript (flat config)
├── Prettier           # Formatage du code
├── Knip               # Détection de code inutilisé
└── TypeScript         # Vérification des types

Outils d'environnement
└── dotenvx            # Gestion des variables d'environnement

Outils DB
├── Drizzle ORM        # Schéma + requêtes typées
└── Drizzle Kit        # Migrations + studio
```

---

## Vite

Build tool pour le frontend React. Rapide grâce à ESBuild et le HMR natif.

### Configuration

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

### Plugins courants

- `@vitejs/plugin-react` — Support React + Fast Refresh
- `@tailwindcss/vite` — Tailwind CSS v4
- `vite-plugin-pwa` — Progressive Web App (optionnel)
- `vite-plugin-wasm` + `vite-plugin-top-level-await` — Support WASM (Automerge, optionnel)

### Commandes

```bash
bun run dev      # Dev server avec HMR (port 5173)
bun run build    # Build production dans dist/
```

---

## TypeScript

Typage statique strict. Configuration unique à la racine du projet.

### Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true,
    "moduleResolution": "bundler",
    "target": "ES2022",
    "module": "ESNext",
    "jsx": "react-jsx"
  }
}
```

### Règles importantes

- **Strict mode activé** : `strict: true`
- **Pas d'implicit any** : Tous les types doivent être explicites ou inférés
- **Inférence privilégiée** : Voir [Stratégie de typage](./typing.md)

```bash
bun run typecheck   # Vérification des types (tsc --noEmit)
```

---

## ESLint

Linting avec flat config pour détecter les erreurs et enforcer les conventions.

### Configuration

```javascript
// eslint.config.js
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{js,jsx}'],
    extends: [
      js.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      globals: globals.browser,
    },
  },
  {
    files: ['netlify/**/*.js'],
    languageOptions: {
      globals: globals.node,
    },
  },
])
```

```bash
bun run lint   # Lint tout le projet
```

---

## Prettier

Formatage automatique du code pour un style cohérent.

### Configuration

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

Le plugin `prettier-plugin-tailwindcss` trie automatiquement les classes Tailwind :

```typescript
// Avant
<div className="p-4 flex bg-white items-center">

// Après (formaté)
<div className="flex items-center bg-white p-4">
```

```bash
bun run format   # Formate tout le code
```

---

## Knip

Détection de code inutilisé (exports, dépendances, fichiers).

### Configuration

Knip est configuré inline dans `package.json` :

```json
{
  "knip": {
    "entry": [
      "netlify/functions/*.ts",
      "scripts/*.ts",
      "src/sw.ts"
    ]
  }
}
```

### Ce que Knip détecte

- **Exports non utilisés** : Fonctions/types exportés mais jamais importés
- **Dépendances fantômes** : Packages dans `package.json` mais non utilisés
- **Fichiers orphelins** : Fichiers non importés dans le projet
- **Types non utilisés** : Interfaces/types jamais référencés

```bash
bun run knip   # Analyse le projet
```

---

## Drizzle ORM + Kit

ORM TypeScript pour PostgreSQL avec inférence de types complète.

### Schéma

```typescript
// netlify/lib/schema.ts
import { pgTable, text, uuid, timestamp } from 'drizzle-orm/pg-core'

export const resources = pgTable('resources', {
  id: uuid('id').defaultRandom().primaryKey(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
})
```

### Commandes

```bash
bun run db:generate   # Génère une migration depuis le schéma
bun run db:migrate    # Applique les migrations
bun run db:studio     # Interface web Drizzle Studio
bun run db:push       # Push le schéma directement (dev)
```

### Configuration

```typescript
// drizzle.config.ts
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  schema: 'netlify/lib/schema.ts',
  out: 'drizzle',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.NETLIFY_DATABASE_URL!,
  },
})
```

---

## dotenvx

Gestion sécurisée des variables d'environnement.

### Usage

```bash
# Charger les variables et exécuter une commande
bun run dotenvx drizzle-kit migrate

# Le script "dotenvx" dans package.json
"dotenvx": "dotenvx run -f .env --"
```

### Pourquoi dotenvx ?

- **Multi-environnement** : `.env`, `.env.production`
- **Détection** des variables manquantes
- Utilisé uniquement pour les commandes qui ont besoin des variables hors Netlify (migrations, scripts)

---

## Tailwind CSS v4

Framework CSS utility-first. La v4 utilise `@tailwindcss/vite` comme plugin Vite (plus de `tailwind.config.js`).

### Configuration

```css
/* src/index.css */
@import 'tailwindcss';

@theme {
  --font-sans: 'Inter Variable', sans-serif;
  --font-heading: 'Sora Variable', sans-serif;
}
```

---

## Script de vérification

### check

Vérifie format, lint, types, dead code et build en une commande :

```bash
bun run check   # format + lint + typecheck + knip + build
```

### Workflow recommandé

1. **Développement** : `bun run dev`
2. **Avant commit** : `bun run check`
3. **Corriger** les erreurs si nécessaire
4. **Commit**

---

## Récapitulatif

| Outil | Rôle | Commande |
| ----- | ---- | -------- |
| Vite | Build + dev server | `bun run dev` / `bun run build` |
| TypeScript | Typage statique | `bun run typecheck` |
| ESLint | Linting | `bun run lint` |
| Prettier | Formatage | `bun run format` |
| Knip | Code inutilisé | `bun run knip` |
| Drizzle Kit | Migrations DB | `bun run db:migrate` |
| Tailwind CSS | Styling | - |
| dotenvx | Variables env | - |

---

**Navigation** : [Index](./README.md) | [Frontend](./frontend.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Tests](./tests.md)
