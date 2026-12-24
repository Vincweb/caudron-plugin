# Blueprint: Web App

Blueprint de référence des projets web Caudron : une app **zero-knowledge** installable, dont le code générique vit dans les paquets `@vincweb/*`. Décrit la stack, l'architecture et les conventions pour créer ou auditer un projet.

## Stack de base

| Couche    | Techno                                                                         |
| --------- | ------------------------------------------------------------------------------ |
| Runtime   | Bun                                                                            |
| Langage   | TypeScript strict                                                              |
| Framework | React 19 + Vite 8                                                              |
| CSS       | Tailwind CSS v4 (`@tailwindcss/vite`)                                          |
| Icons     | Lucide React                                                                   |
| Fonts     | Inter (body) + Sora (headings) via `@fontsource-variable`                      |
| Routing   | React Router v7 (`<Routes>` + `<Route>`)                                       |
| Data      | TanStack Query v5                                                              |
| Auth      | `@vincweb/auth` — WebAuthn / Passkeys + PRF, zero-knowledge                    |
| Sync      | `@vincweb/crdt` — documents Automerge chiffrés (AES-GCM), cache IndexedDB      |
| Crypto    | `@vincweb/crypto` — les clés vivent dans un Web Worker, et nulle part ailleurs |
| UI        | `@vincweb/ui` — écrans d'auth et de réglages, assistant, barre du bas, lecteur |
| Backend   | `@vincweb/api` — Hono dans une seule Netlify Function                          |
| DB        | Neon PostgreSQL + Drizzle ORM, portés par `@vincweb/api`                       |
| Storage   | S3 (URL présignées), S3 personnel ou Dropbox                                   |
| Presence  | Ably (facultatif)                                                              |
| PWA       | `vite-plugin-pwa` (`injectManifest`, mode `prompt`)                            |
| Hosting   | Netlify (functions, blobs, scheduled functions)                                |
| Tests     | Vitest (logique pure) + Playwright (parcours, passkey virtuelle, PGlite)       |

### Modules optionnels

| Module         | Techno                                   | Quand l'activer                                            |
| -------------- | ---------------------------------------- | ---------------------------------------------------------- |
| Charts         | Recharts                                 | Visualisation de données                                   |
| Maps           | Leaflet + React Leaflet                  | Cartographie                                               |
| Assistant IA   | `@vincweb/ui` (chat, voix)               | Interroger et modifier le coffre en langage naturel        |
| Pont MCP local | `@vincweb/mcp-relay`                     | Une IA qui tourne sur la même machine que la page          |
| Relais MCP     | `@vincweb/relais`                        | Servir les outils à Claude quand aucune page n'est ouverte |
| Lecteur        | `@vincweb/ui` (`DocumentReaderProvider`) | Afficher des PDF et des images rangés dans le coffre       |

Pont et Relais : [mcp-bridge.md](./mcp-bridge.md).

## Architecture frontend

Le code générique (auth, CRDT, crypto, écrans communs) vient des paquets. Le projet ne contient que son domaine et le câblage.

