---
name: architecture-audit
description: Audite l'architecture d'un projet web React/Hono contre l'architecture cible Caudron — structure des dossiers, isolation des couches (hooks, contexts, services, composants), inférence de types Hono RPC, validation Zod, filtrage par vault. Utiliser quand on demande un audit d'architecture, une revue de structure, ou une vérification des conventions architecturales du projet.
---

# Skill: Architecture Audit

Analyse le code source pour détecter les écarts avec l'architecture documentée.

## Objectif

Comparer l'implémentation réelle du codebase avec les règles définies dans `${CLAUDE_PLUGIN_ROOT}/blueprints/architecture/` et identifier les violations.

## Prérequis

Lire les blueprints de référence embarqués dans le plugin :

- `${CLAUDE_PLUGIN_ROOT}/blueprints/architecture/frontend.md`
- `${CLAUDE_PLUGIN_ROOT}/blueprints/architecture/backend.md`
- `${CLAUDE_PLUGIN_ROOT}/blueprints/architecture/typing.md`

Les chemins de code audités (`src/`, `netlify/`) sont relatifs à la racine du projet analysé.

## Exécution

Sur un projet de taille non triviale, déléguer à l'agent `architecture-auditor` (read-only) plutôt que de tout lire soi-même. Il peut tourner en parallèle de `design-auditor` et `clean-code-auditor` si un audit complet est demandé.

## Règles d'Audit

### Frontend (FE-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| FE-001 | Hooks simples (TanStack Query only) | HIGH | Chercher `useEffect`, multiples `useState`, logique métier dans `src/hooks/` |
| FE-002 | Contexts sans appels réseau | HIGH | Chercher `fetch`, `honoClient` dans `src/contexts/` |
| FE-003 | Services isolés | MEDIUM | Chercher imports depuis `components`, `hooks`, `contexts`, `pages` dans `src/services/` |
| FE-004 | honoClient pour inférence de types | HIGH | Chercher `honoClient.(get\|post\|patch\|delete)<` (types génériques manuels) dans `src/hooks/` |
| FE-005 | Utiliser res.ok, pas json.success | MEDIUM | Chercher `json.success`, `!json.success`, `.success` dans `src/hooks/` |
| FE-006 | Pas d'export de types *FromApi | MEDIUM | Chercher `export type \w+FromApi` dans `src/hooks/` |
| FE-007 | Composants sans appels réseau | HIGH | Chercher `fetch`, `honoClient` dans `src/components/` |
| FE-008 | Layouts sans props | MEDIUM | Chercher `export const \w+Layout = \(.*:` avec paramètres dans `src/layouts/` |
| FE-009 | Une page = une route | HIGH | Détecter même composant utilisé pour plusieurs routes dans `src/routes/` |
| FE-010 | Pas de navigation dans les hooks data | MEDIUM | Chercher `useNavigate`, `navigate(`, `toast` dans `src/hooks/data/` |
| FE-011 | Pas d'état local dans hooks data | MEDIUM | Chercher `useState` (hors queryFn) dans `src/hooks/data/` |
| FE-012 | Services uniquement dans hooks/data | HIGH | Chercher imports `services/` dans `src/components/`, `src/pages/`, `src/layouts/` |

### Backend (BE-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| BE-001 | Method chaining pour Hono RPC | HIGH | Vérifier `.get().post()` vs `router.get()` séparé dans `netlify/routes/` |
| BE-002 | Validation Zod sur chaque route POST/PATCH | HIGH | Chercher `.post(` ou `.patch(` sans `zValidator` dans `netlify/routes/` |
| BE-003 | Pas de champ `success` dans réponses HTTP | MEDIUM | Chercher `c.json.*success` dans `netlify/routes/` |
| BE-004 | Pas de return type explicite | LOW | Chercher `: Promise<` dans `netlify/routes/` et `netlify/lib/` |
| BE-005 | Filtrage par vault ID (JWT) | HIGH | Vérifier que les routes protégées utilisent `c.get('auth')` pour filtrer |
| BE-006 | Bons codes HTTP | MEDIUM | Vérifier 201 pour POST, 204 pour DELETE dans `netlify/routes/` |

### Typage (TY-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| TY-001 | Pas de return types explicites | LOW | Chercher `: Promise<` dans les fonctions backend |
| TY-002 | Types inférés depuis Drizzle | MEDIUM | Interfaces dupliquant les types du schéma Drizzle |
| TY-003 | Frontend sans duplication de types DB | HIGH | Chercher interfaces d'entités DB dans `src/types/` |

### Code (CD-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| CD-001 | Named exports uniquement | LOW | Chercher `export default` (exception: pages pour React.lazy) |
| CD-002 | Pas d'any explicite | HIGH | Chercher `: any`, `as any`, `<any>` dans tous les fichiers TS |
| CD-003 | Code en anglais | LOW | Vérifier noms de variables/fonctions en français |

## Commandes de Détection

### FE-001: Complexité des Hooks

```bash
grep -r "useEffect" src/hooks/ --include="*.ts" --include="*.tsx"
grep -r "useState.*useState" src/hooks/ --include="*.ts" --include="*.tsx"
```

