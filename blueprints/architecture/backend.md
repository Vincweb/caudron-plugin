# Architecture Backend

Guide d'architecture backend avec Hono.js sur Netlify Functions.

> **App bâtie sur `@vincweb/api`** : le paquet porte déjà tout ce qui suit. L'app n'écrit que `netlify/config/api.ts` (secrets, limites, libellés) et appelle `createApiApp`. Cette page décrit le modèle du paquet, et la forme à donner aux routes qu'un projet ajoute. ⚠️ Ne pas monter les routes du paquet une par une : `createApiApp` porte la garde qui filtre les documents d'un invité.

## Vue d'ensemble

Le backend est une **single Netlify Function** Hono qui expose toutes les routes sous `/api/*`. Les routes sont chaînées (method chaining) pour permettre l'inférence de types côté frontend via Hono RPC.

Les dépendances externes (DB, S3, Blobs) sont **injectées via un middleware de services**, ce qui permet de substituer des implémentations en mémoire pour les tests E2E.

## Structure des dossiers

```text
netlify/
├── types/
│   └── honoEnv.ts             # AppServices, ServicesEnv, AuthServicesEnv
├── app/
│   └── api-core.ts            # createApiApp(middleware) — factory partagée prod/test
├── functions/
│   ├── api.ts                 # Handler Netlify : createApiApp(servicesMiddleware)
│   └── cron.ts                # Scheduled function (@daily)
├── routes/                    # Routes chaînées (RPC-compatible) + Zod validation
│   ├── vault.ts, login.ts, auth.ts, invite.ts, recovery.ts
│   ├── sync.ts, rotate-keyring.ts
│   ├── files.ts, storage.ts, backup.ts
│   ├── push.ts, presence.ts
│   └── ...
├── middleware/
│   ├── auth.ts                # JWT verification → c.set('auth', payload)
│   └── services.ts            # Graphe de services prod → c.set('services', ...)
├── services/                  # Implémentations prod des services externes
│   ├── s3.ts                  # Interface S3Service
│   ├── s3-aws.ts              # createAwsS3Service() — client AWS réel
│   ├── blobStore.ts           # Interface BlobStore + BlobStoreRegistry
│   ├── blob-store-netlify.ts  # createNetlifyBlobRegistry() — Netlify Blobs
│   └── db-neon.ts             # createNeonDb() — Drizzle + Neon HTTP
└── lib/
    ├── schema.ts              # Drizzle ORM schéma (tables)
    ├── db.ts                  # createDbService(drizzle) — query helpers injectables
    ├── validators.ts          # Schémas Zod + helper validate()
    ├── jwt.ts                 # Signing/verification JWT (jose, HS256)
    ├── push.ts                # Web Push (VAPID)
    └── types.ts               # Types partagés backend
```

## Injection de services

### Principe

Les routes n'importent **jamais** de dépendances externes directement (pas de `import { neon }`, pas de `import { getStore }`). Elles récupèrent les services depuis le contexte Hono :

```typescript
// Dans une route
const { db, s3, blobs } = c.get('services')
const { vault, role } = c.get('auth')
```

### Graphe de services

Les services sont déclarés comme interfaces dans `services/` et implémentés séparément :

```typescript
// netlify/types/honoEnv.ts
export interface AppServices {
  s3: S3Service
  blobs: BlobStoreRegistry
  db: DbService
}

export type ServicesEnv = { Variables: { services: AppServices } }
export type AuthServicesEnv = {
  Variables: { services: AppServices; auth: AccessTokenPayload }
}
```

### Middleware prod (`middleware/services.ts`)

Crée le graphe de services réel (Neon, AWS S3, Netlify Blobs) et l'injecte :

```typescript
const services: AppServices = {
  s3: createAwsS3Service(),
  blobs: createNetlifyBlobRegistry(),
  db: createDbService(createNeonDb()),
}

export const servicesMiddleware = createMiddleware<ServicesEnv>(async (c, next) => {
  c.set('services', services)
  await next()
})
```

