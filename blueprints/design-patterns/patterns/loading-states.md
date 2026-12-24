# États de chargement

Patterns pour les états de chargement et le feedback visuel.

---

## Cas d'usage

### Principe fondamental

**Chaque action doit avoir un feedback visuel immédiat.** L'utilisateur ne doit jamais se demander "est-ce que ça a marché ?"

### Types de loaders

| Type | Usage |
|------|-------|
| **Skeleton** | Chargement initial de page/section |
| **Spinner** | Actions, boutons, petites zones |
| **Barre de chargement** | Refetch en arrière-plan, navigation |
| **Loader pleine page** | Démarrage initial de l'app uniquement, écrit en dur dans `index.html` (cf. [App installée](./installed-app.md)) |

### Quand utiliser quel loader

| Scénario | Loader | Position |
|----------|--------|----------|
| Chargement de page | Skeleton | Zone de contenu |
| Chargement de liste | Lignes skeleton | Zone tableau/liste |
| Action de bouton (soumettre, supprimer) | Spinner | Dans le bouton |
| Refetch en arrière-plan | Barre de chargement | Haut de la section |
| Contenu de modale | Spinner | Centre de la modale |
| Scroll infini | Spinner | Bas de la liste |
| Recherche pendant saisie | Spinner | Dans l'input |
| Upload de fichier | Barre de progression | Zone d'upload |

---

## Hiérarchie d'information

### Timing

| Contexte | Délai avant affichage |
|----------|----------------------|
| Actions de bouton | **0ms** (immédiat) |
| Contenu de page | **200ms** (éviter le flash) |
| Refetch en arrière-plan | **500ms** (ne pas distraire) |

| Contexte | Timeout avant erreur |
|----------|---------------------|
| Chargement de page | 10 secondes |
| Upload de fichier | 30 secondes |
| Rapports/exports | 60 secondes |

---

## Bonnes pratiques

### Skeleton qui correspond au contenu

Le skeleton **doit** correspondre à la structure du contenu réel :

```tsx
function ItemsList() {
  const { data, isLoading } = useItems();

  if (isLoading) {
    return (
      <div className="space-y-4">
        {Array.from({ length: 5 }).map((_, i) => (
          <div key={i} className="animate-pulse">
            <div className="h-4 bg-gray-200 rounded w-1/4 mb-2" />
            <div className="h-3 bg-gray-200 rounded w-1/2" />
          </div>
        ))}
      </div>
    );
  }

  return (
    <div className="space-y-4">
      {data.map((item) => (
        <ItemCard key={item.id} item={item} />
      ))}
    </div>
  );
}
```

### Spinner dans le bouton

```tsx
function SaveButton() {
  const mutation = useSaveItem();

  return (
    <Button
      onClick={() => mutation.mutate(formData)}
      disabled={mutation.isPending}
      className="min-w-[100px]" // Empêche le changement de largeur
    >
      {mutation.isPending ? (
        <>
          <Spinner size="sm" className="mr-2" />
          Sauvegarde...
        </>
      ) : (
        'Sauvegarder'
      )}
    </Button>
  );
}
```

### Garder le contenu pendant le refetch

```tsx
function Dashboard() {
  const { data, isLoading, isFetching } = useItems();

  return (
    <div className="relative">
      {/* Barre de chargement non bloquante pour refetch */}
      {isFetching && !isLoading && (
        <div className="absolute top-0 left-0 right-0 h-1 bg-blue-500 animate-pulse" />
      )}

      {isLoading && <ItemListSkeleton />}
      {!isLoading && data && <ItemTable items={data} />}
    </div>
  );
}
```

### Délai pour éviter le flash

```tsx
function useDelayedLoading(isLoading: boolean, delay = 200) {
  const [showLoader, setShowLoader] = useState(false);

  useEffect(() => {
    if (isLoading) {
      const timer = setTimeout(() => setShowLoader(true), delay);
      return () => clearTimeout(timer);
    }
    setShowLoader(false);
  }, [isLoading, delay]);

  return showLoader;
}

// Usage pour contenu de page (avec délai)
function ItemPage() {
  const { data, isLoading } = useItems();
  const showSkeleton = useDelayedLoading(isLoading, 200);

  if (isLoading && showSkeleton) {
    return <ItemSkeleton />;
  }

  return <ItemList items={data} />;
}

// Mais pour les boutons : PAS de délai
function SubmitButton() {
  const [isSubmitting, setIsSubmitting] = useState(false);
  // isLoading immédiat, pas de délai
  return (
    <Button isLoading={isSubmitting}>Soumettre</Button>
  );
}
```

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Spinner pleine page pour fetch de données | Bloque toute l'UI | Skeleton dans la zone de contenu |
| Cacher le contenu pendant refetch | UX saccadée | Barre de chargement + garder le contenu |
| Pas de feedback au clic de bouton | Utilisateur clique à nouveau | Spinner immédiat + désactivé |
| Skeleton qui ne correspond pas | Transition brusque | Correspondre au layout réel |
| Loader visible < 200ms | Flash inutile | Délai de 200ms pour les pages |
| Pas de timeout | Chargement infini | Erreur après 10s |

### Exemples d'erreurs

```tsx
// Ne pas faire : spinner pleine page
function ItemsList() {
  const { data, isLoading } = useItems();

  if (isLoading) {
    return (
      <div className="fixed inset-0 flex items-center justify-center bg-white">
        <Spinner size="xl" />
      </div>
    );
  }

  return <ItemTable items={data} />;
}

// Ne pas faire : rien pendant le chargement
function ItemsList() {
  const { data, isLoading } = useItems();

  if (isLoading) return null; // Écran blanc

  return <ItemTable items={data} />;
}

// Ne pas faire : bouton qui disparaît
function SaveButton() {
  const mutation = useSave();

  if (mutation.isPending) {
    return <Spinner />; // Bouton disparaît, layout change
  }

  return <Button>Sauvegarder</Button>;
}

// Ne pas faire : désactivé sans feedback visuel
function SaveButton() {
  const mutation = useSave();

  return (
    <Button disabled={mutation.isPending}> {/* Désactivé mais pas de spinner */}
      Sauvegarder
    </Button>
  );
}
```

---

## Règles par composant

### Tableaux
- Lignes skeleton (5-10 lignes)
- En-tête toujours visible pendant le chargement
- État vide si pas de résultats

### Formulaires
- **Ne jamais utiliser de skeleton** pour les formulaires
- Pré-remplir les valeurs connues immédiatement
- Spinner seulement sur le bouton de soumission

### Modales
- Spinner centré pendant le chargement du contenu
- Ou préfetch avant ouverture

### Résultats de recherche
- Spinner dans l'input de recherche
- Debounce (300ms)
- Garder les résultats précédents pendant la recherche

---

## Règles pour les boutons

1. **Désactiver immédiatement** le bouton
2. **Afficher un spinner** dans le bouton
3. **Changer le texte** : "Sauvegarder" -> "Sauvegarde..."
4. **Garder la même largeur** - Ne pas redimensionner
5. **À la fin** : Réactiver ou naviguer ailleurs

---

## Voir aussi

[README](../README.md) | [Layouts](./layouts.md) | [Formulaires](./forms.md) | [Gestion des erreurs](./error-handling.md) | [Navigation](./navigation.md) | [États vides](./empty-states.md) | [Actions courantes](./common-actions.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
