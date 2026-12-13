# Atelier 03 — MPD : Modèle Physique de Données

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but du MPD (Modèle Physique de Données) ;
2. Choisir les **types SQL** appropriés pour chaque colonne ;
3. Définir les **contraintes** (NOT NULL, UNIQUE, CHECK, DEFAULT) ;
4. Créer des **index** pour optimiser les recherches ;
5. Générer le code SQL DDL (CREATE TABLE) à partir du MLD.

---

## 1. Qu'est-ce qu'un MPD ?

Le **MPD** (Modèle Physique de Données) est l'implémentation concrète du MLD dans un SGBD spécifique (MySQL, PostgreSQL, SQL Server, Oracle...).

Il répond à la question : **« Comment stocker concrètement les données dans la base de données ? »**

---

## 2. Types SQL courants

| Type SQL | Utilisation | Exemple |
|----------|-------------|---------|
| `INTEGER` / `INT` | Nombres entiers | id, âge, quantité |
| `DECIMAL(p,s)` / `NUMERIC` | Nombres décimaux précis | prix, montant |
| `VARCHAR(n)` | Chaîne de caractères variable | nom, email, titre |
| `CHAR(n)` | Chaîne de caractères fixe | code postal, code pays |
| `TEXT` | Long texte | description, commentaire |
| `DATE` | Date (AAAA-MM-JJ) | date de naissance, date d'emprunt |
| `DATETIME` / `TIMESTAMP` | Date et heure | date de création, heure de connexion |
| `BOOLEAN` | Vrai/Faux | disponible, actif |

---

## 3. Contraintes d'intégrité

| Contrainte | Rôle | Exemple |
|------------|------|---------|
| `PRIMARY KEY` | Identifie de façon unique chaque ligne | `idUtilisateur INT PRIMARY KEY` |
| `FOREIGN KEY` | Lie deux tables | `idCategorie INT REFERENCES CATEGORIE(idCategorie)` |
| `NOT NULL` | Interdit les valeurs vides | `email VARCHAR(100) NOT NULL` |
| `UNIQUE` | Valeur unique dans la colonne | `email VARCHAR(100) UNIQUE` |
| `CHECK` | Condition sur les valeurs | `quantite INT CHECK (quantite >= 0)` |
| `DEFAULT` | Valeur par défaut | `role VARCHAR(20) DEFAULT 'LECTEUR'` |

---

## 4. Index

Un **index** accélère les recherches sur une colonne, au prix d'un peu d'espace disque et d'un ralentissement des écritures.

```sql
CREATE INDEX idx_livre_titre ON LIVRE(titre);
CREATE INDEX idx_emprunt_utilisateur ON EMPRUNT(idUtilisateur);
```

On crée généralement un index sur :
- Les colonnes de jointure (clés étrangères) ;
- Les colonnes fréquemment recherchées (nom, email, titre).

---

## 5. Exemple : MPD de la bibliothèque (MySQL)

```sql
CREATE TABLE CATEGORIE (
    idCategorie INT PRIMARY KEY AUTO_INCREMENT,
    libelle VARCHAR(50) NOT NULL,
    description TEXT
);

CREATE TABLE UTILISATEUR (
    idUtilisateur INT PRIMARY KEY AUTO_INCREMENT,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    role VARCHAR(20) DEFAULT 'LECTEUR'
);

CREATE TABLE LIVRE (
    isbn VARCHAR(20) PRIMARY KEY,
    titre VARCHAR(100) NOT NULL,
    auteur VARCHAR(100) NOT NULL,
    idCategorie INT,
    quantite INT CHECK (quantite >= 0),
    FOREIGN KEY (idCategorie) REFERENCES CATEGORIE(idCategorie)
);

CREATE TABLE EMPRUNT (
    idEmprunt INT PRIMARY KEY AUTO_INCREMENT,
    dateEmprunt DATE NOT NULL,
    dateRetourPrevu DATE NOT NULL,
    dateRetourEffective DATE,
    idUtilisateur INT NOT NULL,
    isbn VARCHAR(20) NOT NULL,
    FOREIGN KEY (idUtilisateur) REFERENCES UTILISATEUR(idUtilisateur),
    FOREIGN KEY (isbn) REFERENCES LIVRE(isbn)
);

-- Index pour optimiser les recherches
CREATE INDEX idx_emprunt_utilisateur ON EMPRUNT(idUtilisateur);
CREATE INDEX idx_emprunt_livre ON EMPRUNT(isbn);
CREATE INDEX idx_livre_categorie ON LIVRE(idCategorie);
```

---

## 6. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour écrire le code SQL du MPD de la bibliothèque.

### Exercice libre

Voir le dossier `exercice-libre/`. Écrivez le code SQL du MPD de location de voitures.

---