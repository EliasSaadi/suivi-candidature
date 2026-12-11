# Architecture

Stack validée : Go, React + TypeScript, PostgreSQL. Les bibliothèques et les choix marqués **(à valider)** seront expliqués et validés à l'étape où ils arrivent.

## 1. Architecture actuelle

Un seul fichier HTML (CSS, interface, règles et données).

```
action → state → commit() → localStorage
                          → renderAll()
                          → writeDisk() → suivi-candidatures.json (sur le PC)
```

| Limite | Conséquence |
|---|---|
| Données dans le navigateur et un fichier local | Pas de modification depuis le téléphone |
| Données personnelles dans le code | Impossible à publier |
| Une seule campagne | Pas de recherches parallèles |
| Entreprise = simple texte sur la candidature | Pas d'annuaire |
| Dernier écrit gagnant | Écrasement possible |
| Aucun test dans le dossier | Évolution risquée |

## 2. Architecture cible

```
PC / téléphone (Chrome)                 Visiteur (sans compte)
        │ HTTPS                                  │ HTTPS
        ▼                                        ▼
     Caddy : HTTPS automatique, un nom de domaine par instance
        │                                        │
        ▼                                        ▼
 Application Go « réelle »              Application Go « démo »
 (connexion obligatoire)                (DEMO_MODE, sans compte)
        │ réseau privé 1                         │ réseau privé 2
        ▼                                        ▼
 PostgreSQL réel                        PostgreSQL démo (fictif)
        │                                        ▲
        ▼                                        │ remise à zéro nocturne
 sauvegarde quotidienne chiffrée        depuis le jeu de données fictives
 vers un stockage S3
```

Le tout tourne sur une petite machine AWS à Paris (`eu-west-3`), avec Docker Compose. Les deux instances Go utilisent **la même image**, avec des configurations différentes.

**Un seul exécutable.** L'interface compilée est incluse dans le binaire Go (`embed`). Une seule image à construire et à déployer, et le navigateur ne parle qu'à une seule origine (pas de configuration CORS).

### Organisation du dépôt

```
backend/          Go
  cmd/server/     point d'entrée (serveur, création du compte, remise à zéro de la démo)
  internal/       auth, searches, companies, applications, relances, stats, importer, demo
  migrations/     schéma SQL, versionné
  testdata/       jeux fictifs : référence de parité, démonstration
web/              React + TypeScript
  src/data/       client de l'API
  src/ui/         composants
  src/pages/
deploy/           Docker, Compose, Caddy, manifestes Kubernetes
docs/
```

### Où vivent les règles

| Côté | Responsabilité |
|---|---|
| **Go** | **Toute la logique métier** : authentification, validation, journal des statuts, date butoir obligatoire, jours ouvrés et jours fériés, relances, statistiques, import et export |
| Navigateur | Affichage uniquement : thème, tri, filtres et recherche sur les données déjà chargées |

**Raison.** Une seule implémentation des règles. Le critère « dates identiques à la version HTML » se teste une seule fois, en Go. La démo utilise le vrai backend, ce qui en fait une meilleure vitrine.

**Prix à payer.** Relances et statistiques sont portées de JavaScript vers Go. Le tableau de bord appelle l'API à chaque changement de période.

**Test de parité.** Le code de la version HTML calcule les dates et les statistiques attendues sur un jeu **fictif** de référence ; ces résultats sont enregistrés dans `backend/testdata/` et le test Go les compare.

## 3. Modèle de données

```
user ─< session
search ─< application >─ company ─< contact
cv ─< application ─< application_event
```

| Table | Champs principaux |
|---|---|
| `search` | nom, type (alternance, CDI, CDD, stage), début de recherche, date butoir, début souhaité, délai de relance, archivée |
| `company` | nom, nom normalisé (unique), site, notes |
| `contact` | entreprise, nom, fonction, e-mail, téléphone, LinkedIn |
| `cv` | nom (par exemple « CV DevOps ») |
| `application` | recherche, entreprise, contact et CV facultatifs, poste, origine (spontanée, sur offre), statut, canal, lieu, contrat, date d'envoi, lien, priorité, prochaine relance, dernière relance, notes, `legacy_id` |
| `application_event` | candidature, date, statut, note |

- La règle « date butoir obligatoire en alternance » est une contrainte de la base.
- Le « type » actuel (spontanée ou sur offre) devient « origine », pour ne pas le confondre avec le type de recherche.
- Un doublon entreprise + poste dans une même recherche déclenche un avertissement, pas un refus : l'import ne doit rien rejeter.
- **CV utilisé** : on enregistre le nom du CV, pas le fichier.

## 4. Séparation entre l'instance réelle et la démo

