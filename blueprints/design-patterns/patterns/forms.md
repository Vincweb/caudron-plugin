# Formulaires

Patterns UI/UX pour les formulaires.

---

## Cas d'usage

### Structure du formulaire

1. **Titre clair** - "Créer un élément", "Modifier le projet"
2. **Champs requis en premier** - Plus importants en haut
3. **Groupes logiques** - Sections avec titres si nécessaire
4. **Actions en bas** - Annuler à gauche, Soumettre à droite

### Disposition des champs

| Règle | Application |
|-------|-------------|
| Labels au-dessus des champs | Jamais de placeholder comme label |
| Une colonne | Largeur max 600px |
| Deux colonnes | Seulement pour champs liés (prénom/nom) |
| Champs requis | Marqués avec `*` |

---

## Hiérarchie d'information

### Ordre des boutons

```
[ Annuler ]                    [ Sauvegarder ]
   ↑ Secondary                   ↑ Primary
   Gauche                        Droite
```

### Affichage des erreurs

| Type d'erreur | Affichage |
|---------------|-----------|
| Champ invalide | Inline, sous le champ + bordure rouge |
| Erreur inter-champs | Alerte en haut du formulaire |
| Erreur serveur | Toast |

### Moment de validation

| Type | Quand valider |
|------|---------------|
| Champ requis | Quand l'utilisateur quitte le champ (blur) |
| Format (courriel, téléphone) | Quand l'utilisateur quitte le champ (blur) |
| Règles complexes (mot de passe) | En temps réel (pendant la saisie) |
| Validation serveur | À la soumission |

---

## Bonnes pratiques

### Erreurs inline

- Afficher sous le champ concerné
- Bordure rouge sur le champ invalide
- Message explicatif (pas juste "Invalide")
- Effacer quand l'utilisateur corrige

### Messages d'erreur

| Mauvais | Bon |
|---------|-----|
| "Invalide" | "Format de courriel invalide" |
| "Erreur" | "Ce champ est requis" |
| "Min 8" | "Le mot de passe doit contenir au moins 8 caractères" |
| "Existe déjà" | "Ce courriel est déjà utilisé" |

### État de chargement à la soumission

- Désactiver le bouton
- Afficher un spinner dans le bouton
- Changer le texte : "Sauvegarder" → "Sauvegarde..."

### Feedback après soumission

| Résultat | Feedback |
|----------|----------|
| Succès | Toast succès + navigation |
| Erreur serveur | Toast erreur, garder les données du formulaire |
| Erreur de validation | Inline sous les champs |

### Modifications non sauvegardées

- Avertir avant de quitter la page
- Dialogue : "Modifications non sauvegardées. Voulez-vous quitter ?"

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Placeholder comme label | Disparaît à la saisie | Label au-dessus |
| Erreurs seulement en haut | Pas contextuel | Inline sous chaque champ |
| Pas de `*` pour les champs requis | Utilisateur ne sait pas | Marquer les champs requis |
| Vider le formulaire en cas d'erreur | Perte de données | Garder les données |
| Toast pour erreur de validation | Pas contextuel | Inline sous le champ |
| Pas de chargement à la soumission | Double-clic possible | Spinner + désactivé |
| Soumettre à gauche, Annuler à droite | Contraire aux conventions | Annuler à gauche, Soumettre à droite |

---

## Types de champs

### Input texte
- Placeholder indicatif (pas comme label)
- Limite de caractères si pertinent
- Compteur visible si limite

### Select
- Option par défaut : "Sélectionner..."
- Options triées logiquement
- Recherche si > 10 options

### Date
- Format clair selon la locale
- Calendrier pour la sélection
- Limites min/max si applicable

### Checkbox
- Pour valeurs oui/non
- Label cliquable
- Groupe pour sélection multiple

### Radio
- 2-5 options mutuellement exclusives
- Select si > 5 options
- Valeur par défaut si logique

### Upload de fichier
- Types acceptés visibles
- Taille max visible
- Indicateur de progression
- Possibilité de supprimer

---

## Formulaires longs

Si > 8 champs ou sections logiques distinctes :

1. **Indicateur de progression** - "Étape 1 sur 3"
2. **Permettre le retour** - Sans perdre les données
3. **Valider chaque étape** - Avant de passer à la suivante
4. **Résumé avant soumission** - Pour les formulaires importants

---

## Voir aussi

[README](../README.md) | [Layouts](./layouts.md) | [États de chargement](./loading-states.md) | [Gestion des erreurs](./error-handling.md) | [Navigation](./navigation.md) | [États vides](./empty-states.md) | [Actions courantes](./common-actions.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
