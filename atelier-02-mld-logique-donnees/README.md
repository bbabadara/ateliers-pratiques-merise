# Atelier 02 — MLD : Modèle Logique de Données

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but du MLD (Modèle Logique de Données) ;
2. Transformer un MCD en MLD (méthode de conversion) ;
3. Créer des **tables**, des **clés primaires** et des **clés étrangères** ;
4. Traduire les cardinalités en colonnes et tables de liaison ;
5. Appliquer les premières règles de **normalisation**.

---

## 1. Qu'est-ce qu'un MLD ?

Le **MLD** (Modèle Logique de Données) est la traduction informatique du MCD. Il organise les données en **tables** (relations), avec des colonnes, des clés primaires et des clés étrangères.

Il répond à la question : **« Comment organiser les données en tables pour une base de données relationnelle ? »**

---

## 2. Méthode de transformation MCD → MLD

### Règle 1 : Une entité devient une table

Chaque entité du MCD devient une table. Ses attributs deviennent des colonnes. Son identifiant devient la **clé primaire (PK)**.

```
MCD: UTILISATEUR(idUtilisateur, nom, prenom, email, role)
MLD: UTILISATEUR(idUtilisateur PK, nom, prenom, email, role)
```

### Règle 2 : Une association 1,N devient une clé étrangère

Dans une association 1,N, on ajoute la clé primaire de l'entité du côté "1" comme **clé étrangère (FK)** dans la table de l'entité du côté "N".

```
UTILISATEUR 1,N ---- EMPRUNTER ---- 0,N LIVRE
```
devient
```
LIVRE(isbn PK, titre, auteur, ..., idUtilisateur FK)
```

### Règle 3 : Une association N,N devient une table de liaison

Une association N,N nécessite une **table intermédiaire** contenant les clés primaires des deux entités, ainsi que les attributs propres de l'association.

```
A 0,N ---- assoc ---- 0,N B
```
devient
```
assoc(idA FK, idB FK, attributs_de_l_association, PK(idA, idB))
```

### Règle 4 : Une association 1,1

On peut fusionner les deux tables ou mettre une clé étrangère dans l'une des deux.

---

## 3. Exemple : MLD de la bibliothèque

### Tables

| Table | Colonnes | Clé primaire | Clés étrangères |
|-------|----------|--------------|-----------------|
| UTILISATEUR | idUtilisateur, nom, prenom, email, role | idUtilisateur | — |
| LIVRE | isbn, titre, auteur, idCategorie, quantite | isbn | idCategorie → CATEGORIE |
| CATEGORIE | idCategorie, libelle, description | idCategorie | — |
| EMPRUNT | idEmprunt, dateEmprunt, dateRetourPrevu, dateRetourEffective, idUtilisateur, isbn | idEmprunt | idUtilisateur → UTILISATEUR, isbn → LIVRE |

### Représentation MLD

```
UTILISATEUR(idUtilisateur*, nom, prenom, email, role)
LIVRE(isbn*, titre, auteur, idCategorie#, quantite)
CATEGORIE(idCategorie*, libelle, description)
EMPRUNT(idEmprunt*, dateEmprunt, dateRetourPrevu, dateRetourEffective, idUtilisateur#, isbn#)

* = Clé primaire
# = Clé étrangère
```

### Schéma de relations

```
CATEGORIE 1 ----< contient >---- N LIVRE
UTILISATEUR 1 ----< emprunte >---- N LIVRE (via EMPRUNT)
```

---

## 4. Normalisation (1NF, 2NF, 3NF)

| Forme normale | Règle |
|---------------|-------|
| **1NF** | Chaque cellule contient une valeur atomique (pas de listes, pas de répétitions) |
| **2NF** | 1NF + pas de dépendance partielle (tout attribut non-clé dépend de toute la clé primaire) |
| **3NF** | 2NF + pas de dépendance transitive (un attribut non-clé ne dépend pas d'un autre attribut non-clé) |

> Objectif : viser au moins la 3NF pour éviter les redondances et anomalies de mise à jour.

---

## 5. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour transformer le MCD de la bibliothèque en MLD.

### Exercice libre

Voir le dossier `exercice-libre/`. Transformez le MCD de location de voitures en MLD.

---