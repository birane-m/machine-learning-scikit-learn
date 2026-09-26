# TP 3 — Validation croisée et introduction au projet

📓 Notebook : [`03-ProjectIntro.ipynb`](03-ProjectIntro.ipynb)

## Objectif
Mettre en place une **validation croisée** (d'abord codée à la main, puis avec scikit-learn), explorer les données du projet [« How Many Shares? »](../tp09-projet-kaggle/) et évaluer un premier classifieur.

## Données
5 000 articles en ligne décrits par 43 variables (longueur, liens, images, mots-clés, thème, sentiment, jour…), avec leur nombre de partages. Pour ce TP, le problème est transformé en **classification** : un article est « très partagé » s'il atteint au moins 1 800 partages (40 % des articles).

## Ce qui est fait
1. Implémentation de **`make_Kfolds`** (découpage en K plis) et d'une fonction **`cross_validate`** qui renvoie les prédictions de validation croisée dans l'ordre d'origine.
2. Comparaison avec `StratifiedKFold`, `cross_val_score` et `cross_val_predict` : à plis identiques, **mes prédictions sont exactement les mêmes** que celles de scikit-learn.
3. **Exploration** : distribution de la cible, corrélations, effet du jour et de la catégorie, variables redondantes.
4. **Encodage one-hot** de `weekday` et `category`, appliqué au train et au test avec les mêmes colonnes.
5. **Naive Bayes gaussien** : ses 210 paramètres, évaluation sur le train puis en validation croisée, courbes ROC, effet de la stratification.

## Résultats
| Évaluation du Naive Bayes | Accuracy | AUC |
|---|---|---|
| Sur le jeu d'entraînement (biaisé) | 0,607 | — |
| Validation croisée 5 plis (`make_Kfolds`) | 0,608 | 0,617 |
| Validation croisée 5 plis (`StratifiedKFold`) | 0,608 | 0,601 |
| Classifieur trivial (toujours « peu partagé ») | 0,598 | 0,5 |

- La **cible est très asymétrique** (asymétrie d'environ 11,7, et d'environ 1,1 après passage au log).
- Les corrélations variable-cible sont **faibles** (|r| ≤ 0,22). Les articles du **week-end** sont plus partagés.
- Stratifier ne change presque rien ici (AUC de 0,631 contre 0,629 sur 20 répétitions), car il y a beaucoup d'exemples et les classes sont peu déséquilibrées.

## À retenir
- En K-fold, chaque exemple est testé **une fois** et sert **K − 1 fois** à l'entraînement.
- Évaluer un modèle sur ses données d'entraînement donne une estimation **optimiste**.
- Moyenner l'AUC pli par pli et calculer une AUC unique sur les prédictions regroupées donnent des valeurs proches, mais **pas identiques**.
- Le Naive Bayes fait à peine mieux que le hasard sur ce problème. Le signal est faible, ce que confirmera le projet.
