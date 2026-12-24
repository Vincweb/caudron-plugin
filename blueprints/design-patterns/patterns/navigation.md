# Navigation

Patterns pour la navigation et le routage.

---

## Cas d'usage

### Hiérarchie de navigation

```
Header (Global)
├── Logo (lien vers accueil)
├── Navigation principale (sections de haut niveau)
└── Menu utilisateur (profil, paramètres, déconnexion)

Sidebar (Section)
├── Navigation de section
└── Sous-sections

Page
├── Fil d'Ariane (contexte de localisation)
├── Onglets (sous-pages dans le même contexte)
└── Contenu
```

### Structure des URL

| Pattern | Usage |
|---------|-------|
| `/items` | Page de liste |
| `/items/new` | Page de création |
| `/items/:id` | Page de détail |
| `/items/:id/edit` | Page de modification |
| `/items/:id/details` | Sous-page |
| `/settings/general` | Page d'onglet |

### Paramètres d'URL

| Paramètre | Usage |
|-----------|-------|
| `?page=2` | Pagination |
| `?search=jean` | Terme de recherche |
| `?status=active` | Valeur de filtre |
| `?sort=name` | Colonne de tri |
| `?order=desc` | Direction du tri |

---

## Hiérarchie d'information

### Quand afficher le fil d'Ariane

| Profondeur de page | URL exemple | Fil d'Ariane |
|--------------------|-------------|--------------|
| Niveau 1 | `/items` | Non |
| Niveau 2 | `/items/123` | Oui |
| Niveau 3+ | `/items/123/edit` | Oui |

### Navigation retour

| Page actuelle | Retour vers |
|---------------|-------------|
| Détail d'un élément | Liste des éléments |
| Modification d'un élément | Détail de l'élément |
| Formulaire de création | Page de liste |
| Modale | Fermer la modale (pas de navigation) |

---

## Bonnes pratiques

### React Router Link

**Toujours** utiliser `Link` ou `NavLink` pour la navigation interne :

```tsx
import { Link, NavLink } from 'react-router-dom';

// Navigation de base
<Link to="/items">Éléments</Link>

// NavLink avec style actif
<NavLink
  to="/dashboard"
  className={({ isActive }) => isActive ? 'nav-link active' : 'nav-link'}
>
  Tableau de bord
</NavLink>

// Navigation programmatique
const navigate = useNavigate();
const handleClick = () => navigate(`/items/${itemId}`);
```

### Synchroniser l'URL avec les filtres/pagination

```tsx
function ItemListPage() {
  const [searchParams, setSearchParams] = useSearchParams();

  const page = Number(searchParams.get('page')) || 1;
  const search = searchParams.get('search') || '';
  const status = searchParams.get('status') || 'all';

  const { data } = useQuery({
    queryKey: ['items', { page, search, status }],
    queryFn: () => fetchItems({ page, search, status }),
  });

  const handleSearchChange = (value: string) => {
    setSearchParams(prev => {
      if (value) prev.set('search', value);
      else prev.delete('search');
      prev.set('page', '1'); // Réinitialiser la pagination
      return prev;
    });
  };

  return (
    <div>
      <SearchInput value={search} onChange={handleSearchChange} />
      <ItemTable items={data?.items} />
      <Pagination currentPage={page} />
    </div>
  );
}
```

### Fil d'Ariane

```tsx
function ItemDetailPage() {
  const { itemId } = useParams();
  const { data: item } = useItem(itemId);

  return (
    <div>
      <Breadcrumb>
        <BreadcrumbItem>
          <BreadcrumbLink as={Link} to="/items">
            Éléments
          </BreadcrumbLink>
        </BreadcrumbItem>
        <BreadcrumbItem isCurrentPage>
          <span>{item?.name || 'Chargement...'}</span>
        </BreadcrumbItem>
      </Breadcrumb>

      <h1>{item?.name}</h1>
    </div>
  );
}
```

### Onglets basés sur l'URL

