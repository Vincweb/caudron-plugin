# Principes

> Principes fondamentaux qui guident les décisions de clean code.

## DRY — Don't Repeat Yourself

### CLEAN-500 : Extraire la logique partagée, mais seulement après 3 occurrences

La « règle de trois » : tolérer la duplication deux fois, extraire à la troisième occurrence. Une abstraction prématurée est pire que la duplication.

**Exemple** :

```typescript
// ❌ Mauvais — abstraction prématurée après la première duplication
function formatCustomerName(customer: Customer) {
  return `${customer.firstName} ${customer.lastName}`
}
// Utilisé à exactement 1 endroit... mais « pourrait être utile plus tard »

// ❌ Aussi mauvais — même logique copiée dans 4 fichiers
// Fichier 1 : `${customer.firstName} ${customer.lastName}`
// Fichier 2 : `${customer.firstName} ${customer.lastName}`
// Fichier 3 : `${customer.firstName} ${customer.lastName}`
// Fichier 4 : `${customer.firstName} ${customer.lastName}`

// ✅ Bon — extrait après avoir prouvé que c'est un vrai pattern
function formatFullName(firstName: string, lastName: string) {
  return `${firstName} ${lastName}`
}
```

---

### CLEAN-501 : Ne pas répéter la logique métier entre les couches

Si la même règle métier existe en frontend et backend, elle doit vivre à un seul endroit.

**Exemple** :

```typescript
// ❌ Mauvais — validation dupliquée
// Frontend : src/utils/validateOrder.ts
function isValidOrder(order: Order) {
  return order.items.length > 0 && order.total > 0 && order.total < 100000
}

// Backend : src/routers/orders/schemas.ts (mêmes règles)
const orderSchema = z.object({
  items: z.array(itemSchema).min(1),
  total: z.number().positive().max(100000),
})

// ✅ Bon — source de vérité unique dans le schéma backend
// Le backend valide, le frontend fait confiance au backend + affiche des messages user-friendly
```

---

## KISS — Keep It Simple

### CLEAN-502 : Choisir la solution la plus simple qui fonctionne

Ne pas sur-ingénierer. Le meilleur code est souvent le plus ennuyeux.

**Exemple** :

```typescript
// ❌ Mauvais — sur-ingénierie
class CustomerFilterBuilder {
  private filters: Filter[] = []

  addFilter(key: string, value: unknown) {
    this.filters.push({ key, value })
    return this
  }

  build() {
    return this.filters.reduce((query, filter) => {
      return query.where(eq(filter.key, filter.value))
    }, db.select().from(customers))
  }
}

new CustomerFilterBuilder().addFilter('isActive', true).addFilter('region', 'EU').build()

// ✅ Bon — simple et direct
function getActiveCustomersByRegion(region: string) {
  return db
    .select()
    .from(customers)
    .where(and(eq(customers.isActive, true), eq(customers.region, region)))
}
```

---

### CLEAN-503 : Éviter l'optimisation prématurée

Écrire du code clair d'abord. Optimiser seulement quand il y a des preuves d'un problème de performance.

**Exemple** (petites collections, ex. < 100 éléments) :

```typescript
// ❌ Mauvais — optimisation prématurée pour petites collections, moins lisible
const customerMap = new Map(customers.map((c) => [c.id, c]))
const orderCustomers = orders.map((o) => customerMap.get(o.customerId)!)

// ✅ Bon — intention claire (optimiser seulement si le profiling montre un problème)
const orderCustomers = orders.map((order) =>
  customers.find((customer) => customer.id === order.customerId),
)
```

> **Note** : pour les grands jeux de données (1000+ éléments), un lookup `Map` est O(n) vs O(n×m) pour un `find()` imbriqué. Dans ce cas, l'approche `Map` est une optimisation correcte, pas prématurée. Cette règle cible les petites collections où la lisibilité doit primer.

---

## YAGNI — You Aren't Gonna Need It

### CLEAN-504 : Ne pas construire pour des besoins hypothétiques futurs

Construire pour les besoins d'aujourd'hui. Étendre plus tard coûte moins cher que maintenir des abstractions inutilisées.

**Exemple** :

```typescript
// ❌ Mauvais — « et si on a besoin de plusieurs formats d'export plus tard ? »
interface ExportStrategy {
  format: string
  export(data: Customer[]): Buffer
}

class CSVExportStrategy implements ExportStrategy {
  format = 'csv'
  export(data: Customer[]) {
    /* ... */
  }
}

class ExportService {
  constructor(private strategy: ExportStrategy) {}
  execute(data: Customer[]) {
    return this.strategy.export(data)
  }
}

// ✅ Bon — juste exporter en CSV (le seul format nécessaire aujourd'hui)
function exportCustomersToCSV(customers: Customer[]): string {
  const headers = 'name,email,phone'
  const rows = customers.map((c) => `${c.name},${c.email},${c.phone}`)
  return [headers, ...rows].join('\n')
}
```

---

## SRP — Principe de responsabilité unique

### CLEAN-505 : Chaque module a une seule raison de changer

Un fichier/module doit avoir une responsabilité unique et une seule raison de changer.

**Exemple** :

```typescript
// ❌ Mauvais — préoccupations mélangées dans un seul fichier
// customerService.ts
export function getCustomer(id: number) {
  /* requête DB */
}
export function formatCustomerName(c: Customer) {
  /* formatage */
}
export function sendWelcomeEmail(c: Customer) {
  /* email */
}
export function validateCustomerInput(data: unknown) {
  /* validation */
}

// ✅ Bon — séparé par préoccupation
// routers/customers/use-cases/getCustomer.ts → requête DB
// routers/customers/schemas.ts → validation
// services/email.ts → envoi d'emails
// utils/formatName.ts → formatage (si utilisé dans 3+ endroits)
```

---

### CLEAN-506 : Éviter les objets God et les fourre-tout utilitaires

Les gros fichiers qui gèrent beaucoup de préoccupations non liées sont difficiles à maintenir.

**Exemple** :

```text
// ❌ Mauvais
src/utils/helpers.ts (800 lignes, 40 fonctions)

// ✅ Bon — groupé par domaine
src/utils/formatDate.ts
src/utils/formatCurrency.ts
src/utils/parseNumber.ts
src/utils/isValidEmail.ts
```

---

## Immutabilité

### CLEAN-507 : Préférer les transformations de données immuables

Ne pas muter les données en entrée. Retourner de nouvelles valeurs à la place.

**Exemple** :

```typescript
// ❌ Mauvais — mute l'entrée
function addDefaultAddress(customer: Customer) {
  customer.address = customer.address ?? 'N/A'
  return customer
}

// ✅ Bon — retourne un nouvel objet
function withDefaultAddress(customer: Customer): Customer {
  return {
    ...customer,
    address: customer.address ?? 'N/A',
  }
}
```

---

## Voir aussi

- [Fonctions](./functions.md) — SRP appliqué aux fonctions
- [Code smells](./code-smells.md) — Patterns qui violent ces principes
- [Architecture](../architecture/) — Principes structurels
