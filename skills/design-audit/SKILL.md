---
name: design-audit
description: Audite les composants UI React contre les design patterns Caudron — boutons, formulaires, états de chargement, gestion d'erreurs, modales, états vides, accessibilité. Utiliser quand on demande un audit de design, une revue UI/UX, ou une vérification de cohérence des composants.
---

# Skill: Design Audit

Analyse le code source pour détecter les écarts avec les design patterns documentés.

## Objectif

Comparer l'implémentation réelle des composants UI avec les règles définies dans `${CLAUDE_PLUGIN_ROOT}/blueprints/design-patterns/` et identifier les violations.

## Prérequis

Lire les blueprints de référence embarqués dans le plugin :

- `${CLAUDE_PLUGIN_ROOT}/blueprints/design-patterns/README.md`
- `${CLAUDE_PLUGIN_ROOT}/blueprints/design-patterns/components/*.md`
- `${CLAUDE_PLUGIN_ROOT}/blueprints/design-patterns/patterns/*.md`

Les chemins de code audités (`src/`) sont relatifs à la racine du projet analysé.

## Exécution

Sur un projet de taille non triviale, déléguer à l'agent `design-auditor` (read-only) plutôt que de tout lire soi-même. Il peut tourner en parallèle de `architecture-auditor` et `clean-code-auditor` si un audit complet est demandé.

## Règles d'Audit

### Boutons (BTN-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| BTN-001 | Un seul bouton primaire par page/vue | HIGH | Chercher plusieurs `variant="default"` dans le même fichier page |
| BTN-002 | Ordre des boutons (Annuler gauche, Primaire droite) | MEDIUM | Vérifier l'ordre des boutons dans les footers |
| BTN-003 | État de chargement pour actions async | HIGH | Chercher `onClick` avec mutation sans `disabled={isPending}` |
| BTN-004 | Confirmation pour actions destructives | HIGH | Chercher `variant="destructive"` avec `onClick` direct (sans dialog) |
| BTN-005 | aria-label pour boutons icônes | MEDIUM | Chercher `size="icon"` sans `aria-label` |

### Formulaires (FRM-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| FRM-001 | Label au-dessus, pas placeholder comme label | HIGH | Chercher `<input>` avec `placeholder` mais sans `<label>` associé |
| FRM-002 | Champs requis marqués avec * | LOW | Vérifier les champs `required` ont un indicateur visuel |
| FRM-003 | Erreurs inline sous le champ | MEDIUM | Chercher `toast.error` pour erreurs de validation (devrait être inline) |
| FRM-004 | Spinner dans bouton soumission | HIGH | Chercher `type="submit"` sans gestion de `isPending` |
| FRM-005 | Garder données en cas d'erreur | HIGH | Chercher `reset()` ou `setFormData({})` dans les handlers `onError` |

### Chargement (LD-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| LD-001 | Skeleton correspond au contenu | MEDIUM | Vérifier que les skeletons correspondent au layout réel |
| LD-002 | Spinner dans bouton, pas pleine page | HIGH | Chercher spinner pleine page (`fixed inset-0`) pour des fetches |
| LD-003 | Garder contenu pendant refetch | MEDIUM | Chercher `if (isLoading) return` sans distinction `isFetching` |
| LD-004 | Pas de skeleton pour formulaires | LOW | Chercher `Skeleton` dans les formulaires (devrait pré-remplir) |

### Erreurs (ERR-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| ERR-001 | Erreurs validation inline, pas toast | HIGH | Chercher `toast.error` pour erreurs de validation de champ |
| ERR-002 | Messages d'erreur conviviaux | MEDIUM | Chercher `error.message` ou `error.stack` affichés directement |
| ERR-003 | Option de réessai pour erreurs chargement | MEDIUM | Chercher états d'erreur sans bouton `refetch` ou "Réessayer" |
| ERR-004 | Toasts d'erreur persistants | LOW | Vérifier configuration des toasts d'erreur (pas de auto-dismiss) |

### Modales (MDL-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| MDL-001 | Pas de modales imbriquées | HIGH | Chercher `<Dialog>` à l'intérieur d'un autre `<Dialog>` |
| MDL-002 | Titres descriptifs | MEDIUM | Chercher `DialogTitle` avec "Êtes-vous sûr" ou contenu générique |
| MDL-003 | Vérification modifications non sauvegardées | MEDIUM | Chercher `Dialog` avec formulaire sans `isDirty` check |
| MDL-004 | Max 6 champs dans formulaire modal | LOW | Compter les inputs dans les `DialogContent` |

