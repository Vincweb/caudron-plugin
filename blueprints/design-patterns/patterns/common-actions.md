# Actions courantes

Patterns UI/UX pour les actions récurrentes.

---

## Cas d'usage

### Actions standards

Ces actions apparaissent fréquemment dans l'application. Elles doivent être cohérentes partout.

| Action | Icône | Variante bouton | Confirmation |
|--------|-------|-----------------|--------------|
| **Créer** | `+` | Primary | Non |
| **Modifier** | Crayon | Secondary/Ghost | Non |
| **Supprimer** | Poubelle | Destructive | **Oui** |
| **Dupliquer** | Copie | Secondary | Non |
| **Annuler** | - | Secondary | Si modifié |
| **Sauvegarder** | - | Primary | Non |
| **Exporter** | Téléchargement | Secondary | Non |
| **Importer** | Upload | Secondary | Non |

---

## Hiérarchie d'information

### Placement des actions

| Contexte | Position |
|----------|----------|
| Action principale de page | En-tête, à droite |
| Actions de formulaire | Pied, Annuler à gauche / Soumettre à droite |
| Actions par ligne (tableau) | Colonne de droite |
| Actions multiples par ligne | Menu déroulant |

### Ordre des boutons

```
[ Annuler ]  [ Brouillon ]  [ Publier ]
     ↑           ↑              ↑
 Secondary   Secondary      Primary
   Gauche      Milieu        Droite
```

---

## Créer

### Règles

- **Variante** : Primary
- **Icône** : `+` (optionnel dans le bouton)
- **Position** : En-tête de page, à droite
- **Texte** : "Créer [entité]" ou "Nouveau [entité]"

### Feedback

| Étape | Feedback |
|-------|----------|
| Clic | Navigation vers formulaire OU ouverture modale |
| Soumission | Chargement dans le bouton |
| Succès | Toast + Navigation vers liste ou détail |
| Erreur | Toast + Garder le formulaire |

---

## Modifier

### Règles

- **Variante** : Secondary ou Ghost (icône seule)
- **Icône** : Crayon
- **Position** : Ligne de tableau ou en-tête de page détail
- **Texte** : "Modifier" ou icône seule avec `aria-label`

### Modes d'édition

| Mode | Quand utiliser |
|------|----------------|
| **Page dédiée** | Formulaire complexe (> 6 champs) |
| **Modale** | Formulaire simple (< 6 champs) |
| **Inline** | Modification d'un seul champ |

### Feedback

| Étape | Feedback |
|-------|----------|
| Clic | Navigation vers formulaire OU ouverture modale |
| Soumission | Chargement dans le bouton |
| Succès | Toast "Modifications sauvegardées" |
| Erreur | Toast + Garder le formulaire |

---

## Supprimer

### Règles

- **Variante** : Destructive
- **Icône** : Poubelle
- **Position** : Menu déroulant OU pied de page détail
- **Confirmation** : **Toujours requise**, sous l'une des deux formes ci-dessous

| Forme | Quand |
|-------|-------|
| **Appui maintenu** (`ConfirmButton`) | Supprimer un élément dont la portée se lit à l'écran |
| **Dialogue** | Le geste emporte autre chose, coupe un accès, ou demande une explication |

L'appui maintenu suffit à empêcher l'accident sans interrompre. Il doit rester utilisable au clavier, et son libellé dire qu'il faut maintenir.

### Dialogue de confirmation

```
Titre : "Supprimer [nom de l'élément]"

Description : "Cette action supprimera définitivement [élément]
et toutes ses données associées. Cette action est irréversible."

Boutons : [Annuler]  [Supprimer]
             ↑           ↑
         Secondary   Destructive
```

### Feedback

| Étape | Feedback |
|-------|----------|
| Clic | Ouverture du dialogue de confirmation |
| Confirmation | Chargement dans le bouton "Supprimer" |
| Succès | Toast "Supprimé" + Navigation vers liste |
| Erreur | Toast + Fermeture du dialogue |

### Suppression groupée

- Afficher le nombre : "Supprimer 5 éléments"
- Confirmation requise
- Lister les éléments si < 5, sinon juste le nombre

---

## Annuler

### Règles

- **Variante** : Secondary
- **Position** : À gauche dans le groupe de boutons
- **Texte** : "Annuler"

### Comportement

| État du formulaire | Action Annuler |
|--------------------|----------------|
| Pas de modifications | Navigation immédiate |
| Modifications non sauvegardées | Dialogue de confirmation |

### Dialogue de confirmation

```
Titre : "Modifications non sauvegardées"

Description : "Vous avez des modifications non sauvegardées.
Voulez-vous vraiment quitter ?"

Boutons : [Rester]  [Quitter sans sauvegarder]
            ↑                ↑
        Secondary        Destructive
```

---

## Sauvegarder

### Règles

- **Variante** : Primary
- **Position** : À droite dans le groupe de boutons
- **Texte** : "Sauvegarder", ou action spécifique ("Créer", "Mettre à jour")

### États du bouton

| État | Apparence |
|------|-----------|
| Normal | "Sauvegarder" |
| Chargement | Spinner + "Sauvegarde..." |
| Désactivé | Grisé (si formulaire invalide) |

### Feedback

| Résultat | Feedback |
|----------|----------|
| Succès | Toast "Sauvegardé" + Navigation ou rester |
| Erreur de validation | Inline sous les champs |
| Erreur serveur | Toast d'erreur + Garder le formulaire |

---

## Exporter

### Règles

- **Variante** : Secondary
- **Icône** : Téléchargement
- **Position** : En-tête de page, actions secondaires

### Comportement

| Type | Comportement |
|------|--------------|
| Export rapide | Téléchargement immédiat |
| Export long | Chargement + Toast "Export en cours" |
| Export terminé | Toast "Export prêt" + Téléchargement |

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Supprimer d'un simple clic | Suppression accidentelle | Appui maintenu ou dialogue |
| Annuler à droite, Sauvegarder à gauche | Contraire aux conventions | Annuler à gauche, Sauvegarder à droite |
| Pas de chargement sur action async | Double-clic | Spinner + désactivé |
| Navigation avant fin de l'action | Perte de feedback | Attendre la fin |
| Message générique "Êtes-vous sûr ?" | Pas de contexte | Message spécifique |

---

## Labels des actions

### Bonnes pratiques

| Faire | Ne pas faire |
|-------|--------------|
| "Créer un élément" | "Soumettre" |
| "Sauvegarder les modifications" | "OK" |
| "Supprimer l'élément" | "Oui" |
| "Annuler" | "Non" |
| Verbe d'action spécifique | Verbe générique |

### Dans les dialogues de confirmation

| Faire | Ne pas faire |
|-------|--------------|
| [Annuler] [Supprimer] | [Non] [Oui] |
| [Rester] [Quitter] | [Annuler] [OK] |
| Verbes descriptifs | Réponses génériques |

---

## Voir aussi

[README](../README.md) | [Layouts](./layouts.md) | [Formulaires](./forms.md) | [États de chargement](./loading-states.md) | [Gestion des erreurs](./error-handling.md) | [Navigation](./navigation.md) | [États vides](./empty-states.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
