# Inputs

Composants et règles pour les champs de formulaire.

---

## Composants

```tsx
// Composants du projet
import { Input, Textarea, Select, Checkbox, RadioGroup, Switch, DatePicker } from '@/components/ui';
```

---

## Input texte

### Cas d'usage

| Type | Usage |
|------|-------|
| `text` | Texte libre court |
| `email` | Adresse courriel (validation format) |
| `password` | Mot de passe (masqué) |
| `tel` | Numéro de téléphone |
| `url` | URL |
| `number` | Valeur numérique |

### Structure

```
Label *
┌─────────────────────────────┐
│ Placeholder...              │
└─────────────────────────────┘
Texte d'aide ou erreur
```

### Règles

| Élément | Règle |
|---------|-------|
| **Label** | Toujours au-dessus, jamais placeholder seul |
| **Placeholder** | Exemple de format, pas le label |
| **Champ requis** | Marqué avec `*` après le label |
| **Texte d'aide** | Sous le champ, `text-gray-500` |
| **Erreur** | Sous le champ, `text-red-500` + bordure rouge |

### Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Placeholder comme label | Label au-dessus |
| Pas d'indication requis | `*` sur les champs requis |
| Erreur dans un toast | Erreur inline sous le champ |

---

## Textarea

### Cas d'usage

- Texte long (description, commentaire, notes)
- Contenu multi-lignes

### Règles

| Élément | Règle |
|---------|-------|
| **Hauteur** | Min 3 lignes, redimensionnable verticalement |
| **Compteur** | Afficher si limite de caractères |
| **Placeholder** | Optionnel, exemple de contenu |

---

## Select

### Cas d'usage

| Nombre d'options | Composant |
|------------------|-----------|
| 2-5 options | Groupe radio |
| 6-15 options | Select simple |
| > 15 options | Select avec recherche |

### Règles

| Élément | Règle |
|---------|-------|
| **Placeholder** | "Sélectionner..." |
| **Tri** | Alphabétique ou par fréquence |
| **Option vide** | Permettre la désélection si non requis |
| **Recherche** | Obligatoire si > 15 options |

### Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Select pour 2-3 options | Groupe radio |
| Pas de placeholder | "Sélectionner..." |
| Options non triées | Tri logique |

---

## Checkbox

### Cas d'usage

- Option oui/non indépendante
- Sélection multiple (groupe de checkboxes)
- Acceptation de conditions

### Règles

| Élément | Règle |
|---------|-------|
| **Label** | À droite de la checkbox, cliquable |
| **État** | Coché, Non coché, Indéterminé (groupe) |
| **Groupe** | Vertical, espace avec `space-y-2` |

### Groupe de checkboxes

```
Notifications
☑ Courriel
☑ SMS
☐ Push
```

---

## Groupe radio

### Cas d'usage

- Choix unique parmi 2-5 options
- Options mutuellement exclusives

### Règles

| Élément | Règle |
|---------|-------|
| **Nombre** | 2-5 options (sinon Select) |
| **Disposition** | Vertical pour > 2 options |
| **Défaut** | Présélectionner si valeur logique |
| **Label** | À droite du radio, cliquable |

### Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Radio pour > 5 options | Select |
| Pas de présélection quand logique | Défaut sur l'option courante |
| Disposition horizontale pour > 3 options | Disposition verticale |

---

## Switch / Toggle

### Cas d'usage

- Activation/désactivation immédiate
- Paramètres on/off
- Changement qui prend effet immédiatement

### Différence avec Checkbox

| Checkbox | Switch |
|----------|--------|
| Changement après submit | Effet immédiat |
| Dans un formulaire | Paramètre autonome |
| Sélection multiple possible | On/Off unique |

### Règles

| Élément | Règle |
|---------|-------|
| **Label** | À gauche ou au-dessus |
| **Feedback** | Changement visuel immédiat |
| **État de chargement** | Spinner si action async |

---

## Sélecteur de date

### Cas d'usage

- Sélection de date unique
- Plage de dates (début - fin)

### Règles

| Élément | Règle |
|---------|-------|
| **Format** | Selon locale (JJ/MM/AAAA au Québec) |
| **Calendrier** | S'ouvre au clic sur l'input |
| **Limites** | Min/max si applicable |
| **Placeholder** | Format attendu (ex: "JJ/MM/AAAA") |

### Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Format ambigu (01/02/2024) | Format explicite ou calendrier |
| Pas de limites min/max | Définir les bornes logiques |

---

## États communs

### États visuels

| État | Apparence |
|------|-----------|
| **Défaut** | Bordure `border-gray-300` |
| **Focus** | Bordure `border-brand-500` + ring |
| **Erreur** | Bordure `border-red-500` |
| **Désactivé** | Fond `bg-gray-100`, texte `text-gray-400` |
| **Lecture seule** | Pas de bordure, fond clair |

### Tailles

| Taille | Usage |
|--------|-------|
| `sm` | Espaces compacts, inline |
| `default` | Formulaires standards |
| `lg` | Formulaires importants, mobile |

---

## Accessibilité

| Règle | Implémentation |
|-------|----------------|
| Label associé | `htmlFor` + `id` |
| Erreur annoncée | `aria-invalid` + `aria-describedby` |
| Champ requis | `aria-required="true"` |
| Groupe de champs | `fieldset` + `legend` |

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
