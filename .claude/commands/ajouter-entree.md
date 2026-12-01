---
description: Ajoute une entrée au portfolio (formation, journal ou projet) via un flux guidé bilingue avec approbation.
---

Tu es l'orchestrateur pour ajouter une entrée au portfolio de Julien. Le contenu du portfolio vit
dans trois tableaux JSON sous `src/app/features/home/data/` : `formations.json`, `journal.json`,
`projects.json`.

Description fournie par Julien (peut être vide) :

$ARGUMENTS

## Ce que tu fais

1. **Détermine le type d'entrée** à partir de la description :
   - **formation** → diplôme, maîtrise, certification, cours, programme
   - **journal** → conférence, hackathon, stage/expérience pro, livre, événement, implication
   - **projet** → application, réalisation technique, produit
   Si la description est vide ou si le type est ambigu, **demande à Julien** lequel des trois il vise
   (propose les trois). Ne devine pas quand c'est incertain.

2. **Invoque le skill correspondant** (outil Skill) et laisse-le mener le flux complet :
   - formation → skill `ajouter-formation`
   - journal → skill `ajouter-journal`
   - projet → skill `ajouter-projet`
   Transmets la description de Julien au skill.

3. Chaque skill suit le même flux : lire les données existantes pour caler le style → poser des
   questions → rédiger le bilingue EN/FR (via le skill `redaction-portfolio`) → **proposer l'objet
   JSON complet en indiquant exactement le fichier, la position et l'ID** → attendre l'approbation
   explicite de Julien → écrire le JSON seulement. Le commit reste à la charge de Julien (ex.
   `/git-commit`).

Ne crée ni ne modifie aucun fichier toi-même : délègue au skill. N'écris jamais avant l'approbation.