```text
index.html                  # Couleurs de l'app et écran de chargement, avant tout script
src/
├── main.tsx, App.tsx       # Providers
├── sw.ts                   # Service worker (précache, notifications, mises à jour)
├── config/
│   ├── routes.ts           # Tous les chemins — aucun n'est écrit en dur ailleurs
│   ├── navigation.ts       # UNE liste d'entrées : en-tête, menu, barre du bas, recherche
│   └── docGroups.ts        # Quel document du coffre appartient à quel groupe d'invitation
├── routes/index.tsx        # <Routes> + <Route>
├── layouts/                # AuthLayout + MainLayout
├── pages/                  # 1 page = 1 route
├── components/
│   ├── ui/                 # Briques d'écran du projet : PageHeader, SettingsCard, ConfirmDialog…
│   ├── Settings/           # Onglets de réglages (enveloppes minces autour de @vincweb/ui)
│   └── …                   # UI du domaine — pas d'appel réseau, pas d'import services/
├── hooks/
│   ├── data/               # Câblage des données — seuls à importer services/
│   ├── app/                # Ce qui tourne avec l'app : sauvegarde automatique, notifications…
│   └── assistant/          # Câblage des outils IA
├── services/               # Logique du domaine, pure et testable
│   └── assistant/          # Outils IA : ni React, ni navigateur (cf. mcp-bridge.md)
├── lib/                    # Ce qu'un composant a le droit de puiser : dates, formats, recherche
├── integrations/           # Câblage app ↔ paquets : auth/, crdt/, mcp/, pwa/, ui/
├── workers/crypto.ts       # Le seul endroit qui voit les clés
├── locales/fr-CA.ts        # Contenu visible (objet typé, import direct)
└── styles/                 # theme, base, animations

netlify/
├── config/api.ts           # createApiConfig : secrets requis, limites, libellés de passkey
└── functions/
    ├── api.ts              # createApiApp(@vincweb/api) sous /api/*
    └── cron.ts             # Envoi des rappels programmés (sans lui, rien ne part)

agent/                      # Relais MCP (optionnel) : l'adaptateur, pas le Relais lui-même
dev/                        # API locale dans Vite, /version.json
tests/                      # *.test.ts (Vitest), e2e/*.spec.ts (Playwright)
.github/                    # deploy.yml, dependabot.yml
```

### Ce qui vient des paquets ne se réécrit pas

Avant d'écrire un hook, un écran ou un service générique, vérifier que `@vincweb/ui`, `@vincweb/auth` ou `@vincweb/crdt` ne l'a pas déjà. Un correctif d'un composant partagé se fait dans le paquet, puis se publie : le recopier dans l'app crée une version que personne ne corrigera. Pas de fichier qui se contente de réexporter un paquet.

### Règles d'import strictes

```text
components/  -->  hooks/data/  -->  services/
     |                |
     v                v
    lib/        integrations/  -->  @vincweb/*
```

