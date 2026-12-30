# Outils de Développement

Guide des outils de développement.

## Vue d'ensemble

```text
Outils de build
├── Vite               # Build frontend + dev server (HMR)
└── TypeScript         # Compilation et typage strict

Outils de qualité de code
├── ESLint             # Linting (flat config)
├── typescript-eslint  # Règles typées — sans lui, ESLint ne lit pas les .ts
├── Prettier           # Formatage du code
├── Knip               # Détection de code inutilisé
└── TypeScript         # Vérification des types

Garde-fou
├── CI sur chaque PR   # Lance la vérification sur un environnement propre
└── husky              # Facultatif : la lance aussi avant chaque commit

Outils d'environnement
└── dotenvx            # Gestion des variables d'environnement

Outils DB
├── Drizzle ORM        # Schéma + requêtes typées
└── Drizzle Kit        # Migrations + studio
```

---

## Vite

Build tool pour le frontend React. Rapide grâce à ESBuild et le HMR natif.

### Configuration

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

### Plugins courants

- `@vitejs/plugin-react` — Support React + Fast Refresh
- `@tailwindcss/vite` — Tailwind CSS v4
- `vite-plugin-pwa` — Progressive Web App (optionnel)
- `vite-plugin-wasm` + `vite-plugin-top-level-await` — Support WASM (Automerge, optionnel)

### Commandes

```bash
bun run dev      # Dev server avec HMR (port 5173)
bun run build    # Build production dans dist/
```

---

## TypeScript

Typage statique strict. Configuration unique à la racine du projet.

### Configuration

```jsonc
// tsconfig.json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "include": [
    "src",
    "netlify",
    "tests",
    "vite.config.ts",
    "vitest.config.ts",
    "playwright.config.ts"
  ],
  "exclude": ["node_modules", "dist"],
  "compilerOptions": {
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "moduleDetection": "force",
    "jsx": "react-jsx",
    "noEmit": true,
    "isolatedModules": true,
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,

    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "noImplicitOverride": true
  }
}
```

### Ce que `strict: true` ne couvre pas

`strict` est un raccourci pour huit options. Les cinq ci-dessous n'en font pas partie, et attrapent des bugs que le typage « strict » laisse passer. Trois sont attendues, deux sont facultatives :

| Option | Ce qu'elle attrape |
| ------ | ------------------ |
| `noUncheckedIndexedAccess` | `arr[0]` typé `T` alors que le tableau peut être vide, `map[clé]` supposée présente. Le plus rentable des cinq. |
| `exactOptionalPropertyTypes` (facultative) | `prop?: T` assigné à `undefined` explicitement — distingue « absente » de « présente et vide » |
| `verbatimModuleSyntax` | Impose `import type` pour les types : plus d'import de valeur effacé au build, ni d'effet de bord silencieusement supprimé |
| `noImplicitOverride` | Une méthode qui masque celle du parent sans le dire |
| `noPropertyAccessFromIndexSignature` (facultative) | `config.maybeTypo` sur un `Record<string, T>` — force `config['clé']` quand la clé n'est pas déclarée |

**Deux sont facultatives, parce qu'elles coûtent cher en rattrapage**, et pour des raisons différentes. Les activer sur un projet neuf si l'on y tient ; ailleurs, leur absence n'est pas un défaut :

- **`exactOptionalPropertyTypes`** : le pattern React `prop?: T` passé explicitement à `undefined` est partout. Sur un projet neuf il ne coûte rien ; en rattrapage, l'activer en dernier, une fois les autres passés.
- **`noPropertyAccessFromIndexSignature`** : le coût n'est pas réparti, il se concentre là où du code lit des données non typées — arguments d'outils, payloads, variables d'environnement. Constaté sur une base de 300 fichiers : 940 erreurs, dont 839 dans un seul sous-système qui lisait ses arguments dans un `Record<string, unknown>`. ⚠️ **Réécrire en `args['clé']` fait taire le compilateur sans rien corriger** : la faute de frappe vaut toujours `undefined`. Le remède est de **typer** ce qui est lu — si un schéma le décrit déjà, il porte le type. Tant que ce n'est pas fait, activer l'option n'achète rien.

