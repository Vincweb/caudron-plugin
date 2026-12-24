# Architecture Frontend

Guide d'architecture frontend React/TypeScript.

## Structure des dossiers

```
src/
├── App.tsx                  # Providers (QueryClient, Router, mises à jour)
├── index.css                # Import Tailwind et styles
├── config/
│   ├── routes.ts            # Tous les chemins
│   └── navigation.ts        # La liste d'entrées : en-tête, menu, barre du bas, recherche
├── contexts/                # React Context providers
├── integrations/            # Câblage des paquets @vincweb/* (auth, crdt, mcp, pwa, ui)
├── routes/
│   └── index.tsx            # <Routes> + <Route>, gardes par layout
├── layouts/                 # Layouts de page (Header/Footer + Outlet)
├── pages/                   # 1 page = 1 route
│   └── auth/                # Pages d'authentification
├── components/              # Composants React réutilisables — UI pure
├── hooks/
│   ├── data/                # Hooks réseau (TanStack Query) — seuls à importer services/
│   └── utils/               # Hooks utilitaires sans réseau
├── services/                # Clients API (Hono RPC, fetch JWT, crypto)
├── locales/
│   └── fr-CA.ts             # Traductions (objet typé, import direct, pas de provider)
├── types/                   # Types frontend partagés (LIMITÉ — voir règles)
├── lib/                     # Fonctions pures UNIQUEMENT (parfois nommé `utils/`)
└── data/                    # Données statiques (JSON, constantes)
```

## Règles par dossier

### /components

**Rôle** : Composants React réutilisables à travers l'application.

**Règles** :
- Les composants PEUVENT utiliser `useContext` pour accéder aux contexts
- Les composants NE DOIVENT PAS faire d'appels réseau directement
- Les composants NE DOIVENT PAS importer depuis `services/` (utiliser hooks/contexts)
- Un composant = un fichier avec export nommé

**Pourquoi** : Séparer la logique de rendu de la logique de données permet de tester les composants en isolation et de les réutiliser plus facilement.

```typescript
// Correct : utilisation de useContext
export const UserAvatar = () => {
  const { user } = useAuth()
  return <img src={user?.avatarUrl} alt={user?.name} />
}

// Incorrect : appel réseau direct
export const UserAvatar = () => {
  const [user, setUser] = useState()
  useEffect(() => {
    fetch('/api/user').then(...)  // NON!
  }, [])
  return <img src={user?.avatarUrl} />
}
```

---

### /contexts

**Rôle** : Gestion d'état global via React Context.

**Règles** :
- Les contexts NE DOIVENT PAS faire d'appels réseau
- Les contexts NE DOIVENT PAS utiliser d'autres hooks (sauf `useState`, `useCallback`, `useMemo`)
- Gestion d'état uniquement avec fonctions pour mettre à jour le state
- Toujours accéder aux contexts via un hook dédié

**Pourquoi** : Garder les contexts simples évite les dépendances circulaires et rend le flux de données prévisible. Les appels réseau appartiennent aux hooks ou services.

```typescript
// Correct : gestion d'état simple
interface ScopeContextValue {
  scope: Scope | null
  setScope: (scope: Scope | null) => void
}

export const ScopeContext = createContext<ScopeContextValue | null>(null)

export const ScopeProvider = ({ children }: { children: ReactNode }) => {
  const [scope, setScope] = useState<Scope | null>(null)

  return (
    <ScopeContext.Provider value={{ scope, setScope }}>
      {children}
    </ScopeContext.Provider>
  )
}

// Hook d'accès (toujours requis)
export const useScope = () => {
  const context = useContext(ScopeContext)
  if (!context) throw new Error('useScope must be used within ScopeProvider')
  return context
}
```

---

### /hooks

**Rôle** : Custom hooks pour la logique réutilisable.

**Organisation** :

- **`/hooks/data/`** : Hooks qui font des appels réseau (TanStack Query, auth)
- **`/hooks/utils/`** : Hooks utilitaires sans réseau (localStorage, scroll, swipe)

**Règles** :

- Garder la complexité minimale
- Pour les données : utiliser TanStack Query avec ses options de filtrage (`select`)
- **Privilégier les états TanStack Query** (`isPending`, `isError`, `isSuccess`, `error`) plutôt que `useState` pour le loading/erreurs
- PAS d'interactions UI/UX dans les hooks (toasts, modals, redirections)
- Laisser les pages gérer les feedbacks utilisateur et la navigation
- Laisser les pages gérer leur propre état local
- Préfixer avec `use`

**Pourquoi** : Les hooks gèrent la logique et les données, les pages orchestrent l'UI/UX. Cette séparation rend les hooks testables en isolation et réutilisables dans différents contextes.

