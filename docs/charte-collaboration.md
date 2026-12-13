# Charte de collaboration

## 1. Convention de nommage des branches

- main : branche stable, toujours livrable. Aucun commit direct.
- feature/<sujet-court> : nouvelle fonctionnalité (ex. feature/charte-collaboration).
- fix/<sujet-court> : correction d'anomalie.
- docs/<sujet-court> : documentation seule.
- Noms en minuscules, mots séparés par des tirets, sans accent ni espace.
- Une branche = un sujet, de courte durée, supprimée après la fusion.

## 2. Règles de commits

- Un commit = une seule intention (commit atomique).
- Message court et explicite, de forme nominale, moins de 72 caractères (ex. « Ajout des critères de revue »).
- Vérifier git status et git diff --cached avant chaque commit.
- Ne jamais committer de mot de passe, token, clé ou fichier personnel.

## 3. Critères de revue

- Le changement correspond à la demande et reste limité à un sujet.
- Les messages de commits sont clairs et les commits atomiques.
- Le contenu est lisible et compréhensible par un tiers.
- Aucun secret ni fichier inutile n'est ajouté.
- Au moins un pair a relu le diff avant la fusion dans main.

## 4. Traitement des conflits

1. Mettre main à jour : git switch main puis git pull.
2. Revenir sur la branche et intégrer main : git switch feature/... puis git merge main.
3. Ouvrir les fichiers en conflit, garder le bon contenu et retirer les marqueurs <<<<<<<, =======, >>>>>>>.
4. git add des fichiers résolus, puis git commit.
5. En cas de doute, discuter avec l'auteur de l'autre modification avant de trancher.

## 5. Definition of Done

Un changement est terminé lorsque :

- il est réalisé sur une branche dédiée et publié sur le dépôt distant ;
- il a été relu et validé par un pair (Pull Request) ;
- il est fusionné dans main sans conflit restant ;
- main est publiée et un clone propre restitue les fichiers ;
- la documentation (README, charte) est à jour.