Les trois attendues (`noUncheckedIndexedAccess`, `verbatimModuleSyntax`, `noImplicitOverride`) passent souvent sans une erreur : les activer d'abord, séparément, pour savoir ce que coûte chacune.

### Règles importantes

- **Une seule config** à la racine — pas de `tsconfig.app.json` / `tsconfig.node.json` séparés : deux configs divergent, et c'est celle qu'on ne lit pas qui laisse passer.
- **`include` liste tout ce qui contient du TypeScript** : front, serveur (`netlify`, ou `backend` et `amplify`), Relais, tests, configs. Un dossier oublié n'est vérifié ni par `tsc`, ni par le lint typé, et rien ne le signale.
- **Inférence privilégiée** : voir [Stratégie de typage](./typing.md)

```bash
bun run typecheck   # Vérification des types (tsc --noEmit)
```

### Paquet publié : la seule exception à la config unique

Un paquet qui émet ses types garde `include: ["src"]`, sinon ses tests partiraient dans `dist`. Les tests ont alors leur propre `tests/tsconfig.json`, qui étend celui de la racine.

⚠️ **Ce second fichier ne sert que si `check` le lance** : `"typecheck:tests": "tsc --noEmit -p tests/tsconfig.json"`. Vitest et `bun test` effacent les types sans les lire. Constaté : des tests verts qui importaient un type inexistant.

⚠️ **Deux options changent ce qui est publié** : `noUncheckedIndexedAccess` peut ajouter `| undefined` à un type inféré exporté, `verbatimModuleSyntax` peut laisser un `import "zod"` là où il ne restait rien. Comparer `dist` avant et après, et monter la version s'il bouge.

---

## ESLint

Linting avec flat config pour détecter les erreurs et enforcer les conventions.

### Configuration

⚠️ **Un bloc `{js,jsx}` seul ne lint pas le projet.** Dans une base TypeScript, il ne matche presque aucun fichier : le lint passe au vert sans avoir rien lu. Il faut un second bloc `{ts,tsx}` étendu par `typescript-eslint`, et c'est lui qui fait le travail.

```javascript
// eslint.config.js
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import tseslint from 'typescript-eslint'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  // `.claude` abrite les worktrees : sans lui, ESLint lirait une copie du dépôt par worktree.
  globalIgnores(['dist', 'dist-amplify', '.amplify', '.netlify', '.claude', 'coverage']),
  {
    files: ['**/*.{js,jsx}'],
    extends: [
      js.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: globals.browser,
      parserOptions: { ecmaFeatures: { jsx: true } },
    },
  },
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.strictTypeChecked,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: globals.browser,
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
        ecmaFeatures: { jsx: true },
      },
    },
    rules: {
      // Même détection que `verbatimModuleSyntax`, mais corrigée par `--fix`.
      '@typescript-eslint/consistent-type-imports': 'error',
      // Même convention que `noUnusedParameters`, qui exempte déjà le préfixe `_`.
      '@typescript-eslint/no-unused-vars': [
        'error',
        { argsIgnorePattern: '^_', caughtErrorsIgnorePattern: '^_' },
      ],
      // Un fichier plus long qu'un écran de lecture est presque toujours
      // plusieurs fichiers. Lignes brutes — ni `skipComments` ni
      // `skipBlankLines` : le nombre signalé est celui de `wc -l`, donc
      // vérifiable sans relancer le lint.
      'max-lines': ['error', { max: 300 }],
    },
  },
  {
    // Une fixture Playwright reçoit un `use()` que la règle prend pour celui de React.
    files: ['tests/e2e/**'],
    rules: { 'react-hooks/rules-of-hooks': 'off' },
  },
  {
    // Le code serveur : garder les dossiers que le projet possède.
    files: ['{netlify,backend,amplify}/**/*.{js,ts}'],
    languageOptions: {
      globals: globals.node,
    },
  },
])
```

Avec `@vincweb/crdt`, ajouter `'@typescript-eslint/no-dynamic-delete': 'off'` : `delete doc[clé]` est la façon dont Automerge retire une entrée, et un document ne peut pas contenir la `Map` que la règle recommande.

```bash
bun add --dev typescript-eslint eslint-plugin-react-hooks eslint-plugin-react-refresh
bun run lint   # eslint . --max-warnings 0
```

