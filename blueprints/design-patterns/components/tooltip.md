# Tooltip et Popover

Composants et règles pour les infobulles et popovers.

---

## Composants

```tsx
// Composants du projet
import { Tooltip, TooltipTrigger, TooltipContent, TooltipProvider } from '@/components/ui';
import { Popover, PopoverTrigger, PopoverContent } from '@/components/ui';
```

---

## Tooltip vs Popover

| Aspect | Tooltip | Popover |
|--------|---------|---------|
| **Déclencheur** | Survol / Focus | Clic |
| **Contenu** | Texte court | Contenu riche |
| **Interaction** | Non interactif | Interactif |
| **Durée** | Temporaire | Jusqu'à fermeture |
| **Usage** | Aide contextuelle | Actions, formulaires |

---

## Tooltip

### Cas d'usage

| Scénario | Exemple |
|----------|---------|
| Expliquer un bouton icône | Icône crayon → "Modifier" |
| Clarifier un terme | Texte abrégé → Texte complet |
| Afficher un raccourci clavier | "Sauvegarder (⌘S)" |
| Texte tronqué | Afficher le texte complet |

### Structure

```tsx
<TooltipProvider>
  <Tooltip>
    <TooltipTrigger asChild>
      <Button variant="ghost" size="icon">
        <PencilIcon className="h-4 w-4" />
      </Button>
    </TooltipTrigger>
    <TooltipContent>
      Modifier
    </TooltipContent>
  </Tooltip>
</TooltipProvider>
```

### Règles

| Règle | Application |
|-------|-------------|
| **Délai d'apparition** | 300-500ms (éviter le flash) |
| **Position** | Haut par défaut, s'adapte |
| **Longueur** | 1-2 lignes max |
| **Contenu** | Texte uniquement |

### Placement

| Position | Quand utiliser |
|----------|----------------|
| `top` | Par défaut |
| `bottom` | Si pas d'espace en haut |
| `left` / `right` | Éléments au bord de l'écran |

```tsx
<TooltipContent side="top">Modifier</TooltipContent>
<TooltipContent side="bottom">Modifier</TooltipContent>
<TooltipContent side="left">Modifier</TooltipContent>
<TooltipContent side="right">Modifier</TooltipContent>
```

---

## Popover

### Cas d'usage

| Scénario | Exemple |
|----------|---------|
| Sélecteur (couleur, date, emoji) | Sélecteur de couleur |
| Menu contextuel riche | Info utilisateur au clic |
| Formulaire rapide | Ajout rapide sans modale |
| Contenu interactif | Liens, boutons dans le popover |

### Structure

```tsx
<Popover>
  <PopoverTrigger asChild>
    <Button variant="secondary">Options</Button>
  </PopoverTrigger>
  <PopoverContent>
    <div className="space-y-2">
      <h4 className="font-medium">Paramètres</h4>
      <p className="text-sm text-gray-500">
        Configurez vos préférences.
      </p>
      <Button size="sm">Appliquer</Button>
    </div>
  </PopoverContent>
</Popover>
```

### Règles

| Règle | Application |
|-------|-------------|
| **Déclencheur** | Clic uniquement |
| **Fermeture** | Clic extérieur, Échap |
| **Contenu** | Peut contenir des interactions |
| **Taille** | S'adapte au contenu, max 320px |

---

## Exemples

### Tooltip sur bouton icône

```tsx
<TooltipProvider>
  <div className="flex gap-2">
    <Tooltip>
      <TooltipTrigger asChild>
        <Button variant="ghost" size="icon" aria-label="Modifier">
          <PencilIcon className="h-4 w-4" />
        </Button>
      </TooltipTrigger>
      <TooltipContent>Modifier</TooltipContent>
    </Tooltip>

    <Tooltip>
      <TooltipTrigger asChild>
        <Button variant="ghost" size="icon" aria-label="Supprimer">
          <TrashIcon className="h-4 w-4" />
        </Button>
      </TooltipTrigger>
      <TooltipContent>Supprimer</TooltipContent>
    </Tooltip>
  </div>
</TooltipProvider>
```

