# TP 7 — Arbres de décision, bagging et forêts aléatoires

📓 Notebook : [`07-TreesAndForests.ipynb`](07-TreesAndForests.ipynb)

## Objectif
Comprendre le fonctionnement et les faiblesses d'un **arbre de décision**, puis voir comment les **méthodes d'ensemble** (bagging, forêts aléatoires) les corrigent.

## Données
- Un **jeu jouet 2D** (6 amas gaussiens disposés en damier) pour visualiser les frontières de décision.
- Les 183 tumeurs endomètre/utérus (3 000 gènes), évaluées en validation croisée stratifiée à 5 plis.

## Ce qui est fait
1. Arbre sur le jeu jouet : frontières **horizontales et verticales**, règles apprises (`export_text`), instabilité mise en évidence avec `splitter='random'`.
2. **5 arbres par défaut** sur les tumeurs : variabilité des résultats et courbes ROC.
3. **Arbre optimisé** (profondeur, taille minimale des feuilles, critère) par recherche sur grille **imbriquée** dans la validation croisée.
4. **Bagging** : de 5 à 80 arbres.
5. **Forêt aléatoire** : 5 arbres, puis optimisation du nombre d'arbres et de `max_features`. Comparaison des temps d'entraînement avec le bagging.
6. Comparaison avec les régressions logistiques L1 et L2 optimisées.

## Résultats
| Modèle | AUC (CV 5 plis) |
|---|---|
| Arbre par défaut (moyenne de 5) | 0,555 ± 0,033 |
| Arbre optimisé (profondeur 2 à 5) | 0,634 |
| Bagging, 5 arbres | 0,682 |
| Bagging, meilleur (80 arbres) | 0,738 |
| Forêt aléatoire, 5 arbres | 0,670 |
| **Forêt aléatoire optimisée** (200 arbres, 10 % des gènes par coupe) | **0,788** |
| Régression logistique L1 optimisée | 0,809 |
| Régression logistique L2 optimisée | 0,790 |

- À nombre d'arbres égal, la forêt aléatoire s'entraîne **environ 30 fois plus vite** que le bagging, car chaque coupe n'examine qu'un sous-ensemble des gènes.

## À retenir
- Un arbre seul a un **biais faible mais une variance très forte** : il sur-apprend et change complètement au moindre changement dans les données.
- Le **bagging** fait la moyenne d'arbres entraînés sur des échantillons bootstrap, ce qui réduit la variance.
- La **forêt aléatoire** tire en plus au hasard les variables candidates à chaque nœud. Les arbres sont alors **moins corrélés**, et la moyenne réduit encore plus la variance (et coûte moins cher à calculer).
- Ajouter des arbres ne fait pas sur-apprendre, cela coûte seulement du temps de calcul.
- Avec 183 exemples en dimension 3 000, les **modèles linéaires régularisés restent au niveau des meilleures forêts**.
