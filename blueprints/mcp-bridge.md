# Outils MCP d'une app zero-knowledge

Deux façons de donner les outils d'une app à une IA, sans que le serveur ne lise rien :

| | Pont local | Relais |
| --- | --- | --- |
| Qui exécute | La page ouverte | Un appareil du coffre, toujours allumé |
| Client | Une IA sur la même machine | Claude, en connecteur distant |
| Paquet | `@vincweb/mcp-relay` | `@vincweb/relais` |
| Quand | Travailler devant son écran | Travailler sans l'app ouverte |

Les deux servent **les mêmes outils**.

## Écrire les outils une seule fois

Les outils vivent dans `src/services/assistant/` : `prompt`, `tools` (définitions), `execute`, `toolbox`. Ils reçoivent des documents bruts et une fonction d'écriture.

- **Ni React, ni navigateur** dans ces fichiers : le Relais les charge sans page. Un import de `@vincweb/ui` (hors types), d'un worker ou d'IndexedDB casse son image. Un test les charge sous Node.
- **La phrase de confirmation et l'écriture lisent les mêmes arguments.** Annoncer un changement que l'écriture ne fera pas est la pire dérive : c'est sur cette phrase que l'accord est donné.
- **Une seule formule par écriture**, partagée avec les hooks de l'app. Réécrite, elle ferait diverger l'écran et l'assistant.
- Un outil qui demande un navigateur (montrer une page de PDF) reste hors de la liste commune.
- Un outil borne lui-même ce qu'il rend, et dit comment lire la suite.

# Pont local

Permet à une IA locale (Ollama, LM Studio, Claude Desktop/Code…) d'utiliser les
données **déchiffrées** d'une app zero-knowledge via des outils MCP, **sans que
le clair ne quitte la machine**. Réutilisable par toute app zero-knowledge de la stack.

## Principe