```tsx
function ItemDetailLayout() {
  const { itemId } = useParams();

  return (
    <div>
      <h1>Détails de l'élément</h1>

      <Tabs>
        <TabsList>
          <TabsTrigger asChild>
            <NavLink to={`/items/${itemId}/profile`}>Profil</NavLink>
          </TabsTrigger>
          <TabsTrigger asChild>
            <NavLink to={`/items/${itemId}/history`}>Historique</NavLink>
          </TabsTrigger>
          <TabsTrigger asChild>
            <NavLink to={`/items/${itemId}/settings`}>Paramètres</NavLink>
          </TabsTrigger>
        </TabsList>
      </Tabs>

      <Outlet /> {/* Route imbriquée */}
    </div>
  );
}
```

### Avertissement modifications non sauvegardées

```tsx
import { useBlocker } from 'react-router-dom';

function ItemEditForm() {
  const [isDirty, setIsDirty] = useState(false);

  const blocker = useBlocker(
    ({ currentLocation, nextLocation }) =>
      isDirty && currentLocation.pathname !== nextLocation.pathname
  );

  return (
    <>
      <form>{/* ... */}</form>

      <Dialog open={blocker.state === 'blocked'}>
        <DialogContent>
          <DialogTitle>Modifications non sauvegardées</DialogTitle>
          <p>Voulez-vous vraiment quitter ?</p>
          <DialogFooter>
            <Button variant="secondary" onClick={() => blocker.reset?.()}>
              Rester
            </Button>
            <Button variant="destructive" onClick={() => blocker.proceed?.()}>
              Quitter sans sauvegarder
            </Button>
          </DialogFooter>
        </DialogContent>
      </Dialog>
    </>
  );
}
```

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| `<a href="/items">` | Rechargement complet de page | `<Link to="/items">` |
| `window.location.href` | Rechargement complet de page | `useNavigate()` |
| useState pour filtres/pagination | Non partageable, perdu au refresh | useSearchParams |
| Onglets en state local | Non bookmarkable | Routes avec NavLink |
| Barre d'onglets qui défile de côté | Les derniers onglets sont invisibles | Libellé court et icône, ou repli dans un menu |
| Liste d'entrées recopiée (en-tête, menu, barre) | Une page ajoutée manque quelque part | Une seule liste, `config/navigation.ts` |
| Pas de fil d'Ariane au niveau 2+ | Perte de contexte | Fil d'Ariane obligatoire |
| Page actuelle comme lien | Confus | Texte, pas lien |
| Pas de vérification isDirty | Perte de données | useBlocker |
| Filtres sans reset de pagination | Résultats incohérents | Reset à la page 1 |

### Exemples d'erreurs

```tsx
// Ne pas faire : balise anchor
<a href="/items">Éléments</a>

// Ne pas faire : window.location
const handleClick = () => {
  window.location.href = `/items/${itemId}`;
};

// Ne pas faire : state local pour filtres
function ItemListPage() {
  const [page, setPage] = useState(1);
  const [search, setSearch] = useState('');
  // URL ne change jamais, non partageable
}

// Ne pas faire : onglets en state local
function ItemDetail() {
  const [activeTab, setActiveTab] = useState('profile');
  // URL ne change pas, retour/avant ne fonctionne pas
}
```

---

## Navigation mobile

Une app installée sur l'écran d'accueil a sa barre du bas ([App installée](./installed-app.md)). Dans le navigateur, le menu reste en haut :

1. **Cachée par défaut** sur mobile
2. **Icône hamburger** pour ouvrir
3. **Overlay plein écran** quand ouvert
4. **Fermer à la navigation** après sélection
5. **Fermer au clic extérieur**

---

## Accessibilité

1. **Lien "Aller au contenu"** comme premier élément focusable
2. **Landmarks** - Utiliser les rôles nav, main, header
3. **Indication de page actuelle** - `aria-current="page"`
4. **Gestion du focus** - Focus sur le contenu principal après navigation
5. **Navigation au clavier** - Tous les éléments de nav focusables

---

## Sidebar

### Règles

1. **Max 7-8 éléments** de haut niveau
2. **Max 2 niveaux** de profondeur
3. **Icônes cohérentes** pour les éléments de haut niveau
4. **Repliable** sur mobile (hamburger)
5. **Mémoriser l'état replié** selon préférence utilisateur

---

## Voir aussi

[README](../README.md) | [Layouts](./layouts.md) | [Formulaires](./forms.md) | [États de chargement](./loading-states.md) | [Gestion des erreurs](./error-handling.md) | [États vides](./empty-states.md) | [Actions courantes](./common-actions.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