```typescript
// Correct : hook avec TanStack Query et filtrage via select
export const useResources = (filter?: string) => {
  return useQuery({
    queryKey: ['resources', filter],
    queryFn: () => honoClient.resources.$get(),
    select: (data) => filter
      ? data.filter(r => r.name.includes(filter))
      : data,
  })
}

// Incorrect : redirection dans le hook
export const useResources = () => {
  const navigate = useNavigate()
  const query = useQuery({...})
  useEffect(() => {
    if (query.error) navigate('/error')  // NON! Redirection dans la page
  }, [query.error])
  return query
}

// Correct : exposer isPending de la mutation TanStack Query
export const useAuth = () => {
  const signOutMutation = useMutation({ mutationFn: ... })
  return {
    signOut: () => signOutMutation.mutateAsync(),
    isSigningOut: signOutMutation.isPending,  // État TanStack Query
  }
}

// Incorrect : gérer le loading avec useState
export const useAuth = () => {
  const [isSigningOut, setIsSigningOut] = useState(false)  // NON!
  const signOut = async () => {
    setIsSigningOut(true)
    await signOutMutation.mutateAsync()
    setIsSigningOut(false)
  }
  return { signOut, isSigningOut }
}
```

---

### /services

**Rôle** : Clients API et services d'infrastructure.

**Règles** :
- **SEULS les hooks/data/ peuvent importer des services**
- Les composants et pages NE DOIVENT PAS importer de services directement
- Services DOIVENT être isolés du reste de l'application
- Pas de dépendances vers components, hooks ou contexts
- **OBLIGATOIRE** : Utiliser le client Hono RPC typé (pas de types génériques manuels)

⚠️ **Deux échappatoires à connaître — elles font passer l'audit tout en violant la règle :**

- **Le re-export dans un hook.** Un `export { isStatementFile }` en tête d'un hook de données, pour qu'un composant l'atteigne « légalement », déplace l'import sans rien découpler : le composant appelle toujours le service, par un alias. Le grep sur `services/` ne le voit plus, et la frontière est percée sans trace.
- **Le helper pur rangé dans `services/` par voisinage.** Une fonction dont un composant a besoin — décider d'une icône, composer une clé, normaliser une chaîne — atterrit dans `services/` parce que c'est là que vivent ses voisins thématiques. Elle y est mal rangée, et chaque composant qui en a besoin devient une violation. Sa place est `lib/`.

Les imports **de type seuls** (`import type`) restent admissibles : ils disparaissent à la compilation et ne créent aucun couplage à l'exécution. Les distinguer dans l'audit — sinon le compte est faux et l'urgence mal placée.

**Pourquoi** : L'isolation des services permet de les remplacer facilement et évite le couplage. Le client Hono RPC typé garantit l'inférence automatique des types depuis le backend.

```typescript
// api.ts — Client Hono RPC typé (CORRECT)
import { hc } from 'hono/client'
import type { AppType } from '../../netlify/functions/api'

export const honoClient = hc<AppType>('/api', { fetch: fetchWithAuth })

// Les types sont inférés automatiquement depuis le backend
const res = await honoClient.resources.$get()
const resources = await res.json()  // Type inféré!
```

```typescript
// INCORRECT : types génériques manuels (perte d'inférence)
const apiClient = {
  get: async <T>(path: string): Promise<T> => { ... }  // NON!
}
const resources = await apiClient.get<Resource[]>(...)  // Type manuel = dette
```

---

### /layouts

**Rôle** : Structure globale des pages (header, footer, outlet).

**Règles** :
- **INTERDIT** : Props en entrée — utiliser les hooks/contexts pour les données
- Garder la complexité minimale
- Gérer uniquement la structure, pas la logique métier
- Utiliser `<Outlet />` pour rendre les pages enfants (React Router)

**Pourquoi** : Les layouts doivent être stables et prévisibles. Les props créent du couplage avec les routes parentes.

```typescript
// CORRECT : layout sans props, utilise les hooks/contexts
export const MainLayout = () => {
  const { user } = useAuth()

  return (
    <div className="flex min-h-screen flex-col">
      <Header user={user} />
      <main className="flex-1 p-6">
        <Outlet />
      </main>
      <Footer />
    </div>
  )
}

// INCORRECT : layout avec props
export const MainLayout = ({ showSidebar }: { showSidebar: boolean }) => {
  // NON! La logique conditionnelle devrait être dans le layout via hooks/contexts
}
```

---

### /pages

**Rôle** : Composants de page correspondant aux routes.

**Règles** :
- **Une page = une route** (relation 1:1 stricte)
- **INTERDIT** : Réutiliser un composant de page pour plusieurs routes
- **INTERDIT** : Importer des services directement (utiliser hooks/contexts)
- Les pages gèrent leur état local (filtres, formulaires, etc.)
- Les pages orchestrent les hooks de données

**Pourquoi** : Une page par route garantit la clarté du code et facilite la maintenance.

```typescript
// CORRECT : une page par route
// routes: /properties -> PropertiesPage
// routes: /property/:id -> PropertyPage

export const PropertiesPage = () => {
  const [filter, setFilter] = useState('')
  const { data: resources, isLoading } = useResources()

  if (isLoading) return <Spinner />

  return (
    <div>
      <SearchInput value={filter} onChange={setFilter} />
      <ResourcesList resources={resources} />
    </div>
  )
}
```

