# Exercice guidé — MPD de la bibliothèque (SQL)

## Énoncé

Écrivez le code SQL DDL (`CREATE TABLE`) pour créer la base de données de la bibliothèque, à partir du MLD de l'atelier 02.

## Contraintes à respecter

| Table | Contraintes spécifiques |
|-------|------------------------|
| UTILISATEUR | email UNIQUE, role DEFAULT 'LECTEUR' |
| LIVRE | quantite CHECK >= 0, isbn en PRIMARY KEY |
| EMPRUNT | dateRetourEffective peut être NULL (pas encore retourné) |
| Toutes | Clés primaires avec AUTO_INCREMENT (sauf isbn) |

## Squelette à compléter

```sql
-- Création de la base de données
CREATE DATABASE bibliotheque;
USE bibliotheque;

-- Table CATEGORIE
CREATE TABLE CATEGORIE (
    -- TODO : idCategorie INT PRIMARY KEY AUTO_INCREMENT,
    -- TODO : libelle VARCHAR(50) NOT NULL,
    -- TODO : description TEXT
);

-- Table UTILISATEUR
CREATE TABLE UTILISATEUR (
    -- TODO : idUtilisateur, nom, prenom, email (UNIQUE), role (DEFAULT 'LECTEUR')
);

-- Table LIVRE
CREATE TABLE LIVRE (
    -- TODO : isbn PRIMARY KEY, titre, auteur, idCategorie, quantite (CHECK >= 0)
    -- TODO : FOREIGN KEY (idCategorie) REFERENCES CATEGORIE(idCategorie)
);

-- Table EMPRUNT
CREATE TABLE EMPRUNT (
    -- TODO : idEmprunt, dates, idUtilisateur, isbn
    -- TODO : FOREIGN KEY (idUtilisateur) REFERENCES UTILISATEUR(idUtilisateur)
    -- TODO : FOREIGN KEY (isbn) REFERENCES LIVRE(isbn)
);

-- Index
-- TODO : CREATE INDEX sur idUtilisateur et isbn dans EMPRUNT
-- TODO : CREATE INDEX sur idCategorie dans LIVRE
```

## Livrable attendu

Un fichier `bibliotheque.sql` contenant tout le code `CREATE TABLE` et les index.

---