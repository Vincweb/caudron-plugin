# Notifications

Composants et règles pour les toasts, alertes et bannières.

---

## Types de notifications

| Type | Usage | Durée | Action utilisateur |
|------|-------|-------|-------------------|
| **Toast** | Résultat d'action, info temporaire | Auto-dismiss | Fermeture optionnelle |
| **Alerte inline** | Info contextuelle, persistante | Persistant | Fermeture optionnelle |
| **Bannière** | Annonces système | Persistant | Fermer ou action |
| **Badge** | Compteurs, indicateurs de statut | Persistant | Aucune |

---

## Cas d'usage

### Quel type utiliser ?

| Scénario | Type |
|----------|------|
| Formulaire sauvegardé avec succès | Toast (succès) |
| Échec de sauvegarde | Toast (erreur) |
| Erreur de validation de champ | Inline sous le champ |
| Erreur API au chargement de page | État d'erreur dans la zone |
| Utilisateur hors ligne | Bannière |
| Annonce nouvelle fonctionnalité | Bannière |
| Compteur non lu | Badge |
| Indication pour un champ | Texte inline |

---

## Toast

### Quand utiliser

- Après une action réussie (création, sauvegarde, suppression)
- Après une action échouée
- Pour une information temporaire

### Variantes

| Variante | Usage | Auto-dismiss |
|----------|-------|--------------|
| Succès (vert) | Action réussie | Oui (5s) |
| Erreur (rouge) | Action échouée | **Non** (fermeture manuelle) |
| Avertissement (jaune) | Avertissement important | Oui (8s) |
| Info (bleu) | Information neutre | Oui (5s) |

### Règles

1. **Position :** En haut à droite du viewport
2. **Max visible :** 3 toasts à la fois
3. **Empilement :** Nouveaux toasts en dessous
4. **Fermeture :** Tous peuvent être fermés manuellement
5. **Toasts d'erreur :** Ne **jamais** auto-dismiss

### Messages

| Correct | Incorrect |
|---------|-----------|
| "Locataire créé avec succès" | "Succès" |
| "Échec de la sauvegarde" | "Erreur" |
| "Courriel envoyé à jean@example.com" | "Fait" |
| "3 éléments supprimés" | "Opération terminée" |

```tsx
// Correct
toast.success("Locataire 'Jean Tremblay' créé avec succès");
toast.error("Impossible de mettre à jour le loyer : valeur invalide");

// Incorrect
toast.success("Succès");
toast.error("Erreur");
```

### Configuration

```tsx
// Toast d'erreur : ne pas auto-dismiss
toast.error("Échec de la sauvegarde", {
  duration: Infinity,
  dismissible: true,
});

// Toast de succès : auto-dismiss après 5s
toast.success("Modifications sauvegardées", {
  duration: 5000,
});
```

---

## Alerte inline

### Quand utiliser

- Information contextuelle persistante
- Avertissement sur l'état actuel
- Texte d'aide pour une section
- Avis de dépréciation

### Variantes

| Variante | Usage |
|----------|-------|
| Info | Information utile |
| Avertissement | Quelque chose nécessite attention |
| Erreur | Quelque chose ne va pas |
| Succès | Confirmation d'état |

### Règles

1. **Position :** En haut de la section concernée
2. **Fermable :** Seulement si l'info n'est pas critique
3. **Message clair :** Quoi et pourquoi
4. **Action :** Inclure si l'utilisateur peut agir

### Exemples

**Alerte info :**
```
Ce rapport est généré chaque nuit. Dernière mise à jour : il y a 2 heures.
```

**Alerte avertissement :**
```
Votre abonnement expire dans 3 jours. Renouvelez maintenant pour éviter toute interruption.
```

**Alerte erreur :**
```
Impossible de synchroniser avec le système externe. Certaines données peuvent être obsolètes.
```

---

## Bannière

### Quand utiliser

- Annonces système
- Maintenance planifiée
- Nouvelles fonctionnalités
- Statut hors ligne
- Avertissements critiques

### Règles

1. **Position :** En haut de l'app, au-dessus du header
2. **Pleine largeur :** Couvre tout le viewport
3. **Fermable :** Généralement oui
4. **Mémoriser fermeture :** Ne pas réafficher le même message
5. **Max une bannière :** Ne pas empiler les bannières

### Contenu

- Message court, une ligne
- Bouton d'action optionnel
- Bouton de fermeture (X)

```tsx
// Correct : annonce système
<Banner variant="warning">
  Maintenance planifiée samedi de 22h à 2h. Certaines fonctionnalités seront indisponibles.
</Banner>

// Correct : statut hors ligne
{!isOnline && (
  <Banner variant="error">
    Vous êtes hors ligne. Les modifications seront sauvegardées à la reconnexion.
  </Banner>
)}
```

---

## Bonnes pratiques

### Un seul feedback par action

Ne **jamais** combiner plusieurs types de notification pour le même résultat.

```tsx
// Correct
const handleDelete = async () => {
  await deleteTenant(tenantId);
  toast.success("Locataire supprimé");
};

// Incorrect
const handleDelete = async () => {
  await deleteTenant(tenantId);
  toast.success("Locataire supprimé");
  setShowSuccessAlert(true); // Redondant
  setShowSuccessModal(true); // Encore plus redondant
};
```

### Messages spécifiques

Toujours décrire **ce qui s'est passé**, pas juste "Succès" ou "Erreur".

### Feedback par action

| Action | Pendant | Succès | Erreur |
|--------|---------|--------|--------|
| Création | Bouton en chargement | Toast + Navigation | Toast |
| Modification | Bouton en chargement | Toast | Toast |
| Suppression | Bouton en chargement | Toast + Navigation/Rafraîchissement | Toast |
| Export | Bouton en chargement | Toast + Téléchargement | Toast |
| Import | Indicateur de progression | Toast + Rafraîchissement | Toast |
| Toggle | Changement immédiat | Pas de feedback | Toast + Retour arrière |

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Toast + Alerte pour la même action | Feedback redondant | Un seul type de notification |
| Toast d'erreur qui disparaît | Utilisateur peut rater l'erreur | `duration: Infinity` pour les erreurs |
| Message générique "Succès" | Pas de contexte | Message spécifique |
| Bannière pour feedback d'action | Mauvais usage | Toast pour les actions |
| Validation de formulaire en toast | Pas contextuel | Erreurs inline sous les champs |

### Exemples d'erreurs

```tsx
// Ne pas faire : bannière pour feedback d'action
const handleSave = async () => {
  await saveData();
  setShowBanner({ type: "success", message: "Données sauvegardées" });
  // Utiliser toast à la place
};

// Ne pas faire : validation en bannière
<Banner variant="error">
  Veuillez remplir tous les champs requis.
  {/* Devrait être des erreurs inline sous chaque champ */}
</Banner>
```

---

## Feedback de formulaire

### Erreurs de validation
- Afficher inline, sous le champ
- Bordure rouge sur le champ invalide
- Effacer l'erreur quand l'utilisateur corrige

### Soumission
- État de chargement sur le bouton
- Succès : Toast + Navigation
- Erreur : Toast + Garder les données du formulaire

### Jamais
- Vider le formulaire en cas d'erreur
- Afficher les erreurs de validation dans un toast
- Multiples feedbacks pour le même événement

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
