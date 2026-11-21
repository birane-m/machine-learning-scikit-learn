# TP 9 — Projet : « How Many Shares? »

📓 Notebook : [`09-Projet-Kaggle.ipynb`](09-Projet-Kaggle.ipynb) · 📄 Prédictions : [`submission.csv`](submission.csv)

## Objectif
Prédire le **nombre de partages** d'un article en ligne à partir de 43 variables qui le décrivent (longueur, liens, images, mots-clés, thème, sentiment, jour de publication). C'est un problème de régression issu d'une compétition Kaggle InClass. L'énoncé est dans `kaggle-project.pdf`.

## Données
5 000 articles étiquetés et 2 000 articles à prédire. La cible est **extrêmement asymétrique** : médiane de 1 403 partages, maximum de 208 300.

## Démarche
1. **Métrique** : la **RMSLE** (RMSE en échelle log), qui mesure une erreur relative et n'est pas dominée par les quelques articles viraux. Tous les modèles apprennent donc `log(1 + partages)`.
2. **Variables** : `log1p` sur 17 variables de comptage asymétriques, one-hot de `category` et `weekday`, ajout de `is_weekend`. On passe ainsi de 43 à 55 variables.
3. **Validation croisée imbriquée** : 5 plis externes pour l'évaluation, 3 plis internes pour choisir les hyperparamètres.
4. **Comparaison des familles de modèles** : linéaire, Ridge, Lasso, k-NN, forêt aléatoire, gradient boosting, SVR.
5. **Modèle final** : moyenne (en log) des 3 meilleurs modèles, puis prédictions sur les 2 000 articles de test.

## Résultats
| Modèle | RMSLE (CV 5 plis) |
|---|---|
| Constante (médiane) | 0,938 |
| Linéaire, **cible brute** | 1,233 |
| Linéaire, cible log | 0,866 |
| Ridge / Lasso | 0,866 / 0,865 |
| k plus proches voisins (k = 50) | 0,871 |
| SVR (noyau RBF) | 0,862 |
| Gradient boosting (HistGB) | 0,852 |
| Forêt aléatoire | 0,848 |
| **Moyenne HistGB + RF + SVR** | **0,845** |

- **La transformation log de la cible est la décision la plus importante** : sans elle, la régression linéaire est pire qu'une constante.
- Les **ensembles d'arbres** sont les meilleurs modèles individuels, et la **moyenne de 3 modèles** de natures différentes améliore encore légèrement le résultat.
- Variables les plus utiles (importance par permutation) : la popularité moyenne des mots-clés (`nb_avea_avek`), la popularité des articles cités en lien, et la **publication le week-end**.

## À retenir
- Le signal est **faible** : le meilleur modèle n'explique qu'environ 18 % de la variance de `log(partages)`. Prédire la viralité d'un article à partir de ces seules métadonnées est intrinsèquement difficile.
- Le **choix de la métrique** et la **transformation de la cible** comptent souvent plus que le choix de l'algorithme.
- La validation croisée **imbriquée** évite de surestimer les performances quand on optimise des hyperparamètres.
- Pour aller plus loin, il faudrait **plus d'information**, comme le texte de l'article ou le contexte de publication, plutôt que des modèles plus complexes.
