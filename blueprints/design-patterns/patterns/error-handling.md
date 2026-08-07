# Gestion des erreurs

Patterns pour l'affichage et la gestion des erreurs.

---

## Cas d'usage

### Principe fondamental

**Afficher les erreurs là où l'utilisateur peut agir.** Erreurs de champ près du champ. Erreurs d'action dans un toast. Erreurs de page dans la zone de page.

### Où afficher chaque erreur

| Type d'erreur | Affichage |
|---------------|-----------|
| Validation de champ | Inline, sous le champ |
| Soumission de formulaire (validation serveur) | Toast |
| Soumission de formulaire (erreur serveur) | Toast |
| Échec de chargement de page | État d'erreur dans la zone |
| Échec d'action (supprimer, modifier) | Toast |
| Erreur réseau | Toast ou Bannière |
| Permission refusée (403) | Redirection ou Toast |
| Non trouvé (404) | Page d'erreur complète |
| Session expirée (401) | Redirection vers login |

---

## Hiérarchie d'information

### Messages d'erreur

| Ne pas montrer | Montrer à la place |
|----------------|-------------------|
| "500 Internal Server Error" | "Une erreur est survenue. Veuillez réessayer." |
| "ECONNREFUSED" | "Impossible de se connecter. Vérifiez votre connexion." |
| "Unique constraint violation" | "Ce courriel est déjà utilisé." |
| "JWT expired" | "Votre session a expiré. Veuillez vous reconnecter." |
| Stack traces | Message convivial |
| Codes HTTP | Message explicatif |

### Contenu requis

