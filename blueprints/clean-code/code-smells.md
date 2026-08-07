# Code smells

> Patterns qui indiquent des problèmes plus profonds dans le code. Pas des bugs, mais des risques de maintenabilité.

## Smells de complexité

### CLEAN-600 : Éviter le code profondément imbriqué (max 3 niveaux)

L'imbrication profonde rend le code difficile à suivre. Utiliser des retours anticipés, l'extraction ou l'inversion.

**Exemple** :

```typescript
// ❌ Mauvais — 4+ niveaux d'imbrication
function processOrders(customers: Customer[]) {
  for (const customer of customers) {
    if (customer.isActive) {
      for (const order of customer.orders) {
        if (order.status === 'pending') {
          for (const item of order.items) {
            if (item.stock > 0) {
              processItem(item)
            }
          }
        }
      }
    }
  }
}

// ✅ Bon — aplati avec des fonctions extraites
function processOrders(customers: Customer[]) {
  const activeCustomers = customers.filter((c) => c.isActive)
  const pendingOrders = activeCustomers.flatMap((c) =>
    c.orders.filter((o) => o.status === 'pending'),
  )
  const availableItems = pendingOrders.flatMap((o) => o.items.filter((item) => item.stock > 0))
  availableItems.forEach(processItem)
}
```

---

### CLEAN-601 : Éviter les longues listes de paramètres dans la construction d'objets

Les gros objets inline sont difficiles à lire. Extraire des variables nommées.

**Exemple** :

```typescript
// ❌ Mauvais — difficile à lire
await db.insert(orders).values({
  customerId: customer.id,
  status: 'pending',
  total: items.reduce((sum, item) => sum + item.price * item.quantity, 0),
  tax: items.reduce((sum, item) => sum + item.price * item.quantity, 0) * 0.2,
  createdAt: new Date(),
  updatedAt: new Date(),
  reference: `ORD-${Date.now()}-${customer.id}`,
})

// ✅ Bon — valeurs intermédiaires nommées
const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0)
const tax = subtotal * 0.2
const now = new Date()

await db.insert(orders).values({
  customerId: customer.id,
  status: 'pending',
  total: subtotal,
  tax,
  createdAt: now,
  updatedAt: now,
  reference: `ORD-${Date.now()}-${customer.id}`,
})
```

---

## Smells de duplication

### CLEAN-602 : Éviter le copier-coller avec variations mineures

Le code quasi-dupliqué doit être paramétré ou extrait.

**Exemple** :

```typescript
// ❌ Mauvais — même pattern, champs différents
function getActiveCustomers() {
  return db.select().from(customers).where(eq(customers.isActive, true)).orderBy(customers.name)
}

function getActiveProducts() {
  return db.select().from(products).where(eq(products.isActive, true)).orderBy(products.name)
}

// ✅ Bon — si le pattern est vraiment identique et utilisé 3+ fois, extraire
// Mais souvent les requêtes vont diverger — ne pas sur-abstraire.
// Extraire seulement quand la duplication est prouvée (règle de trois - CLEAN-500)
```

---

### CLEAN-603 : Ne pas répéter les nombres et chaînes magiques

Extraire des constantes avec des noms significatifs.

**Exemple** :

```typescript
// ❌ Mauvais — nombres magiques
if (password.length < 8) {
  /* ... */
}
if (retryCount > 3) {
  /* ... */
}
setTimeout(callback, 86400000)

// ✅ Bon — constantes nommées
const MIN_PASSWORD_LENGTH = 8
const MAX_RETRY_ATTEMPTS = 3
const ONE_DAY_MS = 24 * 60 * 60 * 1000

if (password.length < MIN_PASSWORD_LENGTH) {
  /* ... */
}
if (retryCount > MAX_RETRY_ATTEMPTS) {
  /* ... */
}
setTimeout(callback, ONE_DAY_MS)
```

---

## Smells de design

### CLEAN-604 : Éviter la « chirurgie au fusil » — les changements doivent être localisés

Si un seul changement nécessite de modifier beaucoup de fichiers, le code est mal organisé.

**Exemple** :

```text
// ❌ Mauvais — ajouter un champ client nécessite des changements dans 8 fichiers :
// models/customer.ts, schemas/customer.ts, routers/customer.ts,
// types/customer.ts, components/CustomerForm.tsx, components/CustomerCard.tsx,
// hooks/useCustomer.ts, utils/formatCustomer.ts

// ✅ Bon — chaîne d'inférence de types qui minimise les changements :
// 1. Ajouter le champ au schéma DB → le type s'infère automatiquement
// 2. Mettre à jour le handler API si nécessaire
// 3. Le frontend récupère via le type de retour TanStack Query
```