**`--max-warnings 0`** : sans lui, un avertissement ne fait rien échouer. `react-hooks/exhaustive-deps` n'est qu'un avertissement par défaut.

### Vérifier que le lint lit vraiment le code

Un lint vert ne prouve rien tant qu'on ne sait pas ce qu'il a lu. Demander à ESLint la config d'un vrai composant :

```bash
bunx eslint --print-config src/App.tsx | jq -c '[.rules["react-hooks/rules-of-hooks", "@typescript-eslint/no-floating-promises"][0]]'
```

| Réponse | Sens |
| ------- | ---- |
| `[2,2]` | Conforme |
| Erreur de `jq` (ESLint a répondu `undefined`) | Aucun bloc ne couvre les `.tsx` : le projet n'est pas linté |
| `[null,…]` | Les règles des Hooks manquent, souvent posées sur `{js,jsx}` seulement |
| `[…,null]` | Preset non typé : les promesses oubliées passent |

Lire la sévérité, pas la présence : une règle à `off` figure aussi dans la réponse, avec `0`.

Constaté sur une app en service : `eslint .` vert depuis des mois, un seul fichier lu, `eslint.config.js` lui-même.

### Pourquoi `strictTypeChecked`

C'est le niveau qui exige le **type checker**, pas seulement l'analyse syntaxique : il trouve les `await` oubliés, les promesses non gérées, les comparaisons toujours vraies, les `any` qui se propagent. `recommended` seul les laisse tous passer. `projectService: true` fournit le programme TypeScript sans avoir à lister les `tsconfig` à la main.

Le coût est réel — `strictTypeChecked` remonte beaucoup sur une base existante. C'est le prix d'une seule fois.

### Rattraper une base existante

- **Partir d'un `tsc` à zéro erreur, après un `bun install` frais.** Un type introuvable vaut `any`, et chaque `any` déclenche des `no-unsafe-*` en cascade : des `node_modules` périmés ont fait passer une app de 113 à 335 signalements.
- **Regarder la répartition avant le total.** Sur une base de 280 fichiers, 509 des 730 signalements venaient de deux règles sans gravité : `no-confusing-void-expression`, que `--fix` corrige, et `restrict-template-expressions` sur des nombres.
- ⚠️ **Admettre les nombres dans un gabarit demande de redire toutes les options.** `{ allowNumber: true }` seul rend aux autres leurs défauts, qui acceptent `undefined` et `any` : la règle ne signale presque plus rien. Écrire `{ allowAny: false, allowBoolean: false, allowNever: false, allowNullish: false, allowNumber: true, allowRegExp: false }`.
- **Commencer par ce qui cache des bugs** : `no-floating-promises`, `no-misused-promises`, `react-hooks/*`, `no-base-to-string`.
- ⚠️ **Ne pas retirer une garde sur une donnée venue d'ailleurs** parce que `no-unnecessary-condition` la dit inutile. Document du coffre écrit par une ancienne version, réseau, fichier importé : le type promet une valeur que la donnée n'a pas toujours. Garder la garde, et plafonner.
- **Plafonner ce qui reste.** Passer la règle en `warn` et fixer `--max-warnings` au nombre constaté : aucun nouveau cas n'entre, et le nombre se baisse à chaque correction. Un `off` laisserait tout entrer.

### Désactiver une règle

Une règle de `strictTypeChecked` qu'on désactive se désactive **une fois, globalement, avec sa raison écrite au-dessus** — jamais par une pluie de commentaires `eslint-disable` qui répètent la même justification à chaque occurrence. Si la même désactivation revient partout, c'est une décision d'architecture : elle se documente dans la config, à un seul endroit.

### `max-lines` : active partout, sans exemption

Outillée, la règle échoue au lint et se corrige tout de suite ; écrite dans un guide, elle se relit et s'oublie. C'est pour ça qu'elle vit ici plutôt que dans une grille d'audit.

**Pas de bloc d'exemption par dossier.** La tentation est d'exclure les fichiers « de données » — traductions, formes de documents, schémas de validation — au motif que leur longueur serait normale. Elle ne l'est pas : un fichier de traductions de 900 lignes se découpe par domaine aussi bien qu'un composant, et l'exemption, une fois posée, accueille silencieusement tout ce qu'on range dans le dossier. Une exemption est une règle qu'on a cessé d'appliquer.

