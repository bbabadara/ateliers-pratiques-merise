# Cours MERISE — Modélisation des Systèmes d'Information

🔗 **Dépôt GitHub :** [bbabadara/ateliers-pratiques-merise](https://github.com/bbabadara/ateliers-pratiques-merise) (public)

Apprenez la **modélisation MERISE** (Méthode d'Étude et de Réalisation Informatique pour les Systèmes d'Entreprise) pas à pas. Ce cours est conçu pour être suivi indépendamment ou en complément des cours PHP, Java, Python et UML de ce même dépôt.

## Prérequis

- Aucun prérequis technique particulier
- Un navigateur web (pour lire ce cours)
- Un outil de dessin (Draw.io/diagrams.net, Lucidchart, pgModeler, MySQL Workbench, ou simplement papier + stylo)

## Philosophie du cours

1. **MERISE avant le code** : on modélise le système d'information avant d'écrire une seule ligne de code.
2. **Approche par niveaux** : Conceptuel → Logique → Physique (données), et Conceptuel → Logique → Organisationnel (traitement).
3. **Fil rouge commun** : une application de gestion de bibliothèque numérique (utilisateurs, livres, catégories, emprunts), identique à celle des autres cours de ce dépôt.
4. **Chaque atelier = un modèle MERISE** avec cours, exercice guidé et exercice libre.

## Comment utiliser ce cours

1. Ouvrez le **portail** : `index.html` dans votre navigateur.
2. Suivez les ateliers **dans l'ordre** (00 → 06).
3. Chaque atelier contient :
   - **`README.md`** : le cours détaillé avec des exemples de schémas MERISE et des explications.
   - **`exercice-guide/`** : un énoncé pas à pas avec des éléments à modéliser.
   - **`exercice-libre/`** : un énoncé autonome, sans guide, pour pratiquer en solo.
4. Dessinez vos schémas sur l'outil de votre choix (Draw.io recommandé pour sa simplicité).

## Sommaire des ateliers

| # | Atelier | Modèle MERISE | Domaine |
|---|---------|---------------|---------|
| 00 | Introduction MERISE | Présentation, niveaux d'abstraction | Général |
| 01 | MCD — Modèle Conceptuel de Données | Entités, associations, cardinalités | Données |
| 02 | MLD — Modèle Logique de Données | Tables, clés primaires, clés étrangères | Données |
| 03 | MPD — Modèle Physique de Données | Types SQL, index, contraintes | Données |
| 04 | MCT — Modèle Conceptuel de Traitement | Processus, flux de données | Traitement |
| 05 | MLT — Modèle Logique de Traitement | Algorithmes, structuration | Traitement |
| 06 | MOT — Modèle Organisationnel | Acteurs, rôles, organigramme | Organisation |
| Projet | Conception MERISE complète | Tous les modèles sur le projet Bibliothèque | Données + Traitement + Organisation |

## Projet final

Le dossier `projet-final/` contient la modélisation MERISE complète de l'application Bibliothèque numérique, avec tous les modèles rassemblés (MCD, MLD, MPD, MCT, MLT, MOT).

## Outils recommandés (GRATUITS)

| Outil | Type | Lien |
|-------|------|------|
| Draw.io / diagrams.net | Dessin en ligne | app.diagrams.net |
| Lucidchart | Dessin en ligne (version gratuite limitée) | lucidchart.com |
| pgModeler | Modélisation de base de données | pgmodeler.com.br |
| MySQL Workbench | Ingénierie de base de données | mysql.com/products/workbench |

---

## 🔗 Parcours et liens vers les autres cours

Ce cours fait partie d'un ensemble de 6 supports pédagogiques disponibles dans le dossier parent `cours-php/`.

| Cours | Dossier | Thème principal | Niveau |
|-------|---------|-----------------|--------|
| **PHP POO → Laravel** | `cours-php/` | POO, architecture type Laravel, API REST, projet bibliothèque | Débutant → Avancé |
| **PHP Fondamentaux** | `cours-php-fondamentaux/` | Syntaxe, console CLI, procédural, sessions, PDO, fichiers, sécurité, SPA, MVC maison | Débutant → Intermédiaire |
| **Java** | `cours-java/` | POO, architecture en couches, Spring Boot, MVC, JPA, API REST, Security | Intermédiaire → Avancé |
| **Python** | `cours-python/` | POO, architecture en couches console, Flask, SQLAlchemy, API REST, Django | Intermédiaire → Avancé |
| **UML** | `cours-uml/` | Cas d'utilisation, classes, séquences, activités, états, composants, déploiement (StarUML) | Conception |

### 🗺️ Parcours suggéré depuis ce cours

1. **Java** — pour implémenter le modèle de données MERISE avec Spring Boot
2. **Python** — pour implémenter le modèle de données avec Flask ou Django
3. **UML** — pour compléter la modélisation avec les diagrammes de classes et séquences

### 🏗️ Projet interconnecté

Un **projet transversal Médiathèque complète** assemble tous les cours :
- API REST Java (Spring Boot)
- Interface web PHP procédural (consomme l'API Java)
- Scripts Python d'automatisation
- Conception UML et MERISE

Voir : `../projet-intercours/README.md`