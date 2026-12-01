---
name: redaction-portfolio
description: Rédige ou révise le texte bilingue EN/FR d'une entrée de portfolio (formation, journal, projet) dans le ton technique, professionnel et orienté résultats de Julien. Déclenche ce skill quand il faut écrire, améliorer, resserrer ou traduire le texte d'une entrée du portfolio, ou quand un des skills ajouter-formation / ajouter-journal / ajouter-projet arrive à l'étape rédaction. Utilise-le aussi seul pour réviser un texte existant du portfolio.
---

# Rédaction portfolio (bilingue EN/FR)

Ce skill produit et affine le **texte** d'une entrée de portfolio. Il ne touche pas aux fichiers
directement : il rend du texte que l'appelant (un des skills `ajouter-*` ou Julien) intègre ensuite.

## Avant d'écrire

1. **Lis des entrées existantes du même type** dans `src/app/features/home/data/`
   (`formations.json`, `journal.json`, `projects.json`) pour caler le ton, la longueur et le
   niveau de détail technique. N'invente pas un style : imite celui déjà en place.
2. Note les conventions observées : phrases pleines, voix active, détails techniques concrets
   (noms d'outils, de méthodes, de résultats), pas de superlatifs creux.

## Principes de style

- **Technique mais clair** : nomme les technologies, méthodes et livrables précis (ex. « agents
  multi-agents », « Angular 21 · Signals », « pipeline ETL »), sans jargon gratuit.
- **Orienté impact/résultats** : dis ce qui a été fait et ce que ça a produit, pas juste la liste
  des tâches. Verbes d'action.
- **Concis et honnête** : pas de survente, pas d'adjectifs marketing (« révolutionnaire »,
  « incroyable »). On laisse les faits parler.
- **Première personne discrète** : le portfolio parle de Julien ; « Mon mémoire porte sur… »,
  « J'ai conçu… ». Garde le registre sobre et professionnel.
- **Cohérence des noms propres** : institutions, outils et titres s'écrivent pareil dans les deux
  langues (ex. « Mila - Institut québécois d'intelligence artificielle »).

## Parité EN ↔ FR (règle centrale)

- Les deux langues doivent dire **le même sens**, pas une traduction littérale maladroite.
- Rédige dans la langue la plus naturelle pour le contenu, puis **adapte** l'autre version :
  reformule pour qu'elle sonne native, pas calquée.
- **Ponctuation française** : guillemets `« … »` (avec espaces insécables), pas `" "`.
  Anglais : guillemets droits `" "`. Accents et apostrophes typographiques corrects en FR.
- Longueur comparable entre EN et FR ; même structure de paragraphes/puces.

## Gabarits par type

- **Journal** (`description` = une phrase ou deux, `{ en, fr }`) : factuel, ponctuel.
  Ex. EN « Attended a conference at … on … » / FR « Participation à une conférence … portant sur … ».
- **Formation** (`description` = tableau de paragraphes, chaque élément string OU `{ list: [...] }`) :
  1–3 paragraphes de contexte puis, au besoin, un paragraphe d'intro + un bloc `{ list }` de
  compétences/thèmes. Reste descriptif, pas un CV à puces.
- **Projet** (`sections` = titre + `paragraphs`) : typiquement Contexte / Approche / Résultats.
  `summary` = 1–2 phrases d'accroche ; `subtitle` = one-liner tech séparé par ` · `
  (ex. « Angular 21 · Signals · Vitest · Azure Static Web Apps »).

## Check-list avant de rendre le texte

- [ ] Sens identique EN et FR, chacun naturel dans sa langue
- [ ] Ponctuation FR (`« »`, espaces insécables, apostrophes `'`) correcte
- [ ] Détails techniques exacts (noms d'outils/méthodes bien orthographiés)
- [ ] Voix active, verbes d'action, zéro survente
- [ ] Longueur et structure alignées sur les entrées existantes du même type

Rends le texte à l'appelant (ou propose-le à Julien pour approbation). Ne modifie pas de fichier ici.
