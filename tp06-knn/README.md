# TP 6 — k plus proches voisins

📓 Notebook : [`06-NearestNeighbors.ipynb`](06-NearestNeighbors.ipynb)

## Objectif
Régler un classifieur **k-NN** (nombre de voisins, métrique d'évaluation, distance) et le comparer à la régression logistique.

## Données
Les mêmes 183 tumeurs endomètre/utérus décrites par 3 000 gènes qu'au [TP 5](../tp05-regularisation/). Évaluation par validation croisée stratifiée à 10 plis, avec standardisation dans chaque pli.

## Ce qui est fait
1. AUC de validation croisée en fonction de **k** (de 1 à 39), d'abord avec ma boucle, puis avec `GridSearchCV` sur un `Pipeline` scaler + k-NN.
2. Effet de la **métrique d'évaluation** (AUC, accuracy, F1, balanced accuracy, average precision) sur le k choisi.
3. Comparaison avec une régression logistique **non régularisée** et **L2 optimisée**.
4. Comparaison de **5 distances** : euclidienne, Manhattan, Chebyshev, cosinus et corrélation.

## Résultats
- **Choix de k** : l'AUC monte de 0,63 (k = 1) jusqu'à un plateau autour de **0,74 pour k ≈ 29-31**, puis redescend.
- **Le k optimal dépend de la métrique** : 31 pour l'AUC, 25 pour l'average precision, 7 pour l'accuracy et la F1, 3 pour la balanced accuracy.

| Modèle | AUC (CV 10 plis) |
|---|---|
| k-NN, distance de **corrélation** | **0,80** |
| k-NN, Manhattan | 0,79 |
| k-NN, cosinus | 0,75 |
| k-NN, euclidienne | 0,74 |
| k-NN, Chebyshev | 0,55 |
| Régression logistique non régularisée | 0,83 |
| Régression logistique L2 optimisée | 0,83 |

## À retenir
- Un petit k donne un modèle à forte variance (sur-apprentissage), un grand k un modèle à fort biais (frontière trop lisse).
- En **grande dimension** (3 000 gènes), le k-NN souffre du fléau de la dimension. Le modèle linéaire, qui pondère chaque gène, s'en sort mieux.
- **Le choix de la distance est un vrai hyperparamètre.** En génomique, la distance de corrélation, qui compare la forme des profils d'expression, est souvent la plus pertinente.
- Il faut choisir la **métrique d'évaluation selon l'usage** avant d'optimiser les hyperparamètres.
