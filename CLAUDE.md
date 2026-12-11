# Règles de travail — escale-cap47

**Reprise de session : lire [`CHANTIERS.md`](CHANTIERS.md).**

Règles communes de collaboration : MD-LIB/collaboration.md, chargé
automatiquement par MD-LIB/CLAUDE.md. Ici, seulement ce qui est propre au projet.
Si MD-LIB n'est pas attaché, lire `collaboration.md` dans `maswaddpt47-cmyk/MD-LIB`.

## Projet

Deux pages autonomes (HTML/CSS/JS sans dépendance, sans build) pour les escales
Cap 47 du Conseil Départemental, déplacées depuis `suivi-accompagnements` le
11/12/2026 (décision de l'utilisateur) :
- `CR_villereal.html` : compte rendu de l'escale (saisie terrain, mobile) ;
- `questions_cap47.html` : questions aux passants, alimente le compte rendu.
Logo : `logo-cd47-blanc.png`. Clé `localStorage` : `escale_cap47_v1` (hors
`accompagnements_v1`). Aucune donnée nominative : phrase, commune, âge.

- Jamais de donnée réelle dans le dépôt ni dans un test ; valeurs fictives (règle 82).
- Tout `innerHTML` alimenté par une donnée passe par un échappement.
- Format de stockage et colonnes CSV (« Poste », « N° échange », « Nombre ») :
  toute modification est soumise à l'utilisateur avant le code.

## Git

Publication directe sur `main`. `git fetch` puis `git merge --ff-only`. Aucun test
automatisé ; vérifier en navigateur (390 px) avant publication.
