# TP 2 — Prétraitement des variables

📓 Notebook : [`02-FeatureProcessing.ipynb`](02-FeatureProcessing.ipynb)

## Objectif
Mesurer l'effet de deux prétraitements essentiels : la **standardisation** des variables numériques et l'**encodage** des variables catégorielles.

## Données
- **Vinho verde** (UCI) : 4 898 vins blancs, 11 mesures physico-chimiques et une note de qualité de 3 à 9 (`winequality-white.csv`).
- **Mushrooms** (UCI) : 8 124 champignons décrits par 22 variables catégorielles, et une étiquette comestible / vénéneux (`mushrooms.csv`).

## Ce qui est fait
1. Histogrammes des variables : leurs échelles sont **très différentes** (dioxyde de soufre jusqu'à 440, densité autour de 1).
2. Régression **5-NN** sur la note du vin, sur données brutes puis standardisées. Le scaler est ajusté **sur le train uniquement** pour éviter les fuites de données.
3. Confirmation par **validation croisée à 10 plis** avec un `Pipeline` (scaler + k-NN).
4. Champignons : **LabelEncoder** (un entier par modalité) comparé au **one-hot encoding**, avec un classifieur 5-NN.

## Résultats
| Expérience | Brut | Standardisé |
|---|---|---|
| RMSE 5-NN (jeu de test) | 0,801 | **0,693** |
| RMSE 5-NN (validation croisée 10 plis) | 0,806 ± 0,025 | **0,705 ± 0,020** |

| Encodage (champignons, 1 000 exemples, 5-NN) | Accuracy CV |
|---|---|
| LabelEncoder (22 colonnes) | 0,973 ± 0,013 |
| One-hot (117 colonnes) | **0,999 ± 0,003** |

## À retenir
- Sans standardisation, la distance euclidienne est **dominée par les variables à grande échelle**, et le k-NN ignore des variables pourtant informatives, comme l'alcool.
- Le prétraitement fait partie du modèle : on l'**ajuste sur le train** et on l'applique tel quel au test, idéalement avec un `Pipeline`.
- Coder des catégories par des entiers crée un **ordre artificiel** qui fausse les distances. Le one-hot met toutes les modalités à égale distance les unes des autres.
