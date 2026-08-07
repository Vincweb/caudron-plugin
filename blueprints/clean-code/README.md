# Clean Code — Guide de référence

> Standards pratiques pour écrire du code TypeScript lisible, maintenable et cohérent.

## Objectif

Ce guide établit les **standards de clean code** pour :

1. **Écrire du code lisible** qui communique clairement son intention
2. **Maintenir la cohérence** entre tous les projets
3. **Éviter les pièges courants** avec des anti-patterns documentés
4. **Faciliter la revue de code** avec des critères objectifs

---

## Table des matières

| Section | Description |
|---------|-------------|
| [Nommage](./naming.md) | Variables, fonctions, fichiers et types |
| [Fonctions](./functions.md) | Design, taille et responsabilité des fonctions |
| [Gestion des erreurs](./error-handling.md) | Patterns de gestion d'erreurs |
| [TypeScript](./typescript.md) | Bonnes pratiques TypeScript |
| [Commentaires](./comments.md) | Quand et comment commenter |
| [Principes](./principles.md) | DRY, KISS, YAGNI, SRP |
| [Code smells](./code-smells.md) | Patterns courants à éviter |

---

## Par où commencer ?

1. **[Nommage](./naming.md)** — Impact maximal sur la lisibilité
2. **[Fonctions](./functions.md)** — Écrire des fonctions courtes et focalisées
3. **[Principes](./principles.md)** — Comprendre les principes fondamentaux
4. **Appliquer** au code frontend ou backend

---

## Conventions de documentation

### Marqueurs de statut

- **Aucun marqueur** — Règle appliquée
- **`[OBJECTIF]`** — Standard cible, pas encore systématiquement appliqué
- **`[LEGACY]`** — Pattern obsolète, en cours de nettoyage

### Format des règles

Chaque règle suit le format `CLEAN-[NNN]` pour référence rapide :

- `CLEAN-001` à `CLEAN-099` — Nommage
- `CLEAN-100` à `CLEAN-199` — Fonctions
- `CLEAN-200` à `CLEAN-299` — Gestion des erreurs
- `CLEAN-300` à `CLEAN-399` — TypeScript
- `CLEAN-400` à `CLEAN-499` — Commentaires
- `CLEAN-500` à `CLEAN-599` — Principes
- `CLEAN-600` à `CLEAN-699` — Code smells

---

## Principes clés

| Principe | Application |
|----------|-------------|
| **Clarté plutôt que complexité** | Le code est lu 10x plus qu'il est écrit — optimiser pour la lecture |
| **Cohérence** | Suivre les patterns établis dans le codebase |
| **Surface minimale** | N'exposer que ce qui est nécessaire |
| **Échouer vite** | Détecter et signaler les erreurs le plus tôt possible |

---

## Voir aussi

- [Architecture](../architecture/) — Conventions structurelles
- [Design patterns](../design-patterns/) — Conventions UI/UX
