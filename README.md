# Mini-supermarché virtuel

Outil d'analyse de ventes pour un supermarché fictif, construit en Python
dans le cadre de ma formation en génie mathématiques et modélisation.
Objectif à long terme : apprendre à piloter un commerce avec la donnée.

## Problème
Quels produits et quelles catégories rapportent le plus ? Comment vérifier
que mes analyses sont fiables ? Comment prévoir les ventes de demain ?
Le produit qui rapporte le plus en chiffre d'affaires est-il aussi le plus
rentable ? Combien de produits mettre en rayon chaque matin ?

## Données
Données **simulées** : 20 produits, prix réalistes en FCFA, 30 jours de
ventes (600 lignes). Les prix, les prix d'achat, les quantités maximales et
les coûts de stockage sont des hypothèses, pas des données de marché réelles.

## Contenu
- `ventes.ipynb` : version 1, analyse des ventes (pandas, SQL, graphiques)
- `ventes_v1.ipynb` : version 2, effet du jour de la semaine, prévision et test
- `ventes_v2.ipynb` : version 3, coûts, marges et bénéfice
- `ventes_v3.ipynb` : versions 4 et 5, gestion de stock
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

| Méthode | Erreur moyenne |
|---|---|
| Par jour de la semaine | 12,7 % |
| Naïve (moyenne de tous les jours) | 19,9 % |

Une part de l'erreur vient du hasard de la simulation : la variabilité d'un
jour à l'autre est d'environ 12 %.

## Version 3 : coûts, marges et bénéfice
Chaque produit reçoit un prix d'achat (hypothèse), ce qui permet de calculer
le bénéfice brut : (prix de vente - prix d'achat) x quantité vendue.
La simulation est identique à la version 2 (même graine aléatoire), seuls
les coûts s'ajoutent.

- Sur 30 jours : environ 24,7 millions de FCFA de CA pour environ 3,5 millions
  de bénéfice, soit une marge globale d'environ 14 %.
- Les classements par CA et par bénéfice diffèrent : le lait concentré (-4),
  le gaz et le lait UHT (-3) reculent, l'eau, le jus, le papier toilette et la
  tomate (+3) avancent.
- Une forte marge ne suffit pas : la baguette (30 %) ne rapporte que
  12 285 FCFA, car son prix est bas.
- Les conserves sont dernières en bénéfice (6 200 FCFA sur 30 jours), à cause
  de leur faible volume et non de leur marge.

![Bénéfice par produit](benefice_par_produit.png)

## Version 4 : gestion de stock
On part de la demande simulée (version 3) et on cherche, pour chaque produit,
le stock à mettre en rayon chaque matin qui maximise le bénéfice.

**Produits périssables** : un invendu est jeté, donc il coûte son prix d'achat,
alors que perdre une vente ne coûte que la marge.

| Produit | Meilleur stock | Bénéfice avec stock | Bénéfice sans limite (v3) | Part perdue |
|---|---|---|---|---|
| Tomate | 4 kg/jour | 12 000 | 56 200 | 78,6 % |
| Baguette | 6 par jour | 2 700 | 12 285 | 78,0 % |

Le meilleur stock est inférieur à la demande moyenne (environ 9 par jour) :
jeter coûte plus cher que manquer une vente.

![Bénéfice de la tomate selon le stock](stock_tomate.png)

**Conserves** (pas de péremption) : un invendu reste en rayon, il coûte
seulement un frais de stockage par boîte et par jour (hypothèse).

| Frais de stockage | Meilleur stock | Bénéfice | Part perdue |
|---|---|---|---|
| 2 FCFA | 7 | 5 904 | 4,8 % |
| 20 FCFA | 4 | 4 200 | 32,3 % |
| 50 FCFA | 2 | 2 850 | 54,0 % |

Les conserves perdent beaucoup moins que les produits périssables, mais leur
avantage dépend du coût de stockage, qui est une hypothèse à mesurer dans un
vrai magasin. Décision : je les garde, car elles ne se périment pas et
complètent l'offre, à condition que le stockage coûte peu.

## Version 5 : stock par jour de la semaine
Pour la tomate, on compare un stock unique et un stock adapté au jour de la
semaine, calculés sur les jours 1 à 21 et testés sur les jours 22 à 30. Le test
est répété sur 200 mois simulés.

| Méthode | Gain moyen vs stock unique | Mois gagnants |
|---|---|---|
| Indices estimés sur 21 jours | +246 FCFA (+9 %), non concluant | 49 % |
| Indices exacts (plafond) | +510 FCFA (+19 %) | 67 % |

Avec peu d'historique, le stock par jour n'apporte rien de démontrable : les
indices sont trop bruités (marge d'erreur de la moyenne : environ 149 FCFA).
Même avec des indices exacts, le gain reste modeste car la demande
quotidienne est très dispersée.

## Vérification
- **Version 1** : total recoupé avec trois méthodes (boucles Python, pandas,
  requêtes SQL avec sqlite3), résultat identique.
- **Version 2** : la prévision est testée sur des jours inconnus (22 à 30) et
  comparée à une prévision naïve.
- **Version 3** : même graine aléatoire que la version 2, donc même chiffre
  d'affaires, seuls les coûts s'ajoutent.
- **Version 4** : calculs de stock vérifiés à la main sur des cas simples, et
  meilleur stock cohérent avec la théorie (centile de la demande).
- **Version 5** : comparaison répétée sur 200 mois simulés et confrontée à un
  plafond (indices exacts), pour ne pas conclure sur un seul tirage.

## Limites
Un seul stock par matin, livraison immédiate, un seul jour de conservation
pour les produits frais, aucune revente à prix réduit, et le coût d'un client
déçu n'est pas compté. Toutes les valeurs de prix, de coûts et de demande sont
des hypothèses : le projet valide une méthode, pas un marché.

## Suite prévue
Combien de jours d'historique faut-il pour que le stock par jour devienne
rentable ? Puis un tableau de bord réunissant CA, bénéfice, prévision et stock.