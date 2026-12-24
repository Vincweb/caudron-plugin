# Layouts

Patterns pour la structure de page et l'organisation du contenu.

---

## Cas d'usage

### Structure de page standard

Chaque page **doit** suivre cette structure :

```
┌─────────────────────────────────────────────────────────┐
│  Logo    Navigation principale               Utilisateur│ ← Header (global)
├──────────┬──────────────────────────────────────────────┤
│          │  Fil d'Ariane (si profondeur > 1)            │
│          ├──────────────────────────────────────────────┤
│ Sidebar  │  Titre de page                    Action(s)  │ ← En-tête de page
│          ├──────────────────────────────────────────────┤
│          │  Filtres (si applicable)                     │
│          ├──────────────────────────────────────────────┤
│          │                                              │
│          │  Contenu principal                           │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

### Quel layout utiliser

| Type de page | Layout |
|--------------|--------|
| Liste (éléments, projets) | Tableau avec filtres, pagination |
| Détail (élément/123) | Sections avec fil d'Ariane |
| Formulaire (élément/nouveau) | Formulaire centré, max 600px |
| Tableau de bord | Grille de cartes/widgets |
| Paramètres | Onglets avec sections |

---

## Hiérarchie d'information

### En-tête de page

| Élément | Position | Requis |
|---------|----------|--------|
| Titre de page | Gauche | Oui |
| Sous-titre | Sous le titre | Non |
| Action principale | Droite | Si applicable |
| Actions secondaires | Droite, avant primaire | Si applicable |

### Pages de liste

L'ordre du contenu **doit** être :
1. **Filtres** - En haut
2. **Comptage des résultats** - "X à Y sur Z"
3. **Tableau/Liste** - Contenu principal
4. **Pagination** - En bas
5. **État vide** - Remplace le tableau si pas de données

### Pages de détail

L'ordre **doit** être :
1. **Navigation retour** - Fil d'Ariane ou bouton
2. **Titre de l'entité** - Nom/ID
3. **Sections** - Groupées logiquement avec titres
4. **Actions** - En bas ou pied de page sticky pour formulaires

---

## Espacement

| Contexte | Espacement | Classe Tailwind |
|----------|------------|-----------------|
| Entre sections majeures | 32px | `space-y-8` |
| Entre éléments liés | 16px | `space-y-4` |
| Entre éléments couplés | 8px | `space-y-2` |
| Padding de page (mobile) | 24px | `p-6` |
| Padding de page (desktop) | 32px | `p-8` |
| Padding interne des cartes | 24px | `p-6` |

```tsx
// Correct : espacement cohérent
function SettingsPage() {
  return (
    <div className="p-6 md:p-8">
      <div className="space-y-8">
        <section>
          <h2 className="text-lg font-semibold mb-4">Profil</h2>
          <div className="space-y-4">
            <FormField label="Nom" />
            <FormField label="Courriel" />
          </div>
        </section>

        <section>
          <h2 className="text-lg font-semibold mb-4">Notifications</h2>
          <div className="space-y-2">
            <Toggle label="Courriel" />
            <Toggle label="Push" />
          </div>
        </section>
      </div>
    </div>
  );
}
```

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Filtres après le tableau | Difficile à trouver | Filtres toujours en haut |
| Pas de fil d'Ariane à niveau > 1 | Perte de contexte | Fil d'Ariane requis |
| Pas de comptage des résultats | Utilisateur perd le sens de la quantité | Toujours afficher "X sur Y" |
| Pas d'état vide | Page blanche confuse | Message + CTA |
| Pagination mélangée avec autres contrôles | Confus | Pagination isolée en bas |
| Espacement arbitraire (15px, 23px) | Incohérent | Utiliser l'échelle Tailwind |

### Exemple d'erreur

```tsx
// Incorrect : ordre inversé, pas de comptage
function ItemsListPage() {
  return (
    <div>
      <DataTable data={data} />
      <div className="flex gap-2 mt-4">
        <DateRangePicker />
        <StatusFilter />
      </div>
      <div className="flex justify-between">
        <Button>Exporter</Button>
        <Pagination />
        <Button>Supprimer</Button>
      </div>
    </div>
  );
}
```

---

## Responsive

### Points de rupture

| Préfixe | Largeur min | Usage |
|---------|-------------|-------|
| (aucun) | 0 | Mobile first |
| `sm:` | 640px | Grands téléphones |
| `md:` | 768px | Tablettes |
| `lg:` | 1024px | Desktop |
| `xl:` | 1280px | Grands écrans |

### Règles responsive

- **Sidebar** : Cachée sur mobile, visible sur desktop
- **Tableaux** : Colonnes secondaires masquées, ou une ligne qui devient une carte — jamais de défilement horizontal
- **Boutons** : Empilés verticalement sur mobile
- **Grilles** : 1 colonne → 2 colonnes → 3 colonnes

```tsx
// Layout responsive
function DashboardLayout({ children }) {
  return (
    <div className="flex min-h-screen">
      <aside className="hidden md:block md:w-64 lg:w-72 border-r">
        <Navigation />
      </aside>
      <main className="flex-1 p-6 md:p-8">
        {children}
      </main>
    </div>
  );
}

// Boutons responsive
function ActionButtons() {
  return (
    <div className="flex flex-col sm:flex-row gap-2 sm:gap-4">
      <Button variant="secondary" className="w-full sm:w-auto">Annuler</Button>
      <Button variant="primary" className="w-full sm:w-auto">Sauvegarder</Button>
    </div>
  );
}
```

---

## États vides et erreurs

### État vide requis

Chaque page de liste **doit** avoir un état vide avec :
1. Icône/illustration
2. Message clair
3. Appel à l'action

```tsx
function ItemsEmptyState() {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <ListIcon className="w-12 h-12 text-gray-400 mb-4" />
      <h3 className="text-lg font-medium text-gray-900 mb-2">Aucun élément</h3>
      <p className="text-sm text-gray-500 mb-6 max-w-sm">
        Commencez par ajouter un élément.
      </p>
      <Button variant="primary">Ajouter un élément</Button>
    </div>
  );
}
```

### État d'erreur requis

Chaque page **doit** gérer l'état d'erreur avec :
1. Icône d'erreur
2. Message convivial (pas technique)
3. Bouton Réessayer
4. Navigation alternative (retour)

```tsx
function PageErrorState({ onRetry }) {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <AlertCircleIcon className="w-12 h-12 text-red-400 mb-4" />
      <h3 className="text-lg font-medium text-gray-900 mb-2">
        Impossible de charger la page
      </h3>
      <p className="text-sm text-gray-500 mb-6 max-w-sm">
        Une erreur est survenue. Veuillez réessayer.
      </p>
      <div className="flex gap-3">
        <Button variant="secondary" onClick={() => navigate(-1)}>Retour</Button>
        <Button variant="primary" onClick={onRetry}>Réessayer</Button>
      </div>
    </div>
  );
}
```

---

## Voir aussi

[README](../README.md) | [Formulaires](./forms.md) | [États de chargement](./loading-states.md) | [Gestion des erreurs](./error-handling.md) | [Navigation](./navigation.md) | [États vides](./empty-states.md) | [Actions courantes](./common-actions.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
