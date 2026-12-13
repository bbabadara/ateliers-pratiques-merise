# Exercice guidé — MLD de la bibliothèque

## Énoncé

Transformez le MCD de la bibliothèque (atelier 01) en MLD.

## Tables à créer

| Table | Colonnes | Clé primaire | Clés étrangères |
|-------|----------|--------------|-----------------|
| UTILISATEUR | idUtilisateur, nom, prenom, email, role | idUtilisateur | — |
| LIVRE | isbn, titre, auteur, idCategorie, quantite | isbn | idCategorie → CATEGORIE |
| CATEGORIE | idCategorie, libelle, description | idCategorie | — |
| EMPRUNT | idEmprunt, dateEmprunt, dateRetourPrevu, dateRetourEffective, idUtilisateur, isbn | idEmprunt | idUtilisateur → UTILISATEUR, isbn → LIVRE |

## Étapes

1. Listez toutes les entités du MCD → une table par entité.
2. Pour chaque entité, listez les attributs → une colonne par attribut.
3. Identifiez la clé primaire de chaque table.
4. Pour l'association EMPRUNTER (1,N entre Utilisateur et Livre), ajoutez la FK appropriée.
5. Pour l'association APPARTENIR (1,N entre Categorie et Livre), ajoutez la FK dans LIVRE.
6. Vérifiez que chaque table est au moins en 1NF.

## Représentation attendue

```sql
-- Exemple de syntaxe (optionnel, pour vous aider à visualiser)
UTILISATEUR(idUtilisateur PK, nom, prenom, email, role)
LIVRE(isbn PK, titre, auteur, idCategorie FK, quantite)
CATEGORIE(idCategorie PK, libelle, description)
EMPRUNT(idEmprunt PK, dateEmprunt, dateRetourPrevu, dateRetourEffective, idUtilisateur FK, isbn FK)
```

## Livrable attendu

Un schéma MLD (texte, dessin, ou fichier Draw.io) contenant les 4 tables avec colonnes, PK et FK.

---