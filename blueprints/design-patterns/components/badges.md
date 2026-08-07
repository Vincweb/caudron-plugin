# Badges et tags

Composants et règles pour les badges et tags.

---

## Composants

```tsx
// Composants du projet
import { Badge } from '@/components/ui';
```

---

## Cas d'usage

### Badge vs Tag

| Type | Usage | Interaction |
|------|-------|-------------|
| **Badge** | Statut, compteur, indicateur | Non interactif |
| **Tag** | Catégorie, étiquette, filtre | Peut être supprimable |

### Quand utiliser

| Scénario | Type |
|----------|------|
| Statut de bail | Badge |
| Nombre de notifications | Badge (compteur) |
| Type de logement | Tag |
| Filtre actif | Tag (supprimable) |
| Nouveau / Bêta | Badge |
| Rôle utilisateur | Badge |

---

## Variantes de couleur

### Couleurs sémantiques

| Couleur | Signification | Exemples |
|---------|---------------|----------|
| **Vert** | Succès, actif, valide | "Actif", "Payé", "Complète" |
| **Rouge** | Erreur, urgent, danger | "Erreur", "Expiré", "Urgent" |
| **Jaune** | Avertissement, en attente | "En attente", "À vérifier" |
| **Bleu** | Info, neutre, nouveau | "Nouveau", "Info", "En cours" |
| **Gris** | Inactif, brouillon, archivé | "Brouillon", "Archivé", "Inactif" |

### Correspondance des statuts courants

| Statut | Couleur | Variante |
|--------|---------|----------|
| Actif | Vert | `success` |
| Inactif | Gris | `secondary` |
| En attente | Jaune | `warning` |
| Erreur | Rouge | `destructive` |
| Nouveau | Bleu | `default` |
| Brouillon | Gris | `outline` |

---

## Structure

### Badge simple

```tsx
<Badge variant="success">Actif</Badge>
<Badge variant="destructive">Erreur</Badge>
<Badge variant="warning">En attente</Badge>
<Badge variant="secondary">Brouillon</Badge>
```

### Badge avec icône

```tsx
<Badge variant="success" className="gap-1">
  <CheckIcon className="h-3 w-3" />
  Valide
</Badge>
```

### Badge compteur

```tsx
<Badge variant="destructive" className="rounded-full px-2">
  5
</Badge>
```

### Tag supprimable

```tsx
<Badge variant="secondary" className="gap-1 pr-1">
  Catégorie
  <button
    onClick={onRemove}
    className="hover:bg-gray-300 rounded-full p-0.5"
  >
    <XIcon className="h-3 w-3" />
  </button>
</Badge>
```

---

## Placement

### Dans un tableau

```tsx
<TableCell>
  <Badge variant="success">Actif</Badge>
</TableCell>
```

### À côté d'un titre

```tsx
<div className="flex items-center gap-2">
  <h1 className="text-2xl font-bold">Locataire</h1>
  <Badge variant="default">Propriétaire</Badge>
</div>
```

### Liste de tags

```tsx
<div className="flex flex-wrap gap-2">
  <Badge variant="secondary">4 1/2</Badge>
  <Badge variant="secondary">Meublé</Badge>
  <Badge variant="secondary">Stationnement</Badge>
</div>
```

### Compteur sur icône

```tsx
<div className="relative">
  <BellIcon className="h-6 w-6" />
  <Badge
    variant="destructive"
    className="absolute -top-2 -right-2 h-5 w-5 rounded-full p-0 flex items-center justify-center text-xs"
  >
    3
  </Badge>
</div>
```

---

## Règles de design

### Tailles

| Contexte | Taille |
|----------|--------|
| Dans un tableau | Petit (`text-xs px-2 py-0.5`) |
| Autonome | Défaut (`text-sm px-2.5 py-0.5`) |
| Compteur sur icône | Mini (`text-xs h-5 w-5 rounded-full`) |

### Cohérence des couleurs

**Règle fondamentale** : Une couleur = une signification dans toute l'application

```
Vert   = Positif (succès, actif, valide)
Rouge  = Négatif (erreur, urgent, expiré)
Jaune  = Avertissement (en attente, à vérifier)
Bleu   = Informatif (nouveau, en cours)
Gris   = Neutre (inactif, brouillon)
```

---

## Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Trop de badges sur un élément | Max 2-3 badges |
| Couleurs incohérentes | Même couleur = même signification |
| Badge trop long | Texte court (1-2 mots) |
| Badge sans signification claire | Label explicite |
| Rouge pour info neutre | Rouge = erreur/danger uniquement |
| Vert pour statut neutre | Vert = succès/positif uniquement |

---

## Exemples par contexte

### Statut de bail

```tsx
function LeaseStatusBadge({ status }) {
  const variants = {
    pending: { variant: 'warning', label: 'En attente' },
    active: { variant: 'success', label: 'Actif' },
    ending: { variant: 'warning', label: 'Fin proche' },
    expired: { variant: 'destructive', label: 'Expiré' },
    cancelled: { variant: 'secondary', label: 'Annulé' },
  };

  const { variant, label } = variants[status];
  return <Badge variant={variant}>{label}</Badge>;
}
```

### Rôle utilisateur

```tsx
function RoleBadge({ role }) {
  const variants = {
    owner: { variant: 'default', label: 'Propriétaire' },
    manager: { variant: 'secondary', label: 'Gestionnaire' },
    tenant: { variant: 'outline', label: 'Locataire' },
  };

  const { variant, label } = variants[role];
  return <Badge variant={variant}>{label}</Badge>;
}
```

### Filtres actifs

```tsx
function ActiveFilters({ filters, onRemove }) {
  return (
    <div className="flex flex-wrap gap-2">
      {filters.map(filter => (
        <Badge key={filter.id} variant="secondary" className="gap-1 pr-1">
          {filter.label}
          <button onClick={() => onRemove(filter.id)}>
            <XIcon className="h-3 w-3" />
          </button>
        </Badge>
      ))}
    </div>
  );
}
```

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
