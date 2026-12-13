# Atelier 04 — MCT : Modèle Conceptuel de Traitement

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but du MCT (Modèle Conceptuel de Traitement) ;
2. Identifier les **processus**, les **flux de données** et les **fichiers** ;
3. Dessiner un diagramme de flux de données (DFD) ;
4. Découper un système en processus de haut niveau ;
5. Comprendre la différence entre un processus et un flux.

---

## 1. Qu'est-ce qu'un MCT ?

Le **MCT** (Modèle Conceptuel de Traitement) décrit **comment les données circulent** dans le système et comment elles sont transformées. Il modélise les flux de données entre les processus, les acteurs et les fichiers.

Il répond à la question : **« Comment les informations circulent-elles et sont-elles transformées dans le système ? »**

---

## 2. Les éléments du MCT

| Élément | Symbole | Signification |
|---------|---------|---------------|
| **Processus** | 🔵 Cercle ou rectangle arrondi | Traitement qui transforme des données en entrée en données en sortie |
| **Flux de données** | 🔗 Flèche avec nom | Déplacement de données d'un élément à un autre |
| **Entité externe** | 🟦 Rectangle (double bordure) | Acteur ou système extérieur qui interagit avec le système |
| **Fichier / Banque de données** | 📂 Rectangle avec une ouverture | Stockage persistant de données (table, fichier) |
| **Flux de contrôle** | (optionnel) | Séquence d'exécution des processus |

---

## 3. Règles de dessin

- Un processus a **au moins une entrée et une sortie**.
- Un flux de données a un **nom** (nom de l'information transportée).
- Les données ne vont pas directement d'un fichier à un autre (elles passent par un processus).
- Les données ne vont pas directement d'une entité externe à une autre (elles passent par un processus).
- On numérote les processus (1, 2, 3...) pour les référencer.

---

## 4. Exemple : MCT de la bibliothèque (niveau 0)

### Entités externes

| Entité | Rôle |
|--------|------|
| Lecteur | Emprunte et retourne des livres |
| Bibliothécaire | Gère les livres et les emprunts |
| Administrateur | Gère les utilisateurs et les rôles |

### Fichiers

| Fichier | Contenu |
|---------|---------|
| F_UTILISATEUR | Données des utilisateurs |
| F_LIVRE | Données des livres |
| F_EMPRUNT | Données des emprunts |

### Processus de haut niveau (niveau 0)

| N° | Processus | Description |
|----|-----------|-------------|
| 1 | Gérer les livres | Ajouter, modifier, supprimer des livres |
| 2 | Gérer les emprunts | Enregistrer et suivre les emprunts |
| 3 | Gérer les retours | Enregistrer le retour d'un livre |
| 4 | Gérer les utilisateurs | Créer et modifier les comptes |

### Schéma de flux (description textuelle)

```
LECTEUR ──► [2 Gérer les emprunts] ──► F_EMPRUNT
BIBLIOTHECAIRE ──► [1 Gérer les livres] ──► F_LIVRE
BIBLIOTHECAIRE ──► [3 Gérer les retours] ──► F_EMPRUNT
ADMINISTRATEUR ──► [4 Gérer les utilisateurs] ──► F_UTILISATEUR

F_LIVRE ──► [2 Gérer les emprunts] (vérification disponibilité)
F_UTILISATEUR ──► [2 Gérer les emprunts] (vérification droits)
```

---

## 5. Découpage (décomposition)

Chaque processus de haut niveau peut être décomposé en sous-processus (niveau 1, niveau 2, etc.).

### Exemple : Décomposition de "2 Gérer les emprunts"

| N° | Sous-processus | Description |
|----|----------------|-------------|
| 2.1 | Vérifier disponibilité livre | Consulter F_LIVRE pour savoir si le livre est disponible |
| 2.2 | Vérifier droits lecteur | Consulter F_UTILISATEUR pour savoir si le lecteur peut emprunter |
| 2.3 | Enregistrer l'emprunt | Écrire dans F_EMPRUNT |
| 2.4 | Confirmer au lecteur | Retourner un message de confirmation |

---

## 6. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour construire le MCT de la bibliothèque.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez un système de commande en ligne avec MCT.

---