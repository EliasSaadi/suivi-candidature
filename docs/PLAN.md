# Plan d'implémentation

Une étape à la fois. Avant chacune : les choix techniques et les nouvelles notions sont expliqués, puis validés. Une étape est finie quand son test passe.

La version HTML reste l'outil de référence jusqu'à la bascule (étape 18).

## Avant d'écrire du Go

Minimum à lire, dans cet ordre :
1. [A Tour of Go](https://go.dev/tour/) : bases, méthodes et interfaces. La concurrence peut se limiter à un survol.
2. [Organiser un module Go](https://go.dev/doc/modules/layout)
3. [Ajouter un test](https://go.dev/doc/tutorial/add-a-test)
4. [Accéder à une base relationnelle](https://go.dev/doc/tutorial/database-access), avant l'étape 5

## Phase 0 : protéger les données

| # | Étape | Test |
|---|---|---|
| 0 | **`.gitignore`** (fichier HTML, données JSON et CSV, `.env`, exports de base), adresse e-mail de commit (choix assumé : l'adresse habituelle, configuration globale de Git), licence, puis premier commit | `git status` n'affiche pas le fichier HTML |
| 1 | Projets GitLab et GitHub publics, miroir automatique | Un commit poussé sur GitLab apparaît sur GitHub |

## Phase 1 : socle local

| # | Étape | Test | Notion |
|---|---|---|---|
| 2 | Serveur Go avec `/api/health` | Test automatique et réponse dans le navigateur | Module Go |
| 3 | PostgreSQL avec Docker Compose | La base démarre et garde ses données après redémarrage | Conteneur, volume |
| 4 | Première migration, santé qui vérifie la base | La migration monte et redescend | Migration |
| 5 | React + TypeScript, tokens convertis en variables CSS, polices, thèmes | Page d'exemple en clair et en sombre à 360 px | Build |
| 6 | Interface servie par le binaire Go | Un seul programme sert la page et l'API | `embed` |

## Phase 2 : données

| # | Étape | Test |
|---|---|---|
| 7 | Compte unique, connexion, déconnexion, limitation des essais | Sans session, l'API répond 401 |
| 8 | Recherches (créer, modifier, archiver) | Alternance sans date butoir refusée |
| 9 | Entreprises, contacts, CV, candidatures (schéma et API). Jeux fictifs en JSON (`*.csv` et `*.sql` sont ignorés par Git) | Tests d'API sur données fictives |
| 10 | Import du JSON, avec simulation et rapport | Fichier fictif de 183 lignes ; second import sans doublon. Puis essai avec ton vrai fichier, par toi, en local |
| 11 | Liste des candidatures sur mobile et PC | Les entrées importées s'affichent à 360 px |
| 12 | Changement de statut et journal (en Go) | Deux touches depuis la liste ; l'événement est ajouté au journal |
| 13 | Fiche : créer, modifier, supprimer, annuler | Parcours complet au téléphone et au clavier |
| 14 | **Relances en Go** : jours ouvrés, jours fériés, prochaine relance. Jeu fictif de référence calculé avec le code de la version HTML | Les dates de Go sont identiques à celles de la référence |

## Phase 3 : mise en ligne

| # | Étape | Test | Notion |
|---|---|---|---|
| 15 | Image Docker de l'application | L'image démarre avec Compose | Image multi-étapes |
| 16 | Pipeline GitLab CI : style, tests, secrets, failles, image | Un test cassé bloque le pipeline | CI |
| 17 | AWS à Paris : budget, machine, HTTPS, déploiement manuel, **sauvegardes et restauration** | Restauration réussie sur une base vide | IAM, EC2, S3 |
| 18 | **Bascule** : export de secours, dernier import, version HTML en lecture seule | Changer un statut au téléphone, le voir sur le PC | |

Après la bascule, ne relance plus d'import : il écraserait les modifications faites en ligne.

## Phase 4 : fin du MVP

| # | Étape | Test |
|---|---|---|
| 19 | Annuaire : fiche entreprise, historique, fusion des doublons | Une entreprise présente dans deux recherches montre tout |
| 20 | Recherche plein texte, filtres, tri, vue globale (dans le navigateur, sur les données chargées) | Mêmes résultats que la version HTML sur le jeu fictif |
| 21 | **Statistiques en Go** et tableau de bord par recherche et global | Mêmes chiffres que la référence HTML sur le jeu fictif |
| 22 | Import et export CSV, sauvegarde et restauration JSON | Aller-retour sans perte |
| 23 | Revue du MVP | Tous les critères du PRD cochés |

## Phase 5 : vitrine

| # | Étape | Test |
|---|---|---|
| 24 | Mode démo dans l'application : `DEMO_MODE`, routes publiques, import désactivé, limites (débit, taille, nombre de lignes), refus de démarrer si la base n'est pas celle de la démo | Tests : démarrage refusé dans les deux sens, 429, requête trop grosse refusée |
| 25 | Jeu de données fictives de démonstration et commande `demo-reset` | Après la commande, la base contient exactement le jeu |
| 26 | Déploiement de la démo : conteneur et PostgreSQL séparés, réseau privé distinct, minuterie de remise à zéro nocturne | Depuis le conteneur de démo, la base réelle est injoignable ; la démo est réinitialisée le lendemain |
| 27 | Page publique, bandeau de démo et README du dépôt | Relecture sur mobile, contrastes vérifiés |

## Phase 6 : Kubernetes

| # | Étape | Test |
|---|---|---|
| 28 | Cluster local, manifestes de l'application, de la base et de la remise à zéro (CronJob) | L'application répond depuis le cluster ; un conteneur supprimé redémarre ; la CronJob remet la démo à zéro |

## Pourquoi l'import arrive tôt

Il permet d'essayer chaque écran avec un volume réel. Tes vraies données restent dans la base de ton PC : ni Git, ni tests, ni captures.
