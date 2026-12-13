# Quiz — Atelier 03 : MPD — Modèle Physique de Données

## Questions

**Q1.** Quel type SQL pour un texte de longueur variable jusqu'à 255 caractères ?
- [ ] CHAR(255)
- [ ] VARCHAR(255)
- [ ] TEXT
- [ ] INTEGER

**Q2.** Quelle contrainte empêche les doublons dans une colonne (sauf NULL) ?
- [ ] PRIMARY KEY
- [ ] FOREIGN KEY
- [ ] UNIQUE
- [ ] CHECK

**Q3.** À quoi sert un index ?
- [ ] À chiffrer les données
- [ ] À accélérer les requêtes SELECT sur cette colonne
- [ ] À supprimer les doublons
- [ ] À sauvegarder la table

**Q4.** Quelle est la différence MLD vs MPD ?
- [ ] MLD = abstrait, MPD = spécifique à un SGBD
- [ ] MLD = physique, MPD = logique
- [ ] Il n'y a pas de différence
- [ ] MLD contient du SQL, MPD non

**Q5.** Quelle contrainte lie deux tables entre elles ?
- [ ] PRIMARY KEY
- [ ] FOREIGN KEY
- [ ] UNIQUE
- [ ] DEFAULT

---

## Corrigé

| Question | Réponse | Explication |
|----------|---------|-------------|
| Q1 | **b)** VARCHAR(255) | Stocke des chaînes de longueur variable |
| Q2 | **c)** UNIQUE | Empêche les valeurs en double (NULL autorisé) |
| Q3 | **b)** À accélérer les requêtes SELECT | L'index optimise les recherches |
| Q4 | **a)** MLD = abstrait, MPD = spécifique à un SGBD | Le MPD choisit les types SQL d'un SGBD précis |
| Q5 | **b)** FOREIGN KEY | Lie une table à une autre et impose l'intégrité référentielle |

**Score :** 5/5 = Maîtrise du MPD MERISE