### Middleware E2E (`tests/middleware/e2e-middleware.ts`)

Substitue des implémentations in-memory (PGlite, Map, stub S3) :

```typescript
const services: AppServices = {
  s3: createS3Stub(),
  blobs: createMemoryBlobRegistry(),
  db: createDbService(await createPgliteDb()),
}

export const e2eServicesMiddleware = createMiddleware<ServicesEnv>(async (c, next) => {
  c.set('services', services)
  await next()
})
```

### Factory d'app (`app/api-core.ts`)

L'app Hono est créée via une factory qui accepte le middleware de services :

```typescript
export function createApiApp(middleware: MiddlewareHandler<ServicesEnv>) {
  return new Hono<ServicesEnv>()
    .use('*', middleware)
    .route('/api/sync', sync)
    .route('/api/auth', auth)
    // ... toutes les routes
}

export type AppType = ReturnType<typeof createApiApp>
```

- **Production** : `functions/api.ts` appelle `createApiApp(servicesMiddleware)`
- **Tests E2E** : `tests/test-server.ts` appelle `createApiApp(e2eServicesMiddleware)`

### Avantages

- Les routes sont **identiques** en prod et en test — zéro `if (process.env.E2E_TEST)`
- Chaque service a une **interface** (`S3Service`, `BlobStore`, `DbService`) et une **implémentation** interchangeable
- Les tests sont **rapides** (PGlite in-memory, pas de Docker) et **isolés**

---

## Routes

**Règle OBLIGATOIRE** : Utiliser le **method chaining** pour que Hono RPC puisse inférer les types côté frontend.

```typescript
// CORRECT : method chaining (types inférés)
const app = new Hono<AuthServicesEnv>()
  .get('/list', authMiddleware, async (c) => {
    const { db } = c.get('services')
    const { vault } = c.get('auth')
    // ...
    return c.json({ data })
  })
  .post('/create', authMiddleware, validate('json', createSchema), async (c) => {
    const { db } = c.get('services')
    const { vault } = c.get('auth')
    const body = c.req.valid('json')
    // ...
    return c.json({ data }, 201)
  })
```

```typescript
// INCORRECT : routes séparées (perte d'inférence RPC)
const app = new Hono()
app.get('/', handler)   // Type NON propagé au client
app.post('/', handler)  // Le frontend ne connaît pas les types
```

---

## Format des réponses JSON

Utiliser le **code HTTP** pour indiquer succès/erreur :

```typescript
// CORRECT : status HTTP
return c.json({ data: resource })           // 200 implicite
return c.json({ data: created }, 201)       // 201 Created
return c.json({ error: 'Not found' }, 404)  // 404 Not Found
return c.body(null, 204)                    // 204 No Content

// INCORRECT (redondant)
return c.json({ success: true, data })      // Le status dit déjà "succès"
```

| Code | Usage |
| --- | --- |
| 200 | GET réussi, PUT/PATCH réussi |
| 201 | POST réussi (création) |
| 204 | DELETE réussi (pas de contenu) |
| 400 | Erreur de validation |
| 401 | Non authentifié |
| 403 | Authentifié mais pas autorisé (viewer sur route editor) |
| 404 | Ressource non trouvée |
| 413 | Quota dépassé (stockage) |
| 500 | Erreur serveur |

---

## Middleware Auth

Le middleware JWT vérifie le token et injecte le payload dans le contexte :

```typescript
export const authMiddleware = async (c: Context, next: Next) => {
  const token = c.req.header('Authorization')?.replace('Bearer ', '')
  if (!token) return c.json({ error: 'Unauthorized' }, 401)

  const payload = await verifyJwt(token)
  c.set('auth', payload)  // { sub, vault, role }
  await next()
}
```

Les routes utilisent deux types d'environnement Hono :

- `ServicesEnv` — routes sans auth (login, health)
- `AuthServicesEnv` — routes protégées (auth + services)

---

## Schéma DB (Drizzle ORM)

Le schéma est dans `netlify/lib/schema.ts`. La DB est accédée via `DbService` (injecté), jamais en import direct :

