# Atelier 00 — Introduction à MERISE

## Objectifs

À la fin de cet atelier, vous serez capable de :

1. Comprendre ce qu'est MERISE (Méthode d'Étude et de Réalisation Informatique pour les Systèmes d'Entreprise) ;
2. Identifier les différents niveaux d'abstraction (conceptuel, logique, physique) ;
3. Différencier le Modèle de Données et le Modèle de Traitement ;
4. Comprendre l'intérêt de modéliser avant de coder ;
5. Présenter le projet fil rouge : la bibliothèque numérique.

---

## 1. Qu'est-ce que MERISE ?

MERISE est une **méthode de conception de systèmes d'information** créée dans les années 1970 en France. Elle permet d'analyser, de concevoir et de gérer un projet informatique de manière structurée.

### Les grands principes

- Séparer les **données** du **traitement** ;
- Progresser du **général vers le détaillé** (niveaux d'abstraction) ;
- Impliquer les utilisateurs métiers dans la conception ;
- Produire une documentation complète avant le développement.

---

## 2. Les niveaux d'abstraction

| Niveau | Objectif | Question principale |
|--------|----------|---------------------|
| **Conceptuel** | Ce que le système doit faire (indépendant de toute technologie) | « Que ? » |
| **Logique** | Comment organiser les données et traitements de manière structurée | « Comment organiser ? » |
| **Physique** | Comment implémenter concrètement (technologie choisie) | « Avec quels outils ? » |

---

## 3. Modèle de Données vs Modèle de Traitement

MERISE sépare deux familles de modèles :

### A. Le Modèle de Données

Il décrit **les informations** manipulées par le système et leur structure.

| Modèle | Niveau | Symbole principal | Utilité |
|--------|--------|-------------------|---------|
| **MCD** | Conceptuel | Entités, associations, cardinalités | Conception indépendante de la technologie |
| **MLD** | Logique | Tables, clés primaires, clés étrangères | Préparation à la base de données |
| **MPD** | Physique | Types SQL, index, contraintes | Implémentation dans un SGBD spécifique |

### B. Le Modèle de Traitement

Il décrit **les fonctions** et les **flux de données** du système.

| Modèle | Niveau | Symbole principal | Utilité |
|--------|--------|-------------------|---------|
| **MCT** | Conceptuel | Processus, flux, fichiers | Analyse fonctionnelle |
| **MLT** | Logique | Algorithmes, structuration | Détail des traitements |
| **MOT** | Organisationnel | Acteurs, rôles, organigramme | Qui fait quoi dans l'organisation |

---

## 4. Le cycle de conception MERISE

```
Besoins métiers
     ↓
┌─────────────────┐
│  MCD (Données)  │──────┐
└─────────────────┘      │
                         ↓
┌─────────────────┐  ┌─────────────────┐
│  MCT (Traitement│──►│  MLT (Trait.)   │
│   Conceptuel)   │  │   Logique       │
└─────────────────┘  └─────────────────┘
                         ↓
┌─────────────────┐  ┌─────────────────┐
│  MLD (Données)  │──►│  MPD (Données)  │
│   Logique       │  │   Physique      │
└─────────────────┘  └─────────────────┘
                         ↓
                    MOT (Organisationnel)
```

---

## 5. Le projet fil rouge : Bibliothèque numérique

Tout au long de ce cours, nous modéliserons une **application de gestion de bibliothèque numérique**.

### Entités principales

| Entité | Description |
|--------|-------------|
| Utilisateur | Personne inscrite à la bibliothèque |
| Livre | Ouvrage disponible à l'emprunt |
| Catégorie | Thème ou genre de livre |
| Emprunt | Enregistrement d'un prêt de livre |

### Rôles

| Rôle | Permissions |
|------|-------------|
| Lecteur | Consulter, emprunter (max 3), retourner |
| Bibliothécaire | Gérer livres, catégories, emprunts |
| Administrateur | Gérer utilisateurs, rôles, statistiques |

### Règles métier

- Un lecteur ne peut pas emprunter plus de 3 livres simultanément.
- Un livre indisponible ne peut pas être emprunté.
- Lors d'un retour, le livre redevient disponible.

---

## 6. Exercices

### Exercice guidé

Voir le dossier `exercice-guide/`. Vous y trouverez un énoncé pas à pas pour vous familiariser avec la démarche MERISE.

### Exercice libre

Voir le dossier `exercice-libre/`. Énoncé autonome pour pratiquer la présentation d'un système d'information.

---