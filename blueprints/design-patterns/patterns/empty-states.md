# États vides

Patterns UI/UX pour les états vides.

---

## Cas d'usage

### Qu'est-ce qu'un état vide ?

Un état vide apparaît quand il n'y a pas de contenu à afficher. C'est une opportunité de guider l'utilisateur, pas un écran blanc.

### Types d'états vides

| Type | Contexte | Exemple |
|------|----------|---------|
| **Première utilisation** | Nouvel utilisateur, pas encore de données | "Aucun élément. Créez votre premier élément." |
| **Aucun résultat** | Recherche ou filtre sans résultats | "Aucun résultat pour 'xyz'. Essayez d'autres termes." |
| **Données supprimées** | Contenu supprimé ou archivé | "Cette liste est vide." |
| **Erreur** | Impossible de charger les données | "Impossible de charger. Réessayez." |
| **Permissions** | Pas d'accès au contenu | "Vous n'avez pas accès à cette ressource." |

---

## Hiérarchie d'information

### Structure requise

Chaque état vide **doit** contenir :

```
┌─────────────────────────────────────┐
│                                     │
│           [Illustration]            │  ← Optionnel mais recommandé
│                                     │
│          Titre descriptif           │  ← Requis
│                                     │
│    Explication + prochaine action   │  ← Requis
│                                     │
│         [ Action principale ]       │  ← Si applicable
│                                     │
└─────────────────────────────────────┘
```

### Éléments

| Élément | Requis | Description |
|---------|--------|-------------|
| **Illustration/Icône** | Non | Icône ou illustration contextuelle |
| **Titre** | Oui | Ce qui est vide ("Aucun élément") |
| **Description** | Oui | Pourquoi c'est vide + comment résoudre |
| **Action principale** | Si applicable | Bouton pour créer/ajouter |
| **Action secondaire** | Non | Lien vers documentation ou aide |

---

## Bonnes pratiques

### Messages selon le contexte

**Première utilisation :**
```
Titre : "Aucun élément"
Description : "Créez votre premier élément pour commencer."
Action : [Créer un élément]
```

**Aucun résultat de recherche :**
```
Titre : "Aucun résultat pour 'xyz'"
Description : "Essayez d'autres termes ou vérifiez l'orthographe."
Action : [Effacer la recherche]
```

**Aucun résultat de filtre :**
```
Titre : "Aucun élément ne correspond aux filtres"
Description : "Modifiez vos filtres pour voir plus de résultats."
Action : [Réinitialiser les filtres]
```

**Liste vide après suppression :**
```
Titre : "Aucun élément"
Description : "Tous les éléments ont été supprimés."
Action : [Créer un élément]
```

**Erreur de chargement :**
```
Titre : "Impossible de charger les données"
Description : "Une erreur est survenue. Veuillez réessayer."
Action : [Réessayer]
```

### Ton des messages

| Faire | Ne pas faire |
|-------|--------------|
| "Aucun élément" | "Il n'y a pas d'éléments" |
| "Créez votre premier élément" | "Vous n'avez aucun élément" |
| "Aucun résultat pour 'xyz'" | "La recherche a échoué" |
| Ton positif, orienté action | Ton négatif, culpabilisant |

### Placement des actions

- Action principale : **Bouton** (visible, centré)
- Action secondaire : **Lien texte** (sous la description)

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Espace blanc sans explication | Utilisateur confus | Message + action |
| Message générique "Pas de données" | Pas de contexte | Message spécifique au contenu |
| Aucune action suggérée | Utilisateur bloqué | Toujours suggérer une action |
| Ton négatif "Vous n'avez rien" | Culpabilisant | Ton positif orienté action |
| Jargon technique | Incompréhensible | Langage simple |
| État vide identique partout | Pas contextuel | Adapter au contenu |

### Exemples d'erreurs

```tsx
// Ne pas faire : espace vide
function ItemsList({ items }) {
  if (items.length === 0) return null; // Écran blanc!
  return <ItemTable items={items} />;
}

// Ne pas faire : message générique
<div className="text-center text-gray-500">
  Pas de données
</div>

// Ne pas faire : pas d'action
<div className="text-center">
  <p>Aucun élément</p>
  {/* Pas de bouton pour créer */}
</div>
```

---

## Exemples par contexte

### Page de liste vide

```tsx
function ItemsEmptyState() {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <ListIcon className="w-12 h-12 text-gray-400 mb-4" />
      <h3 className="text-lg font-medium text-gray-900 mb-2">
        Aucun élément
      </h3>
      <p className="text-sm text-gray-500 mb-6 max-w-sm">
        Ajoutez des éléments pour commencer à les gérer.
      </p>
      <Button variant="primary">Ajouter un élément</Button>
    </div>
  );
}
```

### Recherche sans résultats

```tsx
function SearchEmptyState({ query, onClear }) {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <SearchIcon className="w-12 h-12 text-gray-400 mb-4" />
      <h3 className="text-lg font-medium text-gray-900 mb-2">
        Aucun résultat pour "{query}"
      </h3>
      <p className="text-sm text-gray-500 mb-6 max-w-sm">
        Essayez d'autres termes ou vérifiez l'orthographe.
      </p>
      <Button variant="secondary" onClick={onClear}>
        Effacer la recherche
      </Button>
    </div>
  );
}
```

### Filtres sans résultats

```tsx
function FilterEmptyState({ onReset }) {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <FilterIcon className="w-12 h-12 text-gray-400 mb-4" />
      <h3 className="text-lg font-medium text-gray-900 mb-2">
        Aucun élément correspondant
      </h3>
      <p className="text-sm text-gray-500 mb-6 max-w-sm">
        Modifiez vos filtres pour voir plus de résultats.
      </p>
      <Button variant="secondary" onClick={onReset}>
        Réinitialiser les filtres
      </Button>
    </div>
  );
}
```

---

## Règles de design

### Espacement

- Centré verticalement et horizontalement dans la zone
- Padding vertical : `py-12` minimum
- Largeur max du texte : `max-w-sm` (pour la lisibilité)

### Icône/Illustration

- Taille : `w-12 h-12` (48px)
- Couleur : `text-gray-400`
- Marge inférieure : `mb-4`

### Typographie

- Titre : `text-lg font-medium text-gray-900`
- Description : `text-sm text-gray-500`
- Marge entre titre et description : `mb-2`
- Marge avant bouton : `mb-6`

---

## Voir aussi

[README](../README.md) | [Layouts](./layouts.md) | [Formulaires](./forms.md) | [États de chargement](./loading-states.md) | [Gestion des erreurs](./error-handling.md) | [Navigation](./navigation.md) | [Actions courantes](./common-actions.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
