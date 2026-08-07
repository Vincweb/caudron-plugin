# Commentaires

> Le bon code se documente lui-même. Les commentaires expliquent le **pourquoi**, pas le **quoi**.

## Quand commenter

### CLEAN-400 : Ne pas commenter ce que le code fait — rendre le code clair

Si un commentaire est nécessaire pour expliquer ce que fait le code, refactorer le code à la place.

**Exemple** :

```typescript
// ❌ Mauvais — le commentaire décrit ce que fait le code
// Check if customer is eligible for discount
if (customer.isActive && customer.loyaltyYears > 2 && customer.totalSpent > 5000) {
  applyDiscount(customer)
}

// ✅ Bon — code auto-documenté
const isEligibleForDiscount =
  customer.isActive && customer.loyaltyYears > 2 && customer.totalSpent > 5000

if (isEligibleForDiscount) {
  applyDiscount(customer)
}
```

---

### CLEAN-401 : Commenter le « pourquoi », pas le « quoi »

Les commentaires doivent expliquer les règles métier, les décisions non évidentes ou les contournements.

**Exemple** :

```typescript
// ❌ Mauvais — évident
// Increment counter
counter++

// Set timeout to 5000ms
const TIMEOUT = 5000

// ✅ Bon — explique pourquoi
// Le timeout de retry correspond à la fenêtre de rate limit de l'API externe
const TIMEOUT = 5000

// Les paiements doivent être traités avant minuit CET pour apparaître
// dans la réconciliation bancaire du lendemain (exigence bancaire)
const PROCESSING_CUTOFF_HOUR = 23
```

---

### CLEAN-402 : Ne pas laisser de code commenté

Le code commenté est du code mort. Le supprimer — git a l'historique.

**Exemple** :

```typescript
// ❌ Mauvais
function getCustomers() {
  // const includeInactive = false
  // const limit = 100
  // if (includeInactive) {
  //   return db.select().from(customers)
  // }
  return db.select().from(customers).where(eq(customers.isActive, true))
}

// ✅ Bon — juste le code fonctionnel
function getCustomers() {
  return db.select().from(customers).where(eq(customers.isActive, true))
}
```

---

### CLEAN-403 : Les commentaires TODO doivent avoir du contexte

Les TODO doivent inclure le **pourquoi** et idéalement une référence de ticket.

**Exemple** :

```typescript
// ❌ Mauvais — pas de contexte
// TODO: fix this

// ✅ Bon — actionnable avec contexte
// TODO(#1234): Remplacer par un batch insert quand Drizzle le supportera
for (const customer of customers) {
  await db.insert(customersTable).values(customer)
}
```

---

### CLEAN-404 : Ne pas utiliser JSDoc pour les fonctions internes

Dans un codebase TypeScript, les types fournissent la documentation. Réserver JSDoc pour les API publiques et les librairies.

**Exemple** :

```typescript
// ❌ Mauvais — JSDoc redondant
/**
 * Calculates the total price for an order
 * @param items - The order items
 * @returns The total price as a number
 */
function calculateTotal(items: OrderItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0)
}

// ✅ Bon — les types suffisent comme documentation
function calculateTotal(items: OrderItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0)
}

// ✅ Bon — JSDoc pour un comportement non évident
/** Arrondi à 2 décimales avec l'arrondi bancaire (half-even) */
function roundCurrency(amount: number): number {
  return Math.round((amount + Number.EPSILON) * 100) / 100
}
```

---

## Voir aussi

- [Nommage](./naming.md) — De bons noms réduisent le besoin de commentaires
- [Fonctions](./functions.md) — Les petites fonctions se documentent elles-mêmes
