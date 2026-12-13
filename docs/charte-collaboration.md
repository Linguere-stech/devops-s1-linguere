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