Le seuil de **300** est un plancher dur, pas une cible. Les grilles de clean code visent plus bas — 200 pour un fichier, 150 pour un composant — parce que l'outil bloque le pire pendant que la revue pousse vers le mieux. Un fichier qui approche 300 est déjà un fichier à découper.

Sur une base existante qui dépasse largement, poser le seuil au maximum constaté et le descendre par paliers vaut mieux que de désactiver la règle : un cliquet retient, une exemption non. Un dossier très au-dessus des autres reçoit **son propre plafond**, au maximum constaté, plutôt que de relever celui de tout le projet.

---

## Prettier

Formatage automatique du code pour un style cohérent.

### Configuration

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

`trailingComma: "all"` et non `"es5"` : la virgule finale sur les paramètres de fonction et les imports réduit le diff d'une ligne à l'ajout suivant. C'est le défaut de Prettier depuis la v3 — un projet resté sur `"es5"` produit des diffs plus bruyants que les autres, pour rien.

Le plugin `prettier-plugin-tailwindcss` trie automatiquement les classes Tailwind :

```typescript
// Avant
<div className="p-4 flex bg-white items-center">

// Après (formaté)
<div className="flex items-center bg-white p-4">
```

```bash
bun run format   # Formate tout le code
```

---

## Knip

Détection de code inutilisé (exports, dépendances, fichiers).

### Configuration

Fichier `knip.json` dédié plutôt qu'une clé inline dans `package.json` : le `$schema` donne l'autocomplétion et la validation, et une config qui grandit ne noie pas le manifeste.

```json
{
  "$schema": "https://unpkg.com/knip@6/schema.json",
  "entry": ["netlify/functions/*.ts", "scripts/*.ts", "src/sw.ts", "tests/**/*.spec.ts"]
}
```

Les points d'entrée sont les fichiers que rien n'importe mais qui sont bien exécutés — handlers de fonctions, service worker, specs. Sans eux, Knip les déclare orphelins, ainsi que tout ce qu'eux seuls utilisent.

### `ignore` : chaque ligne est du code mort accepté

`ignore` fait taire Knip, il ne corrige rien. Une entrée qui traîne, c'est un fichier que plus personne n'utilise et que le prochain audit ne signalera pas.

```json
{
  "ignore": [
    // Chargé dynamiquement par la config Vite, invisible du graphe statique.
    "src/plugins/*.ts"
  ]
}
```

Règle : **pas d'`ignore` sans commentaire justificatif au-dessus**, et la justification doit dire pourquoi Knip se trompe — pas pourquoi on n'a pas eu le temps de nettoyer. « À supprimer plus tard » n'est pas une justification, c'est une note qui va dans le suivi des tâches, pas dans la config.

### Ce que Knip détecte

- **Exports non utilisés** : fonctions/types exportés mais jamais importés
- **Dépendances fantômes** : packages dans `package.json` mais non utilisés
- **Fichiers orphelins** : fichiers non importés dans le projet
- **Types non utilisés** : interfaces/types jamais référencés

```bash
bun run knip   # Analyse le projet
```

---

## Drizzle ORM + Kit

ORM TypeScript pour PostgreSQL avec inférence de types complète.

### Schéma

```typescript
// netlify/lib/schema.ts
import { pgTable, text, uuid, timestamp } from 'drizzle-orm/pg-core'

export const resources = pgTable('resources', {
  id: uuid('id').defaultRandom().primaryKey(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
})
```

### Commandes

```bash
bun run db:generate   # Génère une migration depuis le schéma
bun run db:migrate    # Applique les migrations
bun run db:studio     # Interface web Drizzle Studio
bun run db:push       # Push le schéma directement (dev)
```

### Configuration

```typescript
// drizzle.config.ts
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  schema: 'netlify/lib/schema.ts',
  out: 'drizzle',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.NETLIFY_DATABASE_URL!,
  },
})
```

---

## dotenvx

Gestion sécurisée des variables d'environnement.

### Usage

```bash
# Charger les variables et exécuter une commande
bun run dotenvx drizzle-kit migrate

# Le script "dotenvx" dans package.json
"dotenvx": "dotenvx run -f .env --"
```

