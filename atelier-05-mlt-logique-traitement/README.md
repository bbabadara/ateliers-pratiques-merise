# Atelier 05 — MLT : Modèle Logique de Traitement

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre le but du MLT (Modèle Logique de Traitement) ;
2. Décrire un processus par un **algorithme** structuré ;
3. Utiliser les structures de base : séquence, alternative (Si), répétition (Tant que / Pour), choix multiple (Cas) ;
4. Écrire un **pseudo-code** clair et lisible ;
5. Détailler un processus du MCT.

---

## 1. Qu'est-ce qu'un MLT ?

Le **MLT** (Modèle Logique de Traitement) détaille le fonctionnement interne de chaque processus identifié dans le MCT. Il transforme une boîte noire (processus) en une suite d'instructions précises.

Il répond à la question : **« Comment ce processus transforme-t-il ses données d'entrée en données de sortie ? »**

---

## 2. Structures de base

| Structure | Symbole / Mot-clé | Description |
|-----------|-------------------|-------------|
| **Séquence** | Instruction 1 → Instruction 2 → Instruction 3 | Les étapes s'exécutent les unes après les autres |
| **Alternative** | SI condition ALORS ... SINON ... FINSI | Choix entre deux chemins selon une condition |
| **Répétition** | TANT QUE condition FAIRE ... FIN TANT QUE | Répète tant que la condition est vraie |
| **Répétition bornée** | POUR i DE 1 À N FAIRE ... FIN POUR | Répète un nombre déterminé de fois |
| **Choix multiple** | CAS variable DE v1 : ... v2 : ... FIN CAS | Choix parmi plusieurs valeurs possibles |

---

## 3. Règles d'écriture du pseudo-code

- Utilisez des noms de variables explicites (en français ou en anglais, mais cohérent).
- Une instruction par ligne.
- Indentez les blocs (SI, TANT QUE, POUR, CAS).
- Utilisez des opérateurs logiques : ET, OU, NON, =, <>, <, >, <=, >=.
- Affectation : `variable ← valeur` ou `variable := valeur`.

---

## 4. Exemple : Processus "Emprunter un livre"

### Contexte (processus 2.3 du MCT)

**Entrées** : idUtilisateur, isbn, dateEmprunt  
**Sorties** : confirmation ou message d'erreur  
**Fichiers utilisés** : F_UTILISATEUR, F_LIVRE, F_EMPRUNT

### Pseudo-code

```
PROCESSUS EmprunterLivre(idUtilisateur, isbn, dateEmprunt)
    
    // Récupérer les données
    utilisateur ← LIRE F_UTILISATEUR OÙ idUtilisateur = idUtilisateur
    livre ← LIRE F_LIVRE OÙ isbn = isbn
    
    // Vérifier que l'utilisateur existe
    SI utilisateur = NON TROUVÉ ALORS
        RENVOYER "Utilisateur introuvable"
        FIN
    FINSI
    
    // Vérifier le rôle
    SI utilisateur.role = "LECTEUR" ALORS
        // Compter les emprunts en cours
        nbEmprunts ← COMPTER F_EMPRUNT OÙ idUtilisateur = idUtilisateur ET dateRetourEffective = NULL
        
        SI nbEmprunts >= 3 ALORS
            RENVOYER "Limite de 3 emprunts atteinte"
            FIN
        FINSI
    FINSI
    
    // Vérifier la disponibilité du livre
    SI livre = NON TROUVÉ ALORS
        RENVOYER "Livre introuvable"
        FINSI
    
    SI livre.quantite = 0 ALORS
        RENVOYER "Livre indisponible"
        FINSI
    
    // Vérifier qu'il n'est pas déjà emprunté par ce lecteur
    SI EXISTE F_EMPRUNT OÙ idUtilisateur = idUtilisateur ET isbn = isbn ET dateRetourEffective = NULL ALORS
        RENVOYER "Déjà emprunté par ce lecteur"
        FIN
    FINSI
    
    // Enregistrer l'emprunt
    nouvelEmprunt ← {
        idEmprunt ← GÉNÉRER_ID(),
        idUtilisateur ← idUtilisateur,
        isbn ← isbn,
        dateEmprunt ← dateEmprunt,
        dateRetourPrevu ← dateEmprunt + 14 jours,
        dateRetourEffective ← NULL
    }
    
    ÉCRIRE F_EMPRUNT AVEC nouvelEmprunt
    
    // Mettre à jour la quantité disponible
    livre.quantite ← livre.quantite - 1
    MET À JOUR F_LIVRE AVEC livre
    
    RENVOYER "Emprunt enregistré avec succès"
    
FIN PROCESSUS
```

---

## 5. Exemple : Structure alternative et répétition

### Alternative simple

```
SI age >= 18 ALORS
    message ← "Accès autorisé"
SINON
    message ← "Accès refusé"
FINSI
```

### Répétition avec compteur

```
total ← 0
POUR i DE 1 À nbLivres FAIRE
    total ← total + livre[i].prix
FIN POUR
RENVOYER total
```

### Répétition avec condition

```
TANT QUE fichierNonLu FAIRE
    ligne ← LIRE_LIGNE(fichier)
    TRAITER(ligne)
FIN TANT QUE
```

---

## 6. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour rédiger le MLT du processus "Emprunter un livre" et "Retourner un livre".

### Exercice libre

Voir le dossier `exercice-libre/`. Rédigez le MLT d'un processus de commande en ligne.

---