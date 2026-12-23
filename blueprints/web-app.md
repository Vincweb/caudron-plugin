# Blueprint: Web App

Blueprint de référence des projets web Caudron. Décrit la stack, l'architecture et les conventions pour créer ou auditer un projet web.

## Stack de base

| Couche      | Techno                                              |
| ----------- | --------------------------------------------------- |
| Runtime     | Bun                                                 |
| Langage     | TypeScript strict                                   |
| Framework   | React 19 + Vite 7                                   |
| CSS         | Tailwind CSS v4 (`@tailwindcss/vite`)               |
| Icons       | Lucide React                                        |
| Fonts       | Inter (body) + Sora (headings) via `@fontsource-variable` |
| Routing     | React Router v7 (`react-router-dom`, `createBrowserRouter`) |
| Data        | TanStack Query v5 (`@tanstack/react-query`)         |
| Backend     | Hono (single Netlify Function) + Zod (`@hono/zod-validator`) |
| Client API  | Hono RPC (`hono/client`) — client typé, types inférés des routes |
| DB          | Neon PostgreSQL (@netlify/neon) + Drizzle ORM       |
| Hosting     | Netlify (functions, blobs, scheduled functions)      |
| Auth        | WebAuthn/Passkeys (@simplewebauthn) + zero-knowledge |
| Sync        | Automerge CRDT + Netlify Blobs (chiffré AES-GCM)   |
| Storage     | AWS S3 (presigned URLs) + S3 custom + Dropbox       |
| Presence    | Ably (WebSocket temps réel)                         |
| PWA         | vite-plugin-pwa (injectManifest)                    |
| E2E Tests   | Playwright + PGlite (in-memory PostgreSQL)          |

### Modules optionnels (domain-specific)

| Module       | Techno                              | Quand l'activer                     |
| ------------ | ----------------------------------- | ----------------------------------- |
| Charts       | Recharts                            | Visualisation de données            |
| Maps         | Leaflet + React Leaflet             | Cartographie                        |
| AI Assistant | OpenAI-compatible API               | Chat, analyse de texte/documents    |

## Architecture frontend

```text
src/
├── App.tsx                  # Providers (Auth, QueryClient, Router)
├── sw.ts                    # Service Worker (push notifications)
├── index.css                # Animations custom + Tailwind import
├── config/
│   └── queryClient.ts       # TanStack Query client config
├── contexts/                # AuthContext + CrdtContext (state global, pas de logique)
├── routes/
│   └── index.tsx            # createBrowserRouter + AuthGuard/GuestGuard
├── layouts/                 # AuthLayout + MainLayout (Header/Footer/Outlet)
├── pages/                   # 1 page = 1 route, compose les composants
├── components/              # UI pure — PAS d'appels API, PAS d'import services/
│   ├── Auth/                # Login, CreateVault, JoinVault, Recovery, RecoveryKeyDisplay
│   ├── Settings/            # SettingsPage, InvitationsTab, StorageTab, AiTab, ShareInviteModal
│   ├── PresenceIndicator.tsx
│   ├── SyncIndicator.tsx
│   └── ...
├── hooks/
│   ├── data/                # Hooks réseau (TanStack Query) — seuls à importer services/
│   │   ├── useLogin, useCreateVault, useJoinVault, useRecovery
│   │   ├── useInvites, usePushSubscription
│   │   ├── useFiles, useBackup, useStorageUsage
│   │   ├── useAi, useEncryptedExport
│   │   └── ...
│   └── utils/               # Hooks sans réseau
│       ├── useDocument      # Accès CRDT docs
│       ├── usePresence      # Ably présence temps réel
│       └── usePullToRefresh # Geste mobile
├── services/                # Clients API (seuls hooks/data/ peuvent importer)
│   ├── api.ts               # Hono RPC typé
│   ├── authFetch.ts         # Fetch avec JWT + refresh automatique
│   ├── files.ts             # Upload/download chunked multi-provider
│   ├── s3Client.ts          # AWS S3 direct (browser)
│   ├── dropbox.ts           # Dropbox API direct (browser)
│   ├── ai.ts                # Service IA (OpenAI-compatible)
│   └── inviteCrypto.ts      # PBKDF2 + SHA-256 pour invitations
├── crdt/                    # Automerge sync engine
│   ├── CrdtManager.tsx      # Orchestrateur sync (sans UI)
│   ├── types.ts             # DocKey, CrdtDocs, StorageProvider, AiSettings...
│   ├── constants.ts         # DOC_KEYS, DEK_ALIASES, intervalles sync
│   └── storage/             # IndexedDB, remote push/pull, migration
├── crypto/                  # AES-GCM, keyring, WebAuthn PRF
├── locales/
│   └── fr-CA.ts             # Traductions (objet typé, import direct)
├── utils/                   # Fonctions pures
└── types/                   # Types frontend partagés
```

### Règles d'import strictes

```text
components/  -->  hooks/data/  -->  services/  -->  API (Hono RPC)
     |                |
     v                v
hooks/utils/      contexts/
```

