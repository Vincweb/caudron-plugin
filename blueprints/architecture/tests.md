# Tests

Trois niveaux, deux outils, des rôles qui ne se recouvrent pas.

## Stack

| Niveau | Outil | Ce qu'il couvre | Commande |
| ------ | ----- | --------------- | -------- |
| Unitaire | **Vitest** + `@vitest/coverage-v8` | Logique pure de `services/`, helpers, transformations | `bun run test` |
| Composants | **Vitest** + `@testing-library/react` | Rendu, interactions, états d'un composant isolé | `bun run test` |
| Bout en bout | **Playwright** | Parcours réels à travers l'app authentifiée | `bun run test:e2e` |

⚠️ **`test` lance Vitest, `test:e2e` lance Playwright.** C'est `test` qui entre dans `check` : la suite unitaire tourne en secondes et sans serveur, l'E2E demande une app démarrée et n'a pas sa place dans une boucle de développement.

### Pourquoi pas tout en E2E

Un parcours E2E qui échoue dit que *quelque chose* est cassé, rarement quoi. Il est lent, dépend d'un serveur et d'un état, et se met à échouer pour des raisons étrangères au bug. La logique métier pure — calculs, parsing, agrégations, règles de validation — se teste en millisecondes avec Vitest, et l'échec pointe la fonction.

Règle de partage : **si une fonction n'a besoin ni du DOM ni du réseau, elle se teste unitairement.** L'E2E est réservé à ce que seul un vrai navigateur peut vérifier.

## Structure

```text
tests/
├── services/       # Tests unitaires de la logique pure (miroir de src/services/)
├── components/     # Tests de composants (testing-library)
├── hooks/          # Tests de hooks
└── e2e/
    ├── pages/      # Parcours par page (miroir de src/pages/)
    ├── seed/       # Création/suppression de données via API
    └── utils/      # Helpers (auth-headers, inject-token)
```

Unitaires en `*.test.ts` / `*.test.tsx`, E2E en `*.spec.ts`.

⚠️ **Le suffixe seul ne sépare rien** : les globs par défaut des deux outils ramassent `test` **et** `spec`. Sans les deux lignes ci-dessous, Playwright exécute les tests unitaires et Vitest tente d'exécuter les parcours E2E — chacun échouant sur les fichiers de l'autre.

```typescript
// playwright.config.ts
testDir: './tests/e2e'

// vitest.config.ts
test: { include: ['tests/**/*.test.{ts,tsx}'] }
```

