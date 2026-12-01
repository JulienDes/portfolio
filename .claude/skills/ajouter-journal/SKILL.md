---
name: ajouter-journal
description: Ajoute une entrée de journal (conférence, hackathon, expérience professionnelle, livre, certification, événement, implication) au portfolio de Julien, dans src/app/features/home/data/journal.json. Déclenche ce skill quand Julien veut ajouter une entrée à son journal/parcours, noter un événement, une conférence, un stage, une lecture ou une implication. Le skill lit les entrées existantes pour caler le style, propose une catégorie parmi celles déjà utilisées, rédige le bilingue EN/FR via redaction-portfolio, propose l'objet JSON en indiquant le fichier/la position/l'ID, et n'écrit qu'après approbation explicite.
---

# Ajouter une entrée de journal au portfolio

Cible : `src/app/features/home/data/journal.json` (tableau JSON). Modèle :
`src/app/features/home/models/journal-entry.ts`.

## Étape 1 — Lire et comprendre

1. Lis la description fournie par Julien.
2. Lis **`journal.json`** en entier pour caler le ton (factuel, une à deux phrases), le formatage
   (indentation 2 espaces, ponctuation FR `« »`) et surtout **les catégories déjà utilisées**.

## Étape 2 — Schéma à remplir (tous les champs requis)

```ts
interface JournalEntry {
  id: string;                        // kebab-case, PRÉFIXÉ PAR L'ANNÉE (ex. "2024-conference-mila-voice-agent")
  date: string;                      // "YYYY-MM", une plage "YYYY-MM – YYYY-MM", ou "TBD"
  category: { en: string; fr: string };
  description: { en: string; fr: string };
}
```

## Étape 3 — Questions et propositions

- **Catégorie** : propose-la **parmi celles déjà présentes** dans le fichier (ex. Conferences /
  Conférences, Student Association / Vie associative, Hackathon, Professional / Professionnel,
  Books / Livres, Certifications, Events / Événements, Involvement / Implication). Ne crée une
  nouvelle catégorie bilingue que si rien ne convient, et signale-le.
- **Date** : mois (`YYYY-MM`), plage (`YYYY-MM – YYYY-MM`, avec le tiret long « – »), ou `"TBD"`.
- Détails factuels manquants (lieu, organisme, rôle, titre de l'événement/livre).

## Étape 4 — Rédiger

Invoque **`redaction-portfolio`** pour écrire la `description` EN + FR (factuelle, concise).

## Étape 5 — Proposer (barrière d'approbation)

Montre :
- l'**objet JSON complet** rendu,
- le **fichier cible** : `src/app/features/home/data/journal.json`,
- la **position** : explique que le journal est **trié à l'exécution par date décroissante**
  (`journal-table.ts`), donc la position dans le fichier n'affecte pas l'affichage ; par convention
  on insère **en tête** du tableau. (`"TBD"` s'affiche toujours en bas de la liste.)
- l'**ID** généré (préfixé par l'année).

**N'écris rien** avant approbation explicite de Julien.

## Étape 6 — Écrire

Après approbation : insère l'objet en tête du tableau, JSON valide, indentation respectée.
Arrête-toi et signale que le commit reste à faire (ex. via `/git-commit`).
