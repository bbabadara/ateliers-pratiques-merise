# Atelier 06 — MOT : Modèle Organisationnel et de Traitement

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but du MOT (Modèle Organisationnel et de Traitement) ;
2. Identifier les **acteurs** et les **rôles** de l'organisation ;
3. Dresser un **organigramme** des responsabilités ;
4. Répartir les **tâches** entre les acteurs ;
5. Décrire les **procédures opératoires** et les modes de travail.

---

## 1. Qu'est-ce qu'un MOT ?

Le **MOT** (Modèle Organisationnel et de Traitement) décrit **qui fait quoi** dans l'organisation. Il lie les acteurs humains aux processus informatiques et définit les responsabilités de chacun.

Il répond à la question : **« Qui exécute quel traitement, avec quelle responsabilité, et selon quelle procédure ? »**

---

## 2. Les éléments du MOT

| Élément | Signification |
|---------|---------------|
| **Acteur** | Personne ou service qui intervient dans le système |
| **Rôle** | Fonction exercée par un actor (ex: Lecteur, Bibliothécaire, Administrateur) |
| **Organigramme** | Hiérarchie et liens entre les acteurs |
| **Répartition des tâches** | Matrice qui associe chaque processus aux acteurs concernés |
| **Procédure opératoire** | Description étape par étape du travail d'un acteur |

---

## 3. Les acteurs et rôles de la bibliothèque

| Rôle | Description | Responsabilités principales |
|------|-------------|----------------------------|
| **Lecteur** | Utilisateur inscrit qui emprunte des livres | Consulter le catalogue, emprunter (max 3), retourner, consulter son historique |
| **Bibliothécaire** | Gestionnaire des ressources | Gérer les livres, les catégories, les emprunts et les retours |
| **Administrateur** | Responsable du système | Gérer les utilisateurs, les rôles, consulter les statistiques |

---

## 4. Matrice de répartition des tâches

| Processus | Lecteur | Bibliothécaire | Administrateur |
|-----------|---------|----------------|----------------|
| Consulter le catalogue | ✅ | ✅ | ✅ |
| Emprunter un livre | ✅ | ❌ | ❌ |
| Retourner un livre | ✅ | ❌ | ❌ |
| Ajouter un livre | ❌ | ✅ | ✅ |
| Modifier un livre | ❌ | ✅ | ✅ |
| Supprimer un livre | ❌ | ✅ | ✅ |
| Gérer les emprunts | ❌ | ✅ | ✅ |
| Gérer les retours | ❌ | ✅ | ✅ |
| Créer un utilisateur | ❌ | ❌ | ✅ |
| Modifier un utilisateur | ❌ | ❌ | ✅ |
| Supprimer un utilisateur | ❌ | ❌ | ✅ |
| Consulter les statistiques | ❌ | ✅ (partielles) | ✅ (complètes) |

---

## 5. Organigramme (représentation textuelle)

```
DIRECTION
    │
    ├── ADMINISTRATEUR (responsable système)
    │       ├── Gestion des utilisateurs
    │       ├── Gestion des rôles
    │       └── Statistiques globales
    │
    └── RESPONSABLE BIBLIOTHÈQUE (bibliothécaire chef)
            ├── Gestion des livres et catégories
            ├── Suivi des emprunts et retours
            └── Statistiques de la bibliothèque
```

---

## 6. Procédure opératoire : Emprunter un livre (Lecteur)

```
ÉTAPE 1 : Le lecteur se connecte à son compte.
ÉTAPE 2 : Il consulte le catalogue des livres disponibles.
ÉTAPE 3 : Il sélectionne un livre disponible.
ÉTAPE 4 : Il clique sur "Emprunter".
ÉTAPE 5 : Le système vérifie :
          - Qu'il n'a pas déjà 3 emprunts en cours.
          - Que le livre n'est pas déjà emprunté par lui.
ÉTAPE 6 : Si toutes les vérifications passent, l'emprunt est enregistré.
ÉTAPE 7 : Le système affiche une confirmation et la date de retour prévue.
ÉTAPE 8 : Le lecteur reçoit un email de confirmation.
```

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour construire le MOT de la bibliothèque.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez l'organisation d'un site e-commerce.

---