- **components/** : UI pure. N'importe JAMAIS depuis `services/`.
- **hooks/data/** : Seuls fichiers autorisés à importer `services/`. Utilisent `useMutation`/`useQuery`.
- **hooks/utils/** : Pas de réseau. localStorage, scroll, CRDT, présence.
- **services/** : Clients API. N'importent pas depuis components/hooks/contexts/pages.
- **pages/** : 1 page = 1 route. Composent les composants, pas de logique métier.
- **layouts/** : Wrappers avec Header/Footer + `<Outlet />`.

## Architecture backend (Netlify Functions + Hono)

```text
netlify/
├── functions/
│   ├── api.ts               # Point d'entrée unique Hono (path: '/api/*')
│   └── cron.ts              # Scheduled functions (rappels, relances…)
├── routes/                  # Routes chaînables (RPC-compatible) + Zod validation
│   ├── vault.ts, login.ts, auth.ts, invite.ts, recovery.ts
│   ├── sync.ts, rotate-keyring.ts
│   ├── files.ts, storage.ts, backup.ts
│   ├── push.ts, presence.ts
│   └── ...
├── middleware/
│   └── auth.ts              # JWT verification middleware
└── lib/
    ├── schema.ts            # Drizzle schéma (tables)
    ├── db.ts                # Drizzle instance + query helpers (PGlite en test)
    ├── blobs.ts             # Abstraction Netlify Blobs (in-memory en test)
    ├── s3.ts                # AWS S3 client (presigned URLs)
    ├── validators.ts        # Schémas Zod + helper validate()
    ├── jwt.ts               # JWT signing/verification (jose, HS256)
    └── types.ts             # Types partagés backend
```

### Patterns backend

- **Single function** : un seul point d'entrée Hono (`/api/*`)
- **Zod validation** : chaque route POST/PATCH valide ses inputs avec `@hono/zod-validator`
- **RPC-compatible** : routes chaînées pour inférence de types côté client
- **Middleware** : JWT verification via `c.set('auth', payload)`
- **DB** : Drizzle ORM, pas de raw SQL. PGlite in-memory pour les tests E2E
- **Blobs** : Netlify Blobs en prod, Map in-memory en test (`lib/blobs.ts`)
- **Rate limiting** : plateforme Netlify, par IP (`config.rateLimit` dans `functions/api.ts`)

## Features génériques (incluses dans le template)

### Sécurité & Auth

- WebAuthn passkeys (PRF) + zero-knowledge encryption
- JWT + refresh tokens (7j), keyring (DEKs wrappées par KEK)
- Rôles editor/viewer, recovery key (QR + texte)
- Invitations (scope full/private, rôle editor/viewer)

### Données & Sync

- CRDT Automerge chiffré + Netlify Blobs
- IndexedDB cache, sync 60s, push debounced 2s
- Export/import JSON + export chiffré (recovery key)

### Stockage fichiers

- Upload/download chunked (5 Mo, 6 concurrent)
- Multi-provider : S3 interne (presigned), S3 custom, Dropbox
- Backup incrémental (ETag, cascade, max 10)

### Collaboration

- Présence temps réel (Ably WebSocket)
- Push notifications (Web Push + VAPID)

### UI

- Settings : Profil, Préférences, Invitations, Stockage, IA, Données
- PWA installable (iOS Safari prompt)
- Pull-to-refresh en mode standalone
- Viewer banner (lecture seule)
- Sync indicator

### IA

- Configuration multi-provider (OpenAI, Anthropic, Mistral, Groq, Custom)
- Clé API chiffrée E2E, token usage tracking
- Service générique avec system prompt injectable

### Tests E2E

- Playwright + Chromium avec virtual authenticator WebAuthn (CDP)
- PGlite (PostgreSQL WASM in-memory) — zéro Docker
- Netlify Blobs mockés en mémoire
- Test server standalone (Vite middleware + Hono)

## Configuration files

### package.json (scripts essentiels)

```json
{
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "format": "prettier --write .",
    "knip": "knip",
    "check": "bun run format && bun run lint && bun run typecheck && bun run knip && bun run build",
    "test:setup": "playwright install chromium",
    "test": "playwright test",
    "test:ui": "playwright test --ui",
    "db:migrate": "bun run dotenvx drizzle-kit migrate",
    "db:generate": "drizzle-kit generate",
    "dotenvx": "dotenvx run -f .env --"
  }
}
```

### tsconfig.json

```json
{
  "include": ["src", "vite.config.ts", "netlify", "tests", "playwright.config.ts"],
  "compilerOptions": {
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "moduleResolution": "bundler",
    "target": "ES2022",
    "module": "ESNext",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true,
    "jsx": "react-jsx",
    "noEmit": true
  }
}
```

### .prettierrc

```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

## Conventions de code

### Style

- **Palette** : Minimaliste, neutral (noir/gris/blanc). Couleurs vives uniquement dans les graphiques.
- **Typographie** : Inter body, Sora headings. Letter-spacing tight sur les titres.
- **Composants** : Bordures `border-neutral-200`, coins `rounded-xl`, ombres minimales.
- **Animations** : Subtiles, avec stagger delays.

### Code

- Composants fonctionnels React avec hooks
- TypeScript strict pour tout le code
- Français pour le contenu visible (via `locales/fr-CA.ts`)
- Anglais pour le code (variables, fonctions, props)
- Pas d'emojis dans les headings/labels UI
- **Import rules** : composants n'importent jamais `services/` ; seuls `hooks/data/` importent `services/`
- **Nouveaux hooks data** : toujours `useMutation`/`useQuery` via TanStack Query
- **Pas de `useState`/`useEffect` dans hooks/data/** — utiliser TanStack Query
- **Validation Zod** sur chaque route POST/PATCH backend

### Workflow

1. Développer la feature
2. `bun run check` (format + lint + typecheck + knip + build)
3. `bun run test` (tests E2E ; `bun run test:setup` si Chromium Playwright manquant)
4. Corriger les erreurs si nécessaire
5. Commit