---

### /routes

**Rôle** : Configuration du routing React Router.

**Règles** :
- Définir toutes les routes au même endroit (`routes/index.tsx`)
- Appliquer les guards d'authentification via layouts
- Chaque route doit pointer vers un composant de page unique
- Un chemin ne s'écrit jamais en dur : il vient de `config/routes.ts`

```typescript
export const AppRoutes = () => (
  <Routes>
    <Route element={<MainLayout />}>
      <Route path={routes.home} element={<HomePage />} />
      <Route path={routes.settings} element={<SettingsPage />} />
    </Route>
    <Route element={<AuthLayout />}>
      <Route path={routes.login} element={<LoginPage />} />
    </Route>
  </Routes>
)
```

---

### /locales

**Rôle** : Traductions (objet typé, import direct).

**Règles** :
- Traductions fortement typées (pas de clés string)
- Toujours utiliser `t.section.key`, jamais de strings hardcodées
- Import direct de l'objet, pas de provider i18n

```typescript
// locales/fr-CA.ts
export const t = {
  common: {
    save: 'Enregistrer',
    cancel: 'Annuler',
  },
  resources: {
    title: 'Mes ressources',
    addNew: 'Ajouter une ressource',
  },
} as const

// Utilisation
import { t } from '../locales/fr-CA'
<button>{t.common.save}</button>
```

---

### /types

**Rôle** : Types TypeScript spécifiques au frontend.

**Règles STRICTES** :
- **INTERDIT** : Dupliquer manuellement les types de la base de données
- **AUTORISÉ** : Types de formulaires (`*FormData`)
- **AUTORISÉ** : Types de props de composants
- **AUTORISÉ** : Types d'état local de l'application

**Pourquoi** : Les types des données doivent être inférés depuis le backend via le client Hono RPC. La duplication manuelle crée de la dette technique.

```typescript
// INCORRECT : duplication manuelle des types DB
export interface Resource {
  id: string
  name: string
  // ... duplication = dette technique!
}

// CORRECT : types de formulaires (paramètres d'entrée)
export interface ResourceFormData {
  name: string
  description: string
}

// CORRECT : types d'état local
export type ResourceStatus = 'draft' | 'active' | 'archived'
```

---

### /integrations

**Rôle** : Brancher les paquets `@vincweb/*` sur l'app.

**Règles** :
- Une couche fine : configuration, formes des documents, providers. Aucune règle du domaine
- Pas de fichier qui se contente de réexporter un paquet : importer directement depuis le paquet
- Ce qui existe dans un paquet ne se réécrit pas ici. Un correctif se fait dans le paquet

---

### /lib

**Rôle** : Fonctions utilitaires pures — **et le seul dossier hors `hooks/data/` où un composant a le droit de puiser**.

**Règles** :
- Fonctions pures, testables, sans side effects
- Éviter d'en créer trop — privilégier les packages de la communauté

**Le discriminant `lib/` ou `services/`** — c'est lui qui manque le plus souvent, et son absence produit des dizaines de violations de la règle d'import :

> Ce dont dépend **le rendu d'une ligne** va dans `lib/`. Ce qui applique une **règle du domaine** va dans `services/`, et son résultat parvient au composant par un champ que le hook a calculé.

`canPreview(filename, mime)` décide d'une icône : `lib/`. `expectedValue(opportunity)` applique une règle commerciale : `services/`, et le hook expose la liste enrichie (`{ ...opportunity, expectedValue }`) plutôt que la fonction. La différence n'est pas la pureté — les deux sont pures — mais **qui doit connaître la règle**.

⚠️ **Enrichir plutôt qu'exposer, mais sans mélanger stocké et calculé.** Le champ ajouté par le hook ne doit jamais repartir en écriture : un `update(id, { ...entry })` persisterait le calcul dans la base. Un type dérivé nommé (`OpportunityEntry extends Opportunity`) rend la distinction lisible.

---

## Patterns importants

### Accès aux données

```
Page → Hook (TanStack Query) → honoClient (types inférés) → API Backend
```

### Gestion d'état

- **État local** : `useState` dans la page
- **État global** : Context (auth, theme)
- **État serveur** : TanStack Query (cache, synchronisation)

⚠️ Dans une app dont les données vivent dans des documents Automerge, l'état du coffre n'est pas de l'état serveur : il se lit par `useDocument`, et ses pièges sont décrits dans [Données du coffre](./vault-data.md).

### Chaîne d'import

```
components/  →  hooks/data/  →  services/  →  API (Hono RPC)
     |               |
     ↓               ↓
hooks/utils/     contexts/
```

---

**Navigation** : [Index](./README.md) | [Données du coffre](./vault-data.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Tests](./tests.md) | [Outils](./tools.md)
