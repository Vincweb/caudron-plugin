# Cartes

Composants et règles pour les cartes.

---

## Composants

```tsx
// Composants du projet
import { Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter } from '@/components/ui';
```

---

## Cas d'usage

### Quand utiliser une carte

| Scénario | Pourquoi |
|----------|----------|
| Grouper du contenu lié | Séparation visuelle claire |
| Afficher un résumé | Aperçu avant détail |
| Liste d'éléments riches | Plus visuel qu'un tableau |
| Widgets de tableau de bord | Sections distinctes |

### Quand NE PAS utiliser

| Scénario | Alternative |
|----------|-------------|
| Données tabulaires comparables | Tableau |
| Contenu pleine page | Section simple |
| Élément unique | Pas besoin de carte |
| Liste simple | Liste sans carte |

---

## Structure

```
┌─────────────────────────────────────┐
│ En-tête                    [Actions]│  ← Optionnel
├─────────────────────────────────────┤
│                                     │
│ Contenu                             │  ← Principal
│                                     │
├─────────────────────────────────────┤
│ Pied                                │  ← Optionnel
└─────────────────────────────────────┘
```

### Éléments

| Élément | Contenu | Requis |
|---------|---------|--------|
| **En-tête** | Titre, description, actions | Non |
| **Contenu** | Contenu principal | Oui |
| **Pied** | Actions, métadonnées | Non |

---

## Hiérarchie d'information

### Dans l'en-tête

1. **Titre** - Ce que représente la carte
2. **Description** - Contexte additionnel (optionnel)
3. **Actions** - Menu ou boutons (à droite)

### Dans le contenu

- Information principale d'abord
- Détails secondaires ensuite
- Espacement cohérent `space-y-4`

### Dans le pied

- Actions primaires à droite
- Métadonnées à gauche (date, auteur...)

---

## Variantes

### Carte simple

```tsx
<Card>
  <CardHeader>
    <CardTitle>Titre</CardTitle>
    <CardDescription>Description optionnelle</CardDescription>
  </CardHeader>
  <CardContent>
    Contenu principal
  </CardContent>
</Card>
```

### Carte avec actions

```tsx
<Card>
  <CardHeader className="flex flex-row items-center justify-between">
    <div>
      <CardTitle>123 rue Principale</CardTitle>
      <CardDescription>Créé le 12 janvier 2024</CardDescription>
    </div>
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="ghost" size="icon">
          <MoreVertical className="h-4 w-4" />
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent>
        <DropdownMenuItem>Modifier</DropdownMenuItem>
        <DropdownMenuItem>Dupliquer</DropdownMenuItem>
        <DropdownMenuItem className="text-red-600">Supprimer</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  </CardHeader>
  <CardContent>
    {/* Contenu */}
  </CardContent>
</Card>
```

### Carte cliquable

```tsx
<Card
  className="cursor-pointer hover:shadow-md transition-shadow"
  onClick={() => navigate(`/properties/${id}`)}
>
  <CardHeader>
    <CardTitle>123 rue Principale</CardTitle>
  </CardHeader>
  <CardContent>
    {/* Contenu */}
  </CardContent>
</Card>
```

### Carte avec pied

```tsx
<Card>
  <CardHeader>
    <CardTitle>Locataire</CardTitle>
  </CardHeader>
  <CardContent>
    {/* Info locataire */}
  </CardContent>
  <CardFooter className="flex justify-between">
    <span className="text-sm text-gray-500">Membre depuis 2023</span>
    <Button variant="secondary">Voir le profil</Button>
  </CardFooter>
</Card>
```

---

## Grille de cartes

### Layout responsive

```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {properties.map(property => (
    <Card key={property.id}>
      {/* ... */}
    </Card>
  ))}
</div>
```

### Règles de grille

| Écran | Colonnes |
|-------|----------|
| Mobile | 1 |
| Tablette | 2 |
| Desktop | 3-4 |

---

## États

### État de chargement

```tsx
<Card>
  <CardHeader>
    <Skeleton className="h-6 w-1/3" />
    <Skeleton className="h-4 w-1/2" />
  </CardHeader>
  <CardContent>
    <Skeleton className="h-20 w-full" />
  </CardContent>
</Card>
```

### État vide (dans une grille)

Voir [États vides](../patterns/empty-states.md)

---

## Style

### Dimensions

| Propriété | Valeur |
|-----------|--------|
| Padding interne | `p-6` (24px) |
| Rayon de bordure | `rounded-lg` |
| Bordure | `border border-gray-200` |
| Ombre | `shadow-sm` |
| Écart entre cartes | `gap-6` (24px) |

### Survol (si cliquable)

```tsx
className="hover:shadow-md transition-shadow cursor-pointer"
```

---

## Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Carte pour un seul élément | Section simple |
| Trop de contenu dans une carte | Limiter, lien vers détail |
| Actions cachées sans indicateur | Menu visible (⋮) |
| Cartes de tailles très différentes | Hauteur cohérente dans une grille |
| Carte sans padding | Padding `p-6` |

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Badges](./badges.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
