# TP 8 — Machines à vecteurs de support (SVM)

📓 Notebook : [`08-SVM.ipynb`](08-SVM.ipynb)

## Objectif
Visualiser ce que fait un SVM (marge, vecteurs de support), comprendre le rôle des hyperparamètres **C** et **γ**, et sélectionner un modèle par validation croisée.

## Données
Le jeu **Iris** : 150 fleurs, 3 espèces (setosa, versicolour, virginica) et 4 mesures (longueur et largeur du sépale et du pétale).

## Ce qui est fait
1. **SVM linéaire** en 2D (variables du sépale) : setosa contre virginica, puis versicolour contre virginica. Tracé de la frontière, des marges et des vecteurs de support.
2. **Noyau RBF** : effet de γ sur le score d'entraînement, frontière du « meilleur » modèle, courbes train/test pour mettre en évidence le sur-apprentissage.
3. Rôle de **C** (score train/test et nombre de vecteurs de support quand C augmente).
4. **Sélection de modèle** avec les 4 variables : `GridSearchCV` (noyau, C, γ) sur données standardisées, puis évaluation sur un jeu de test.
5. **Multi-classe** : stratégies un-contre-un et un-contre-tous.

## Résultats
| Tâche | Modèle | Résultat |
|---|---|---|
| Setosa / virginica, 2 variables | linéaire, C = 1000 | accuracy 1,0, **3 vecteurs de support** |
| Versicolour / virginica, 2 variables | linéaire, C = 1000 | accuracy 0,73, 67 vecteurs de support sur 100 |
| Versicolour / virginica, 2 variables | meilleur modèle par CV (linéaire, C = 1) | CV 0,75, test 0,675 |
| Setosa / virginica, **4 variables** | linéaire, C = 0,01 | CV 1,0, test **1,0** |
| Versicolour / virginica, **4 variables** | RBF, C = 10, γ = 0,1 | CV 0,957, test **1,0** |
| 3 classes, 4 variables | SVC RBF (un-contre-un) | accuracy CV 0,953 |

## À retenir
- La frontière d'un SVM ne dépend que des **vecteurs de support**, c'est-à-dire des points sur la marge ou qui la violent.
- **γ** (noyau RBF) règle la portée de l'influence de chaque point. Un γ grand donne une frontière très tortueuse, avec un risque de sur-apprentissage.
- **C** règle le compromis entre marge large et erreurs d'entraînement. Un C grand donne moins de vecteurs de support et un risque de sur-apprentissage (en test, on tombe à 0,625 avec C = 10⁴).
- Le gain principal est venu des **bonnes variables** (celles des pétales), plus que du noyau.
- Avec 30 exemples de test, une accuracy de 100 % est à relativiser : l'estimation par validation croisée est plus fiable.
