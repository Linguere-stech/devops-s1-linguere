# Retour d'expérience

Auteur : Linguere-stech
Relecteur : linguere660-Innov (Pull Request #1)

## Ce que j'ai réalisé

J'ai créé le dépôt devops-s1-linguere sur GitHub et un dépôt local relié par origin. Après un premier commit du README sur main, j'ai rédigé la charte de collaboration sur la branche feature/charte-collaboration en trois commits atomiques. J'ai publié la branche, ouvert la Pull Request #1, obtenu une relecture, puis fusionné avec --no-ff et vérifié le résultat par un clone.

## Difficultés rencontrées

D'abord, mon Git était configuré globalement avec un autre compte GitHub : mes commits auraient été attribués au mauvais compte. Ensuite, après avoir rouvert Git Bash, mes commandes échouaient avec « fatal: not a git repository ».

## Méthode de résolution

J'ai contrôlé l'identité avec git config user.name et git config user.email, puis défini une identité propre au dépôt avec git config sans --global. Pour la seconde erreur, l'invite du terminal montrait que j'étais dans mon dossier personnel : un cd vers le dépôt a suffi.

## Pratique DevOps retenue

Je retiens la branche courte avec revue avant fusion. La Pull Request rend le changement visible et discutable, et la fusion --no-ff laisse une trace claire dans l'historique. Avec des commits atomiques, chacun peut comprendre et vérifier le travail.
