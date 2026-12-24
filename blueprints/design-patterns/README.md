# Patterns de design Frontend

Guide de décision pour implémenter des interfaces utilisateur cohérentes.

---

## Objectif

Ce système de design est un **guide de décision** qui vous aide à :

1. **Choisir le bon composant** selon le cas d'usage
2. **Implémenter correctement** en suivant les patterns établis
3. **Éviter les erreurs courantes** grâce aux anti-patterns documentés

---

## Utilisation

### Quand consulter cette documentation ?

| Situation | Action |
|-----------|--------|
| Créer un nouvel écran | Voir `patterns/layouts.md` |
| Ajouter un bouton ou action | Voir `components/buttons.md` |
| Afficher des données en tableau | Voir `components/tables.md` |
| Implémenter un formulaire | Voir `patterns/forms.md` |
| Afficher un état de chargement | Voir `patterns/loading-states.md` |
| Afficher une confirmation | Voir `components/modals.md` |
| Toucher à la coque ou au mode installé | Voir `patterns/installed-app.md` |
| Afficher un message succès/erreur | Voir `components/notifications.md` |

### Comment lire la documentation ?

**Pour les composants** (`components/`) :

- **Composant** : Quel composant utiliser et comment
- **Cas d'usage** : Quand utiliser ce composant
- **Bonnes pratiques** : Recommandations UI/UX
- **Quand NE PAS utiliser** : Cas où un autre composant est plus approprié

**Pour les patterns** (`patterns/`) :
- **Cas d'usage** : Quand appliquer ce pattern
- **Anti-patterns** : Ce qu'il ne faut PAS faire
- **Hiérarchie d'information** : Quelle info afficher en premier

---

## Structure

### Composants

| Fichier | Description |
|---------|-------------|
| [buttons.md](./components/buttons.md) | Boutons, actions, variantes |
| [modals.md](./components/modals.md) | Dialogues, confirmations, overlays |
| [tables.md](./components/tables.md) | Tableaux de données, listes, pagination |
| [notifications.md](./components/notifications.md) | Toasts, alertes, bannières |
| [inputs.md](./components/inputs.md) | Champs de formulaire, select, checkbox, radio |
| [cards.md](./components/cards.md) | Cartes, grilles, conteneurs |
| [badges.md](./components/badges.md) | Badges, tags, indicateurs de statut |
| [accordion.md](./components/accordion.md) | Accordéons, sections pliables |
| [tooltip.md](./components/tooltip.md) | Infobulles, popovers |

### Patterns

| Fichier | Description |
|---------|-------------|
| [layouts.md](./patterns/layouts.md) | Structure de page, espacement |
| [forms.md](./patterns/forms.md) | Formulaires, validation, feedback |
| [loading-states.md](./patterns/loading-states.md) | Skeleton loaders, spinners |
| [error-handling.md](./patterns/error-handling.md) | Affichage et récupération d'erreurs |
| [navigation.md](./patterns/navigation.md) | Menus, fil d'Ariane, onglets |
| [installed-app.md](./patterns/installed-app.md) | App installée : barre du bas, haut de l'écran, démarrage, mises à jour |
| [empty-states.md](./patterns/empty-states.md) | États vides, messages, actions |
| [common-actions.md](./patterns/common-actions.md) | Créer, modifier, supprimer, annuler |

---

## Principes clés

| Principe | Application |
|----------|-------------|
| **Feedback immédiat** | Chaque action utilisateur a un retour visuel |
| **Prévention des erreurs** | Désactiver les boutons indisponibles, valider en temps réel |
| **Composants réutilisables** | Toujours utiliser les composants partagés du projet quand disponibles |
| **Hiérarchie** | Info principale visible, info secondaire accessible |
| **Rien ne défile de côté** | Ni la page, ni une barre dedans, dès 375 px |
| **Contraste** | 4,5:1 au moins, y compris un gris posé sur un fond teinté |

---

## Référence rapide

### Quel type de feedback utiliser ?

| Situation | Méthode |
|-----------|---------|
| Erreur de validation de champ | Inline, sous le champ |
| Erreur serveur à la soumission | Toast (erreur) |
| Erreur serveur au chargement | État d'erreur dans le composant |
| Succès (création, modification, suppression) | Toast (succès) |
| Action destructive | Appui maintenu, ou dialogue de confirmation d'abord |
| Action longue | Spinner dans le bouton + bouton désactivé |

### Quel composant utiliser ?

| Besoin | Composant |
|--------|-----------|
| Action principale | `Button` variant="primary" |
| Action secondaire | `Button` variant="secondary" |
| Action dangereuse | `Button` variant="destructive" |
| Supprimer un élément | `ConfirmButton` (appui maintenu) |
| Confirmation qui demande une explication | `Dialog` |
| Formulaire rapide sans quitter la page | `Dialog` avec formulaire |
| Actions multiples sur une ligne | `DropdownMenu` |
| Message succès/erreur | Toast |
| Message système important | Bannière |

---

## TODO : Patterns et composants futurs

Ajouts potentiels à documenter :

### Patterns

- [ ] **Recherche** - Champ de recherche, autocomplétion, affichage des résultats, debounce
- [ ] **Filtrage** - Chips de filtre, filtres sauvegardés, réinitialisation, combinaison avec recherche
- [ ] **Sélection** - Sélection simple/multiple, actions groupées, "tout sélectionner"
- [ ] **Édition inline** - Cliquer pour éditer, édition sur place
- [ ] **Contenu débordant** - Troncature, "voir plus", déplier/replier
- [ ] **Date et heure** - Formats d'affichage de date, temps relatif ("il y a 2 heures")
- [ ] **Onboarding** - Expérience premier utilisateur, visites guidées, infobulles d'aide

### Composants

- [ ] **Indicateurs de statut** - Points de statut, barres de progression, stepper
- [ ] **Avatar** - Avatars utilisateur, initiales, groupes
- [ ] **Onglets** - Variantes d'onglets, patterns de navigation par onglets
- [ ] **Fil d'Ariane** - Patterns du composant breadcrumb
- [ ] **Skeleton** - Variantes du composant skeleton loader

---

## Voir aussi

**Composants** : [Boutons](./components/buttons.md) | [Modales](./components/modals.md) | [Tableaux](./components/tables.md) | [Notifications](./components/notifications.md) | [Inputs](./components/inputs.md) | [Cartes](./components/cards.md) | [Badges](./components/badges.md) | [Accordéon](./components/accordion.md) | [Tooltip](./components/tooltip.md)

**Patterns** : [Layouts](./patterns/layouts.md) | [Formulaires](./patterns/forms.md) | [États de chargement](./patterns/loading-states.md) | [Gestion des erreurs](./patterns/error-handling.md) | [Navigation](./patterns/navigation.md) | [App installée](./patterns/installed-app.md) | [États vides](./patterns/empty-states.md) | [Actions courantes](./patterns/common-actions.md)
