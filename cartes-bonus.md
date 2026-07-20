# Cartes bonus · les étages du Jour 9

Le socle de chaque atelier est obligatoire. Ces cartes sont pour ceux qui ont fini en avance : monte autant d'étages que tu veux, dans l'ordre que tu veux (dans l'atelier en cours).

## Atelier 1 · Ton agent publie la boutique

- **Étage 1 · La carte de visite.** Demande à ton agent d'écrire un vrai README : un titre, la liste des règles métier de la boutique, et une section « Les robots de ce repo ». Fais-le pousser.
- **Étage 2 · Sous le capot.** Refais la publication toi-même en terminal, sans l'agent : `git init && git add -A && git commit -m "boutique"`, puis `gh repo create --public --source=. --push`. Tu vois exactement ce que l'agent a fait pour toi.

## Atelier 2 · L'employé automatique

- **Étage 1 · Le badge.** Ajoute en haut du README la pastille verte des vrais projets : `![tests](https://github.com/TON-PSEUDO/TON-REPO/actions/workflows/garde.yml/badge.svg)` (remplace pseudo et repo).
- **Étage 2 · Les logs.** Ouvre le détail d'un run dans l'onglet Actions et retrouve la ligne exacte où pytest annonce le nombre de tests passés.
- **Étage 3 · Deux Python d'un coup.** Dans `garde.yml`, fais tourner les tests sur deux versions de Python en parallèle avec `strategy: matrix`. Indice : `python-version: ["3.11", "3.12"]` et `${{ matrix.python-version }}`.

## Atelier 3 · La porte fermée

- **Étage 1 · Double tour.** Dans la protection de branche, exige EN PLUS une approbation humaine (« Require a pull request before merging » + 1 review). Même verte, une PR attendra un humain.
- **Étage 2 · L'œil du relecteur.** Dans l'onglet « Files changed » de la PR, lis le diff ligne par ligne : vert = ajouté, rouge = retiré. C'est la vue que ton agent lira cet après-midi.

## Atelier 4 · Le coffre et le relecteur

- **Étage 1 · Le relecteur parle comme toi.** Dans `relecteur.yml`, modifie la mission : verdict en 3 lignes maximum, ou tutoiement, ou une pointe d'humour. Pousse, ouvre une PR de test, compare.
- **Étage 2 · Ta loi, sa loi.** Ajoute une règle à `CONVENTIONS.md` (par exemple : « tout nouveau paramètre de fonction doit avoir une valeur par défaut ») et vérifie sur la PR suivante que le relecteur l'applique.

## Atelier 5 · Vous êtes le chef

- **Étage 1 · Le piège maison.** Écris ta propre livraison piégée (un bug discret dans `boutique.py`) et ouvre-la en PR sur TON repo : ton relecteur la voit-il ?
- **Étage 2 · L'échange de pièges.** Propose ta livraison piégée au voisin (il la colle dans son repo) : son robot et lui doivent la juger. Compare vos verdicts.

## Épilogue · Le veilleur de nuit

- **Étage 1 · La ronde sur mesure.** Modifie la mission du veilleur : ajoute « signale les fichiers sans docstring » à sa liste d'observations.
- **Étage 2 · L'heure de la ronde.** Change l'heure du cron (attention : elle est en heure UTC, Paris été = UTC+2).
