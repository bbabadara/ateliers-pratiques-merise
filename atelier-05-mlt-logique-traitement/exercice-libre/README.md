# Exercice libre — MLT de commande en ligne

## Énoncé

Rédigez, sans squelette fourni, le MLT d'un processus de **commande en ligne** sur un site e-commerce.

## Processus suggéré : PasserCommande

**Entrées** : idClient, listeProduits (avec quantités), adresseLivraison, modePaiement  
**Sorties** : numéro de commande, confirmation ou message d'erreur  
**Fichiers** : F_CLIENT, F_PRODUIT, F_COMMANDE, F_LIGNE_COMMANDE, F_PAIEMENT

## Règles métier suggérées

- Le client doit exister.
- Chaque produit doit exister et avoir un stock suffisant.
- Le paiement doit être validé.
- La commande est créée avec le statut "En attente".
- Le stock de chaque produit est diminué.

## Contraintes

- Aucun fichier n'est fourni.
- Utilisez les structures : SI, TANT QUE/POUR, affectation, lecture/écriture fichiers.
- Une instruction par ligne, avec indentation.
- Nommez clairement vos variables.

## Livrable attendu

Un pseudo-code complet et lisible.

Bonne chance !