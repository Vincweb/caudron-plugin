# Pont « IA locale (MCP) » — pattern zero-knowledge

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
  `McpBridgeProvider` (persiste `settings.mcp` en CRDT chiffré, injecte le
  toolbox + `appId`) et un panneau qui rend `McpBridgePanel`.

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
2. Créer `src/integrations/mcp/McpBridgeProvider.tsx` — wrapper mince qui persiste
   `settings.mcp` en CRDT chiffré et injecte le toolbox, avec un `RELAY_APP_ID`
   unique à l'app et ses propres labels.
3. Monter `<McpBridgeProvider>` dans `MainLayout` (autour du shell).
4. Ajouter un panneau de réglages qui rend `<McpBridgePanel appId=… labels=…
   groupTool=…/>`.
5. Ajouter `mcp?: McpBridgeConfig` (importé de `@vincweb/ui`) à `SettingsDoc`.
6. Installer/lancer le relais : `vincweb-mcp-relay init --app <id> --allow-origin <origin>`.
