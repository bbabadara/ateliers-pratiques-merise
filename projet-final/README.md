# 🏛️ Projet final — Bibliothèque numérique (MERISE complet)

Ce projet final consiste à modéliser complètement l'application de **gestion de bibliothèque numérique** avec **tous les modèles MERISE** appriss au cours des 7 ateliers.

## Objectif

Produire une conception MERISE complète et cohérente, du besoin métier à l'implémentation physique, en passant par les traitements et l'organisation.

## Modèles à inclure

| # | Modèle | Niveau | Contenu |
|---|--------|--------|---------|
| 1 | **MCD** | Conceptuel Données | Entités, associations, cardinalités, identifiants |
| 2 | **MLD** | Logique Données | Tables, clés primaires, clés étrangères |
| 3 | **MPD** | Physique Données | Types SQL, contraintes, index, code DDL |
| 4 | **MCT** | Conceptuel Traitement | Processus, flux de données, entités externes, fichiers |
| 5 | **MLT** | Logique Traitement | Algorithmes, pseudo-code des processus clés |
| 6 | **MOT** | Organisationnel | Acteurs, rôles, organigramme, répartition des tâches, procédures |

## Cohérence attendue

Les éléments doivent être cohérents d'un modèle à l'autre :

- Les **entités du MCD** se retrouvent dans les **tables du MLD**.
- Les **tables du MLD** utilisent les **types et contraintes du MPD**.
- Les **processus du MCT** manipulent les **données des fichiers** (qui correspondent aux tables du MLD).
- Les **algorithmes du MLT** détaillent les **processus du MCT**.
- Les **acteurs du MOT** exécutent les **processus du MCT**.
- Les **règles métier** (max 3 emprunts, livre indisponible, etc.) apparaissent dans le MCD, le MLT et le MOT.

## Livrable attendu

- Un ou plusieurs fichiers de schémas (Draw.io, PNG, SVG, PDF, ou fichiers .sql pour le MPD)
- Un document récapitulatif (`README.md` ou PDF) présentant chaque modèle et justifiant les choix de conception

## Étapes suggérées

1. Reprenez vos exercices guidés des ateliers 00 à 06.
2. Vérifiez la cohérence entre tous les modèles.
3. Complétez les éventuelles incohérences.
4. Rédigez un document de présentation expliquant votre architecture MERISE.
5. Exportez chaque schéma en image.

## Règles métier à respecter (fil rouge Bibliothèque)

| Règle | Modèle concerné |
|-------|-----------------|
| Un lecteur ne peut pas emprunter plus de 3 livres simultanément | MCD (cardinalité), MLT (vérification), MOT (procédure) |
| Un livre indisponible ne peut pas être emprunté | MCD (attribut quantite), MLT (vérification), MPD (CHECK) |
| Lors d'un retour, le livre redevient disponible | MLT (mise à jour quantite), MPD (contrainte) |
| Seul un administrateur peut gérer les utilisateurs | MOT (matrice), MPD (contrainte sur role) |

---