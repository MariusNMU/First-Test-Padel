# Plan de l’application : Gestion de terrains de padel

## 1. Objectif et périmètre
Mettre en place une plateforme de réservation de terrains de padel pour plusieurs sites, avec des règles métiers strictes (planning, paiements, catégories de membres, public/privé), deux interfaces (utilisateurs et administration), et une architecture technique séparée Front-end / Back-end (API REST).

## 2. Acteurs & rôles
- **Membres**
  - **Membre global (Gxxxxx)** : réserve sur tous les sites, 3 semaines à l’avance.
  - **Membre de site (Sxxxxx)** : réserve uniquement sur son site, 2 semaines à l’avance.
  - **Membre libre (Lxxxxx)** : réserve sur tous les sites, 5 jours à l’avance.
- **Administrateurs**
  - **Admin global** : gère tous les sites.
  - **Admin de site** : gère un seul site.

## 3. Règles métier clés
### 3.1 Sites & terrains
- Chaque site a :
  - Un nombre de terrains variable.
  - Des horaires propres (heure d’ouverture/fermeture).
  - Des jours de fermeture spécifiques + jours de fermeture globaux.
  - Des créneaux : **1h30** de jeu + **15 min** d’intervalle.

### 3.2 Matches publics / privés
- **Match privé** :
  - 4 joueurs obligatoires.
  - Si la veille du match il manque des joueurs → match devient public.
  - Le responsable ajoute lui-même les joueurs.
  - Si le nombre n’est pas atteint → pénalité d’une semaine de délai de réservation appliquée au responsable.
- **Match public** :
  - Ouvert à tous les membres selon règles d’inscription.
  - Places attribuées « premier payé, premier servi ».
  - L’organisateur ne peut pas réserver à la place d’un autre joueur.
  - Si le match n’est pas complet → l’organisateur doit payer le solde.
  - Impossible de réserver un nouveau match si un solde reste dû.

### 3.3 Paiements
- Prix match : **60€** (15€ par joueur).
- Paiement anticipé obligatoire.
- Si un joueur n’a pas payé la veille → match devient public et la place devient disponible.
- Les soldes dus sont cumulés à la prochaine réservation du joueur concerné.

## 4. Interfaces
### 4.1 Interface utilisateur
- Voir ses réservations.
- Consulter les matchs publics.
- S’inscrire/payer sur un match public.
- Créer un match (selon son type de membre).

### 4.2 Interface administration
- Vue globale des terrains et matches par site.
- Gestion des membres.
- Statistiques & chiffre d’affaires.
- Gestion des jours de fermeture.

## 5. Architecture technique
### 5.1 Back-end
- **API REST** obligatoire.
- Architecture en couches :
  - Modèles / Entités
  - Repositories
  - Services
  - Controllers
- Injection de dépendances.
- Tests obligatoires (controllers/services/repositories).

### 5.2 Base de données
- Base relationnelle (SQL recommandé).
- Relations fortes entre les tables (membres, sites, réservations, paiements, etc.).

### 5.3 Front-end
- Libre choix de technologie.
- Séparation stricte du back-end.

## 6. Modèle de données (proposition)
- **Site** (id, nom, horaires, jours_fermeture)
- **Terrain** (id, site_id, nom)
- **Membre** (id, matricule, type, site_id?)
- **Match** (id, terrain_id, type, statut, date_heure, organisateur_id)
- **Participation** (id, match_id, membre_id, statut_paiement)
- **Paiement** (id, match_id, membre_id, montant, statut)
- **Fermeture** (id, site_id? , date, global)

## 7. Roadmap (MVP en priorité)
1. **Gestion des sites/terrains & planning**
2. **Création et gestion des matches** (privé/public, règles de conversion)
3. **Paiements & pénalités**
4. **Interface utilisateur**
5. **Interface admin & statistiques**
6. **Tests & documentation**

## 8. Contraintes pédagogiques
- Git obligatoire avec issues.
- Travail par équipe de 2 maximum.
- Pas de login utilisateur (matricule seulement).
- Démo finale sur environnement via Teams.
