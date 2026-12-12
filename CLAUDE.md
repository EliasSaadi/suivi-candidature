# Règles du projet

Application de suivi de candidatures : Go, React + TypeScript, PostgreSQL.
Besoins : `docs/PRD.md`. Choix techniques : `docs/ARCHITECTURE.md`. Étapes : `docs/PLAN.md`.

## Données et secrets (règles strictes)

Les dépôts sont publics (GitLab, miroir GitHub).

- Aucune donnée personnelle réelle dans le code, les tests, la documentation, les messages de commit, les captures ou les journaux.
- Aucun secret dans Git : mots de passe, jetons, clés, fichiers `.env`.
- Développement, tests et démo utilisent des données fictives : entreprises inventées, e-mails en `@example.com`, téléphones dans une plage réservée à la fiction.
- `Suivi des candidatures.html` et `suivi-candidatures.json` contiennent des données réelles. Ne jamais les committer, les copier ni les citer. N'en lire les données que sur demande.
- Avant chaque commit : ajouter les fichiers un par un (pas de `git add .`) et relire le diff.
- L'instance de démo n'a jamais accès à la base réelle ni à ses identifiants.

## Méthode de travail

- Expliquer chaque choix technique (options, raison, conséquence) et attendre l'accord avant de l'appliquer.
- Expliquer chaque nouvelle notion au moment où on l'utilise (Docker, GitLab CI, AWS, Kubernetes, etc.).
- Une petite étape à la fois, utilisable et testée avant la suivante.
- La version HTML reste l'outil en service jusqu'à la bascule : ne pas la modifier sans demande.

## Git

- Ne jamais committer directement sur `develop` ni sur `main`.
- Les branches `feat/`, `fix/` et `chore/` partent de `develop`, y reviennent par merge request, puis sont supprimées.
- `develop` reçoit toutes les merge requests de travail.
- Quand un lot de fonctionnalités est terminé : merge request `develop` → `main`, puis un tag de version (versionnage sémantique : `v0.1.0`, `v0.2.0`…).

## Design

- Couleurs, polices, espacements et arrondis viennent de `docs/design-system/tokens.json`, en variables CSS. Aucune valeur écrite en dur.
- Besoin non couvert par les tokens : proposer une solution cohérente et attendre l'accord.

## Go

- La personne propriétaire du projet débute en Go : expliquer le code et indiquer quoi lire avant (voir `docs/PLAN.md`).
- Bibliothèque standard d'abord. Toute dépendance est justifiée et validée avant d'être ajoutée.
- Toute la logique métier est en Go ; le navigateur se limite à l'affichage.

## Langue

Interface et documentation en français. L'interface utilise le vouvoiement.