### Pourquoi dotenvx ?

- **Multi-environnement** : `.env`, `.env.production`
- **Détection** des variables manquantes
- Utilisé uniquement pour les commandes qui ont besoin des variables hors Netlify (migrations, scripts)

---

## Tailwind CSS v4

Framework CSS utility-first. La v4 utilise `@tailwindcss/vite` comme plugin Vite (plus de `tailwind.config.js`).

### Configuration

```css
/* src/index.css */
@import 'tailwindcss';

@theme {
  --font-sans: 'Inter Variable', sans-serif;
  --font-heading: 'Sora Variable', sans-serif;
}
```

---

## Scripts de vérification

Deux niveaux, et la distinction compte : `check` est rapide, tourne en boucle pendant le développement et c'est **lui** que le hook pre-commit lance ; `deep-check` est complet et se lance délibérément, avant une livraison. En intégration continue, `format:check` le remplace (cf. « Intégration continue »).

### check

```json
"check": "bun run lint && bun run typecheck && bun run test && bun run build"
```

Lint, types, tests, build. ⚠️ **`check` ne lance ni `format` ni `knip`** — un fichier mal formaté ou un export mort passe donc sans bruit.

### deep-check

```json
"deep-check": "bun install && bun run format && bun run check && bun run knip"
```

Ajoute l'installation (pour partir d'un `node_modules` à jour), le formatage et la détection de code mort.

⚠️ **`security` n'y est pas** — cf. la section suivante : ce n'est pas un oubli, c'est la seule façon qu'il reste utile.

Il **ne va pas dans le hook pre-commit** : `bun i` dépend du réseau, et une réponse lente bloquerait un commit qui n'a rien à se reprocher. Sa place est avant une livraison, en pre-push, ou en CI.

### security

```json
"security": "bun audit"
```

**`bun audit` est un outil de diagnostic, pas de remédiation.** C'est la distinction qui décide où le brancher : il dit ce qui est vulnérable, il ne dit pas ce que tu peux y faire — et sur un projet qui consomme des packages internes ou un écosystème de build fourni, la réponse est souvent « rien ».

⚠️ **Ne le brancher dans aucune chaîne bloquante locale** — ni `check`, ni `deep-check`, ni le hook pre-commit. Une vulnérabilité transitive publiée un mardi matin, ou simplement non corrigeable, rendrait la chaîne rouge en permanence. Un garde-fou qui bloque toujours finit contourné, puis retiré, et ne sert plus le jour où il signale quelque chose de réel. Constaté : un audit qui remonte dix-huit failles dont aucune n'est corrigeable sur place ne produit aucune action, seulement l'habitude d'ignorer une sortie rouge.

**La remédiation vient de Dependabot**, qui n'ouvre une PR que lorsqu'un correctif **existe** — c'est-à-dire exactement quand il y a quelque chose à faire. `security` se lance à la main : avant une livraison, et quand une PR de mise à jour arrive, pour voir ce qu'elle referme. En CI, il peut échouer sans gêner personne (cf. « Intégration continue »).

⚠️ **Le compteur additionne ce qui n'est pas comparable.** Le score d'un avis suppose le pire contexte, pas le tien. Trois surfaces à séparer avant de s'alarmer :

| Surface | Exposition | Exemple |
| ------- | ---------- | ------- |
| Bundle client | Un attaquant qui n'est pas déjà chez toi | Une visionneuse PDF qui exécute du script sur un fichier piégé |
| Fonction serveur | L'API, depuis Internet | Un parseur atteint par une requête |
| Outillage de build | Ta machine, ta CI — supply chain | Un déni de service dans un parseur de globs pendant un lint |

Une faille « haute » dans un parseur qui ne verra jamais l'entrée concernée ne vaut rien. Une faille « moyenne » sur un chemin réel du bundle client compte plus que dix hautes en devDependencies. Trier par surface avant de trier par sévérité.

À savoir : `bun audit` **saute les packages qui ne viennent pas du registre par défaut**. Les dépendances internes publiées sur un registre privé ne sont donc pas couvertes — leur sécurité se vérifie chez elles, pas ici. Elles restent la porte par laquelle leurs propres transitives vulnérables entrent chez toi : c'est là que le correctif se pose.

