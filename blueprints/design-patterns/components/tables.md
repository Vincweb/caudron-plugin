# Tableaux

Composants et règles pour les tableaux de données et listes.

---

## Composants

```tsx
// Composants du projet
import {
  Table,
  TableHeader,
  TableBody,
  TableRow,
  TableHead,
  TableCell,
} from '@/components/ui';
```

---

## Cas d'usage

### Quand utiliser un tableau

| Scénario | Pourquoi |
|----------|----------|
| Afficher des données structurées | Colonnes claires |
| Comparer des éléments | Alignement des données |
| Actions par ligne | Actions contextuelles |
| Tri et filtrage | Manipulation des données |

### Quand utiliser une liste (vs tableau)

| Scénario | Format |
|----------|--------|
| Données tabulaires avec colonnes | Tableau |
| Cartes avec images/médias | Liste de cartes |
| Timeline d'événements | Liste verticale |
| Options de sélection | Liste simple |

---

## Bonnes pratiques

### Gérer tous les états

Chaque tableau **doit gérer** : chargement, erreur, vide, succès.

```tsx
function TenantsTable() {
  const { data, isLoading, isError, refetch } = useTenants();

  if (isLoading) {
    return (
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>Nom</TableHead>
            <TableHead>Courriel</TableHead>
            <TableHead>Statut</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          {Array.from({ length: 5 }).map((_, i) => (
            <TableRow key={i}>
              <TableCell><Skeleton className="h-4 w-24" /></TableCell>
              <TableCell><Skeleton className="h-4 w-32" /></TableCell>
              <TableCell><Skeleton className="h-4 w-20" /></TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    );
  }

  if (isError) {
    return (
      <div className="flex flex-col items-center py-12">
        <AlertCircle className="h-12 w-12 text-red-500 mb-4" />
        <p className="text-gray-600 mb-4">Impossible de charger les données</p>
        <Button onClick={() => refetch()}>Réessayer</Button>
      </div>
    );
  }

  if (!data?.length) {
    return (
      <div className="flex flex-col items-center py-12">
        <UsersIcon className="h-12 w-12 text-gray-400 mb-4" />
        <p className="text-gray-600 mb-4">Aucun locataire</p>
        <Button onClick={() => navigate('/tenants/new')}>Ajouter un locataire</Button>
      </div>
    );
  }

  return (
    <Table>
      {/* ... */}
    </Table>
  );
}
```

### Actions par ligne

- **Placement :** Colonne la plus à droite
- **1-2 actions :** Boutons icônes visibles
- **3+ actions :** Menu déroulant
- **Actions destructives :** Toujours dans un dropdown, jamais directement visibles

