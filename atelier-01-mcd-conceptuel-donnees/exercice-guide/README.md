# Exercice guidé — MCD de la bibliothèque

## Énoncé

Construisez le MCD (Modèle Conceptuel de Données) de la bibliothèque numérique.

## Entités à créer

| Entité | Attributs | Identifiant |
|--------|-----------|-------------|
| UTILISATEUR | idUtilisateur, nom, prenom, email, role | idUtilisateur |
| LIVRE | isbn, titre, auteur, categorie, quantite | isbn |
| CATEGORIE | idCategorie, libelle, description | idCategorie |
| EMPRUNT | idEmprunt, dateEmprunt, dateRetourPrevu, dateRetourEffective | idEmprunt |

## Associations à créer

| Association | Entité 1 | Card. 1 | Entité 2 | Card. 2 |
|-------------|----------|---------|----------|---------|
| EMPRUNTER | UTILISATEUR | 1,N | LIVRE | 0,N |
| APPARTENIR | LIVRE | 1,N | CATEGORIE | 0,1 |

## Règles métier à respecter

- Un utilisateur peut emprunter 0, 1 ou plusieurs livres.
- Un livre peut être emprunté par 0, 1 ou plusieurs utilisateurs (dans le temps).
- Un livre appartient à 0 ou 1 catégorie.
- Une catégorie peut contenir 1 ou plusieurs livres.

## Étapes dans Draw.io (ou équivalent)

1. Créez un nouveau diagramme.
2. Ajoutez les 4 entités avec leurs attributs.
3. Soulignez les identifiants.
4. Ajoutez les 2 associations (losanges).
5. Reliez les entités aux associations avec des lignes.
6. Indiquez les cardinalités de chaque côté.
7. Nommez chaque association.

## Livrable attendu

Un schéma MCD (image PNG, SVG, ou fichier Draw.io) contenant :
- 4 entités avec attributs et identifiants
- 2 associations avec cardinalités correctes

---