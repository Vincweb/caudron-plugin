<div align="center">

<img src="docs/banner.png" alt="" width="600">

# caudron-plugin

**L'architecture cible, les règles de code et les agents d'audit — dans Claude Code.**

Plugin qui embarque les conventions des projets web Caudron et les skills qui les appliquent.
Il s'installe **au niveau de chaque projet** : une fois en place, Claude connaît l'architecture
attendue et sait auditer le code contre elle, sans dépendre d'aucun chemin extérieur.

</div>

<br>

## Contenu

### Skills

| Commande | Rôle |
| -------- | ---- |
| `/caudron-plugin:diff-audit` | **Les changements en cours** — conformité + achèvement de la tâche |
| `/caudron-plugin:architecture-audit` | Structure, isolation des couches, inférence Hono RPC, filtrage par vault — plus rigueur du `tsconfig`, stratégie de tests et outillage |
| `/caudron-plugin:clean-code-audit` | Nommage, fonctions, gestion d'erreurs, TypeScript strict, commentaires, code smells |
| `/caudron-plugin:design-audit` | Boutons, formulaires, chargement, erreurs, modales, états vides, app installée, accessibilité |

Les trois derniers auditent un projet entier. `diff-audit` n'audite que ce qui vient d'être écrit, s'appuie sur leurs grilles pour les seuls domaines touchés, et ajoute la question qu'aucune grille ne pose : **la tâche est-elle vraiment finie ?** Sa description invite à la lancer en fin de tâche sans qu'on ait à la demander.

### Agents

Trois auditeurs spécialisés, tous **read-only** (`Read`, `Grep`, `Glob`, `Bash` en lecture seule — pas d'`Edit`, pas de `Write`). Chacun lit son domaine de blueprints et rend un diagnostic sourcé `fichier:ligne`. Sur un audit complet, ils tournent en parallèle.

| Agent | Domaine |
| ----- | ------- |
| `architecture-auditor` | `FE-*`, `BE-*`, `VD-*` (données du coffre), `TY-*`, `CD-*`, `CFG-*` (tsconfig), `TE-*` (tests), `TL-*` (outillage) |
| `design-auditor` | `BTN-*`, `FRM-*`, `LD-*`, `ERR-*`, `MDL-*`, `EMP-*`, `CRD-*`, `APP-*` (app installée) |
| `clean-code-auditor` | `NM-*`, `FN-*`, `EH-*`, `TS-*`, `CM-*`, `PR-*`, `CS-*` |

### Règles

`blueprints/` contient l'architecture cible et les standards — la source de vérité, lue à la demande :

```text
blueprints/
├── architecture/      # frontend, backend, vault-data, typing, tests, tools
├── design-patterns/   # components/ et patterns/
├── clean-code/        # naming, functions, error-handling, typescript, comments, principles, code-smells
├── web-app.md         # blueprint d'un projet web complet
└── mcp-bridge.md      # outils MCP : pont local et Relais
```

Skills et agents y accèdent via `${CLAUDE_PLUGIN_ROOT}/blueprints/...`, résolu à l'exécution vers le répertoire d'installation du plugin. Un plugin ne peut pas référencer de fichiers hors de son dossier : c'est pour ça que les blueprints vivent ici et nulle part ailleurs.

## Stack visée

Bun · TypeScript strict · React 19 + Vite 8 · Tailwind v4 · Hono sur Netlify Functions · Drizzle ORM · Automerge (CRDT) · TanStack Query. Code en anglais, contenu visible en français.

Les agents signalent explicitement un projet hors stack plutôt que d'auditer contre des règles inapplicables.

## Installation

Le repo est son propre marketplace. Dans Claude Code :

```shell
/plugin marketplace add Vincweb/caudron-plugin
/plugin install caudron-plugin@caudron
```

Choisir le scope **user** à la confirmation : c'est ce qui rend le plugin disponible dans chacun des projets, qui sont autant de repos git indépendants. Le contenu du plugin est orienté projet ; le scope d'installation, lui, est global pour éviter d'avoir à l'installer repo par repo. Si le résumé d'installation affiche `Run /reload-plugins to activate.`, lancer cette commande.

## Développement

Depuis le dossier parent du repo cloné :

```bash
claude --plugin-dir ./caudron-plugin       # charger sans installer
claude plugin validate ./caudron-plugin    # valider la structure
```

`/reload-plugins` recharge skills, agents et blueprints en cours de session.

## Faire évoluer les règles

Les blueprints changent ici. Après modification :

1. Bump `version` dans `.claude-plugin/plugin.json` **et** dans l'entrée `plugins[]` de `.claude-plugin/marketplace.json` — les deux vivent côte à côte, et sans ce bump les installations existantes ne reçoivent pas la mise à jour
2. Pousser sur `main`
3. `/plugin marketplace update caudron` côté consommateur

## Licence

[MIT](LICENSE)
