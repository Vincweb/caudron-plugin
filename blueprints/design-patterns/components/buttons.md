# Boutons

Composants et règles pour les boutons et actions.

---

## Composants

```tsx
// Composants du projet
import { Button } from '@/components/ui';
```

### Variantes

| Variante | Usage |
|----------|-------|
| `primary` | Action principale. **Une seule par page.** |
| `secondary` | Actions secondaires, Annuler |
| `ghost` | Actions discrètes, barres d'outils, icônes |
| `tertiary` | Actions inline, style lien |
| `destructive` | Supprimer, actions dangereuses |
| `link` | Navigation stylée comme lien |

### Tailles

| Taille | Usage |
|--------|-------|
| `default` | Boutons standards |
| `sm` | Espaces compacts, tableaux |
| `lg` | CTAs proéminents |
| `icon` | Bouton icône seule |
| `icon-sm` | Petit bouton icône |

---

## Cas d'usage

### Quelle variante utiliser ?

| Besoin | Variante |
|--------|----------|
| Action principale de la page | `primary` |
| Soumettre un formulaire | `primary` |
| "Suivant" dans un assistant | `primary` |
| "Confirmer" dans un dialogue | `primary` |
| Annuler une action | `secondary` |
| Action alternative | `secondary` |
| Action dans une barre d'outils | `ghost` |
| Action dans une ligne de tableau | `ghost` |
| Supprimer un élément | `destructive` |
| Révoquer un accès | `destructive` |

### Placement des boutons

| Contexte | Placement |
|----------|-----------|
| En-tête de page | Droite, max 2 visibles |
| Pied de formulaire | Annuler à gauche, Soumettre à droite |
| Ligne de tableau | Droite, icônes ou dropdown |
| Pied de modale | Annuler à gauche, Confirmer à droite |
| Carte | En-tête (droite) ou pied (droite) |

---

## Bonnes pratiques

### Règle du bouton primaire unique

Chaque page/vue a **au maximum UN bouton primaire**. Plusieurs boutons primaires créent de la confusion.

```tsx
// Correct
<div className="flex gap-2">
  <Button variant="secondary">Exporter</Button>
  <Button variant="primary">Créer</Button>
</div>

// Incorrect
<div className="flex gap-2">
  <Button variant="primary">Exporter</Button>
  <Button variant="primary">Créer</Button>
</div>
```

### Ordre des boutons

Toujours de gauche à droite par importance décroissante (Annuler → Secondaire → Primaire) :

```
[ Annuler ]  [ Brouillon ]  [ Publier ]
   ←              ←              ←
  Gauche       Milieu      Droite (Primaire)
```

### État de chargement obligatoire

Chaque action asynchrone doit :
1. Désactiver le bouton immédiatement
2. Afficher un spinner
3. Changer le texte ("Sauvegarder" → "Sauvegarde...")

```tsx
<Button
  variant="primary"
  onClick={handleClick}
  disabled={isLoading}
  isLoading={isLoading}
>
  {isLoading ? "Sauvegarde..." : "Sauvegarder"}
</Button>
```

### Confirmation pour actions destructives

Les actions destructives (supprimer, retirer) **doivent toujours** ouvrir un dialogue de confirmation.

### Boutons icônes accessibles

Les boutons avec seulement une icône **doivent avoir** un `aria-label` :

```tsx
<Button
  variant="ghost"
  size="icon-sm"
  onClick={onEdit}
  aria-label="Modifier"
  title="Modifier"
>
  <PencilIcon className="h-4 w-4" />
</Button>
```

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Plusieurs boutons `primary` | Confusion sur l'action principale | Un seul `primary`, le reste en `secondary` |
| Supprimer sans confirmation | Risque de perte de données | Toujours afficher un dialogue de confirmation |
| Action async sans chargement | Double-clic, confusion utilisateur | `disabled={isLoading}` + spinner |
| Icône sans `aria-label` | Inaccessible aux lecteurs d'écran | Ajouter `aria-label` et `title` |
| Primaire à gauche, Annuler à droite | Incohérent avec les conventions | Annuler à gauche, Primaire à droite |

### Erreurs courantes

```tsx
// Ne jamais faire : suppression immédiate
<Button variant="destructive" onClick={() => deleteTenant(id)}>
  Supprimer
</Button>

// Toujours faire : confirmation d'abord
<Button variant="destructive" onClick={() => setShowConfirm(true)}>
  Supprimer
</Button>
```

---

## Feedback après action

| Type d'action | Feedback |
|---------------|----------|
| Navigation | Navigation immédiate |
| Soumission de formulaire | Chargement → Toast succès → Navigation |
| Suppression | Dialogue de confirmation → Chargement → Toast → Navigation/Rafraîchissement |
| Toggle | Changement UI immédiat (optimiste) |
| Ouvrir modale | Ouverture immédiate |

---

## Menu déroulant

Utiliser `DropdownMenu` quand :
- Plus de 2-3 actions pour un élément
- Actions secondaires/contextuelles
- Espace limité (lignes de tableau)

```tsx
import {
  DropdownMenu,
  DropdownMenuTrigger,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuSeparator
} from '@/components/ui';

<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="ghost" size="icon">
      <MoreVertical />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end">
    <DropdownMenuItem onClick={handleEdit}>Modifier</DropdownMenuItem>
    <DropdownMenuItem onClick={handleDuplicate}>Dupliquer</DropdownMenuItem>
    <DropdownMenuSeparator />
    <DropdownMenuItem onClick={handleDelete} className="text-red-600">
      Supprimer
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

**Règles du dropdown :**
- Déclencheur visible (icône "⋮" ou bouton "Actions")
- Actions destructives en dernier, séparées
- Icônes pour reconnaissance rapide

---

## Voir aussi

[README](../README.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