### Tooltip avec raccourci

```tsx
<Tooltip>
  <TooltipTrigger asChild>
    <Button>Sauvegarder</Button>
  </TooltipTrigger>
  <TooltipContent>
    <span>Sauvegarder</span>
    <kbd className="ml-2 px-1 py-0.5 bg-gray-100 rounded text-xs">⌘S</kbd>
  </TooltipContent>
</Tooltip>
```

### Popover avec info utilisateur

```tsx
<Popover>
  <PopoverTrigger asChild>
    <Button variant="ghost" className="gap-2">
      <Avatar src={user.avatar} size="sm" />
      {user.name}
    </Button>
  </PopoverTrigger>
  <PopoverContent className="w-64">
    <div className="flex gap-3">
      <Avatar src={user.avatar} />
      <div>
        <p className="font-medium">{user.name}</p>
        <p className="text-sm text-gray-500">{user.email}</p>
      </div>
    </div>
    <div className="mt-4 pt-4 border-t space-y-2">
      <Button variant="secondary" size="sm" className="w-full">
        Voir le profil
      </Button>
      <Button variant="ghost" size="sm" className="w-full">
        Se déconnecter
      </Button>
    </div>
  </PopoverContent>
</Popover>
```

### Popover formulaire rapide

```tsx
<Popover>
  <PopoverTrigger asChild>
    <Button>Ajouter une note</Button>
  </PopoverTrigger>
  <PopoverContent className="w-80">
    <div className="space-y-4">
      <h4 className="font-medium">Nouvelle note</h4>
      <Textarea placeholder="Écrivez votre note..." />
      <div className="flex justify-end gap-2">
        <PopoverClose asChild>
          <Button variant="secondary" size="sm">Annuler</Button>
        </PopoverClose>
        <Button size="sm">Ajouter</Button>
      </div>
    </div>
  </PopoverContent>
</Popover>
```

---

## Anti-patterns

### Tooltip

| Ne pas faire | Faire |
|--------------|-------|
| Contenu interactif | Utiliser Popover |
| Texte très long | 1-2 lignes max |
| Tooltip sur mobile (pas de survol) | Alternative clic ou rien |
| Information critique | Afficher directement |
| Tooltip sur élément désactivé | Expliquer pourquoi désactivé |

### Popover

| Ne pas faire | Faire |
|--------------|-------|
| Popover trop grand | Utiliser Modale |
| Formulaire complexe | Utiliser Modale |
| Déclencheur au survol | Clic uniquement |
| Pas de moyen de fermer | Clic extérieur + Échap |

---

## Accessibilité

### Tooltip

| Règle | Implémentation |
|-------|----------------|
| Déclencheur focusable | Tooltip apparaît aussi au focus |
| `aria-label` | Si icône seule, label accessible |
| Pas d'info critique | Doit être accessible autrement |

### Popover

| Règle | Implémentation |
|-------|----------------|
| Piège à focus | Focus reste dans le popover |
| Échap | Ferme le popover |
| Retour du focus | Focus retourne au déclencheur |

---

## Style

### Tooltip

| Propriété | Valeur |
|-----------|--------|
| Fond | `bg-gray-900` (sombre) |
| Texte | `text-white text-sm` |
| Padding | `px-3 py-1.5` |
| Rayon de bordure | `rounded-md` |
| Ombre | `shadow-md` |

### Popover

| Propriété | Valeur |
|-----------|--------|
| Fond | `bg-white` |
| Bordure | `border border-gray-200` |
| Padding | `p-4` |
| Rayon de bordure | `rounded-lg` |
| Ombre | `shadow-lg` |
| Largeur max | `max-w-sm` (320px) |

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Accordéon](./accordion.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