```tsx
// 1-2 actions : boutons visibles
<div className="flex justify-end gap-2">
  <Button variant="ghost" size="icon-sm" aria-label="Voir">
    <Eye className="h-4 w-4" />
  </Button>
  <Button variant="ghost" size="icon-sm" aria-label="Modifier">
    <Pencil className="h-4 w-4" />
  </Button>
</div>

// 3+ actions : dropdown
<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="ghost" size="sm">
      <MoreHorizontal className="h-4 w-4" />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end">
    <DropdownMenuItem>Voir</DropdownMenuItem>
    <DropdownMenuItem>Modifier</DropdownMenuItem>
    <DropdownMenuSeparator />
    <DropdownMenuItem className="text-red-600">Supprimer</DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

### Pagination synchronisée avec l'URL

La pagination **doit** être synchronisée avec l'URL pour permettre le partage et les favoris.

```tsx
function PaginatedTable() {
  const [searchParams, setSearchParams] = useSearchParams();

  const page = Number(searchParams.get('page')) || 1;
  const pageSize = 25;

  const { data } = useLeases({ page, pageSize });

  const setPage = (newPage: number) => {
    setSearchParams((prev) => {
      prev.set('page', String(newPage));
      return prev;
    });
  };

  // Retourner à la page 1 quand les filtres changent
  const setFilter = (key: string, value: string) => {
    setSearchParams((prev) => {
      prev.set(key, value);
      prev.set('page', '1'); // Réinitialiser la pagination
      return prev;
    });
  };

  return (
    <div>
      <Table>{/* ... */}</Table>
      <div className="flex items-center justify-between">
        <p className="text-sm text-gray-600">
          {/* Toujours afficher le comptage */}
          Affichage de {startItem} à {endItem} sur {data?.total || 0}
        </p>
        <div className="flex gap-2">
          <Button onClick={() => setPage(page - 1)} disabled={page <= 1}>
            Précédent
          </Button>
          <Button onClick={() => setPage(page + 1)} disabled={page >= totalPages}>
            Suivant
          </Button>
        </div>
      </div>
    </div>
  );
}
```

### Actions groupées

- Checkbox dans la colonne la plus à gauche
- Afficher le nombre d'éléments sélectionnés
- Confirmation obligatoire pour actions destructives

```tsx
{selectedIds.size > 0 && (
  <div className="flex items-center justify-between bg-blue-50 p-3 rounded-lg">
    <span className="text-sm font-medium">
      {selectedIds.size} élément{selectedIds.size > 1 ? 's' : ''} sélectionné{selectedIds.size > 1 ? 's' : ''}
    </span>
    <div className="flex gap-2">
      <Button variant="outline" size="sm" onClick={() => setSelectedIds(new Set())}>
        Tout désélectionner
      </Button>
      <Button variant="destructive" size="sm" onClick={() => setShowDeleteConfirm(true)}>
        Supprimer
      </Button>
    </div>
  </div>
)}
```

---

## Hiérarchie d'information

### Ordre des colonnes

1. **Identifiant/Nom** (gauche) - Ce qui identifie la ligne
2. **Information principale** - Données les plus importantes
3. **Information secondaire** - Détails additionnels
4. **Statut** - État actuel
5. **Actions** (droite) - Boutons d'action

### Colonnes requises

| Élément | Requis |
|---------|--------|
| En-têtes de colonnes | Oui, labels clairs |
| Actions par ligne | Selon besoin |
| État vide | Oui |
| État de chargement | Oui |
| État d'erreur | Oui |

### Colonnes recommandées

| Élément | Quand |
|---------|-------|
| Recherche/Filtres | > 10 éléments possibles |
| Pagination | > 25 éléments possibles |
| Tri | Quand l'utilisateur doit trouver un élément spécifique |
| Actions groupées | Quand l'utilisateur doit agir sur plusieurs éléments |
| Comptage total | Toujours afficher "X sur Y" |

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Pas d'état de chargement | Tableau vide pendant le chargement | Lignes skeleton |
| Pas d'état vide | Tableau confus sans données | Message + CTA |
| Supprimer d'un simple clic | Risque de suppression accidentelle | Appui maintenu, ou menu + confirmation |
| Actions à gauche | Incohérent avec les conventions | Actions à droite |
| Pagination locale (useState) | Non partageable, perdu au rafraîchissement | Sync avec URL |
| Filtres sans reset de pagination | Résultats incohérents | Retour à la page 1 |

### Exemples d'erreurs

```tsx
// Ne jamais faire : juste les données
function LeasesTable() {
  const { data } = useLeases();
  return (
    <Table>
      <TableBody>
        {data?.map((lease) => (
          <TableRow key={lease.id}>{/* ... */}</TableRow>
        ))}
      </TableBody>
    </Table>
  );
  // Pas de chargement, pas d'erreur, pas d'état vide
}
```

---

## Directives additionnelles

### Filtres selon le volume

| Volume | Filtres recommandés |
|--------|---------------------|
| < 10 éléments | Pas de filtre nécessaire |
| 10-50 éléments | Recherche uniquement |
| 50-200 éléments | Recherche + filtres clés |
| > 200 éléments | Recherche + filtres multiples + filtres sauvegardés |

### Colonnes triables

**Triable :**
- Nom/Titre (alphabétique)
- Date (chronologique)
- Nombre (numérique)
- Statut (par importance)

**Non triable :**
- Colonne actions
- Checkboxes
- Miniatures

### Comportement responsive (< 768px)

1. Pas de défilement horizontal : une colonne hors de l'écran n'existe pas pour qui ne la cherche pas
2. Colonnes moins importantes cachées, ou ligne transformée en carte (nom d'abord, état dessous, montant à droite)
3. Filtres empilés verticalement

### Performance

- **Virtualiser** si > 100 lignes visibles
- **Paginer** plutôt que scroll infini
- **Debounce** la recherche (300ms)
- **Cacher** les pages pour la navigation arrière
- **Prefetch** la page suivante au survol

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
