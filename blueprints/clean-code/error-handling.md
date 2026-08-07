# Gestion des erreurs

> Une bonne gestion des erreurs sépare le code robuste du code fragile.

## Design des erreurs

### CLEAN-200 : Utiliser des types d'erreur spécifiques, pas Error générique

Créer des erreurs spécifiques au domaine qui portent un contexte significatif.

**Exemple** :

```typescript
// ❌ Mauvais — erreur générique
throw new Error('Not found')
throw new Error('Invalid input')

// ✅ Bon — erreurs spécifiques (pattern HTTPException du projet avec Hono)
import { HTTPException } from 'hono/http-exception'

throw new HTTPException(404, { message: 'Customer not found' })
throw new HTTPException(400, { message: 'Invalid email format' })
```

---

### CLEAN-201 : Ne pas avaler les erreurs silencieusement

Les blocs catch vides cachent les bugs. Au minimum, logger l'erreur.

**Exemple** :

```typescript
// ❌ Mauvais — erreur avalée
try {
  await saveCustomer(data)
} catch (error) {
  // échec silencieux — personne ne sait ce qui s'est passé
}

// ❌ Mauvais — catch avec juste un console.log
try {
  await saveCustomer(data)
} catch (error) {
  console.log(error)
}

// ✅ Bon — gérer ou propager
try {
  await saveCustomer(data)
} catch (error) {
  logger.error('Failed to save customer', { error, customerId: data.id })
  throw error // re-throw si l'appelant doit savoir
}
```

---

### CLEAN-202 : Ne pas utiliser les exceptions pour le flux de contrôle

Les exceptions sont pour les situations exceptionnelles, pas pour le branchement attendu.

**Exemple** :

```typescript
// ❌ Mauvais — exception pour le flux de contrôle
function findCustomer(id: number) {
  try {
    return customers.find((c) => c.id === id)!
  } catch {
    return null
  }
}

// ✅ Bon — vérification explicite
function findCustomer(id: number) {
  return customers.find((customer) => customer.id === id) ?? null
}
```

---

### CLEAN-203 : Valider aux frontières du système

Valider les entrées au point d'entrée (handler API, soumission de formulaire), pas au fond de la logique métier.

**Exemple** :

```typescript
// ❌ Mauvais — validation éparpillée partout
function calculateDiscount(customer: Customer) {
  if (!customer) throw new Error('Customer required')
  if (!customer.id) throw new Error('Customer ID required')
  if (typeof customer.loyaltyYears !== 'number') throw new Error('Invalid loyalty years')
  // ... logique métier
}

// ✅ Bon — validation à la frontière (schéma Zod dans le handler)
// routers/customers/schemas.ts
const discountQuerySchema = z.object({
  customerId: z.coerce.number().positive(),
})

// routers/customers/handlers.ts — la validation se fait ici
app.get('/customers/:customerId/discount', async (c) => {
  const { customerId } = discountQuerySchema.parse(c.req.param())
  const discount = await calculateDiscount(customerId) // faire confiance à l'entrée à l'intérieur
  return c.json({ discount })
})
```

---

## Patterns de gestion d'erreurs

### CLEAN-204 : Préférer retourner les erreurs plutôt que lancer dans les utilitaires

Pour les fonctions utilitaires qui peuvent raisonnablement échouer, préférer retourner `null` ou un type résultat.

**Exemple** :

```typescript
// ❌ Mauvais — lance pour un cas attendu
function parseDate(input: string): Date {
  const date = new Date(input)
  if (isNaN(date.getTime())) {
    throw new Error(`Invalid date: ${input}`)
  }
  return date
}

// ✅ Bon — retourne null pour un échec attendu
function parseDate(input: string): Date | null {
  const date = new Date(input)
  return isNaN(date.getTime()) ? null : date
}
```

---

### CLEAN-205 : Utiliser un logging d'erreur structuré

Inclure le contexte dans les logs d'erreur : ce qui était en cours, quelles données étaient impliquées.

**Exemple** :

```typescript
// ❌ Mauvais — pas de contexte
logger.error('Operation failed')
logger.error(error.message)

// ✅ Bon — contexte structuré
logger.error('Failed to process order', {
  orderId,
  customerId: order.customerId,
  error,
})
```

---

### CLEAN-206 : Libérer les ressources dans les blocs finally

Utiliser `finally` pour garantir la libération des ressources, que ce soit en cas de succès ou d'échec.

**Exemple** :

```typescript
// ❌ Mauvais — nettoyage uniquement sur le chemin de succès
async function processFile(path: string) {
  const file = await openFile(path)
  const data = await file.read()
  await file.close()
  return data
}

// ✅ Bon — nettoyage garanti
async function processFile(path: string) {
  const file = await openFile(path)
  try {
    return await file.read()
  } finally {
    await file.close()
  }
}
```

---

## Gestion d'erreurs frontend

### CLEAN-207 : Utiliser les error boundaries pour les erreurs UI

Les error boundaries React empêchent toute l'application de planter quand un composant échoue.

**Exemple** :

```tsx
// ❌ Mauvais — erreur non gérée qui plante la page
function CustomerDashboard() {
  const { data } = useCustomers()
  return <CustomerTable data={data!} /> // plante si data est undefined
}

// ✅ Bon — error boundary + rendu sécurisé
function CustomerDashboard() {
  const { data, error, isLoading } = useCustomers()

  if (isLoading) return <Skeleton />
  if (error) return <ErrorState message="Impossible de charger les clients" />
  if (!data?.length) return <EmptyState />

  return <CustomerTable data={data} />
}
```

---

## Voir aussi

- [Fonctions](./functions.md) — Gestion d'erreurs async dans les fonctions
- [Architecture : Backend](../architecture/backend.md) — Patterns de middleware d'erreur
