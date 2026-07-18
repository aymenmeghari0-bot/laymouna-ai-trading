# Propositions de tâches après revue de la base de code

La base de code contient actuellement uniquement le fichier `README.md`. Les propositions ci-dessous ciblent donc les problèmes visibles dans l'état actuel du dépôt et préparent les prochaines améliorations.

## 1. Corriger une coquille typographique

**Constat :** la description du projet utilise `ai` en minuscules.

**Tâche proposée :** remplacer `ai` par `AI` dans la description courte du projet pour respecter l'usage courant de l'acronyme.

## 2. Corriger un bug

**Constat :** aucun code applicatif n'est présent dans le dépôt. En l'état, il n'existe pas de point d'entrée exécutable ni de mécanisme permettant de valider le comportement d'une plateforme de trading.

**Tâche proposée :** ajouter un squelette applicatif minimal avec un point d'entrée et une validation explicite des paramètres critiques de trading, notamment l'obligation de rejeter un ordre dont la quantité est nulle ou négative.

## 3. Corriger une anomalie dans la documentation

**Constat :** le `README.md` ne décrit pas comment installer, lancer ou tester le projet.

**Tâche proposée :** enrichir le `README.md` avec une section d'installation, une commande de démarrage, une commande de test et une description du périmètre fonctionnel initial.

## 4. Améliorer un test

**Constat :** aucun test automatisé n'est présent dans le dépôt.

**Tâche proposée :** ajouter un premier test automatisé couvrant le rejet d'un ordre de trading invalide, par exemple un ordre avec une quantité négative, afin d'empêcher une régression sur les règles métier de base.
