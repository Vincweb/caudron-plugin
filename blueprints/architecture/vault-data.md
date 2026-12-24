# Données du coffre

Règles pour les documents Automerge chiffrés d'une app zero-knowledge (`@vincweb/crdt`).

Presque toutes les fautes décrites ici ont le même défaut : **elles ne se voient pas**. L'écran confirme, les types passent, et la donnée manque ou se contredit sur un autre appareil.

## Déclarer un document

Un document se déclare à quatre endroits : sa clé (`DOC_KEYS`), sa forme TypeScript, son schéma Zod, et son groupe d'invitation (`config/docGroups.ts`). Chaque document a sa propre clé de chiffrement : c'est ce découpage qui permet d'en partager un sans les autres. Un document fourre-tout rend tout partage tout-ou-rien.

### Un document d'entrées passe par `collection()`

```typescript
// CORRECT : une table d'entrées indexées par identifiant
trips: collection(tripSchema)

// INCORRECT : le schéma d'une entrée seule
trips: tripSchema
```

Avec le schéma seul, les défauts de l'entrée (`title: ''`, `kind: 'other'`) se posent au premier niveau du document : chaque coffre naît avec une entrée fantôme. `collection()` écarte aussi les valeurs qui ne sont pas des objets, car un document qui ne valide pas **cesse de se synchroniser**.

Lire une collection en sautant les clés internes (préfixées `_`) : un `Object.entries` naïf ramasse le numéro de version comme une entrée.

### Pas de défaut imbriqué

```typescript
// INCORRECT : chaque appareil neuf crée sa propre table vide avant la première synchro
shards: z.record(z.string(), shardSchema).default({})

// CORRECT : optionnel, créé au moment d'écrire
shards: z.record(z.string(), shardSchema).optional()
// …
if (!doc.shards) doc.shards = {}
```

Deux tables créées séparément sont deux objets différents pour Automerge, qui n'en montre qu'un. Quand c'est la vide qui gagne, tout le contenu disparaît de l'écran, sur tous les appareils.

## Écrire

### Automerge refuse `undefined`

```typescript
// INCORRECT : toute la modification est rejetée, pas seulement ce champ
doc.storage = { bucket, prefix: prefix.trim() || undefined }

// CORRECT : un champ facultatif vide ne s'écrit pas
const trimmed = prefix.trim()
doc.storage = { bucket, ...(trimmed && { prefix: trimmed }) }

// CORRECT : vider un champ existant
delete entry.notes
```

⚠️ Le refus ne remonte pas jusqu'à l'écran : le formulaire peut annoncer « Enregistré ». `exactOptionalPropertyTypes` (cf. [Typage](./typing.md)) attrape une partie de ces cas à la compilation.

Même refus pour un objet **déjà rangé** dans un document qu'on rattache ailleurs : le recopier d'abord.

### Une table, jamais un tableau, pour ce que deux appareils alimentent

Deux ajouts simultanés dans un tableau donnent **deux entrées** : c'est le comportement normal d'une séquence. Une table fusionne par clé.

```typescript
links: Record<string, true>            // { 'invoice:42': true }
usage: Record<string, UsageEntry>      // clé 'jour|service|modèle'
```

Écrire **clé par clé**. Réassigner la table entière efface ce qu'un autre appareil vient d'y poser.

### Un lien se range d'un seul côté

Le côté « plusieurs » porte l'identifiant (`invoice.quoteId`). La vue inverse est un index calculé, jamais un second champ : deux champs qui se répondent finissent par se contredire à la première fusion.

### Un lecteur n'écrit rien

Le serveur refuse ses envois (403). Une écriture locale partie d'un lecteur repousse donc à chaque synchro, avec un message d'erreur sans fin. Commandes masquées, **et** rien d'automatique : ni compteur, ni réparation, ni sauvegarde.

## Restaurer

⚠️ **Jamais en remettant le binaire sauvegardé en place.** Un état plus ancien est déjà contenu dans l'historique actuel : la prochaine fusion avec un autre appareil le rend muet, sans bruit. Une restauration s'écrit comme de **nouvelles modifications** (`applyState`), après avoir tout lu et déchiffré.

## Changer de schéma

- **Ajouter un document ou un champ `.optional()` ne monte pas la version.**
- Quand la forme d'un document existant change : écrire l'étape de migration **d'abord**, monter `SCHEMA_VERSION` **ensuite**. Une version montée sans son étape remplace le document par un document vide, aussitôt enregistré. En développement, le rechargement à chaud suffit à le déclencher.

## Dates

- **Le jour courant se lit en local.** `new Date().toISOString().slice(0, 10)` rend la date UTC : la veille ou le lendemain, selon l'heure et le fuseau. Et cette date s'écrit dans le coffre.
- **Une date nue ne passe pas par `new Date('2026-03-12')`** : la norme la lit en UTC, donc un lecteur à l'ouest de Greenwich voit le 11.
- **Ajouter des jours se fait en calendrier**, pas en millisecondes : un changement d'heure décale d'un jour.

Ces trois formules vivent dans `lib/dates.ts`, et nulle part ailleurs.

## Vérifier

- **L'écran ne prouve pas l'écriture.** Un parcours E2E attend la réponse de `/api/sync/save` du document concerné, puis recharge et relit la valeur.
- L'enregistrement local est différé : une page rechargée dans la seconde perd la modification. Attendre l'envoi avant de recharger.

---

**Navigation** : [Index](./README.md) | [Frontend](./frontend.md) | [Backend](./backend.md) | [Typage](./typing.md) | [Tests](./tests.md) | [Outils](./tools.md)
