# Modales

Composants et règles pour les dialogues, confirmations et overlays.

---

## Composants

```tsx
// Composants du projet
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogDescription,
  DialogFooter,
  DialogTrigger,
  DialogClose,
} from '@/components/ui';
```

### Structure

```
Dialog
├── DialogTrigger (optionnel)
└── DialogContent
    ├── DialogHeader
    │   ├── DialogTitle
    │   └── DialogDescription (optionnel)
    ├── [Contenu]
    └── DialogFooter
        ├── Button (Annuler)
        └── Button (Confirmer)
```

---

## Cas d'usage

### Quand utiliser une modale

| Scénario | Pourquoi |
|----------|----------|
| Confirmation avant action destructive | Prévenir la perte de données |
| Création/modification rapide sans quitter la page | Garder le contexte |
| Afficher des détails sans navigation | Aperçu rapide |
| Formulaire simple (< 6 champs) | Pas besoin de page dédiée |
| Tâche unique et ciblée | Retirer les distractions |

### Quand NE PAS utiliser une modale

| Scénario | Utiliser plutôt |
|----------|-----------------|
| Formulaire complexe (> 6 champs) | Page dédiée |
| Assistant multi-étapes | Page dédiée |
| Contenu qui nécessite une URL | Page avec route |
| Contenu partageable | Page avec route |
| Modales imbriquées | Repenser le flux |
| Contenu long avec défilement | Page |

---

## Types de modales

### 1. Dialogue de confirmation

**Usage :** Confirmer des actions destructives ou importantes, quand il faut dire ce qui va arriver. Pour supprimer un simple élément, un appui maintenu suffit (cf. [Actions courantes](../patterns/common-actions.md)).

**Doit contenir :**
- Titre clair décrivant l'action
- Description des conséquences
- Bouton Annuler (secondaire)
- Bouton Confirmer (primaire ou destructif)

```tsx
<Dialog open={isOpen} onOpenChange={setIsOpen}>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Supprimer "Jean Tremblay"</DialogTitle>
      <DialogDescription>
        Cette action supprimera définitivement le locataire et toutes ses données.
        Cette action est irréversible.
      </DialogDescription>
    </DialogHeader>
    <DialogFooter>
      <Button variant="secondary" onClick={() => setIsOpen(false)}>
        Annuler
      </Button>
      <Button variant="destructive" onClick={handleDelete}>
        Supprimer
      </Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

### 2. Dialogue de formulaire

**Usage :** Création/modification rapide sans quitter la page.

**Doit contenir :**
- Titre du formulaire
- Champs (max 6)
- Bouton Annuler
- Bouton Soumettre avec état de chargement

**Règles :**
- Disposition en une colonne
- Auto-focus sur le premier champ
- Fermer uniquement en cas de succès

### 3. Dialogue d'information

**Usage :** Afficher des détails ou informations.

**Doit contenir :**
- Titre clair
- Zone de contenu
- Bouton Fermer

---

## Bonnes pratiques

### Tailles recommandées

| Contenu | Taille |
|---------|--------|
| Confirmation simple | Petite (400px) |
| Formulaire court (3-4 champs) | Défaut (500px) |
| Formulaire moyen (5-6 champs) | Grande (600px) |
| Contenu riche / aperçu | Très grande (800px) |

### Titres et boutons descriptifs

```tsx
// Correct
<DialogTitle>Supprimer "Rapport Q4 2024"</DialogTitle>
<Button variant="destructive">Supprimer le rapport</Button>

