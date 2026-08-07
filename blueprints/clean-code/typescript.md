# Bonnes pratiques TypeScript

> Exploiter le système de types de TypeScript pour attraper les erreurs à la compilation, pas à l'exécution.

## Sûreté des types

### CLEAN-300 : Éviter le type `any`

`any` désactive la vérification de types. Utiliser `unknown` quand le type est vraiment inconnu.

**Exemple** :

```typescript
// ❌ Mauvais
function processData(data: any) {
  return data.name.toUpperCase()
}

// ✅ Bon — rétrécir le type
function processData(data: unknown) {
  if (typeof data === 'object' && data !== null && 'name' in data) {
    return (data as { name: string }).name.toUpperCase()
  }
  return null
}

// ✅ Mieux — utiliser un schéma
const dataSchema = z.object({ name: z.string() })

function processData(data: unknown) {
  const parsed = dataSchema.parse(data)
  return parsed.name.toUpperCase()
}
```

---

### CLEAN-301 : Utiliser des objets `as const` plutôt que des enums

Les enums ont des comportements bizarres en TypeScript. Les objets const offrent la même valeur avec une meilleure inférence de types.

**Exemple** :

```typescript
// ❌ À éviter — enum TypeScript
enum OrderStatus {
  Pending = 'pending',
  Processing = 'processing',
  Shipped = 'shipped',
}

// ✅ Bon — objet const
const OrderStatus = {
  Pending: 'pending',
  Processing: 'processing',
  Shipped: 'shipped',
} as const

type OrderStatus = (typeof OrderStatus)[keyof typeof OrderStatus]
```

---

### CLEAN-302 : Laisser TypeScript inférer les types quand c'est évident

Ne pas annoter les types que TypeScript infère déjà correctement.

**Exemple** :

```typescript
// ❌ Mauvais — annotations redondantes
const name: string = 'John'
const count: number = 0
const isActive: boolean = true
const customers: Customer[] = getCustomers()

// ✅ Bon — TypeScript infère ces types
const name = 'John'
const count = 0
const isActive = true
const customers = getCustomers() // inféré depuis le type de retour
```

**Quand annoter** :

```typescript
// ✅ Annoter les signatures de fonctions (API publique)
function calculateDiscount(customer: Customer): number {}

// ✅ Annoter quand l'inférence est incorrecte ou peu claire
const config: AppConfig = {} // construction incrémentale
const id: number = Number(params.id) // clarifier la conversion
```

---

### CLEAN-303 : Utiliser les unions discriminées pour la gestion d'état

Modéliser les états exclusifs explicitement plutôt qu'avec des propriétés optionnelles.

**Exemple** :

```typescript
// ❌ Mauvais — combinaisons valides peu claires
interface ApiState {
  data?: Customer[]
  error?: string
  isLoading: boolean
}

// ✅ Bon — union discriminée
type ApiState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: Customer[] }
  | { status: 'error'; error: string }
```

---

### CLEAN-304 : Préférer `interface` pour les formes d'objets, `type` pour les unions/intersections

**Exemple** :

```typescript
// ✅ interface — forme d'objet (extensible)
interface Customer {
  id: number
  name: string
  email: string
}

// ✅ type — union, intersection ou calculé
type CustomerStatus = 'active' | 'inactive' | 'suspended'
type CustomerWithOrders = Customer & { orders: Order[] }
type CustomerKeys = keyof Customer
```

---

## Patterns de types

### CLEAN-305 : Utiliser `satisfies` pour valider sans élargir le type

**Exemple** :

```typescript
// ❌ Mauvais — perd les types littéraux
const routes: Record<string, string> = {
  home: '/',
  customers: '/customers',
}
// routes.home est `string`, pas `"/"`

// ✅ Bon — valide ET préserve les littéraux
const routes = {
  home: '/',
  customers: '/customers',
} satisfies Record<string, string>
// routes.home est `"/"`
```

---

### CLEAN-306 : Ne pas utiliser l'assertion non-null (`!`) sauf dans les tests

L'opérateur `!` dit à TypeScript « fais-moi confiance, ce n'est pas null » — mais c'est souvent faux.

**Exemple** :

```typescript
// ❌ Mauvais — crash à l'exécution si customer est undefined
const customer = customers.find((c) => c.id === id)!
console.log(customer.name)

// ✅ Bon — gérer le cas undefined
const customer = customers.find((c) => c.id === id)
if (!customer) {
  throw new HTTPException(404, { message: 'Customer not found' })
}
console.log(customer.name) // TypeScript sait que c'est défini ici
```

---

### CLEAN-307 : Utiliser `readonly` pour les données qui ne doivent pas changer

**Exemple** :

```typescript
// ❌ Mauvais — config mutable
interface Config {
  apiUrl: string
  timeout: number
}

// ✅ Bon — config immuable
interface Config {
  readonly apiUrl: string
  readonly timeout: number
}

// Pour les tableaux
function processItems(items: readonly Customer[]) {
  // items.push() → erreur TypeScript
}
```

---

### CLEAN-308 : Éviter les assertions de type (`as`) — rétrécir à la place

Les assertions de type contournent le compilateur. Préférer les type guards ou le rétrécissement.

**Exemple** :

```typescript
// ❌ Mauvais — assertion non sûre
const customer = response.data as Customer

// ✅ Bon — validation à l'exécution
const customer = customerSchema.parse(response.data)

// ✅ Bon — type guard
function isCustomer(data: unknown): data is Customer {
  return typeof data === 'object' && data !== null && 'id' in data && 'name' in data
}
```

---

### CLEAN-309 : Éviter le point-virgule de garde en début de ligne (`;(`)

Un `;` placé **devant** une expression entre parenthèses sert parfois à éviter l’ambiguïté avec l’[insertion automatique de points-virgules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion) (ligne précédente + ligne qui commence par `(`). C’est difficile à lire et facile à oublier.

**Préférer** une variable intermédiaire typée, puis assigner avec l’indexation habituelle.

**Exemple** :

```typescript
// ❌ À éviter — « defensive semicolon »
;(docs as Record<DocKey, SomeDoc>)[key] = merged

// ✅ Bon — alias typé réutilisable dans la portée
const docsByKey = docs as Record<DocKey, SomeDoc>
docsByKey[key] = merged
```

---

## Voir aussi

- [Nommage](./naming.md) — Conventions de nommage TypeScript
- [Architecture : Typing](../architecture/typing.md) — Chaîne d'inférence de types complète
