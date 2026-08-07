# Fonctions

> Des fonctions courtes et focalisées sont les briques de base du clean code.

## Taille et responsabilité

### CLEAN-100 : Une fonction fait une seule chose

Une fonction doit accomplir une tâche unique et bien définie. Si on peut en extraire des sous-fonctions significatives, l'originale en fait trop.

**Exemple** :

```typescript
// ❌ Mauvais — fait plusieurs choses
async function processOrder(orderId: number) {
  const order = await db.select().from(orders).where(eq(orders.id, orderId))
  const total = order.items.reduce((sum, item) => sum + item.price * item.qty, 0)
  const tax = total * 0.2
  await sendEmail(order.customer.email, { total, tax })
  await db.update(orders).set({ status: 'processed', total: total + tax })
  logger.info(`Order ${orderId} processed`)
}

// ✅ Bon — chaque fonction fait une seule chose
async function processOrder(orderId: number) {
  const order = await getOrder(orderId)
  const invoice = calculateInvoice(order)
  await notifyCustomer(order.customer, invoice)
  await markOrderProcessed(orderId, invoice.total)
}
```

---

### CLEAN-101 : Garder les fonctions courtes

Les fonctions devraient faire **20-30 lignes** maximum. Les fonctions longues sont difficiles à comprendre, tester et maintenir.

**Repère** : si une fonction ne tient pas sur un écran, elle est trop longue.

---

### CLEAN-102 : Limiter les paramètres à 3

Les fonctions avec plus de 3 paramètres sont difficiles à appeler et comprendre. Utiliser un objet d'options.

**Exemple** :

```typescript
// ❌ Mauvais — trop de paramètres
function createCustomer(
  name: string,
  email: string,
  phone: string,
  address: string,
  companyId: number,
  isActive: boolean,
) {}

// ✅ Bon — objet d'options
function createCustomer(input: CreateCustomerInput) {}

// ✅ Bon — déstructuré pour la clarté
function createCustomer({ name, email, companyId }: CreateCustomerInput) {}
```

---

### CLEAN-103 : Pas de paramètre booléen

Un paramètre booléen signifie que la fonction fait deux choses. Séparer en deux fonctions.

**Exemple** :

```typescript
// ❌ Mauvais — flag booléen
function getCustomers(includeInactive: boolean) {
  if (includeInactive) {
    return db.select().from(customers)
  }
  return db.select().from(customers).where(eq(customers.isActive, true))
}

// ✅ Bon — fonctions séparées
function getActiveCustomers() {
  return db.select().from(customers).where(eq(customers.isActive, true))
}

function getAllCustomers() {
  return db.select().from(customers)
}
```

---

## Design des fonctions

### CLEAN-104 : Retourner tôt, éviter l'imbrication profonde

Utiliser des clauses de garde pour traiter les cas limites en premier. Éviter les blocs else après un return.

**Exemple** :

```typescript
// ❌ Mauvais — imbrication profonde
function getDiscount(customer: Customer) {
  if (customer) {
    if (customer.isVIP) {
      if (customer.loyaltyYears > 5) {
        return 0.2
      } else {
        return 0.1
      }
    } else {
      return 0
    }
  } else {
    return 0
  }
}

// ✅ Bon — retours anticipés
function getDiscount(customer: Customer | null) {
  if (!customer) return 0
  if (!customer.isVIP) return 0
  if (customer.loyaltyYears > 5) return 0.2
  return 0.1
}
```

---

### CLEAN-105 : Pas d'effets de bord dans les fonctions pures

Les fonctions qui calculent des valeurs ne doivent pas modifier l'état externe. Séparer le calcul de la mutation.

**Exemple** :

```typescript
// ❌ Mauvais — effet de bord caché
let taxRate = 0.2
function calculateTotal(items: OrderItem[]) {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0)
  taxRate = subtotal > 1000 ? 0.15 : 0.2 // effet de bord !
  return subtotal * (1 + taxRate)
}

// ✅ Bon — fonction pure
function calculateTotal(items: OrderItem[], taxRate: number) {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0)
  return subtotal * (1 + taxRate)
}
```

---

### CLEAN-106 : Ne pas utiliser de paramètres de sortie

Les fonctions doivent retourner leur résultat, pas modifier les arguments passés.

**Exemple** :

```typescript
// ❌ Mauvais — modifie l'entrée
function addDefaults(config: AppConfig) {
  config.timeout = config.timeout ?? 5000
  config.retries = config.retries ?? 3
}

// ✅ Bon — retourne une nouvelle valeur
function withDefaults(config: Partial<AppConfig>): AppConfig {
  return {
    timeout: 5000,
    retries: 3,
    ...config,
  }
}
```

---

### CLEAN-107 : Préférer les patterns fonctionnels pour la transformation de données

Utiliser `map`, `filter`, `reduce` plutôt que des boucles impératives pour transformer des données.

**Exemple** :

```typescript
// ❌ Mauvais — impératif
const activeNames: string[] = []
for (let i = 0; i < customers.length; i++) {
  if (customers[i].isActive) {
    activeNames.push(customers[i].name.toUpperCase())
  }
}

// ✅ Bon — fonctionnel
const activeNames = customers
  .filter((customer) => customer.isActive)
  .map((customer) => customer.name.toUpperCase())
```

---

## Fonctions asynchrones

### CLEAN-108 : Toujours gérer les erreurs async

Chaque appel de fonction async doit avoir une gestion d'erreur ou propager vers un handler.

**Exemple** :

```typescript
// ❌ Mauvais — rejet non géré
async function syncData() {
  const data = await fetchExternalAPI()
  await saveToDatabase(data)
}

// ✅ Bon — gestion d'erreur au bon niveau
async function syncData() {
  const data = await fetchExternalAPI()
  await saveToDatabase(data)
}

// Appelé avec gestion d'erreur
try {
  await syncData()
} catch (error) {
  logger.error('Data sync failed', { error })
}
```

---

### CLEAN-109 : Ne pas mélanger les patterns async

Ne pas mélanger `async/await` avec des chaînes `.then()` dans la même fonction.

**Exemple** :

```typescript
// ❌ Mauvais — patterns mélangés
async function getCustomerOrders(customerId: number) {
  const customer = await getCustomer(customerId)
  return getOrders(customer.id).then((orders) => {
    return orders.filter((o) => o.status === 'active')
  })
}

// ✅ Bon — async/await cohérent
async function getCustomerOrders(customerId: number) {
  const customer = await getCustomer(customerId)
  const orders = await getOrders(customer.id)
  return orders.filter((order) => order.status === 'active')
}
```

---

## Voir aussi

- [Nommage](./naming.md) — Conventions de nommage des fonctions
- [Gestion des erreurs](./error-handling.md) — Patterns d'erreurs dans les fonctions
- [Principes](./principles.md) — SRP appliqué aux fonctions
