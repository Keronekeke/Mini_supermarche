# Mini-supermarché virtuel

Outil d'analyse de ventes pour un supermarché fictif, construit en Python
dans le cadre de ma formation en génie mathématiques et modélisation.

## Problème
Quels produits et quelles catégories rapportent le plus ? Comment vérifier
que mes analyses sont fiables ? Comment prévoir les ventes de demain ?
Le produit qui rapporte le plus en chiffre d'affaires est-il aussi celui qui
rapporte le plus en bénéfice ?

## Données
Données **simulées** : 20 produits, prix réalistes en FCFA, 30 jours de
ventes (600 lignes). Les prix, les prix d'achat et les quantités maximales
sont des hypothèses, pas des données de marché réelles.

## Contenu
- `ventes.ipynb` : version 1, analyse des ventes (pandas, SQL, graphiques)
- `ventes_v1.ipynb` : version 2, effet du jour de la semaine, prévision et test
- `ventes_v2.ipynb` : version 3, coûts, marges et bénéfice
- `ventes.csv`, `ventes_v1.csv`, `ventes_v2.csv` : les données de chaque version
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

## Version 3 : coûts, marges et bénéfice
Chaque produit reçoit un prix d'achat (hypothèse), ce qui permet de calculer
le bénéfice brut : (prix de vente - prix d'achat) x quantité vendue.
La simulation est identique à la version 2 (même graine aléatoire), seuls
les coûts s'ajoutent.

- Sur 30 jours : environ 24,7 millions de FCFA de CA pour environ 3,5 millions
  de bénéfice, soit une marge globale d'environ 14 %.
- Les classements par CA et par bénéfice diffèrent : les produits à faible
  marge (gaz 5 %, lait UHT 6 %) perdent jusqu'à 3 places, ceux à marge élevée
  (eau, jus, papier toilette, tomate) en gagnent 3.
- Une forte marge ne suffit pas : la baguette (30 %) ne rapporte que
  12 285 FCFA, car son prix est bas.
- Les conserves sont dernières en bénéfice (6 200 FCFA sur 30 jours).

![Bénéfice par produit](benefice_par_produit.png)

## Vérification
Total de la version 1 recoupé avec trois méthodes (boucles Python, pandas,
requêtes SQL avec sqlite3) : résultat identique.

## Suite prévue
Gestion de stock (ruptures, péremption) et optimisation des commandes.