```typescript
// CORRECT : via services
const { db } = c.get('services')
const vault = await db.getVaultById(vaultId)

// INCORRECT : import direct
import { getVaultById } from '../lib/db.js'  // NON — pas injectable/testable
```

### Migrations

```bash
bun run db:generate   # Génère une migration depuis le schéma
bun run db:migrate    # Applique les migrations
bun run db:studio     # Interface web Drizzle Studio
```

---

## Validation Zod

Chaque route POST/PATCH avec un body JSON **doit** valider avec `@hono/zod-validator` :

```typescript
import { validate, createResourceSchema } from '../lib/validators.js'

.post('/create', authMiddleware, validate('json', createResourceSchema), async (c) => {
  const body = c.req.valid('json')  // Typé automatiquement
  // ...
})
```

**Exceptions documentées** (routes sans JSON body) :

```typescript
// No Zod: raw binary body, validated via X-Doc-Key header
.post('/save', authMiddleware, async (c) => { ... })

// No Zod: reads refresh token from cookie, no JSON body
.post('/refresh', async (c) => { ... })

// No Zod: action trigger, no JSON body
.post('/create', authMiddleware, async (c) => { ... })
```

---

## Sécurité

- JWT signé HS256, durée courte (1h)
- Refresh token en cookie HttpOnly (7j)
- Toutes les requêtes filtrées par vault ID (extrait du JWT)
- Les viewers sont bloqués sur les routes d'écriture côté serveur
- Rate limiting plateforme Netlify (`config.rateLimit` dans `functions/api.ts`)

### Un secret requis absent arrête le démarrage

⚠️ **Jamais de valeur de repli sur un secret.** C'est la faute la plus grave qu'aucun outil ne détecte : elle ne casse rien, ne lève aucune alerte, et laisse l'application parfaitement fonctionnelle.

```typescript
// INTERDIT : la variable manque → les jetons sont signés avec une valeur publique,
// présente en clair dans le dépôt. Le vault et le rôle qu'ils portent deviennent
// forgeables par quiconque a lu le code, et rien ne l'indique nulle part.
jwtSecret: process.env.JWT_SECRET || 'secret'

// CORRECT : échouer bruyamment, au chargement du module
const jwtSecret = process.env.JWT_SECRET
if (!jwtSecret) throw new Error('JWT_SECRET is required')
```

La règle se décline en deux cas, et il faut trancher pour **chaque** variable :

- **Requis** (secret de signature, identifiants de base, clés de stockage) → lever au démarrage. Un déploiement mal configuré doit échouer au premier appel, pas servir des jetons faibles pendant six mois.
- **Facultatif** (une fonctionnalité qui se désactive proprement — présence temps réel, notifications push) → tester la présence et désactiver la fonctionnalité, en le disant dans la réponse ou les logs.

Ce qui n'existe pas : un secret requis avec une valeur par défaut. Le repli n'est jamais « pratique en dev » — en dev aussi il masque une configuration absente, et c'est là qu'on prend l'habitude.

⚠️ **Un audit de dépendances ne verra jamais ça.** C'est du code applicatif, pas une CVE : `bun audit` peut être vert et le vault ouvert à qui a lu le dépôt.

---

## Règles générales

### Inférence des types

- **Ne pas typer le retour des fonctions** — Laisser TypeScript inférer
- **Créer le minimum d'interfaces** — Inférer depuis Drizzle quand possible

### Accès aux services

- Toujours `c.get('services')` — jamais d'import direct de `@netlify/neon`, `@netlify/blobs`, `@aws-sdk`
- Les services sont des **interfaces** (`S3Service`, `BlobStore`, `DbService`) avec des implémentations interchangeables
- Le `lib/db.ts` exporte `createDbService(drizzle)` qui retourne un objet de méthodes — pas de fonctions globales

---

**Navigation** : [Index](./README.md) | [Données du coffre](./vault-data.md) | [Frontend](./frontend.md) | [Typage](./typing.md) | [Tests](./tests.md) | [Outils](./tools.md)
