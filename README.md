# Mini-supermarché virtuel

Outil d'analyse de ventes pour un supermarché fictif, construit en Python
dans le cadre de ma formation en génie mathématiques et modélisation.

## Problème
Quels produits et quelles catégories rapportent le plus ? Comment vérifier
que mes analyses sont fiables ?

## Données
Données **simulées** : 20 produits, prix réalistes en FCFA, 30 jours de
ventes (600 lignes). Les prix et les quantités maximales sont des
hypothèses, pas des données de marché réelles.

## Contenu
- `ventes.py` : génère les ventes et le fichier `ventes.csv`
- `analyse.py` : analyse avec pandas et produit les graphiques
- `*.png` : graphiques (top 5, CA par jour, catégories)

## Résultats
- CA total : 23,8 millions de FCFA sur 30 jours
- Riz importé et poulet entier en tête (environ 4 millions chacun)
- Les céréales dominent par le prix moyen, les huiles par le volume

## Vérification
Total recoupé avec deux méthodes (boucles Python et pandas) : identique.

## Suite prévue
Prévision de la demande, gestion de stock, coûts et marges.