Dans une app zero-knowledge, seule la **page** (l'onglet navigateur) détient le
clair — c'est donc elle le vrai « serveur MCP ». Mais une page ne peut pas
écouter sur un port. Trois composants :

```text
Client IA ─stdio(MCP)─▶ front-end ─ws /frontend─▶ DAEMON ─ws / ─▶ page (outils)
                                                  127.0.0.1  (Origin+token, par app)
```

- **`@vincweb/mcp-relay`** — daemon local persistant (possède le port, verrou
  singleton) + front-end stdio jetable lancé par le client IA. Multi-app : une
  page par `appId`. Voir son `PROTOCOL.md`.
- **`@vincweb/ui`** — côté page :
  - `createMcpBridge` / `useMcpBridge` : client WebSocket (auth token, reconnexion,
    `tools/list` / `tools/call`, `list_changed`).
  - `toolboxToMcpTools` : adapte un `AssistantToolbox` existant → outils MCP.
  - **`McpBridgeHost`** : moteur générique (file d'approbations FIFO + compte à
    rebours + auto-refus, mode unsafe de session, audit persistant IndexedDB,
    attention en arrière-plan, modale). Injecter `toolbox`, `config` +
    `onConfigChange`, `appId`, `relayUrl`, `labels`.
  - **`McpBridgePanel`** : panneau de réglages générique (labels + regroupement
    d'outils injectables).
- **App** — wrappers minces, à placer dans `src/integrations/mcp/` :
  `McpBridgeProvider` (recompose la connexion et les politiques, injecte le
  toolbox + `appId`) et un panneau qui rend `McpBridgePanel`.

## Où vit la configuration

⚠️ **L'état de connexion reste sur l'appareil, il n'entre pas dans `settings`.**

| Donnée | Où | Pourquoi |
| --- | --- | --- |
| `token`, `enabled`, `relayUrl` | IndexedDB de l'appareil | Ils décrivent **une machine** |
| `allowRead`, `allowWrite`, `disabledTools`, `notify` | `settings`, synchronisé et chiffré | Ce sont des autorisations |

Synchronisé, `enabled` ferait ouvrir à un téléphone une connexion vers un port mort, et le token, secret d'appairage avec un seul relais, partirait sur tous les appareils et chez les invités.

Une seule ouverture d'IndexedDB par base : deux versions concurrentes de la même base lèvent un `VersionError`.

## Posture de sécurité (non négociable)

- **Loopback only** — le clair ne transite que sur `127.0.0.1`. Aucun appel
  réseau sortant avec des données déchiffrées.
- **Le token est la seule vraie défense** contre les autres process locaux ;
  l'Origin check n'est que de la défense en profondeur (navigateurs). Token
  passé au relais **via l'environnement** (`MCP_RELAY_TOKEN`), jamais en argv.
- **Lecture par défaut, écriture opt-in.** Les mutations sont **fail-closed** :
  sans approbation humaine explicite, rien ne s'exécute. Les suppressions
  exigent toujours un hold-to-confirm, **même en mode unsafe**.
- **Injection de prompt** : les données lues (libellés de transactions, docs…)
  peuvent contenir des instructions. Un outil ne doit jamais enchaîner une
  lecture vers une écriture non supervisée.
- **Auditabilité** : chaque `tools/call` est journalisé (lecture/écriture +
  issue), persistant et local.
- **Consentement** : la clé d'appairage est **définie à l'installation** du
  relais (`MCP_RELAY_TOKEN`, la source de vérité — le relais la lit au lancement)
  puis **enregistrée dans l'app**. L'app ne fait que la refléter pour
  s'authentifier ; elle ne la génère pas.

## Ajouter le pont à une nouvelle app

1. L'app doit exposer un `AssistantToolbox` (hook `useAssistantToolbox`).
2. Créer `src/integrations/mcp/` : `connection.ts` (état de connexion, sur
   l'appareil) et `McpBridgeProvider.tsx`, wrapper mince qui réunit connexion et
   politiques et injecte le toolbox, avec un `RELAY_APP_ID` unique à l'app et ses
   propres labels. Un lecteur ne connecte pas le pont.
3. Monter `<McpBridgeProvider>` dans `MainLayout` (autour du shell).
4. Ajouter un panneau de réglages qui rend `<McpBridgePanel appId=… labels=…
   groupTool=…/>`.
5. Ajouter à `SettingsDoc` un champ `mcp?` limité aux quatre politiques
   (`Pick<McpBridgeConfig, …>`) : le type rend la faute impossible.
6. Installer/lancer le relais : `vincweb-mcp-relay init --app <id> --allow-origin <origin>`.

# Relais

Un appareil invité dans le coffre (toute machine avec Docker), avec sa propre clé et sa copie des documents **en mémoire**. Il sert les outils en MCP distant, derrière sa propre connexion OAuth. Le Relais vit dans `@vincweb/relais` ; le dossier `agent/` de l'app n'en est que l'adaptateur (nom, schéma, toolbox, libellés).

## Écrire, avec ou sans accord

| Rôle d'invité | Une modification |
| --- | --- |
| **Lecteur** | Devient une demande scellée, que la page du propriétaire montre puis exécute par **sa** toolbox |
| **Éditeur** | S'écrit dans la copie du Relais, puis se synchronise |

- **Ce qui ne se défait pas reste une demande, même pour un éditeur** (`alwaysProposed`) : supprimer un fichier, par exemple.
- **Lire un fichier du coffre est toujours une demande** (`askedReads`) : la page dit lequel, l'ouvre après accord, et rend son contenu dans une réponse scellée.
- **La phrase approuvée se calcule sur l'appareil du propriétaire**, jamais à partir de ce que le Relais envoie.
- ⚠️ **Un outil écrit sans `await`** : le Relais rassemble les écritures pendant l'appel synchrone. Attendre avant d'écrire mêlerait deux appels.
- Une écriture acceptée répond même si la synchronisation échoue ensuite, et le dit : la redemander l'appliquerait deux fois.

## Posture de sécurité

- **Rien de déchiffré sur le disque.** L'historique garde le nom de l'outil, le client et l'heure, jamais les arguments ni la réponse.
- **La clé de l'appareil est scellée au repos** : un Relais redémarré reste verrouillé jusqu'à la passkey de son propriétaire.
- **Le conteneur ne pilote jamais Docker.** Lui donner le socket reviendrait à lui donner la machine.
- **Révocable d'un geste** : le Relais est un invité comme un autre, il se retire de l'onglet Invitations.

## Version

L'image se publie à chaque mise en ligne de l'app, sur le même commit, même si `agent/` n'a pas changé. L'app publie `/version.json` ; le Relais compare et signale son retard. Un Relais en retard n'écrit pas dans un document d'un schéma plus récent.
