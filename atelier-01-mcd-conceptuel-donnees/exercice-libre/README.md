# Exercice libre — MCD de location de voitures

## Énoncé

Concevez, sans squelette fourni, un MCD pour un **système de location de voitures**.

## Entités suggérées

- CLIENT (idClient, nom, prenom, permis, telephone)
- VOITURE (immatriculation, marque, modele, annee, disponible)
- AGENCE (idAgence, ville, adresse)
- LOCATION (idLocation, dateDebut, dateFin, kmDepart, kmRetour)

## Associations suggérées

- LOUER : CLIENT ↔ VOITURE
- GERE : AGENCE ↔ VOITURE
- EFFECTUER : CLIENT ↔ LOCATION
- CONCERNE : VOITURE ↔ LOCATION

## Contraintes

- Aucun fichier n'est fourni.
- Respectez les règles de dessin MERISE (entités en rectangle, associations en losange, cardinalités, identifiants soulignés).
- Ajoutez au moins 3 entités et 2 associations.
- Exportez le schéma en image (PNG, SVG ou JPG).

## Livrable attendu

Un schéma MCD complet et cohérent.

Bonne chance !