### Hook pre-commit

La vérification n'est une règle que si elle est automatique. **Il en faut une, pas deux** : une CI sur chaque PR suffit, et le hook devient alors facultatif. Un projet sans CI, ou où l'on pousse directement sur `main`, a besoin du hook.

```bash
bun add --dev husky
bunx husky init
```

`husky init` crée `.husky/pre-commit` et ajoute le script `prepare` au `package.json` — il n'y a plus ni `husky install` ni wrapper shell à écrire à la main. Remplacer ensuite le contenu du hook généré par :

```bash
bun run check
```

**`check`, pas `deep-check`.** Un hook doit être rapide et hors ligne : il se déclenche à chaque commit, et tout ce qui dépend du réseau ou prend une minute finit contourné au `--no-verify`, puis désactivé. Lint, types, tests et build suffisent à empêcher un commit cassé.

Le `prepare` réinstalle les hooks après chaque `bun install`, y compris sur un clone frais. Pour outrepasser ponctuellement : `HUSKY=0 git commit …` ou `git commit --no-verify`.

### Workflow

1. **Développement** : `bun run dev`, `bun run check` en boucle
2. **Commit** : `bun run check` avant, ou le hook s'en charge
3. **Avant de pousser ou de livrer** : `bun run deep-check`, qui ajoute format et knip
4. **Ponctuellement** : `bun run security`, avant une livraison ou à l'arrivée d'une PR Dependabot — jamais dans une chaîne bloquante

---

## Environnement figé

Trois fichiers courts qui évitent trois classes de « ça marche chez moi ».

### .editorconfig

Applique l'indentation et les fins de ligne **avant** que Prettier ne tourne, et dans tous les éditeurs — y compris pour les fichiers que Prettier ne traite pas (`.env.sample`, `Makefile`, YAML).

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false
```

### Version du runtime

Déclarée dans `package.json` :

```json
"engines": {
  "bun": ">=1.3.0",
  "node": ">=22"
}
```

⚠️ **`engines` ne bloque rien avec Bun** : `bun install` l'ignore, sans erreur ni avertissement (npm ne l'applique qu'avec `engine-strict=true`). C'est une déclaration d'intention, lue par les humains et par la CI — pas un garde-fou.

Pour qu'il en soit un, la contrainte doit être posée là où elle s'exécute : la version épinglée dans le workflow CI (`oven-sh/setup-bun` accepte `bun-version`), et un `.node-version` que les gestionnaires de version locaux savent lire.

### Mises à jour de dépendances

**C'est le canal de remédiation du projet**, pas un confort : `bun audit` détecte, Dependabot corrige. Sans lui il ne reste qu'une liste d'avis que personne n'a le temps de traiter, et la sortie rouge devient du décor.

```yaml
version: 2
registries:
  github-npm:
    type: npm-registry
    url: https://npm.pkg.github.com
    token: ${{secrets.NPM_TOKEN}}
updates:
  - package-ecosystem: npm
    directory: /
    registries:
      - github-npm
    schedule:
      interval: weekly
    ignore:
      # typescript-eslint exige `typescript <6.1.0` : TypeScript 7 fait échouer tout le lint.
      # À retirer quand sa peerDependency l'accepte.
      - dependency-name: typescript
        update-types: ['version-update:semver-major']
    groups:
      dev-dependencies:
        dependency-type: development
