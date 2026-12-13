# Exercice guidé — MCT de la bibliothèque

## Énoncé

Construisez le MCT (Modèle Conceptuel de Traitement) de la bibliothèque numérique.

## Entités externes

| Entité | Rôle |
|--------|------|
| Lecteur | Emprunte et retourne des livres |
| Bibliothécaire | Gère les livres, les emprunts et les retours |
| Administrateur | Gère les utilisateurs et les rôles |

## Fichiers (banques de données)

| Fichier | Contenu |
|---------|---------|
| F_UTILISATEUR | Données des utilisateurs (id, nom, email, role...) |
| F_LIVRE | Données des livres (isbn, titre, auteur, quantite...) |
| F_EMPRUNT | Données des emprunts (id, dates, utilisateur, livre...) |

## Processus de haut niveau à créer

| N° | Nom | Description |
|----|-----|-------------|
| 1 | Gérer les livres | Ajouter, modifier, supprimer, consulter les livres |
| 2 | Gérer les emprunts | Vérifier disponibilité, enregistrer l'emprunt |
| 3 | Gérer les retours | Enregistrer le retour, mettre à jour la disponibilité |
| 4 | Gérer les utilisateurs | Créer, modifier, supprimer les comptes |

## Flux de données à identifier

Au moins 6 flux, par exemple :
- "Demande d'emprunt" (Lecteur → Processus 2)
- "Vérification disponibilité" (Processus 2 → F_LIVRE)
- "Confirmation d'emprunt" (Processus 2 → Lecteur)
- etc.

## Étapes dans Draw.io

1. Créez un nouveau diagramme.
2. Ajoutez les entités externes (rectangles double bordure).
3. Ajoutez les fichiers (rectangles avec ouverture).
4. Ajoutez les 4 processus (cercles ou rectangles arrondis, numérotés).
5. Reliez avec des flèches nommées (flux de données).
6. Vérifiez que chaque processus a au moins une entrée et une sortie.

## Livrable attendu

Un schéma MCT (image ou fichier Draw.io) contenant :
- 3 entités externes
- 3 fichiers
- 4 processus numérotés
- Au moins 6 flux de données nommés

---