### FE-002: Réseau dans Contexts

```bash
grep -rE "(fetch|honoClient)" src/contexts/ --include="*.ts" --include="*.tsx"
```

### FE-003: Isolation Services

```bash
grep -rE "from '.*/components|from '.*/hooks|from '.*/contexts|from '.*/pages" src/services/ --include="*.ts" --include="*.tsx"
```

### FE-004: honoClient Type Inférence

```bash
grep -rE "honoClient\.(get|post|patch|delete|upload)<" src/hooks/ --include="*.ts" --include="*.tsx"
```

### FE-005: res.ok Check

```bash
grep -rE "(json\.success|!json\.success|\.success)" src/hooks/ --include="*.ts"
```

### FE-006: Export FromApi Types

```bash
grep -rE "export type \w+FromApi" src/hooks/ --include="*.ts"
```

### FE-007: Composants sans appels réseau

```bash
grep -rE "(fetch\(|honoClient\.)" src/components/ --include="*.ts" --include="*.tsx"
```

### FE-008: Layouts sans props

```bash
grep -rE "export const \w+Layout = \(\{[^}]*\}:" src/layouts/ --include="*.tsx" | grep -v "children"
```

### FE-009: Une page = une route

```bash
grep -rE "<Route.*element=\{<\w+Page" src/routes/ --include="*.tsx"
```

### FE-010: Pas de navigation dans les hooks data

```bash
grep -rE "(useNavigate|navigate\(|toast\(|toast\.)" src/hooks/data/ --include="*.ts"
```

### FE-011: Pas d'état local dans hooks data

```bash
grep -rE "useState\(" src/hooks/data/ --include="*.ts"
```

### FE-012: Services uniquement dans hooks/data

```bash
grep -rE "from '.*/services/" src/components/ src/pages/ src/layouts/ --include="*.ts" --include="*.tsx"
```

### BE-001: Method chaining Hono RPC

```bash
# Chercher routes séparées (perte d'inférence)
grep -rE "^\w+\.(get|post|patch|delete)\(" netlify/routes/ --include="*.ts"
```

### BE-002: Validation Zod manquante

```bash
grep -rE "\.(post|patch)\(" netlify/routes/ --include="*.ts" | grep -v "zValidator"
```

### BE-003: Champ success dans réponses HTTP

```bash
grep -rE "c\.json\(.*success" netlify/routes/ --include="*.ts"
```

### BE-004: Return types explicites

```bash
grep -rE "\): Promise<" netlify/routes/ netlify/lib/ --include="*.ts"
```

### TY-003: Duplication Types Frontend

```bash
# Chercher des interfaces qui dupliquent le schéma Drizzle dans src/types/
grep -rE "^export interface" src/types/ --include="*.ts"
```

### CD-001: Named exports uniquement

```bash
grep -rE "^export default" src/ netlify/ --include="*.ts" --include="*.tsx" | grep -v "/pages/"
```

### CD-002: Pas d'any explicite

```bash
grep -rE "(: any|as any|<any>)" src/ netlify/ --include="*.ts" --include="*.tsx"
```

## Classification des Sévérités

| Sévérité | Critères |
| -------- | -------- |
| **CRITICAL** | Risque sécurité, intégrité des données, bloque fonctionnalité core |
| **HIGH** | Violation architecturale impactant la maintenabilité |
| **MEDIUM** | Déviation mineure, dette technique |
| **LOW** | Convention/style, opportunité d'amélioration |

## Format de Rapport

Le rapport généré doit inclure :

1. **Résumé** — Totaux par sévérité
2. **Violations par catégorie** — FE-*, BE-*, TY-*, CD-* avec fichier, ligne, description
3. **Tâches recommandées** — Actions de remédiation priorisées
4. **Couverture des règles** — Status PASS/FAIL par règle

## Principes

- **Non-destructif** : Ne jamais modifier le code source
- **Basé sur preuves** : Chaque violation cite fichier et ligne
- **Actionnable** : Chaque violation a une action de remédiation claire
- **Priorisé** : Focus sur violations à fort impact
- **Déterministe** : Même codebase = même rapport

## Exceptions Connues

Certains patterns sont intentionnels :

- Types `*FormData`, `*WithRelations`, `*Props` sont autorisés dans `src/types/`
- Les fichiers dans `src/pages/` peuvent utiliser `export default` pour React.lazy()
- Le binary sync CRDT peut utiliser `fetchWithAuth` directement (pas TanStack Query)

### BE-003: Clarification success interne vs HTTP

Le champ `success` est **interdit dans les réponses HTTP** (`c.json`) mais **autorisé en interne** entre fonctions comme discriminated union pour la gestion d'erreurs type-safe :

```typescript
// INTERDIT : success dans la réponse HTTP
return c.json({ success: true, data: user })  // NON!

// AUTORISÉ : success interne (fonction → route)
const result = await authenticate(credentials)
if (!result.success) {
  return c.json({ error: 'Unauthorized' }, 401)
}
return c.json({ data: result.user })  // OK : pas de success dans la réponse
```
