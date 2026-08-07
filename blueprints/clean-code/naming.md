# Nommage

> Un nommage clair et cohérent est la pratique de clean code la plus impactante.

## Règles générales

### CLEAN-001 : Utiliser des noms descriptifs qui révèlent l'intention

Les noms doivent répondre à : **quoi** ça représente, **pourquoi** ça existe, et **comment** c'est utilisé.

**Exemple** :

```typescript
// ❌ Mauvais
const d = new Date()
const list = customers.filter((c) => c.a)
const val = getVal()

// ✅ Bon
const createdAt = new Date()
const activeCustomers = customers.filter((customer) => customer.isActive)
const discountPercentage = getDiscountPercentage()
```

---

### CLEAN-002 : Utiliser un vocabulaire cohérent

Un seul mot pour un concept dans tout le codebase. Ne pas mélanger les synonymes.

**Exemple** :

```typescript
// ❌ Mauvais — mélange fetch/get/retrieve/load
function fetchCustomers() {}
function getOrders() {}
function retrieveProducts() {}
function loadInvoices() {}

// ✅ Bon — cohérent avec la convention du projet
function getCustomers() {} // les requêtes utilisent "get"
function getOrders() {}
function getProducts() {}
function getInvoices() {}
```

**Conventions du projet** :

| Action        | Préfixe             | Exemple                     |
| ------------- | ------------------- | --------------------------- |
| Lire un seul  | `get`               | `getCustomer()`             |
| Lire une liste| `get`               | `getCustomers()`            |
| Créer         | `create`            | `createCustomer()`          |
| Modifier      | `update`            | `updateCustomer()`          |
| Supprimer     | `delete`            | `deleteCustomer()`          |
| Basculer      | `toggle`            | `toggleSidebar()`           |
| Booléen       | `is/has/can/should` | `isActive`, `hasPermission` |

---

### CLEAN-003 : Éviter les abréviations et les variables à une lettre

Sauf dans les contextes bien compris (index de boucle `i`, coordonnées `x/y`, erreur `err` dans un catch).

**Exemple** :

```typescript
// ❌ Mauvais
const cust = getCustomer(id)
const prod = getProduct(pid)
const btn = document.querySelector('.btn')
const tmr = setTimeout(cb, 1000)

// ✅ Bon
const customer = getCustomer(customerId)
const product = getProduct(productId)
const submitButton = document.querySelector('.submit-button')
const autoSaveTimer = setTimeout(handleAutoSave, 1000)
```

---

### CLEAN-004 : Les noms de booléens se lisent comme des questions

Les booléens utilisent les préfixes `is`, `has`, `can`, `should` ou `was`.

**Exemple** :

```typescript
// ❌ Mauvais
const open = modal.visible
const permission = user.admin
const loading = true
const valid = form.checkValidity()

// ✅ Bon
const isOpen = modal.visible
const hasPermission = user.isAdmin
const isLoading = true
const isValid = form.checkValidity()
```

---

### CLEAN-005 : Les handlers utilisent `handle`, les props callback utilisent `on`

**Exemple** :

```tsx
// ❌ Mauvais
function clickSubmit() {}
;<Button click={clickSubmit} />

// ✅ Bon
function handleSubmit() {}
;<Button onClick={handleSubmit} />

// Pattern : le composant reçoit onX, le handler est handleX
interface Props {
  onSelect: (id: number) => void // prop callback : préfixe "on"
  onChange: (value: string) => void
}

function CustomerList({ onSelect }: Props) {
  const handleRowClick = (id: number) => {
    // handler : préfixe "handle"
    onSelect(id)
  }
}
```

---

## Nommage des fichiers et dossiers

### CLEAN-006 : Le nom du fichier correspond à son export par défaut

**Exemple** :

```text
// ❌ Mauvais
src/components/custCard.tsx         → exporte CustomerCard
src/hooks/data.ts                   → exporte useCustomers
src/utils/helpers.ts                → exporte formatDate, parseNumber

// ✅ Bon
src/components/CustomerCard.tsx     → exporte CustomerCard
src/hooks/useCustomers.ts           → exporte useCustomers
src/utils/formatDate.ts             → exporte formatDate
```

**Conventions** :

| Type             | Casse                         | Exemple                  |
| ---------------- | ----------------------------- | ------------------------ |
| Composant React  | PascalCase                    | `CustomerCard.tsx`       |
| Hook             | camelCase avec préfixe `use`  | `useCustomers.ts`        |
| Fonction utilitaire | camelCase                  | `formatDate.ts`          |
| Fichier type/schéma | camelCase                  | `schemas.ts`, `types.ts` |
| Constantes       | camelCase                     | `errorCodes.ts`          |
| Router backend   | kebab-case (dossier)          | `routers/customers/`     |

---

### CLEAN-007 : Éviter les noms de fichiers génériques

Les fichiers nommés `utils.ts`, `helpers.ts`, `misc.ts` ou `common.ts` deviennent des fourre-tout.

**Exemple** :

```text
// ❌ Mauvais
src/utils/helpers.ts       → formatDate, parseNumber, capitalize, isValidEmail
src/utils/utils.ts         → tout le reste

// ✅ Bon
src/utils/formatDate.ts    → formatDate, formatDateRange
src/utils/parseNumber.ts   → parseNumber, parseDecimal
src/utils/capitalize.ts    → capitalize
src/utils/isValidEmail.ts  → isValidEmail
```

---

## Nommage TypeScript

### CLEAN-008 : Types et interfaces en PascalCase, sans préfixe

**Exemple** :

```typescript
// ❌ Mauvais
interface ICustomer {} // préfixe "I" (convention C#, pas TypeScript)
type TCustomerResponse = {} // préfixe "T"
type customer_response = {} // snake_case

// ✅ Bon
interface Customer {}
type CustomerResponse = {}
type CreateCustomerInput = {}
```

---

### CLEAN-009 : Valeurs d'enum en PascalCase

**Exemple** :

```typescript
// ❌ Mauvais
enum Status {
  ACTIVE = 'ACTIVE',
  IN_PROGRESS = 'IN_PROGRESS',
}

// ✅ Bon — utiliser un objet const plutôt qu'un enum (voir CLEAN-301)
const Status = {
  Active: 'active',
  InProgress: 'in_progress',
} as const
```

---

### CLEAN-010 : Les paramètres de type génériques sont descriptifs quand non évidents

**Exemple** :

```typescript
// ❌ Mauvais — T, U, V peu clairs
function merge<T, U, V>(source: T, target: U, options: V): T & U {}

// ✅ Bon — génériques descriptifs
function merge<TSource, TTarget, TOptions>(
  source: TSource,
  target: TTarget,
  options: TOptions,
): TSource & TTarget {}

// ✅ Aussi bon — une seule lettre OK pour les patterns simples et bien connus
function identity<T>(value: T): T {
  return value
}
function map<T, R>(items: T[], fn: (item: T) => R): R[] {}
```

---

## Voir aussi

- [Fonctions](./functions.md) — Le nommage des fonctions suit ces mêmes conventions
- [TypeScript](./typescript.md) — Patterns de nommage au niveau des types
- [Architecture : Typing](../architecture/typing.md) — Chaîne d'inférence de types