| Garde-fou | Mise en œuvre |
|---|---|
| Processus distincts | Deux conteneurs, même image |
| Bases distinctes | Un conteneur PostgreSQL par instance, chacun sur son propre réseau Docker : la démo n'a **aucune route** vers la base réelle |
| Identifiants distincts | Secrets différents ; la démo ne reçoit jamais ceux de la base réelle |
| Démarrage vérifié | La démo refuse de démarrer si la base ne porte pas la marque « démo » (table de contrôle) ; l'instance réelle refuse de démarrer si `DEMO_MODE` est actif |
| Pas de comptes en démo | Routes publiques ; la création de compte et l'import sont désactivés |
| Limites | Débit par adresse (`golang.org/x/time/rate`), taille maximale des requêtes (`http.MaxBytesReader`), plafond du nombre de lignes, longueur maximale des champs |
| Remise à zéro | Chaque nuit : vider la base de démo puis recharger `backend/testdata/demo.json` (commande `server demo-reset`, lancée par une minuterie de la machine ; une CronJob dans Kubernetes) |
| Données | Fictives uniquement : entreprises inventées, adresses en `@example.com`, téléphones fictifs |

Le jeu de démo est en JSON : `.gitignore` exclut volontairement `*.csv` et `*.sql`.

Plus tard, si les visiteurs se gênent entre eux : un bac à sable par visiteur (copie du jeu à la première visite, supprimée après 24 h).

La mémoire de la machine doit accueillir deux PostgreSQL : à vérifier avant le déploiement ; sinon, une seule instance PostgreSQL avec deux bases et deux rôles sans droits croisés.

## 5. Backend Go : bibliothèques

La bibliothèque standard couvre le serveur et les routes (`net/http`), le SQL (`database/sql`), les journaux (`log/slog`), les tests (`testing`, `httptest`), les jetons (`crypto/rand`) et la protection contre les requêtes intersites (`http.CrossOriginProtection`, Go 1.25).

| Ajout (à valider) | Pourquoi |
|---|---|
| `github.com/jackc/pgx/v5` | La bibliothèque standard n'a pas de pilote PostgreSQL |
| `golang.org/x/crypto/bcrypt` | Hachage du mot de passe ; ne jamais l'écrire soi-même |
| `github.com/pressly/goose` | Migrations versionnées : modifier le schéma sans perdre de données |
| `golang.org/x/time/rate` | Limiter les tentatives de connexion et le débit en démo |

Pas de framework web ni d'ORM : le SQL est écrit à la main.

## 6. Interface

| Choix (à valider) | Pourquoi |
|---|---|
| Vite | Outil de build de React |
| React Router | Adresses distinctes : page publique, démo, application |
| CSS Modules et variables CSS | Intégrés à Vite ; les tokens restent la seule source de valeurs |
| Graphiques SVG écrits à la main | Ceux d'aujourd'hui se portent sans bibliothèque |
| Vitest, puis Playwright | Tests de l'affichage, puis des parcours sur mobile |
| Polices hébergées avec l'application | Aucune requête vers un service tiers, donc aucune adresse IP transmise |

`tokens.json` est transformé en variables CSS par un petit script. Aucune valeur de design n'est écrite en dur dans les composants.

## 7. Sécurité

- Compte unique créé en ligne de commande ; aucune route d'inscription.
- Session : jeton aléatoire dans un cookie `HttpOnly`, `Secure`, `SameSite=Lax` ; seule son empreinte est en base.
- Instance réelle : toutes les routes `/api/*` exigent une session, sauf la connexion et le contrôle de santé.
- Secrets dans des variables d'environnement et les variables protégées de GitLab CI.
- Journaux sans nom, e-mail, téléphone ni contenu de note.
- PostgreSQL n'est pas accessible depuis internet.
- Second facteur de connexion (code temporaire) : proposé après le MVP.

## 8. Étapes

| Étape | État | Ce qui est possible |
|---|---|---|
| 0 | Aujourd'hui | Version HTML sur le PC |
| 1 | Socle local | Go, PostgreSQL et React sur le PC |
| 2 | Données | Connexion, import et consultation en local |
| 3 | En ligne | Utilisation depuis le téléphone, bascule |
| 4 | Complet (MVP) | Annuaire, tableau de bord, export |
| 5 | Vitrine | Instance de démo et page publique |
| 6 | Apprentissage | Kubernetes en local |

La mise en ligne arrive avant le tableau de bord, parce que l'accès mobile est la priorité.

## 9. Chaîne de livraison

- **GitLab** : dépôt principal. **GitHub** : miroir, via la mise en miroir intégrée à GitLab.
- **Pipeline** : vérifications de style → tests (dont la parité) → analyse des secrets et des failles → construction de l'image → déploiement déclenché à la main.
- **Kubernetes** : en local uniquement. La production reste sur Docker Compose.
- **Coûts** : à vérifier avant de créer la moindre ressource AWS, avec une alerte de budget.