**Toujours inclure :**
- Ce qui s'est passé (en langage simple)
- Comment corriger (si l'utilisateur peut agir)
- Option de réessai (si approprié)

**Ne jamais inclure :**
- Stack traces
- Codes HTTP
- Messages techniques
- Messages système internes

---

## Bonnes pratiques

### Erreurs de validation inline

```tsx
function EmailField() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState<string | null>(null);

  const handleBlur = () => {
    if (!email) {
      setError('Le courriel est requis');
    } else if (!isValidEmail(email)) {
      setError('Format de courriel invalide');
    } else {
      setError(null);
    }
  };

  return (
    <div className="space-y-1">
      <label className="text-sm font-medium">Courriel</label>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        onBlur={handleBlur}
        className={cn(
          'w-full rounded border px-3 py-2',
          error ? 'border-red-500' : 'border-gray-300'
        )}
      />
      {error && <p className="text-sm text-red-600">{error}</p>}
    </div>
  );
}
```

### Erreurs serveur avec Toast

```tsx
const mutation = useMutation({
  mutationFn: createItem,
  onSuccess: () => {
    toast.success('Élément créé');
    navigate('/items');
  },
  onError: (error) => {
    // Toast pour erreur serveur, données du formulaire intactes
    toast.error(getErrorMessage(error));
  },
});

function getErrorMessage(error: unknown): string {
  if (error instanceof AxiosError) {
    switch (error.response?.status) {
      case 400: return 'Veuillez vérifier vos données.';
      case 401: return 'Session expirée. Veuillez vous reconnecter.';
      case 403: return 'Vous n\'avez pas la permission.';
      case 404: return 'Élément non trouvé.';
      case 409: return 'Cet élément existe déjà.';
      default: return 'Une erreur est survenue. Veuillez réessayer.';
    }
  }
  return 'Une erreur inattendue est survenue.';
}
```

### État d'erreur avec réessai

```tsx
function ItemsList() {
  const { data, error, isLoading, refetch } = useQuery({
    queryKey: ['items'],
    queryFn: fetchItems,
  });

  if (isLoading) return <LoadingSpinner />;

  if (error) {
    return (
      <div className="flex flex-col items-center justify-center py-12 text-center">
        <AlertCircle className="h-12 w-12 text-red-500 mb-4" />
        <h3 className="text-lg font-semibold mb-2">Impossible de charger les éléments</h3>
        <p className="text-gray-500 mb-4">
          Une erreur est survenue lors du chargement.
        </p>
        <Button onClick={() => refetch()}>Réessayer</Button>
      </div>
    );
  }

  return <ItemTable items={data} />;
}
```

---

## Anti-patterns

### Ne pas faire

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Toast pour erreur de validation | Pas contextuel | Inline sous le champ |
| Vider le formulaire en cas d'erreur | Perte de données | Garder les données |
| Message technique ("Error 500") | Incompréhensible | Message convivial |
| Pas d'option de réessai | Utilisateur bloqué | Bouton "Réessayer" |
| Alerte inline pour erreur serveur | Confusion avec validation | Toast |
| Stack trace visible | Non professionnel, risque sécurité | Message simple |

### Exemples d'erreurs

```tsx
// Ne pas faire : toast pour validation
function EmailField() {
  const handleBlur = () => {
    if (!email) {
      toast.error('Le courriel est requis'); // Mauvais : utiliser inline
    }
  };
  return <input onBlur={handleBlur} />;
}

// Ne pas faire : vider en cas d'erreur
const handleSubmit = async (data) => {
  try {
    await createItem(data);
  } catch (error) {
    setFormData({ name: '', email: '' }); // Perte de données!
    setError('Échec');
  }
};

// Ne pas faire : message technique
if (error) {
  return (
    <div className="text-red-500">
      Erreur : {error.message} {/* "Request failed with status 500" */}
      <pre>{error.stack}</pre> {/* Stack trace visible! */}
    </div>
  );
}
```

---

## Règles de validation

### Moment

| Type de validation | Quand |
|--------------------|-------|
| Champ requis | Au blur |
| Format (courriel, téléphone) | Au blur |
| Complexe (mot de passe) | Au changement (temps réel) |
| Inter-champs | À la soumission |
| Côté serveur | À la soumission |

### Affichage

1. Erreur sous le champ
2. Bordure rouge sur le champ
3. Message explicatif
4. Effacer quand l'utilisateur corrige

---

## Règles des toasts d'erreur

1. **Durée** : Les toasts d'erreur ne doivent **pas** disparaître automatiquement
2. **Position** : En haut à droite de l'écran
3. **Max visible** : 3 toasts
4. **Contenu** : Message court, optionnellement action de réessai

---

## Pages d'erreur

### 404 - Non trouvé

**Afficher :**
- Message "Page non trouvée"
- Suggestion de retour ou accueil
- Option de recherche si applicable

### 403 - Accès refusé

**Afficher :**
- Message "Accès refusé"
- Explication pourquoi (si connue)
- Action pour demander accès ou upgrader
- Navigation retour

### État d'erreur générique

**Doit contenir :**
1. Icône d'erreur (rouge)
2. Titre : "Impossible de charger [contenu]"
3. Description brève
4. Bouton Réessayer
5. Navigation alternative (retour, accueil)

**Ne doit pas contenir :**
- Détails techniques
- Stack traces
- Blame ("Le serveur a planté")

---

## Arbre de décision

```
Erreur de validation ?
  -> Oui : Inline sous le champ
  -> Non : Continuer...

Pendant le chargement de page/section ?
  -> Oui : État d'erreur dans cette zone avec réessai
  -> Non : Continuer...

Après une action utilisateur ?
  -> Oui : Toast
  -> Non : Continuer...

Erreur de permission ?
  -> Oui : Redirection ou page accès refusé
  -> Non : Continuer...

404 ?
  -> Oui : Page non trouvée
  -> Non : Toast générique
```

---

## Voir aussi

[README](../README.md) | [Layouts](./layouts.md) | [Formulaires](./forms.md) | [États de chargement](./loading-states.md) | [Navigation](./navigation.md) | [États vides](./empty-states.md) | [Actions courantes](./common-actions.md)

[Boutons](../components/buttons.md) | [Modales](../components/modals.md) | [Tableaux](../components/tables.md) | [Notifications](../components/notifications.md) | [Inputs](../components/inputs.md) | [Cartes](../components/cards.md) | [Badges](../components/badges.md) | [Accordéon](../components/accordion.md) | [Tooltip](../components/tooltip.md)
