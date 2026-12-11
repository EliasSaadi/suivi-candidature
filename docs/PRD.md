# PRD : suivi de candidatures

## 1. Objectif

Suivre plusieurs recherches (alternance, CDI, CDD, stage) depuis un PC ou un smartphone, avec un annuaire des entreprises et de leurs contacts. Le projet sert aussi de vitrine, surtout pour un profil DevOps.

Problème principal à résoudre : aujourd'hui, il faut être sur son ordinateur pour changer un statut.

## 2. Utilisateurs

| Utilisateur | Accès |
|---|---|
| Propriétaire (un seul) | Application complète, après authentification |
| Visiteur ou recruteur | Page publique et démo, sans compte |

Pas d'inscription publique.

## 3. Priorités

1. Consulter et modifier depuis un téléphone (Chrome).
2. Annuaire des entreprises.
3. Affichage plus lisible.

Les fonctions actuelles sont conservées.

## 4. Fonctionnalités

### 4.1 Recherches parallèles
- Créer, modifier et archiver une recherche.
- Types : alternance, CDI, CDD, stage.
- Date butoir : obligatoire pour l'alternance, facultative pour les autres.
- Date de début souhaitée pour un stage.
- Chaque recherche a son nom, sa date de début de recherche et son délai de relance.
- Une vue par recherche et une vue globale.

### 4.2 Annuaire des entreprises
- Une seule fiche par entreprise, commune à toutes les recherches.
- Contacts (nom, fonction, e-mail, téléphone, LinkedIn) rattachés à l'entreprise.
- Historique : a-t-on postulé, quand, à quel poste, par quel canal, avec quel résultat.
- Recherche dans l'annuaire.
- Fusion de deux fiches en doublon.

### 4.3 Candidatures
- Une candidature appartient à une recherche et à une entreprise.
- Changement de statut en deux touches depuis la liste sur mobile.
- Statuts, types, canaux, priorité, notes, lien de l'offre et journal comme aujourd'hui.
- **CV utilisé** : choisi dans une liste de CV nommés (sans dépôt de fichier).

### 4.4 Fonctions conservées
- Tableau de bord : compte à rebours (si date butoir), indicateurs, graphiques, périodes.
- Relances calculées en jours ouvrés (jours fériés français) : relancer, reporter, clore.
- Recherche plein texte, filtres, tri.
- Import et export CSV (colonnes du modèle actuel), sauvegarde et restauration JSON.
- Annulation d'une action.
- Thème clair, sombre ou automatique.

### 4.5 Site public et démo
- Page de présentation du projet.
- **Mode démo** : mêmes écrans, sans compte, servi par la même application Go dans une **instance distincte**, avec sa propre base de données **fictive**.
- Remise à zéro chaque nuit depuis un jeu de données fictives versionné.
- La démo indique qu'elle contient des données fictives et que les modifications sont effacées chaque nuit.
- Import désactivé en démo.
- Limites en démo : débit par adresse, taille des requêtes, nombre maximal de lignes.
- L'instance de démo ne peut atteindre ni la base réelle ni ses identifiants.

### 4.6 Reprise des données
- Import du fichier `suivi-candidatures.json` actuel (183 candidatures).
- Les réglages actuels deviennent la première recherche.
- Les entreprises sont regroupées par nom, les rapprochements douteux sont signalés.
- Les contacts saisis sur les candidatures passent sur la fiche entreprise.
- Réimporter le fichier met à jour sans créer de doublons, car la version HTML reste utilisée pendant le développement.

## 5. Exigences non fonctionnelles

- **Mobile** : utilisable à 360 px de large, sans défilement horizontal.
- **Sécurité** : HTTPS, authentification, limitation des tentatives de connexion, secrets hors de Git.
- **Données personnelles** (les tiennes et celles de tes contacts) : hébergement dans l'Union européenne, suppression possible d'un contact, aucune donnée personnelle dans les journaux.
- **Sauvegardes** : automatiques, avec une restauration testée.
- **Accessibilité** : navigation au clavier, contrastes lisibles.
- **Cohérence des règles** : relances et statistiques sont calculées à un seul endroit, côté Go.
- **Coût** : à plafonner avant tout déploiement.

## 6. Périmètre

**Dans le MVP :** authentification, recherches parallèles, annuaire, candidatures, relances, tableau de bord, filtres, import et export, interface mobile, import des données actuelles, déploiement en ligne.

**Juste après le MVP :** démo et page publique (indispensables avant de montrer le projet).

**Hors périmètre :** Gmail, agenda, import d'offres, comptes publics, application native, usage hors connexion, bac à sable par visiteur en démo.

## 7. Critères d'acceptation

### MVP
- [ ] Sur un téléphone, après connexion, changer un statut et le retrouver sur le PC.
- [ ] Sans connexion, aucune donnée réelle n'est accessible, y compris par l'API.
- [ ] Créer une alternance sans date butoir est refusé. Un CDI sans date butoir est accepté.
- [ ] La vue globale totalise les candidatures de toutes les recherches.
- [ ] La fiche d'une entreprise présente dans deux recherches montre les deux candidatures et les mêmes contacts.
- [ ] L'import donne 183 candidatures, sans champ ni journal perdu.
- [ ] Un second import du même fichier ne crée aucun doublon.
- [ ] Sur le jeu fictif de référence, les dates de relance et les statistiques calculées par Go sont identiques à celles de la version HTML.
- [ ] Un export JSON suivi d'une restauration redonne les mêmes données.
- [ ] Le dépôt ne contient ni donnée personnelle réelle ni secret.

### Démo
- [ ] L'instance de démo ne démarre que reliée à la base fictive ; l'instance réelle refuse de démarrer en mode démo.
- [ ] L'instance de démo n'a aucune route réseau ni aucun identifiant vers la base réelle.
- [ ] Après la remise à zéro nocturne, la démo contient exactement le jeu fictif de référence.
- [ ] En démo, l'import est refusé, une requête trop grosse est refusée, et un débit trop élevé reçoit une erreur 429.
- [ ] En démo, au-delà du nombre maximal de lignes, l'ajout est refusé.
- [ ] Aucune donnée réelle ne figure dans le jeu de démonstration.

## 8. Décisions

- Statuts et canaux identiques pour toutes les recherches.
- « CV utilisé » dans le MVP ; salaire et durée hors MVP.
- Pas d'usage hors connexion.
- Hébergement dans l'Union européenne ; Kubernetes en local seulement.
- Démo servie par le backend Go, avec une base fictive distincte et toute la logique métier en Go.
- Interface en vouvoiement.

## 9. Design

L'application et la page publique utilisent exclusivement les valeurs de `docs/design-system/tokens.json`, converties en variables CSS. Aucune valeur de couleur, de police, d'espacement ou d'arrondi n'est écrite en dur. Un besoin non couvert par les tokens est proposé puis validé avant d'être appliqué.
