# App installée

Patterns pour une app web posée sur l'écran d'accueil d'un téléphone : barre du bas, haut de l'écran, démarrage, mises à jour.

---

## Principes

| Principe | Application |
|----------|-------------|
| **Le navigateur garde sa navigation** | La barre du bas n'existe que dans l'app installée, sur téléphone |
| **Une seule liste d'entrées** | En-tête, menu, barre du bas et recherche lisent `config/navigation.ts` |
| **Le haut de l'écran reste blanc** | L'en-tête prolonge la barre d'état du téléphone |
| **Rien ne défile de côté** | Ni la page, ni une barre dedans |
| **Une mise à jour ne coupe pas une saisie** | Elle s'annonce, puis attend |

---

## Barre du bas

- **`data-pwa` sur `<html>`**, posé avant le premier rendu (`markInstalledApp`), active la variante Tailwind `pwa:`. Tout ce qui est propre à l'app installée passe par elle.
- **Cinq onglets au plus**, réglages compris. Au-delà, regrouper derrière une page sommaire (« Plus »).
- La barre vient de `@vincweb/ui` ; l'app n'en donne que les onglets.
- **Ce qui flotte se pose au-dessus** : bouton d'assistant, toast et bandeau lisent une variable commune (`--dock`, `--dock-toast`), jamais un `bottom-4` en dur, qui les ferait passer sous la barre.

```tsx
// Correct
<button className="fixed right-4 bottom-(--dock)">…</button>

// Incorrect : recouvert par la barre dans l'app installée
<button className="fixed right-4 bottom-4">…</button>
```

---

## Haut de l'écran et fond de couleur

- **En-tête, `theme-color` et `theme_color` du manifeste : le même blanc opaque.** Un en-tête translucide ou teinté laisse une bande d'une autre couleur derrière l'heure et la batterie.
- **Un seul fond de couleur** pour toute l'app : plein à la connexion et au chargement, allégé sous les pages. Aucun fond opaque sur la coque, il cacherait celui-ci.
- Tout texte garde 4,5:1 **sur ce fond**, pas seulement sur du blanc.
- Compter l'encoche : `env(safe-area-inset-top)` et `env(safe-area-inset-bottom)`.

---

## Écran de chargement

L'app met un moment à démarrer : clés, documents, déchiffrement. Une page blanche pendant ce temps passe pour une panne.

- L'écran est écrit **en dur dans `index.html`**, avec ses styles : il s'affiche avant tout script. Les styles de l'app arrivent trop tard.
- Le composant React qui prend la suite montre **exactement** le même écran. Modifier l'un oblige à modifier l'autre.

---

## Rien ne défile de côté

Ce qui déborde passe à la ligne, se réduit à son icône, ou se replie dans un menu. Une barre d'onglets qui défile cache ses derniers onglets sans le dire.

Un parcours E2E ouvre chaque page à 375 px et cherche tout élément plus large que son cadre. Ajouter une page, c'est l'ajouter à cette liste.

---

## Mises à jour

- Service worker en mode **`prompt`**, enregistré à un seul endroit (`injectRegister: null`). En `autoUpdate` avec `injectManifest`, la nouvelle version attend la fermeture de **tous** les onglets : un téléphone garde l'ancienne indéfiniment.
- `sw.ts` garde son écoute de `SKIP_WAITING`. Sans elle, le rechargement reprend l'ancienne version.
- Chercher une version régulièrement, au retour au premier plan et au retour du réseau.
- L'annonce s'applique après un décompte, **suspendu** tant qu'une fenêtre est ouverte ou qu'un champ a le focus.

---

## Notifications touchées

Une notification mène à la page concernée par un **message** envoyé à l'app, pas par `client.navigate()`, qui n'ouvre pas la bonne page dans l'app installée. La garde de connexion retient l'adresse visée, pour y mener après la passkey.

⚠️ Le texte d'une notification programmée est lisible par le serveur. Y mettre un nombre et un délai (« 2 échéances cette semaine »), jamais un intitulé du coffre.

---

## Recherche

La recherche de l'app lit les données déchiffrées, **sur l'appareil**. Rien ne part au serveur. Accents et casse ignorés, termes cumulés : chaque mot ajouté resserre le résultat.

---

## Anti-patterns

| Anti-pattern | Problème | Solution |
|--------------|----------|----------|
| Barre du bas aussi dans le navigateur | Deux navigations superposées | Variante `pwa:` |
| Liste d'onglets recopiée | Une page ajoutée manque quelque part | `config/navigation.ts` |
| `bottom-4` en dur | Élément caché par la barre | `bottom-(--dock)` |
| En-tête translucide | Bande de couleur derrière l'heure | Blanc opaque |
| Onglets qui défilent de côté | Onglets invisibles | Icône et libellé court, ou menu |
| Mise à jour immédiate | Saisie perdue | Décompte suspendu |

---

## Voir aussi

[README](../README.md) | [Navigation](./navigation.md) | [Layouts](./layouts.md) | [États de chargement](./loading-states.md) | [Actions courantes](./common-actions.md)
