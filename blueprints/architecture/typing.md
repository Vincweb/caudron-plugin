# Stratégie de Typage

Guide de typage end-to-end : de la base de données jusqu'au frontend.

## Principe fondamental

> **Inférer le plus possible, créer le minimum d'interfaces**

La chaîne d'inférence des types :

```
Drizzle Schema (TypeScript) → Backend (Hono routes) → Frontend (Hono Client RPC)
```

**Pourquoi** : La duplication de types crée de la dette technique. Quand le schéma change, tous les types manuels doivent être mis à jour. L'inférence automatique élimine ce problème.

---

## Étape 1 : Schéma Drizzle (source de vérité)

Le schéma Drizzle est défini en TypeScript — les types sont directement disponibles :

```typescript
// netlify/lib/schema.ts
import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core'

export const resources = pgTable('resources', {
  id: uuid('id').defaultRandom().primaryKey(),
  vaultId: uuid('vault_id').notNull(),
  name: text('name').notNull(),
  description: text('description'),
  createdAt: timestamp('created_at').defaultNow(),
})
```

### Utilisation dans le backend

```typescript
// Le type est inféré depuis la requête Drizzle
const data = await db.query.resources.findMany({
  where: eq(schema.resources.vaultId, vaultId),
})
// data est automatiquement typé depuis le schéma
```

---

## Étape 2 : Inférence Backend → Frontend

Le frontend utilise le client Hono RPC. Les types sont automatiquement inférés depuis les routes Hono.

### Configuration du client

```typescript
// src/services/api.ts
import { hc } from 'hono/client'
import type { AppType } from '../../netlify/functions/api'

export const honoClient = hc<AppType>('/api', { fetch: fetchWithAuth })
```

### Utilisation dans le frontend

```typescript
// Le type de retour est automatiquement inféré
const res = await honoClient.resources.$get()
const { data } = await res.json()
// data est typé sans import manuel de type
```

---

## Règles de typage

### 1. Ne pas typer le retour des fonctions

Laisser TypeScript inférer le type de retour :

```typescript
// Correct : type inféré
export const listResources = async (vaultId: string) => {
  return db.query.resources.findMany({
    where: eq(schema.resources.vaultId, vaultId),
  })
}

// Incorrect : type explicite
export const listResources = async (
  vaultId: string
): Promise<Resource[]> => {  // NON!
  ...
}
```

**Pourquoi** : Le type explicite peut diverger du type réel retourné. L'inférence garantit la cohérence.

### 2. Créer le minimum d'interfaces

Éviter de créer des interfaces pour les données qui viennent de la DB :

```typescript
// Incorrect : interface manuelle
interface Resource {
  id: string
  name: string
  description: string
  // ... duplication du schéma
}

// Correct : inférence directe depuis Drizzle
const resources = await db.query.resources.findMany()
// Le type est automatique
```

### 3. Interfaces seulement pour les params d'entrée

Les interfaces sont utiles pour les paramètres d'entrée (schémas Zod, formulaires) :

```typescript
// Correct : schéma Zod pour validation + types
const createResourceSchema = z.object({
  name: z.string().min(1),
  description: z.string().optional(),
})

// Le type est inféré depuis le schéma Zod
type CreateResourceInput = z.infer<typeof createResourceSchema>
```

---

## Exemple complet : Flux DB → Backend → Frontend

### 1. Schéma Drizzle

```typescript
// netlify/lib/schema.ts
export const resources = pgTable('resources', {
  id: uuid('id').defaultRandom().primaryKey(),
  vaultId: uuid('vault_id').notNull(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
})
```

### 2. Route Hono (inférence)

```typescript
// netlify/routes/resources.ts
export const resources = new Hono()
  .get('/resources', async (c) => {
    const { vault } = c.get('auth')
    const data = await db.query.resources.findMany({
      where: eq(schema.resources.vaultId, vault),
    })
    return c.json({ data })  // Type exporté via AppType
  })
```

### 3. Hook frontend (inférence)

```typescript
// src/hooks/data/useResources.ts
export const useResources = () => {
  return useQuery({
    queryKey: ['resources'],
    queryFn: async () => {
      const res = await honoClient.resources.$get()
      if (!res.ok) throw new Error('Failed to fetch')
      const { data } = await res.json()
      return data  // Type inféré depuis la route Hono!
    },
  })
}
```

### 4. Composant (inférence)

```typescript
// src/pages/ResourcesPage.tsx
export const ResourcesPage = () => {
  const { data: resources } = useResources()

  return (
    <ul>
      {resources?.map(resource => (
        // Autocomplétion fonctionne : resource.name, resource.createdAt, etc.
        <li key={resource.id}>{resource.name}</li>
      ))}
    </ul>
  )
}
```

---

## Récapitulatif

| Couche | Source du type | Action |
| ------ | ------------- | ------ |
| DB | Schéma Drizzle (TypeScript) | Définir dans `schema.ts` |
| Backend | Requêtes Drizzle | Inférence automatique |
| API | Routes Hono chaînées | Export `AppType` |
| Frontend | Client Hono RPC | Inférence automatique |
| Composants | Hooks de données | Inférence automatique |

**Résultat** : Un seul endroit définit la vérité (le schéma Drizzle), et les types se propagent automatiquement à travers toute l'application.

---

**Navigation** : [Index](./README.md) | [Données du coffre](./vault-data.md) | [Frontend](./frontend.md) | [Backend](./backend.md) | [Tests](./tests.md) | [Outils](./tools.md)
