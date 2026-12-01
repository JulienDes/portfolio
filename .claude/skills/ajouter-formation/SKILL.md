---
name: ajouter-formation
description: Ajoute une formation (diplôme, certification, ou programme) au portfolio de Julien, dans src/app/features/home/data/formations.json. Déclenche ce skill quand Julien veut ajouter/inscrire une formation, un diplôme, une maîtrise, un certificat, un cours ou une certification à son portfolio. Le skill lit les formations existantes pour caler le style, pose des questions pour combler le schéma, rédige le bilingue EN/FR via le skill redaction-portfolio, propose l'objet JSON complet en indiquant le fichier/la position/l'ID, et n'écrit qu'après approbation explicite.
---

# Ajouter une formation au portfolio

Cible : `src/app/features/home/data/formations.json` (tableau JSON, ordonné du plus récent au
plus ancien). Modèle : `src/app/features/home/models/formation.ts`.

## Étape 1 — Lire et comprendre

1. Lis la description fournie par Julien.
2. Lis **`formations.json`** en entier et **`formation.ts`** pour comprendre le schéma exact, le
   ton, le niveau de détail et le formatage (indentation 2 espaces, ponctuation FR `« »`).

## Étape 2 — Schéma à remplir

```ts
interface Formation {
  id: string;                 // kebab-case, descriptif (ex. "maitrise-...-uqtr"). Pas de préfixe année obligatoire.
  type: 'certification' | 'degree' | 'diploma';
  title: { en: string; fr: string };
  institution: string;        // NON localisé (un seul texte)
  date: string;               // ex. "2022-2026" ou "2026-2028"
  duration?: { en: string; fr: string };            // optionnel
  description: { en: Block[]; fr: Block[] };          // Block = string (paragraphe) OU { list: string[] }
  skills: string[];           // requis (peut être vide [])
  referenceUrl?: string | null;
  credentialUrl?: string | null;
  formateur?: string | null;  // instructeur, si pertinent
  diplome?: { en: string; fr: string };              // ex. { en: "Master of Science (M.Sc.)", fr: "Maîtrise ès sciences (M. Sc.)" }
  statut?: { en: 'Certified'|'Completed'|'In Progress'; fr: 'Certifié'|'Complété'|'En cours' };
}
```

**Détail porteur** : `description.en` / `description.fr` sont des **tableaux de paragraphes**. Chaque
élément est soit une string (paragraphe), soit un objet `{ "list": ["…", "…"] }` qui s'affiche en
liste à puces. Garde la même structure dans les deux langues (mêmes paragraphes, même bloc `list`).

## Étape 3 — Questions à poser

Pose seulement ce qui manque après avoir lu la description :
- Type : certification, diplôme (`degree`) ou programme (`diploma`) ?
- Institution ? Dates (`date`) ? Durée (`duration`) si pertinent ?
- Statut : complété / en cours / certifié (`statut`) ?
- URL(s) : page de référence (`referenceUrl`), attestation (`credentialUrl`) ?
- Compétences développées (`skills`) ?
- Faut-il une liste à puces dans la description (bloc `{ list }`), ou seulement des paragraphes ?
- Instructeur (`formateur`), intitulé du diplôme (`diplome`) si applicable ?

Propose des valeurs par défaut sensées (ex. `type` déduit, `statut` selon les dates) plutôt que de
tout demander.

## Étape 4 — Rédiger

Invoque le skill **`redaction-portfolio`** pour écrire `title`, `description` (EN + FR) et les
autres champs textuels, dans le ton du portfolio.

## Étape 5 — Proposer (barrière d'approbation)

Montre à Julien :
- l'**objet JSON complet** rendu (formaté 2 espaces, comme le fichier),
- le **fichier cible** : `src/app/features/home/data/formations.json`,
- la **position** exacte dans le tableau (le fichier est du plus récent au plus ancien → insère
  selon `date` ; précise avant quelle entrée),
- l'**ID** généré.

**N'écris rien** tant que Julien n'a pas approuvé explicitement.

## Étape 6 — Écrire

Après approbation : insère l'objet à la bonne position dans le tableau, en respectant
l'indentation et les virgules. Vérifie que le JSON reste valide. Puis arrête-toi et signale que le
commit reste à faire (ex. via `/git-commit`).
