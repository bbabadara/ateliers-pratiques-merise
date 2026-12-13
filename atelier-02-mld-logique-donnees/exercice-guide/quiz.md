# Quiz — Atelier 02 : MLD — Modèle Logique de Données

## Questions

**Q1.** Une entité MCD devient dans le MLD :
- [ ] Une vue
- [ ] Une table
- [ ] Une procédure stockée
- [ ] Un index

**Q2.** Dans une association 1,N, la clé étrangère se place :
- [ ] Dans la table du côté "1"
- [ ] Dans la table du côté "N"
- [ ] Dans une table intermédiaire
- [ ] Partout

**Q3.** Pour une association N,N, on crée :
- [ ] Une simple clé étrangère
- [ ] Une table de liaison avec les deux clés primaires
- [ ] Rien de spécial
- [ ] Une clé primaire composite uniquement

**Q4.** La première forme normale (1NF) exige :
- [ ] Pas de clés étrangères
- [ ] Des valeurs atomiques (pas de listes dans une cellule)
- [ ] Toutes les tables en majuscules
- [ ] Au moins 3 tables

**Q5.** La 3NF élimine :
- [ ] Les clés primaires
- [ ] Les dépendances transitives
- [ ] Les clés étrangères
- [ ] Les index

---

## Corrigé

| Question | Réponse | Explication |
|----------|---------|-------------|
| Q1 | **b)** Une table | Chaque entité MCD devient une table MLD |
| Q2 | **b)** Dans la table du côté "N" | La clé de l'entité "1" devient FK dans la table du côté "N" |
| Q3 | **b)** Une table de liaison avec les deux clés primaires | Nécessaire pour résoudre le N,N |
| Q4 | **b)** Des valeurs atomiques | Chaque cellule contient une seule valeur |
| Q5 | **b)** Les dépendances transitives | La 3NF supprime les dépendances entre attributs non-clés |

**Score :** 5/5 = Maîtrise du MLD MERISE