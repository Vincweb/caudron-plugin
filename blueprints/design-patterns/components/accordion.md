# Accordéon

Composants et règles pour les accordéons.

---

## Composants

```tsx
// Composants du projet
import { Accordion, AccordionItem, AccordionTrigger, AccordionContent } from '@/components/ui';
```

---

## Cas d'usage

### Quand utiliser

| Scénario | Pourquoi |
|----------|----------|
| FAQ | Questions/réponses pliables |
| Contenu long à parcourir | Réduire le défilement |
| Paramètres groupés | Sections organisées |
| Détails optionnels | Affichage à la demande |
| Filtres avancés | Masquer la complexité |

### Quand NE PAS utiliser

| Scénario | Alternative |
|----------|-------------|
| Contenu critique | Afficher directement |
| Navigation principale | Menu ou onglets |
| Seulement 1-2 éléments | Pas besoin d'accordéon |
| Contenu à comparer | Afficher côte à côte |

---

## Structure

### Accordéon fermé

```
┌─────────────────────────────────────┐
│ Titre de section                 ▼  │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ Autre section                    ▼  │
└─────────────────────────────────────┘
```

### Accordéon ouvert

```
┌─────────────────────────────────────┐
│ Titre de section                 ▲  │
├─────────────────────────────────────┤
│                                     │
│ Contenu de la section               │
│                                     │
└─────────────────────────────────────┘
┌─────────────────────────────────────┐
│ Autre section                    ▼  │
└─────────────────────────────────────┘
```

---

## Types

### Simple (un seul ouvert)

Un seul élément peut être ouvert à la fois. Ouvrir un élément ferme les autres.

```tsx
<Accordion type="single" collapsible>
  <AccordionItem value="item-1">
    <AccordionTrigger>Section 1</AccordionTrigger>
    <AccordionContent>Contenu 1</AccordionContent>
  </AccordionItem>
  <AccordionItem value="item-2">
    <AccordionTrigger>Section 2</AccordionTrigger>
    <AccordionContent>Contenu 2</AccordionContent>
  </AccordionItem>
</Accordion>
```

### Multiple (plusieurs ouverts)

Plusieurs éléments peuvent être ouverts simultanément.

```tsx
<Accordion type="multiple">
  <AccordionItem value="item-1">
    <AccordionTrigger>Section 1</AccordionTrigger>
    <AccordionContent>Contenu 1</AccordionContent>
  </AccordionItem>
  <AccordionItem value="item-2">
    <AccordionTrigger>Section 2</AccordionTrigger>
    <AccordionContent>Contenu 2</AccordionContent>
  </AccordionItem>
</Accordion>
```

### Quel type choisir ?

| Type | Quand utiliser |
|------|----------------|
| **Simple** | Contenu long, focus sur un seul sujet |
| **Multiple** | Comparaison possible, contenu court |

---

## Règles

### Comportement

| Règle | Application |
|-------|-------------|
| **Indicateur** | Chevron ▼/▲ à droite |
| **Animation** | Transition fluide à l'ouverture/fermeture |
| **État initial** | Tout fermé par défaut (sauf si pertinent) |
| **Collapsible** | Permettre de tout fermer (type single) |

### Titres

| Faire | Ne pas faire |
|-------|--------------|
| Titre descriptif | "Section 1" |
| Phrase courte | Paragraphe |
| Indiquer le contenu | Titre vague |

### Contenu

| Faire | Ne pas faire |
|-------|--------------|
| Contenu ciblé | Tout mettre dans un seul élément |
| Padding interne | Contenu collé aux bords |
| Longueur raisonnable | Défilement infini dans l'accordéon |

---

## Exemples

### FAQ

```tsx
<Accordion type="single" collapsible>
  <AccordionItem value="q1">
    <AccordionTrigger>Comment ajouter un logement ?</AccordionTrigger>
    <AccordionContent>
      Cliquez sur "Nouveau logement" dans l'en-tête de la page Logements
      et remplissez le formulaire...
    </AccordionContent>
  </AccordionItem>
  <AccordionItem value="q2">
    <AccordionTrigger>Comment inviter un locataire ?</AccordionTrigger>
    <AccordionContent>
      Sur la page du bail, cliquez sur "Inviter le locataire"...
    </AccordionContent>
  </AccordionItem>
</Accordion>
```

### Filtres avancés

```tsx
<Accordion type="multiple" defaultValue={["status"]}>
  <AccordionItem value="status">
    <AccordionTrigger>Statut</AccordionTrigger>
    <AccordionContent>
      <div className="space-y-2">
        <Checkbox label="Actif" />
        <Checkbox label="Inactif" />
        <Checkbox label="En attente" />
      </div>
    </AccordionContent>
  </AccordionItem>
  <AccordionItem value="date">
    <AccordionTrigger>Date de création</AccordionTrigger>
    <AccordionContent>
      <DateRangePicker />
    </AccordionContent>
  </AccordionItem>
</Accordion>
```

### Paramètres groupés

```tsx
<Accordion type="single" collapsible>
  <AccordionItem value="profile">
    <AccordionTrigger>Profil</AccordionTrigger>
    <AccordionContent>
      <div className="space-y-4">
        <Input label="Nom" />
        <Input label="Courriel" />
      </div>
    </AccordionContent>
  </AccordionItem>
  <AccordionItem value="notifications">
    <AccordionTrigger>Notifications</AccordionTrigger>
    <AccordionContent>
      <div className="space-y-2">
        <Switch label="Courriel" />
        <Switch label="Push" />
      </div>
    </AccordionContent>
  </AccordionItem>
  <AccordionItem value="security">
    <AccordionTrigger>Sécurité</AccordionTrigger>
    <AccordionContent>
      <Button variant="secondary">Changer le mot de passe</Button>
    </AccordionContent>
  </AccordionItem>
</Accordion>
```

---

## Style

| Propriété | Valeur |
|-----------|--------|
| Bordure | `border-b` entre les éléments |
| Padding trigger | `py-4` |
| Padding contenu | `pb-4` |
| Chevron | Rotation 180° à l'ouverture |
| Transition | `transition-all` fluide |

---

## Anti-patterns

| Ne pas faire | Faire |
|--------------|-------|
| Accordéon dans accordéon | Structure plate |
| Contenu critique caché | Afficher le contenu important |
| Trop de niveaux | Max 1 niveau |
| Titres identiques | Titres descriptifs uniques |
| Actions importantes cachées | Actions visibles |
| Accordéon pour 1-2 éléments | Afficher directement |

---

## Accessibilité

| Règle | Implémentation |
|-------|----------------|
| Clavier | Enter/Espace pour basculer |
| Focus visible | Ring sur le trigger |
| ARIA | `aria-expanded`, `aria-controls` |
| Rôle | `role="region"` sur le contenu |

---

## Voir aussi

[README](../README.md) | [Boutons](./buttons.md) | [Modales](./modals.md) | [Tableaux](./tables.md) | [Notifications](./notifications.md) | [Inputs](./inputs.md) | [Cartes](./cards.md) | [Badges](./badges.md) | [Tooltip](./tooltip.md)

[Layouts](../patterns/layouts.md) | [Formulaires](../patterns/forms.md) | [États de chargement](../patterns/loading-states.md) | [Gestion des erreurs](../patterns/error-handling.md) | [Navigation](../patterns/navigation.md) | [États vides](../patterns/empty-states.md) | [Actions courantes](../patterns/common-actions.md)