---

### CLEAN-605 : Éviter l'envie de fonctionnalité — le code doit vivre où sont ses données

Une fonction qui utilise plus de données d'un autre module que du sien appartient à cet autre module.

**Exemple** :

```typescript
// ❌ Mauvais — orderUtils.ts accède aux détails internes de customer
function calculateOrderPriority(order: Order, customer: Customer) {
  const isVIP = customer.loyaltyYears > 5 && customer.totalSpent > 10000
  const hasRecentComplaints =
    customer.complaints.filter((c) => c.date > subDays(new Date(), 30)).length > 0
  return isVIP && !hasRecentComplaints ? 'high' : 'normal'
}

// ✅ Bon — la logique client vit dans le domaine client
// customerUtils.ts
function isVIPCustomer(customer: Customer): boolean {
  return customer.loyaltyYears > 5 && customer.totalSpent > 10000
}

// orderUtils.ts
function calculateOrderPriority(order: Order, isVIP: boolean): 'high' | 'normal' {
  return isVIP ? 'high' : 'normal'
}
```

---

### CLEAN-606 : Éviter les abstractions inutiles [OBJECTIF]

Ne pas envelopper des opérations simples dans des classes ou factories quand une fonction suffit.

**Exemple** :

```typescript
// ❌ Mauvais — abstraction inutile
class DateFormatter {
  private pattern: string
  constructor(pattern: string) {
    this.pattern = pattern
  }
  format(date: Date): string {
    return formatDate(date, this.pattern)
  }
}

const formatter = new DateFormatter('yyyy-MM-dd')
formatter.format(new Date())

// ✅ Bon — fonction simple
formatDate(new Date(), 'yyyy-MM-dd')
```

---

## Smells base de données

### CLEAN-609 : Éviter le SQL brut quand Drizzle ORM peut exprimer la requête

Le SQL brut (`db.execute(sql\`...\`)`) perd la sûreté de types et retourne `Record<string, unknown>`. Utiliser Drizzle ORM pour les requêtes standard.

**Exemple** :

```typescript
// ❌ Mauvais — SQL brut pour une requête simple
const result = await db.execute(sql`
  SELECT id, name FROM customers WHERE id = ${id}
`)
const customer = result.rows[0] as Record<string, unknown>

// ✅ Bon — Drizzle ORM avec inférence de types complète
const customer = await db.query.customers.findFirst({
  where: eq(customers.id, id),
})
```

**Exceptions** (SQL brut acceptable) : verrous `FOR UPDATE`, CTE, fonctions de fenêtrage, clauses `HAVING` complexes, fonctionnalités PostgreSQL pas encore supportées par Drizzle. Toujours ajouter un commentaire expliquant pourquoi le SQL brut est nécessaire.

---

## Smells React

### CLEAN-607 : Éviter le prop drilling au-delà de 2 niveaux

Si une prop traverse 3+ composants sans être touchée, utiliser un contexte ou la composition.

**Exemple** :

```tsx
// ❌ Mauvais — prop drilling
<Page user={user}>
  <Sidebar user={user}>
    <UserMenu user={user}>
      <Avatar name={user.name} />
    </UserMenu>
  </Sidebar>
</Page>

// ✅ Bon — contexte ou composition
<UserProvider user={user}>
  <Page>
    <Sidebar>
      <UserMenu /> {/* lit depuis le contexte */}
    </Sidebar>
  </Page>
</UserProvider>
```

---

### CLEAN-608 : Éviter les gros composants (max ~150 lignes)

Les composants de plus de 150 lignes font probablement trop de choses. Extraire des sous-composants ou des hooks.

**Exemple** :

```text
// ❌ Mauvais
CustomerDashboard.tsx (400 lignes)
  - Récupère les données
  - Gère le formulaire
  - Affiche la table
  - Gère les modales
  - Formate les dates

// ✅ Bon
CustomerDashboard.tsx (60 lignes) — orchestration
  CustomerStats.tsx — cartes de résumé
  CustomerTable.tsx — table de données
  CustomerForm.tsx — formulaire création/édition
  useCustomerDashboard.ts — hook de récupération de données
```

---

## Voir aussi

- [Fonctions](./functions.md) — Garder les fonctions courtes
- [Principes](./principles.md) — Les violations de DRY, KISS, SRP causent des smells
- [Nommage](./naming.md) — Un mauvais nommage est le premier code smell