### États vides (EMP-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| EMP-001 | Message + action pour états vides | HIGH | Chercher `length === 0` retournant `null` ou juste du texte sans action |
| EMP-002 | Message spécifique au contexte | MEDIUM | Chercher messages génériques "Pas de données", "Aucun élément" |
| EMP-003 | Ton positif orienté action | LOW | Vérifier le wording des états vides |

### Cartes (CRD-*)

| ID | Règle | Sévérité | Pattern de Détection |
| -- | ----- | -------- | -------------------- |
| CRD-001 | Padding standard p-6 | LOW | Chercher `<Card>` sans padding ou avec padding non-standard |
| CRD-002 | Grille responsive | MEDIUM | Chercher grilles de cartes sans classes responsive (`md:grid-cols-2`) |

## Commandes de Détection

### BTN-001: Bouton primaire unique

```bash
grep -rE "variant=['\"]default['\"]" src/pages/ --include="*.tsx" -c | awk -F: '$2 > 1'
```

### BTN-004: Suppression sans confirmation

```bash
grep -rE "variant=['\"]destructive['\"].*onClick=\{[^}]*delete" src/ --include="*.tsx" | grep -v "setShow\|setOpen\|Confirm"
```

### BTN-005: Boutons icônes sans aria-label

```bash
grep -rE "size=['\"]icon" src/ --include="*.tsx" | grep -v "aria-label"
```

### FRM-001: Input sans label

```bash
grep -rE "<(Input|input).*placeholder=" src/ --include="*.tsx"
```

### FRM-003: Toast pour erreurs de validation

```bash
grep -rE "toast\.error.*invalid|toast\.error.*required|toast\.error.*validation" src/ --include="*.tsx" -i
```

### LD-002: Spinner pleine page pour fetch

```bash
grep -rE "fixed inset-0.*Spinner|Spinner.*fixed inset-0" src/pages/ --include="*.tsx"
```

### ERR-001: Toast pour validation

```bash
grep -rE "toast\.error.*form|toast\.error.*field|toast\.error.*input" src/ --include="*.tsx" -i
```

### ERR-002: Messages techniques exposés

```bash
grep -rE "error\.(message|stack)|\.message\}" src/ --include="*.tsx" | grep -v "getErrorMessage\|formatError"
```

### MDL-001: Modales imbriquées

```bash
grep -rE "<Dialog" src/ --include="*.tsx" -A 50 | grep -E "DialogContent.*Dialog"
```

### MDL-002: Titres génériques

```bash
grep -rE "DialogTitle.*[Êê]tes-vous|DialogTitle.*[Aa]re you sure|DialogTitle.*[Cc]onfirm" src/ --include="*.tsx"
```

### EMP-001: États vides sans action

```bash
grep -rE "\.length === 0.*return" src/ --include="*.tsx" | grep -v "Button\|Link\|action"
```

## Classification des Sévérités

| Sévérité | Critères |
| -------- | -------- |
| **HIGH** | Impact UX majeur, confusion utilisateur, perte de données potentielle |
| **MEDIUM** | Déviation du pattern, UX dégradée |
| **LOW** | Convention/style, amélioration mineure |

## Format de Rapport

Le rapport généré doit inclure :

1. **Résumé** — Totaux par sévérité
2. **Violations par catégorie** — BTN-*, FRM-*, LD-*, ERR-*, MDL-*, EMP-*, CRD-* avec fichier, ligne, description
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

- Les pages de paramètres peuvent avoir plusieurs boutons primaires (sauvegarde par section)
- Les formulaires multi-étapes peuvent dépasser 6 champs au total
- Les confirmations système peuvent utiliser des titres génériques

## Règles à vérifier manuellement

Certaines règles nécessitent une vérification visuelle :

1. **Skeleton correspond au layout** — Le skeleton doit avoir la même structure que le contenu réel
2. **Ordre des boutons** — Annuler à gauche, action principale à droite
3. **Ton des messages d'état vide** — Positif et orienté action
4. **Grille de cartes responsive** — 1 colonne mobile, 2-3 colonnes desktop