## Couverture

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    include: ['tests/**/*.test.{ts,tsx}'],
    environment: 'jsdom',
    coverage: {
      provider: 'v8',
      include: ['src/services/**', 'src/lib/**'],
      thresholds: { lines: 80, functions: 80, branches: 70 },
    },
  },
})
```

`environment: 'jsdom'` exige la devDependency `jsdom` — sans elle, Vitest échoue au démarrage sur les tests de composants.

Le seuil porte sur **la logique pure**, pas sur `src/` entier : viser un pourcentage global pousse à écrire des tests de composants sans valeur pour faire monter le chiffre. `services/` et `lib/` sont testables sans effort et c'est là que vivent les bugs de calcul.

Un seuil qui n'échoue pas le build n'est pas un seuil. `bun run test:coverage` doit sortir en erreur sous la barre.

### Sur une base existante : un cliquet, pas la cible

80 / 80 / 70 est la cible d'un projet qui a écrit ses tests au fur et à mesure. Posé tel quel sur une base qui part de zéro, il fait échouer `check` en permanence — donc on le retire, et il ne reste rien.

Même mécanique que `max-lines` (cf. [Outils](./tools.md)) : **poser le seuil juste sous le niveau atteint, et le remonter à chaque lot de tests**. Un cliquet retient, une absence de seuil non.

⚠️ Deux conditions pour que ce ne soit pas un alibi : le commentaire de la config dit **la cible et pourquoi on n'y est pas**, et l'écart vit dans le suivi des tâches avec le prochain lot nommé. Un seuil bas sans plan écrit est un seuil désactivé qui se donne un air.

⚠️ **Descendre un seuil pour faire passer un `check` est le geste à ne jamais faire** : c'est le lot de tests qui manque, pas le seuil qui est trop haut. La seule baisse légitime accompagne une suppression de code testé.

## Configuration Playwright

```typescript
// playwright.config.ts
export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:8888',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'Mobile Safari', use: { ...devices['iPhone 12'] } },
  ],
})
```

Cette config suppose un serveur de dev lancé à part (`bun run dev`). Une app derrière une passkey le fait lancer par Playwright (cf. « Authentification »).

## Authentification

### App derrière une passkey

Une app zero-knowledge ne s'ouvre pas avec un jeton injecté : sans la passkey, le trousseau reste fermé et aucun écran n'a de données. Les parcours utilisent l'authenticator virtuel de Chrome (DevTools Protocol).

```typescript
await cdp.send('WebAuthn.addVirtualAuthenticator', {
  options: {
    protocol: 'ctap2',
    transport: 'internal',
    hasResidentKey: true,
    hasUserVerification: true,
    isUserVerified: true, // sans lui, le PRF n'est pas évalué
    hasPrf: true, // sans lui, le trousseau ne s'ouvre pas
  },
})
```

- Un test qui a besoin d'un coffre déroule le **vrai** écran de création (`createVault(page)`). Chromium seulement : les autres navigateurs n'ont pas cet authenticator.
- Le serveur de test est lancé par Playwright (`webServer`), base et fichiers **en mémoire**, avec `reuseExistingServer: false`. Réutilisé, un `bun dev` laissé ouvert ferait tourner les tests sur un coffre déjà rempli.
- ⚠️ **L'écran ne prouve pas l'écriture** : attendre la réponse de `/api/sync/save` du document concerné, puis recharger et relire la valeur.
- **À 375 px**, un parcours ouvre chaque page et vérifie que rien ne défile de côté. Une page ajoutée s'ajoute à sa liste.

### App à jeton simple

Hors zero-knowledge, un service obtient un JWT via l'API et l'injecte dans `localStorage` :

```typescript
// tests/services/auth.ts
export async function authenticateAsEditor(page: Page): Promise<void>
export async function authenticateAsViewer(page: Page): Promise<void>
```

L'injection se fait via `page.addInitScript()` qui écrit dans `localStorage` avant le chargement de la page.

## Seed de données

Les fonctions de seed créent et suppriment des données via l'API backend :

```typescript
// tests/seed/
createTestResource(page, overrides?)   → { id, name }
deleteTestResource(page, id)           → void
```

Chaque fonction utilise un token authentifié pour s'authentifier.

## Patterns de test

### Page publique

```typescript
test.use({ storageState: { cookies: [], origins: [] } })

test.beforeEach(async ({ page }) => {
  await page.goto('/login')
  await page.waitForLoadState('networkidle')
})
```

### Page authentifiée

```typescript
test.beforeEach(async ({ page }) => {
  await authenticateAsEditor(page)
  await page.goto('/app/resources')
  await page.waitForLoadState('networkidle')
})
```

### Avec données de test

```typescript
let resourceId: string

test.beforeAll(async ({ browser }) => {
  const page = await browser.newPage()
  const resource = await createTestResource(page)
  resourceId = resource.id
  await page.close()
})

test.afterAll(async ({ browser }) => {
  const page = await browser.newPage()
  await deleteTestResource(page, resourceId)
  await page.close()
})
```

## Commandes

```bash
bun run test                    # Suite unitaire (Vitest) — entre dans `check`
bun run test:watch              # Vitest en continu pendant le développement
bun run test:coverage           # Vitest + seuils de couverture
bun run test:e2e                # Suite Playwright — serveur de dev requis
bun run test:e2e -- --ui        # Interface Playwright
bun run test:e2e -- --headed    # Navigateur visible
```

## Portée de la suite E2E

Les parcours complets vivent dans le fichier de test de leur domaine plutôt que dans un fichier « flows » à part. Les préoccupations transversales (responsive) sont vérifiées dans le contexte réel de chaque page via les deux projets Playwright (Desktop Chrome + Mobile Safari), pas dans une suite dédiée.

Garder cette suite courte est un objectif en soi : chaque parcours ajouté allonge le temps avant de savoir si le code marche. Ce qu'un test unitaire peut couvrir n'a rien à faire ici.

---

**Navigation** : [Index](./README.md) | [Données du coffre](./vault-data.md) | [Frontend](./frontend.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Outils](./tools.md)
