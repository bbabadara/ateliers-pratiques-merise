# Exercice guidé — MLT des processus d'emprunt et de retour

## Énoncé

Rédigez le MLT (pseudo-code) de deux processus de la bibliothèque :

1. **Emprunter un livre** (détail du processus 2.3 du MCT)
2. **Retourner un livre** (processus de retour)

## Processus 1 : Emprunter un livre

**Entrées** : idUtilisateur, isbn, dateEmprunt  
**Sorties** : message de confirmation ou d'erreur  
**Fichiers** : F_UTILISATEUR, F_LIVRE, F_EMPRUNT

### Règles métier
- L'utilisateur doit exister.
- Un lecteur ne peut pas avoir plus de 3 emprunts en cours.
- Le livre doit exister et avoir une quantité > 0.
- Le livre ne doit pas déjà être emprunté par ce lecteur (pas de doublon simultané).
- Lors de l'emprunt, la quantité du livre diminue de 1.

### Squelette à compléter

```
PROCESSUS EmprunterLivre(idUtilisateur, isbn, dateEmprunt)
    
    // TODO : Récupérer utilisateur depuis F_UTILISATEUR
    // TODO : Récupérer livre depuis F_LIVRE
    
    // TODO : Vérifier que l'utilisateur existe
    
    // TODO : Si lecteur, compter les emprunts en cours et vérifier < 3
    
    // TODO : Vérifier que le livre existe et est disponible (quantite > 0)
    
    // TODO : Vérifier qu'il n'y a pas déjà un emprunt en cours pour ce couple (utilisateur, livre)
    
    // TODO : Créer l'enregistrement d'emprunt (idEmprunt, dateEmprunt, dateRetourPrevu = +14 jours)
    // TODO : Écrire dans F_EMPRUNT
    // TODO : Diminuer livre.quantite de 1 et mettre à jour F_LIVRE
    
    // TODO : Renvoyer confirmation
    
FIN PROCESSUS
```

## Processus 2 : Retourner un livre

**Entrées** : idEmprunt  
**Sorties** : message de confirmation ou d'erreur  
**Fichiers** : F_EMPRUNT, F_LIVRE

### Règles métier
- L'emprunt doit exister et être en cours (dateRetourEffective = NULL).
- Lors du retour, dateRetourEffective ← date du jour.
- La quantité du livre augmente de 1.

### Squelette à compléter

```
PROCESSUS RetournerLivre(idEmprunt)
    
    // TODO : Récupérer l'emprunt depuis F_EMPRUNT
    
    // TODO : Vérifier que l'emprunt existe et est en cours
    
    // TODO : Mettre dateRetourEffective ← date du jour
    // TODO : Mettre à jour F_EMPRUNT
    
    // TODO : Récupérer le livre et augmenter sa quantite de 1
    // TODO : Mettre à jour F_LIVRE
    
    // TODO : Renvoyer confirmation
    
FIN PROCESSUS
```

## Livrable attendu

Un fichier texte contenant les deux pseudo-codes complets.

---