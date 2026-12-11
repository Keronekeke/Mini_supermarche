# Mini-supermarché virtuel

Outil d'analyse de ventes pour un supermarché fictif, construit en Python
dans le cadre de ma formation en génie mathématiques et modélisation.

## Problème
Quels produits et quelles catégories rapportent le plus ? Comment vérifier
que mes analyses sont fiables ? Comment prévoir les ventes de demain ?

## Données
Données **simulées** : 20 produits, prix réalistes en FCFA, 30 jours de
ventes (600 lignes). Les prix et les quantités maximales sont des
hypothèses, pas des données de marché réelles.

## Contenu
- `ventes.ipynb` : version 1, génère les ventes simulées, les analyse avec pandas et SQL, et produit les graphiques
- `ventes.csv` : les 600 lignes de la version 1
- `ventes_v1.ipynb` : version 2, ajoute l'effet du jour de la semaine, la prévision et son test
- `ventes_v1.csv` : les 600 lignes de la version 2
- `*.png` : graphiques

## Version 1 : analyse des ventes
- CA total : 23,8 millions de FCFA sur 30 jours
- Riz importé et poulet entier en tête (environ 4 millions chacun)
- Les céréales dominent par le prix moyen, les huiles par le volume

![Top 5 produits](top5_produits.png)
![CA par jour](ca_par_jour.png)
![Volume et CA par catégorie](categories.png)

## Version 2 : effet du jour de la semaine et prévision
Un coefficient est appliqué à chaque jour (samedi x1,5, lundi x0,8...) pour
rendre la simulation plus réaliste. L'analyse retrouve bien l'effet : le
samedi rapporte environ deux fois plus que le lundi.

![CA moyen par jour de la semaine](ca_jour_semaine.png)

**Prévision** : le CA d'un jour est prévu par la moyenne des mêmes jours de
la semaine passés. Testée sur les jours 22 à 30, à partir des jours 1 à 21
seulement :
- erreur moyenne de **12,7 %** avec la prévision par jour de la semaine
- erreur moyenne de **19,9 %** avec une prévision naïve (moyenne de tous les jours)

Une part de l'erreur vient du hasard de la simulation : la variabilité d'un
jour à l'autre est d'environ 12 %.

## Vérification
Total de la version 1 recoupé avec trois méthodes (boucles Python, pandas,
requêtes SQL avec sqlite3) : résultat identique.

## Suite prévue
Coûts et marges (quel produit rapporte du bénéfice ?), gestion de stock
(ruptures, péremption), optimisation des commandes.