// Incorrect
<DialogTitle>Êtes-vous sûr ?</DialogTitle>
<Button>Oui</Button>
```

### Gestion de l'état du formulaire

```tsx
function EditModal({ tenant, onSave }) {
  const [open, setOpen] = useState(false);
  const form = useForm();

  // Réinitialiser le formulaire à l'ouverture
  useEffect(() => {
    if (open) {
      form.reset({ name: tenant.name, email: tenant.email });
    }
  }, [open, tenant]);

  // Vérifier les modifications non sauvegardées avant fermeture
  const handleOpenChange = (newOpen: boolean) => {
    if (!newOpen && form.formState.isDirty) {
      if (!confirm('Abandonner les modifications ?')) return;
    }
    setOpen(newOpen);
  };

  return (
    <Dialog open={open} onOpenChange={handleOpenChange}>
      {/* ... */}
    </Dialog>
  );
}
```

---

## Anti-patterns

### Ne jamais imbriquer les modales

Si une confirmation est nécessaire depuis une modale, **remplacer le contenu** au lieu d'ouvrir une seconde modale :

```tsx
// Correct : remplacement du contenu
function EditModal() {
  const [showDeleteConfirm, setShowDeleteConfirm] = useState(false);

  if (showDeleteConfirm) {
    return (
      <Dialog open>
        <DialogContent>
          <DialogTitle>Supprimer ?</DialogTitle>
          <DialogFooter>
            <Button onClick={() => setShowDeleteConfirm(false)}>Retour</Button>
            <Button variant="destructive" onClick={onDelete}>Supprimer</Button>
          </DialogFooter>
        </DialogContent>
      </Dialog>
    );
  }

  return (
    <Dialog open>
      <DialogContent>
        <DialogTitle>Modifier</DialogTitle>
        {/* Formulaire */}
        <DialogFooter>
          <Button variant="destructive" onClick={() => setShowDeleteConfirm(true)}>
            Supprimer
          </Button>
          <Button type="submit">Sauvegarder</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

### Pièges du `Modal` de `@vincweb/ui`

- **Il ne rend que ses fentes directes** (`Modal.Header`, `Modal.Body`, `Modal.Footer`). Un `<form>` autour d'elles donne une fenêtre **vide, sans erreur**. Le formulaire vit dans `Modal.Body`, et le bouton du pied le vise par `form={id}`.
- **Il donne le focus à son bouton de fermeture** : un `autoFocus` dans un champ est perdu. Poser le focus par une `ref`, après l'ouverture.
- **Son `Toggle` est un bouton sans `type`** : dans un `<form>`, il l'envoie.

### Ne pas créer d'implémentations personnalisées

Toujours utiliser le composant `Dialog`, jamais un `div` avec `position: fixed`.

### Autres erreurs courantes

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Modale imbriquée | UX confuse, problèmes d'accessibilité | Remplacer le contenu de la modale |
| Fermer sans vérifier les modifications | Perte de données | `form.formState.isDirty` |
| Titre générique "Êtes-vous sûr ?" | Manque de contexte | Titre spécifique à l'action |
| Boutons "Oui/Non" | Pas clair | Verbes d'action ("Supprimer", "Annuler") |
| Pas de chargement à la soumission | Confusion utilisateur | `isLoading` + texte "Sauvegarde..." |

---

## Comportement

### À l'ouverture
1. Focus déplacé vers la modale
2. Arrière-plan assombri
3. Défilement du body désactivé
4. Piège à focus actif

### Fermeture possible via
- Bouton X
- Bouton Annuler
- Touche Échap
- Clic sur l'overlay (sauf si formulaire modifié)
- Action réussie

### Règles critiques
1. **Avertir avant fermeture** si formulaire modifié
2. **Ne pas fermer en cas d'erreur** - garder la modale ouverte
3. **Fermer automatiquement en cas de succès** - avec toast
4. **Retourner le focus** à l'élément déclencheur

---

## Modale vs autres patterns

| Besoin | Pattern |
|--------|---------|
| Confirmation rapide | Modale |
| Création rapide (< 6 champs) | Modale |
| Aperçu de contenu | Modale |
| Formulaire complexe | Page dédiée |
| Assistant multi-étapes | Page dédiée |
| Panneau de paramètres | Drawer (panneau latéral) |
| Contenu partageable | Page avec URL |

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Accordéon](./accordion.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
