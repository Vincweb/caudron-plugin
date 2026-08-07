# Tests E2E

Architecture des tests end-to-end avec Playwright.

## Stack

- **Playwright** pour les tests E2E
- **Bun** comme runtime
- Pas de framework de test unitaire (tout est E2E)

## Structure

```
tests/
├── pages/          # Tests par page (miroir de src/pages/)
├── seed/           # Création/suppression de données via API
├── services/       # Authentification (token JWT)
└── utils/          # Helpers (auth-headers, inject-token)
```

Les fichiers de test suivent la structure du frontend : `pages/{domaine}/{action}.spec.ts`.

## Configuration Playwright

```typescript
// playwright.config.ts
export default defineConfig({
  testDir: './tests',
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

Pas de `webServer` : le serveur de dev doit être lancé séparément (`bun run dev`).

## Authentification

Les tests utilisent un service qui obtient un JWT via l'API et l'injecte dans `localStorage` :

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
bun run test                    # Tous les tests
bun run test:ui                 # Interface Playwright UI
bun run test:headed             # Navigateur visible
bun run test:debug              # Mode debug
bun run test:chromium           # Chromium uniquement
```

## Couverture

Les tests de parcours complets (flows) sont intégrés dans les fichiers de test de leur domaine respectif. Les préoccupations UI transversales (responsive) sont testées dans le contexte réel de chaque page via les deux projets Playwright (Desktop Chrome + Mobile Safari).

---

**Navigation** : [Index](./README.md) | [Frontend](./frontend.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Outils](./tools.md)
