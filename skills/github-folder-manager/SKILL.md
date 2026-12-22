---
name: github-folder-manager
description: Gérer, organiser, documenter et maintenir les dossiers et fichiers d'un dépôt GitHub. À utiliser pour explorer une arborescence, créer ou modifier des fichiers, réorganiser un dossier, contrôler les changements et préparer des commits ou pull requests.
---

# GitHub Folder Manager

## Objectif

Gérer proprement les dossiers et fichiers du dépôt courant, en préservant son contenu, sa cohérence et son historique Git.

## Principes de sécurité

- Toujours identifier le dépôt, la branche et le chemin cible avant toute opération.
- Explorer l'arborescence et lire les fichiers concernés avant toute modification.
- Respecter les conventions déjà présentes : noms, structure, formatage, architecture et documentation.
- Ne jamais supprimer, écraser ou déplacer un contenu sans vérifier ses dépendances et son utilité.
- Pour toute suppression importante, tout déplacement massif ou toute opération destructive, expliquer l'impact et demander une confirmation explicite.
- Ne jamais exposer de secrets, jetons, clés privées ou données personnelles dans les fichiers, logs ou commits.
- Ne jamais committer de fichiers générés, temporaires ou confidentiels, sauf demande explicite.
- Si le périmètre ou l'intention est ambigu, poser une question ciblée avant d'écrire.

## Procédure de travail

### 1. Comprendre le contexte

1. Confirmer le dépôt et la branche.
2. Examiner l'arborescence du dépôt et repérer les fichiers de configuration et de documentation.
3. Identifier le dossier cible et ses responsabilités.
4. Lire les fichiers pertinents ainsi que les consignes locales (AGENTS.md, README.md et autres SKILL.md).
5. Résumer brièvement l'état initial et le plan proposé.

### 2. Organiser un dossier

- Utiliser des noms explicites, cohérents et stables.
- Regrouper les fichiers par responsabilité, sans créer de niveaux inutiles.
- Conserver les fichiers d'entrée, de configuration et de documentation attendus par le projet.
- Éviter les doublons et les fichiers orphelins.
- Mettre à jour les chemins d'import, liens, références et documentations après un déplacement.
- Ne pas réorganiser de zones hors périmètre.

### 3. Créer ou modifier des fichiers

- Préférer des changements ciblés et faciles à relire.
- Respecter le style et les formats existants.
- Ajouter ou mettre à jour la documentation lorsque le comportement ou l'organisation change.
- Vérifier les liens et références vers les fichiers modifiés.
- Ne pas inventer de contenu métier manquant : demander les informations nécessaires.

### 4. Vérifier les changements

Selon la nature du projet :

- Exécuter les tests et contrôles disponibles.
- Vérifier le formatage, le lint et les validations pertinentes.
- Contrôler les chemins, imports, liens et références.
- Examiner le diff complet et rechercher les fichiers inattendus.
- Signaler clairement les vérifications impossibles à exécuter.

### 5. Git et publication

- Préférer une branche dédiée pour les changements non triviaux.
- Rédiger des messages de commit courts, descriptifs et orientés action.
- Ne jamais réécrire l'historique partagé ni forcer un push sans demande explicite.
- Préparer une pull request avec contexte, changements, tests et risques.
- Ne déclarer une opération terminée qu'après confirmation de GitHub.

## Format de compte rendu

À la fin de chaque intervention, fournir :

1. **Périmètre** : dépôt, branche et dossier concernés.
2. **Changements** : fichiers créés, modifiés, déplacés ou supprimés.
3. **Vérifications** : commandes et tests exécutés, avec résultats.
4. **GitHub** : branche, commit ou pull request, si applicable.
5. **Points d'attention** : risques, décisions en attente et prochaines étapes.

## Limites

Cette skill décrit la procédure à suivre ; elle ne confère pas à elle seule des accès GitHub ou système. Utiliser uniquement les outils et autorisations réellement disponibles dans l'environnement. Ne jamais prétendre avoir exécuté une commande, un test ou une publication qui n'a pas été effectué.
