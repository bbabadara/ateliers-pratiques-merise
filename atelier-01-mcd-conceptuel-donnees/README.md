# Atelier 01 — MCD : Modèle Conceptuel de Données

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but du MCD (Modèle Conceptuel de Données) ;
2. Identifier les **entités** et les **associations** d'un système ;
3. Définir les **cardinalités** (min/max) ;
4. Définir les **identifiants** des entités ;
5. Dessiner un MCD pour le projet Bibliothèque.

---

## 1. Qu'est-ce qu'un MCD ?

Le **MCD** (Modèle Conceptuel de Données) est un schéma qui décrit la structure des données d'un système, indépendamment de toute technologie (pas de tables SQL, pas de langage de programmation).

Il répond à la question : **« Quelles données manipulons-nous et comment sont-elles liées ? »**

---

## 2. Les éléments du MCD

| Élément | Symbole | Signification |
|---------|---------|---------------|
| **Entité** | 🟦 Rectangle | Objet du monde réel dont on veut garder des informations |
| **Association** | 🔶 Losange | Lien entre deux ou plusieurs entités |
| **Cardinalité** | Nombres (min, max) | Nombre minimum et maximum d'occurrences |
| **Identifiant** | Souligné | Attribut qui identifie de façon unique une entité |
| **Exclusivité** | Arc en cercle | Une occurrence ne peut appartenir qu'à une seule branche |

---

## 3. Les entités

Une entité est une classe d'objets du monde réel. Elle possède des **attributs** (propriétés) et un **identifiant**.

### Exemple : Utilisateur

```
┌─────────────┐
│ UTILISATEUR │
├─────────────┤
│ idUtilisateur │ (identifiant)
│ nom          │
│ prenom       │
│ email        │
│ role         │
└─────────────┘
```

### Exemple : Livre

```
┌────────┐
│ LIVRE  │
├────────┤
│ isbn     │ (identifiant)
│ titre    │
│ auteur   │
│ categorie│
│ quantite │
└────────┘
```

---

## 4. Les associations

Une association relie des entités. Elle a un nom (généralement un verbe) et des cardinalités de chaque côté.

### Syntaxe des cardinalités

```
min, min  --  max, max
```

| Cardinalité | Signification |
|-------------|---------------|
| 0,1 | Zéro ou une (optionnel, unique) |
| 1,1 | Une et une seule (obligatoire, unique) |
| 0,N | Zéro ou plusieurs (optionnel, multiple) |
| 1,N | Une ou plusieurs (obligatoire, multiple) |

### Exemple : Emprunter

Un Utilisateur peut emprunter plusieurs Livres. Un Livre peut être emprunté par plusieurs Utilisateurs (dans le temps).

```
UTILISATEUR 1,N ----<emprunter>---- 0,N LIVRE
             (emprunte)              (est emprunté par)
```

---

## 5. Exemple complet : MCD de la bibliothèque

```
┌─────────────┐           ┌─────────────┐           ┌──────────┐
│ UTILISATEUR │           │ EMPRUNT     │           │ LIVRE    │
├─────────────┤           ├─────────────┤           ├──────────┤
│ idUtilisateur││ idEmprunt   ││ isbn        ││
│ nom         ││ dateEmprunt   ││ titre       ││
│ prenom      ││ dateRetour    ││ auteur      ││
│ email       ││ dateRetourPrevu││ categorie   ││
│ role        ││               ││ quantite    ││
└──────┬──────┘           └──────┬──────┘           └────┬─────┘
       │                          │                        │
       │ 1,N                      │ 0,N                    │ 1,N
       │                          │                        │
       ▼                          ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                           EMPRUNTER                             │
│  (association entre UTILISATEUR et LIVRE via EMPRUNT)           │
└─────────────────────────────────────────────────────────────────┘
```

### Associations détaillées

| Association | Entité 1 | Card. 1 | Entité 2 | Card. 2 | Signification |
|-------------|----------|---------|----------|---------|---------------|
| emprunter | Utilisateur | 1,N | Livre | 0,N | Un utilisateur emprunte plusieurs livres |
| appartenir | Livre | 1,N | Categorie | 0,1 | Un livre appartient à une catégorie (optionnelle) |

---

## 6. Règles de dessin

- Les entités sont en **rectangles** avec le nom en majuscules.
- Les associations sont en **losanges** avec le nom en minuscules.
- Les cardinalités s'écrivent de chaque côté de la ligne : `min,min -- max,max`.
- L'identifiant est **souligné**.
- On ne met pas de méthodes dans un MCD (seules les données).

---

## 7. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour construire le MCD de la bibliothèque.

### Exercice libre

Voir le dossier `exercice-libre/`. Modélisez un système de location de voitures avec MCD.

---