- **components/** : UI pure. N'importe JAMAIS depuis `services/` (un `import type` seul reste admis).
- **hooks/data/** : seuls à importer `services/`.
- **services/** : n'importent ni composant, ni hook, ni contexte.
- **lib/** : ce dont dépend le rendu d'une ligne. Une règle du domaine va dans `services/`.

Détail et contre-exemples : [architecture/frontend.md](./architecture/frontend.md).

## Architecture backend

`@vincweb/api` porte les routes, la validation, le schéma et les migrations. Le projet n'écrit que sa configuration.

- **`createApiApp` et rien d'autre** : monter les routes du paquet une par une contourne la garde qui filtre les documents d'un invité.
- **Un secret requis absent arrête le démarrage** (`JWT_SECRET`), il ne prend jamais de valeur de repli. Un service facultatif (`ABLY_API_KEY`, clés VAPID) se teste et se désactive.
- **Rate limiting** : par la plateforme (`config.rateLimit` dans `functions/api.ts`).
- Un projet qui ajoute ses propres routes suit [architecture/backend.md](./architecture/backend.md).

## Données du coffre

Le serveur ne possède aucune clé : tout ce qu'il range est chiffré dans le navigateur. Les documents Automerge ont leurs propres pièges, dont la plupart ne lèvent aucune erreur visible : **[architecture/vault-data.md](./architecture/vault-data.md)**, à lire avant d'ajouter un document ou un champ.

## Auth et partage

- **Passkey WebAuthn + PRF** : la passkey ouvre la clé du coffre, qui ouvre le trousseau (une clé par document). Un code de récupération l'ouvre aussi.
- **Un nouvel appareil se connecte en deux gestes** : la page de connexion passe `newDevice` à `LoginScreen`. Sans lui, la connexion attend un second geste que rien ne demande, et ne finit jamais.
- **La connexion ramène à la page demandée** : la garde retient l'adresse visée. C'est ce qui permet à une notification touchée d'arriver au bon endroit.
- **Rôle et périmètre sont indépendants** : le périmètre décide des documents déchiffrables, le rôle (éditeur ou lecteur) du droit d'écrire. Les réglages portent des secrets (clés d'IA, identifiants S3) : ils sortent de tout périmètre restreint.
- **Le sel d'invitation est propre à l'app et ne change jamais** : les codes déjà émis ne s'ouvriraient plus.

## Coque et app installée

Barre du bas, en-tête blanc, écran de chargement, mises à jour : **[design-patterns/patterns/installed-app.md](./design-patterns/patterns/installed-app.md)**.

## Assistant IA

- **Le prompt système et la liste des outils ouvrent chaque requête**, et le cache de prompt est un préfixe : une date, un nom ou un compteur glissé au début le casse à chaque message. Un élément variable va **à la fin**.
- **Pas de `tool_choice` forcé** : certains modèles le refusent. Proposer l'outil (`auto`), le nommer dans le prompt, et échouer franchement s'il n'est pas appelé, avant toute écriture.
- **Une extraction passe par des numéros courts**, jamais par des identifiants réels : un petit modèle recopie mal un UUID.
- **Un lecteur n'écrit rien**, pas même sa consommation : le serveur refuserait.
- L'appel part du navigateur vers le fournisseur choisi. Le serveur de l'app reste aveugle, mais ce fournisseur lit ce qu'on lui envoie : le dire à l'utilisateur.

## Sauvegardes

- **Une restauration s'écrit en nouvelles modifications**, jamais en remettant le binaire sauvegardé (cf. [vault-data.md](./architecture/vault-data.md)).
- Tout lire et déchiffrer d'abord, sauvegarder l'état actuel, puis écrire. Le profil et les réglages ne reviennent jamais.
- La sauvegarde automatique est éteinte par défaut, et ne tourne que chez le propriétaire du coffre.

## Développement local

`bun run dev` suffit : il sert le front **et** l'API sur la même origine, avec PGlite et le disque. Ni docker, ni service distant.

L'origine unique n'est pas un confort : le cookie de session est `SameSite=Strict` et la passkey est liée à l'origine. Une API servie sur un second port donne des connexions qui échouent sans explication.

## Configuration

Scripts, `tsconfig`, ESLint, Prettier, Knip, hook de commit : [architecture/tools.md](./architecture/tools.md). Tests : [architecture/tests.md](./architecture/tests.md). Trois points propres à cette stack :

- **Workers au format ES** (`worker.format: 'es'`) : un worker qui découpe son code fait échouer le build au format par défaut.
- **Hors du précache** (`globIgnores`) : les modèles vocaux, leur WASM et les fichiers de pdf.js. Seul qui s'en sert les télécharge.
- **pdf.js cherche ses décodeurs par URL à l'exécution** : le plugin `pdfAssets()` de `@vincweb/ui/vite` les sert. Sans lui, un scan compressé donne une page blanche, sans erreur.

## Version et mise en ligne

- **`main` ne met rien en ligne.** L'hébergeur construit la branche `deploy/prod`, et elle seule. Une Action lancée à la main monte la version, la commite sur `main`, puis remet `deploy/prod` dessus.
- **La version ne se monte jamais dans une PR.** Le numéro en pied de page est donc celui de ce qui est en ligne.
- **Ne jamais commiter sur `deploy/prod`** : la mise en ligne suivante efface ce qui n'est pas dans `main`.
- **Revenir en arrière** : relancer l'Action sur un ancien commit de `main`.

## Conventions de code

### Style

- **Palette** : neutre (noir, gris, blanc), plus **une** couleur d'action par app, exposée en jeton (`ui-accent`) et jamais écrite en dur. Autres couleurs vives : dans les graphiques seulement.
- **Contraste** : 4,5:1 au moins pour tout texte, y compris un gris posé sur un fond teinté.
- **Typographie** : Inter body, Sora headings.
- **Composants** : bordures `border-neutral-200`, coins `rounded-xl`, ombres minimales.
- **Rien ne défile de côté**, ni la page ni une barre dedans.

### Code

- Composants fonctionnels, TypeScript strict
- Français pour le contenu visible (via `locales/`), anglais pour le code
- Pas d'emojis dans les titres et libellés

### Workflow

1. Développer
2. `bun run check` (lint, types, tests unitaires, build)
3. `bun run test:e2e` quand un parcours change
4. Commit, puis PR vers `main`