```

Grouper les dépendances de développement évite la pluie de PR d'une par package. Le revers : une seule version incompatible bloque les autres. D'où `ignore`, toujours avec ce qui permettra de le retirer.

⚠️ **Déclarer les registres privés, sinon les packages internes sont ignorés en silence.** Sans le bloc `registries`, Dependabot ne résout pas les `@scope/*` publiés ailleurs que sur npm — donc précisément ceux dont tu maîtrises le correctif. Même angle mort que `bun audit`, qui les saute aussi : personne ne les regarde, et c'est par eux qu'entrent leurs propres transitives.

### Versions figées et versions forcées

Une transitive vulnérable est souvent figée **en dessous** de ce que l'amont autorise déjà : le paquet qui la consomme déclare `^6.1.0`, le correctif est en `6.2.3`, et c'est le lockfile seul qui retient l'ancienne. Le remède est de **remonter le lockfile**, pas de forcer une version.

⚠️ `bun update` ne touche que les dépendances **directes** — les transitives ne bougent pas. Il faut `bun update --latest` ou une réinstallation sans lockfile, qui emportent aussi les directes : à faire délibérément, pas au détour d'un audit.

⚠️ **Un bloc `overrides` sort du contrat des paquets qui consomment la dépendance.** Il marche, y compris hors des `peerDependencies` déclarées, et c'est le problème : rien ne signale la divergence, ni au prochain bump amont, ni quand le correctif arrive par la voie normale. Si l'on en pose un, décider **du même geste ce qui le retire** — sinon il survit à la raison qui l'a créé.

---

## Intégration continue

C'est le garde-fou par défaut d'un projet qui passe par des PR. Elle vérifie sur un environnement propre — un `node_modules` local peut cacher une dépendance oubliée du `package.json`, ou des paquets périmés.

Un workflow suffit :

```yaml
name: check
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install --frozen-lockfile
      - run: bun run format:check
      - run: bun run check
      - run: bun run knip
      - run: bun run security
```

Trois points comptent ici :

- **`bun run security` a sa place ici et nulle part ailleurs en bloquant.** Un job rouge se regarde sans empêcher qui que ce soit de travailler, contrairement à un `deep-check` ou un hook. Si même en CI le rouge devient permanent faute de correctif disponible, sortir l'étape plutôt que la subir — et compter sur Dependabot.
- **`--frozen-lockfile`** fait échouer le job si le lockfile ne correspond pas au `package.json`, au lieu de le mettre à jour en silence. C'est, plus que l'audit, la vraie protection supply chain : le vecteur réel des compromissions npm est un paquet substitué ou un script d'installation, pas un avis publié.
- **`format:check` et non `deep-check`.** `deep-check` appelle `format`, c'est-à-dire `prettier --write` : en CI, il corrigerait le formatage puis jetterait le résultat, laissant passer la dérive que le job prétend bloquer. Il faut un script qui vérifie sans écrire :

```json
"format:check": "prettier --check ."
```

---

## Récapitulatif

| Outil | Rôle | Commande |
| ----- | ---- | -------- |
| Vite | Build + dev server | `bun run dev` / `bun run build` |
| TypeScript | Typage statique | `bun run typecheck` |
| ESLint | Linting | `bun run lint` |
| typescript-eslint | Règles typées — **à brancher dans `eslint.config`**, l'installer ne suffit pas | `bun run lint` |
| Prettier | Formatage | `bun run format` |
| Knip | Code inutilisé | `bun run knip` |
| Vitest | Tests unitaires + couverture (`@vitest/coverage-v8`, `jsdom`) | `bun run test` |
| testing-library | Tests de composants React | `bun run test` |
| Playwright | Tests E2E | `bun run test:e2e` |
| bun audit | Dépendances vulnérables — **diagnostic seul**, hors des chaînes bloquantes | `bun run security` |
| Dependabot | Remédiation : une PR quand un correctif existe | `.github/dependabot.yml` |
| husky | Vérification avant commit — facultatif avec une CI de PR | `.husky/pre-commit` |
| Drizzle Kit | Migrations DB | `bun run db:migrate` |
| Tailwind CSS | Styling | - |
| dotenvx | Variables env | - |

### Scripts attendus

```json
{
  "check": "bun run lint && bun run typecheck && bun run test && bun run build",
  "deep-check": "bun install && bun run format && bun run check && bun run knip",
  "lint": "eslint . --max-warnings 0",
  "typecheck": "tsc --noEmit",
  "format": "prettier --write .",
  "format:check": "prettier --check .",
  "knip": "knip",
  "security": "bun audit",
  "test": "vitest run",
  "test:watch": "vitest",
  "test:coverage": "vitest run --coverage",
  "test:e2e": "playwright test"
}
```

⚠️ **`test` désigne les tests unitaires, `test:e2e` les tests de bout en bout.** Un projet où `test` lance Playwright fait échouer `check` sur une suite lente qui exige un serveur — et n'a nulle part où mettre les tests unitaires.

---

**Navigation** : [Index](./README.md) | [Données du coffre](./vault-data.md) | [Frontend](./frontend.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Tests](./tests.md)
