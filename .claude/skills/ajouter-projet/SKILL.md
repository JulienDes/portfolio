---
name: ajouter-projet
description: Ajoute un projet au portfolio de Julien, dans src/app/features/home/data/projects.json. Déclenche ce skill quand Julien veut ajouter/présenter un projet, une réalisation technique, une application ou un produit à son portfolio. Le skill lit les projets existants pour caler le style, pose des questions (stack, rôle, sections, image), rédige le bilingue EN/FR via redaction-portfolio, gère l'image dans public/, propose l'objet JSON en indiquant le fichier/la position/l'ID, et n'écrit qu'après approbation explicite.
---

# Ajouter un projet au portfolio

Cible : `src/app/features/home/data/projects.json` (tableau JSON, ordonné du plus récent au plus
ancien). Modèle : `src/app/features/home/models/project.ts`.

## Étape 1 — Lire et comprendre

1. Lis la description fournie par Julien.
2. Lis **`projects.json`** en entier et **`project.ts`** pour caler le ton, la structure des
   `sections` (Contexte / Approche / Résultats), le style du `subtitle` et le formatage (2 espaces).

## Étape 2 — Schéma à remplir (tous les champs requis)

```ts
interface Project {
  id: string;                        // kebab-case (ex. "filon-website")
  title: { en: string; fr: string };
  subtitle: { en: string; fr: string };   // one-liner tech, séparé par " · " (ex. "Angular 21 · Signals · Vitest")
  summary: { en: string; fr: string };     // 1–2 phrases d'accroche
  date: string;                            // ex. "2026"
  stack: string[];                         // technologies
  sections: { title: {en,fr}; paragraphs: { en: string[]; fr: string[] } }[];  // typiquement Contexte/Approche/Résultats
  duration: { en: string; fr: string };
  role: { en: string; fr: string };
  team: { en: string; fr: string };
  image: string;                           // ex. "assets/filon-website.webp" (fichier dans public/)
  tags: { en: string; fr: string }[];      // chips localisées (ex. Frontend, Angular, AI-assisted development)
  links: { name: { en: string; fr: string }; url: string }[];
}
```

## Étape 3 — Questions à poser

- `stack` (technos), `date`, `duration`, `role`, `team` ?
- `tags` : propose-les en t'inspirant de ceux déjà utilisés dans le fichier.
- `sections` : confirme le découpage (Contexte / Approche / Résultats, ou autre) et recueille le
  contenu de chaque section.
- `links` : site, dépôt, démo… (nom bilingue + URL).

## Étape 4 — Image (important)

Je ne peux pas générer l'image. Demande à Julien :
- de **placer le fichier image dans `public/`** (il sera servi sous `assets/...`), puis
- confirme le chemin exact à mettre dans `image` (ex. `"assets/mon-projet.webp"`).

Si l'image n'est pas encore disponible, propose un **placeholder** et **signale-le clairement** dans
la proposition pour que Julien pense à la fournir avant publication.

## Étape 5 — Rédiger

Invoque **`redaction-portfolio`** pour `title`, `subtitle`, `summary`, les `sections` et les champs
textuels (EN + FR), dans le ton du portfolio.

## Étape 6 — Proposer (barrière d'approbation)

Montre :
- l'**objet JSON complet** rendu (2 espaces),
- le **fichier cible** : `src/app/features/home/data/projects.json`,
- la **position** : le fichier est du plus récent au plus ancien, pas de tri runtime → insère
  **en tête** du tableau,
- l'**ID** généré,
- l'état de l'**image** (fournie / placeholder à remplacer).

**N'écris rien** avant approbation explicite de Julien.

## Étape 7 — Écrire

Après approbation : insère l'objet en tête du tableau, JSON valide, indentation respectée.
Arrête-toi et signale que le commit reste à faire (ex. via `/git-commit`), et rappelle de déposer
l'image dans `public/` si ce n'est pas fait.
