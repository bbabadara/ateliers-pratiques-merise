# 🏃 Projet Second — Gestion de club sportif (MERISE)

Ce projet est une application de gestion de club sportif, indépendante du projet bibliothèque. Elle met en pratique la modélisation MERISE (MCD, MLD, MPD, MCT, MLT, MOT).

## Fonctionnalités attendues

| Domaine | Entités | Fonctionnalités |
|---------|---------|-----------------|
| **Adhérents** | Adherent, Type adhésion, Paiement | Gérer les adhérents, suivre les cotisations |
| **Cours** | Cours, Créneau, Salle | Gérer le planning des cours, réserver un créneau |
| **Entraîneurs** | Entraineur, Spécialité | Gérer les entraîneurs, leurs spécialités |
| **Inscriptions** | Inscription, Adherent, Cours | Inscrire un adhérent à un cours, suivre les présences |

## Rôles et permissions

| Rôle | Peut s'inscrire à un cours | Peut gérer les cours | Peut gérer les adhérents | Peut voir les stats |
|------|--------------------------|---------------------|------------------------|---------------------|
| Adhérent | ✅ | ❌ | ❌ | ❌ (uniquement les siennes) |
| Entraîneur | ✅ | ✅ (ses cours) | ❌ | ✅ (partielles) |
| Admin | ✅ | ✅ | ✅ | ✅ (complètes) |

## Règles métier

- Un cours ne peut pas dépasser sa capacité maximale.
- Un adhérent ne peut pas s'inscrire à deux cours simultanés.
- Une inscription nécessite le paiement de la cotisation associée.
- Un adhérent peut annuler son inscription jusqu'à 24h avant le cours.

## Modèles MERISE à réaliser

| Modèle | Contenu |
|--------|---------|
| **MCD** | Entités (Adhérent, Cours, Entraîneur, Inscription, Paiement), Associations, Cardinalités, Identifiants |
| **MLD** | Tables, Clés primaires, Clés étrangères, Tables de liaison (pour les associations N,N) |
| **MPD** | Types SQL, Contraintes (NOT NULL, UNIQUE, CHECK, DEFAULT), Index, Code DDL |
| **MCT** | Processus (S'inscrire à un cours, Gérer un cours, Gérer un adhérent, Gérer les paiements), Flux de données, Entités externes, Fichiers |
| **MLT** | Algorithmes (Vérifier disponibilité cours, Calculer cotisation, Générer reçu), Pseudo-code |
| **MOT** | Acteurs (Adhérent, Entraîneur, Admin), Rôles, Organigramme, Matrice des tâches, Procédures opératoires |

## Architecture attendue

```
club-sportif/
├── documentation/
│   ├── merise/
│   │   ├── mcd.drawio
│   │   ├── mld.drawio
│   │   ├── mpd.drawio
│   │   ├── mct.drawio
│   │   ├── mlt.drawio
│   │   └── mot.drawio
│   └── exports/
│       ├── *.png
│       └── *.svg
```

## Exercices associés

Cet exercice peut être réalisé en parallèle des ateliers 00 à 06 du cours MERISE. Chaque atelier peut être appliqué à ce projet au lieu (ou en complément) du projet bibliothèque.

---

*Ce projet est un exercice d'application indépendant. Il n'est pas lié au projet bibliothèque du cours principal.*